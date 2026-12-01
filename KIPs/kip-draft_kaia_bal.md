---
kip: <to be assigned>
title: Kaia Block Access List
description: Defines a per-block list of the state changes of a block, how it is validated, and how it is propagated.
author: Yumiel (@yoomee1313)
discussions-to: <URL>
status: Draft
type: Standards Track
category: Core
created: 2026-11-23
requires: 227
---

## Abstract

This KIP defines the Kaia block access list (BAL): every value a block changes, as it stands after each step of the block. It follows the block-level access list of [EIP-7928](#references), adds the Kaia account fields and account resets, and leaves out the reads.

A BAL is a forward state diff. Applying the BAL of block `N` to its parent state gives the state of block `N` without executing the block. This KIP defines the BAL and its hash, how a node validates a BAL it did not produce, and two p2p messages to propagate BALs. From a hard fork, the header commits the BAL hash and the size of a BAL is bounded.

Everything except the hard fork rules applies as soon as nodes implement it. How consensus nodes use BALs while agreeing on a block, such as for parallel execution, is defined in a separate BAL consensus KIP.

## Motivation

To get the state of a past block, a Kaia node today keeps an archive of the state trie or executes the chain from genesis. Both are expensive. A block changes only a few accounts and slots, and a list of those changes is enough to rebuild the state of a block from its parent, to answer historical state queries, and to sync without execution.

Such a list is useful across nodes only if every node produces the same bytes for the same block, so that its hash can be signed or committed. This KIP fixes one encoding and one hash. It reuses EIP-7928 so that tools and reviewers can work from a known specification. It refers to EIP-7928 as of commit `d4c575521d99ec881a444ab3af604e684b5f0743` (2026-10-27) of the `ethereum/EIPs` repository, and later changes to EIP-7928 do not apply. The differences are listed in Rationale.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### Definition

A BAL records how one block changes the state, so that applying the BAL of block `N` to its parent state gives the state of block `N`, and the state after any of its steps, without executing the block. It is a `BlockAccessList`, encoded as RLP: one `AccountChanges` for each account the block changed, sorted by address, each change marked with the index of the step that made it.

```go
type BlockAccessList []AccountChanges
```

**Steps.** A block with `n` transactions is executed in `n+2` steps, in order, each applied to the state left by the one before it. Each step is numbered by its index, from `0` to `n+1`:

- step `0` executes everything before the first transaction;
- step `k`, for `k` from `1` to `n`, executes the `k`-th transaction;
- step `n+1` executes everything after the last transaction.

**Accounts.** The state is a set of accounts and nothing else, so a step changes the state only by changing accounts. An `AccountChanges` holds the changes of one account, one list for each kind of change:

```go
type AccountChanges struct {
    Address        common.Address
    StorageChanges []SlotChanges           // one list for each storage slot
    StorageReads   []*uint256.Int          // reads; always empty, kept for EIP-7928
    BalanceChanges []Change[*uint256.Int]
    NonceChanges   []Change[uint64]
    CodeChanges    []Change[[]byte]
    AccountRecords []Change[AccountRecord]
    Resets         []uint32
}
```

The first six fields and every integer encoding are those of EIP-7928; `AccountRecords` and `Resets` are added by this KIP. The kinds of change are:

- **Balance, nonce, code**: the value after the step, with the index of the step.

  ```go
  type Change[T any] struct {
      Index uint32 // the index of the step
      Value T      // the value after the step
  }
  ```

- **Storage slot**: the same, with one list for each slot, sorted by slot. A slot with no change is left out.

  ```go
  type SlotChanges struct {
      Slot    *uint256.Int
      Changes []Change[*uint256.Int]
  }
  ```

- **Account record**: the Kaia account fields that Ethereum accounts do not have. They change rarely, so one record holds them all instead of a list for each. It holds only these fields, so every node writes the same bytes.

  ```go
  type AccountRecord struct {
      Type          uint8  // 0: legacy, 1: externally owned, 2: smart contract
      HumanReadable bool
      Key           []byte // the RLP encoding of the AccountKey; empty for a legacy account
      CodeInfo      uint8  // code format and VM version; 0 if the account has none
  }
  ```

- **Reset**: the step deleted the account, or created it again while it existed. Only the index of the step is held. Every earlier value of the account, including its storage, no longer applies. A deletion and a recreation in the same step are one reset. An account that does not exist has no account record, so a new account always has an account record change, and a reset without one is a deletion.

Every list of changes, and `Resets`, is sorted by index, with at most one entry per index.

### Generation

Every node that executes a block MUST generate its BAL as follows. Block `0` is not executed: its state is built from the genesis allocation, so it has no BAL.

#### Recording

`bal` holds the `AccountChanges` of each account of the block; the BAL is these, sorted as in Definition. Only values that end a step different from their base are recorded. A node records each step `i`, from `0` to `n+1`, in three stages:

1. Execute step `i`, noting each account it touches: whether it reset the account, and which storage slots it wrote.

   ```go
   touched := execute(i)
   ```

2. At the end of step `i`, take each account it touched and record it.

   ```go
   for account, touch := range touched {
       record(i, account, touch)
   }
   ```

3. Compare the account at the end of step `i` with its base, and record each value that differs. The base is the account at the end of step `i-1`, or an empty account if step `i` reset it.

   ```go
   func record(i int, account Address, touch Touch) {
       base, now := stateAt(i-1, account), stateAt(i, account) // stateAt(-1, ·) is the parent state
       if touch.Reset {
           bal[account].Resets = append(bal[account].Resets, i)
           base = Account{} // a reset drops every earlier value, including storage
       }
       for _, v := range values(touch) { // balance, nonce, code, account record, each slot in touch.Slots
           if now.Get(v) != base.Get(v) {
               bal[account].Append(v, Change{i, now.Get(v)}) // to the list of v, e.g. BalanceChanges
           }
       }
   }
   ```

### Validation

The BAL hash of a block is the hash of the RLP encoding of its BAL:

```
bal_hash = keccak256(rlp(bal))
```

The BAL of a block that changes nothing encodes to `0xc0`, and its hash is `0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347`.

A node uses a BAL it did not produce only after three checks. A BAL that fails any of them is invalid.

- **Form.** The BAL MUST follow the rules in Definition: the sort orders, no slot without a change, and an empty `StorageReads`. A decoder MUST reject a BAL that does not.
- **Size.** For a block from `FORK_BLOCK`, the BAL MUST have at most `32,768` write entries. Each account in the BAL counts as one entry, and each slot in its `StorageChanges` counts as one more, however many steps changed it. The value is provisional: the largest BAL on Kairos up to block 143,188,913, reads included, had 21,138 entries. It is fixed once every block before `FORK_BLOCK` is checked to stay within it.
- **Hash.** Its hash MUST equal a BAL hash the node trusts for the block. The state root is not enough: it proves only the end state, and two BALs with different values after intermediate steps can give the same root.

Until the node has a trusted BAL hash for the block, it MUST NOT use the BAL. A node trusts the BAL hash of a block from one of these sources:

1. **Its own production**: the node executed the block and produced the BAL.
2. **The Kaia Foundation**: BAL hashes that the foundation publishes through a trusted channel. For example, the foundation can sign a list of BAL hashes and ship it in the client release package. How the list is built, signed, and shipped is not part of this KIP.
3. **The block header**: from `FORK_BLOCK`, the header commits the BAL hash, as defined below.

#### From FORK_BLOCK

From the hard fork block `FORK_BLOCK` (to be set), the following are consensus rules. They are the only part of this KIP that needs a hard fork. Everything else applies as soon as a node implements it, for every block from block `1`.

- **Header field.** The block header includes a new field `BlockAccessListHash`, the BAL hash of the block. It is appended after `VRank`, the last field of the header ([KIP-227](#references)), and is RLP-encoded like the other optional fields added at hard forks.
- **Block validity.** A node that executes a block produces its BAL. The block is valid only if the hash of that BAL equals `BlockAccessListHash`, and the BAL passes the Size check.
- **Block production.** A block producer leaves out a transaction that would make the BAL cross the entry limit.

```go
type Header struct {
    ParentHash          common.Hash
    // ... existing fields ...
    BaseFee             *big.Int
    RandomReveal        []byte
    MixHash             []byte
    BlobGasUsed         *uint64
    ExcessBlobGas       *uint64
    VRank               []byte
    BlockAccessListHash common.Hash  // New field
}
```

### Propagation

A BAL is not part of the block, so nodes exchange BALs with two messages added to the Kaia p2p protocol from version `kaia/69`. A node MUST NOT send them to a peer whose negotiated version is lower.

| Message | Code | Body |
| :--- | :--- | :--- |
| `BALsRequest` | to be assigned | `List[Hash32]`: block hashes |
| `BALs` | to be assigned | `List[bytes]`: one entry per requested hash, in order |

Each entry of `BALs` is the RLP encoding of the BAL of the requested block, so its keccak256 is the BAL hash. An empty byte string means the node does not have that BAL. A node SHOULD stop adding entries once the response exceeds 2 MiB, and a receiver MUST accept a response with fewer entries than requested. A receiver validates each BAL as defined in Validation.

## Rationale

### Differences from EIP-7928

This KIP keeps the encoding of EIP-7928 and differs as follows:

| | EIP-7928 | This KIP |
| :--- | :--- | :--- |
| Values kept | after each block access index | after each block access index |
| Kaia-only fields | none | `AccountRecords`, `Resets` |
| Kinds recorded | writes and reads | writes only |
| Size bound | `bal_items <= block_gas_limit // ITEM_COST` | at most 32,768 write entries, from `FORK_BLOCK` |
| Header commitment | the BAL hash in the header | the BAL hash in the header, from `FORK_BLOCK` |

### Kaia-specific contents

The contents of a BAL must differ from EIP-7928 in two ways:

- **Resets.** Ethereum uses BALs only after EIP-6780, from which `SELFDESTRUCT` no longer deletes an existing account. Kaia BALs start at block `1`, so they also cover blocks before Kaia adopted EIP-6780, where accounts were deleted and created again. Without resets, applying the BAL of such a block would not give its state.
- **Writes only.** Rebuilding a state needs no reads. Leaving them out makes the BAL smaller and keeps read rules, which depend on execution details, out of what nodes must agree on. Their use as prefetch hints belongs to the BAL consensus KIP.

JSON-RPC stays compatible with Ethereum tools:

- `eth_getBlockAccessList` returns a BAL in the JSON form of the Ethereum execution APIs. That form has no place for `AccountRecords` and `Resets`, so they are left out, and `storageReads` is empty.
- `kaia_getBlockAccessList` returns the same JSON with `accountRecords` and `resets` added.

### Foundation hashes

Blocks before `FORK_BLOCK` never commit their BAL, so a node that did not execute them cannot check their intermediate values. This matters for the history node ([Kaia history node KIP](#references)), which Kaia intends as the default node: it keeps the BAL of every block from block `1` and answers state queries at any past block from the current state and these BALs, without past state tries. Such a node can take past BALs from peers instead of executing from genesis only if it trusts their hashes. The foundation already ships the client, so a hash list in the same release adds no new trust. From `FORK_BLOCK` the header commits the hash, and neither source is needed.

## Backwards Compatibility

Before `FORK_BLOCK`, this KIP changes no block, header, transaction, or state transition. Nodes on `kaia/68` or lower keep working and are not sent the new messages.

From `FORK_BLOCK`, the header field, block validity, and block production rules are consensus rules and need the hard fork. Nodes that do not implement them cannot follow the chain after `FORK_BLOCK`.

The encoding, the contents, and the BAL hash MUST NOT change once BAL hashes of past blocks are published or committed.

## Test Cases

To be added: encoded BALs and their hashes for an empty block, a value transfer, a fee-delegated transaction, a contract deployment, an `AccountKey` update, a deleted account, an account created again in the same block, and system changes at steps `0` and `n+1`.

## Implementation

To be linked.

The index of a step is what EIP-7928 and the implementation call the block access index.

## Security Considerations

- **Intermediate values.** The state root verifies only the end state. A BAL with wrong intermediate values still reproduces it, which is why a BAL MUST NOT be used before its hash is validated.
- **Foundation hashes.** A node that uses foundation hashes trusts the foundation for intermediate values. A node that does not want this executes the blocks itself.
- **Form.** If one block had more than one valid encoding, it would have more than one BAL hash, and a correct BAL could fail the comparison with a trusted hash. Rejecting every BAL that breaks the rules in Definition keeps one encoding and one hash per block.
- **Size.** Before `FORK_BLOCK`, a block producer is not bound by the entry limit. Decoders SHOULD stop decoding a BAL from a peer once it exceeds the limit.

## References

- [KIP-227: Candidate and Validator Evaluation](https://kips.kaia.io/KIPs/kip-227).
- [Kaia history node KIP](./kip-draft_kaia_history_node.md) (draft).
- [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928), as of commit `d4c575521d99ec881a444ab3af604e684b5f0743`.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
