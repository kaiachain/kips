---
kip: <to be assigned>
title: Kaia Block Access List
description: Defines the per-step state diff of a block, how it is validated and exchanged, and how validators agree on it.
author: Yumiel (@yoomee1313)
discussions-to: <URL>
status: Draft
type: Standards Track
category: Core
created: 2026-11-23
requires: 227
---

## Abstract

This KIP defines the Kaia block access list (BAL): the changes a block makes to the state, step by step. It follows [EIP-7928](#references), adds the Kaia account fields, account deletions, and storage clears, and leaves out the reads. It also defines how a node validates a BAL it did not produce and how nodes exchange BALs. From the hard fork that activates this KIP, the header commits the BAL hash, the size of a BAL is bounded, and validators agree on the reads and writes of a proposed block.

## Motivation

A Kaia node that needs the state of a past block keeps an archive of state tries or executes the chain from genesis. Both are costly. A block changes few accounts and slots, and a list of those changes is enough to:

- rebuild the state of a block from its parent, without execution;
- answer state queries at any past block;
- with the reads added, let validators load state ahead and execute a proposed block in parallel.

Such a list is useful across nodes only if every node produces the same bytes for the same block, so that its hash can be committed. This KIP fixes one encoding and one hash, reusing EIP-7928 as of commit `d4c575521d99ec881a444ab3af604e684b5f0743` (2026-10-27) of `ethereum/EIPs`. Later changes to EIP-7928 do not apply.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

`FORK_BLOCK` is the first block of the hard fork that activates this KIP.

### Definition

A BAL records how one block changes the state. Applying the BAL of block `N` to its parent state gives the state of block `N`, and the state after any of its steps, without executing the block. It is a `BlockAccessList`, encoded as RLP, holding one `AccountChanges` for each account the block changed, sorted by address.

```go
type BlockAccessList struct {
    Accounts []AccountChanges
}
```

**Steps.** A block with `n` transactions is executed in `n+2` steps, in order, each on the state the previous one left. Each step has an index, from `0` to `n+1`:

- step `0` executes everything before the first transaction;
- step `k`, for `k` from `1` to `n`, executes the `k`-th transaction;
- step `n+1` executes everything after the last transaction.

EIP-7928 calls the index of a step the block access index.

**Accounts.** The state is a set of accounts and nothing else, so a step changes the state only by changing accounts. An `AccountChanges` holds the changes of one account, one list for each kind of change:

```go
type AccountChanges struct {
    Address        common.Address
    StorageChanges []SlotChanges   // one list for each storage slot
    StorageReads   []common.Hash   // empty, kept for EIP-7928
    BalanceChanges []BalanceChange
    NonceChanges   []NonceChange
    CodeChanges    []CodeChange
    AccountRecords []AccountRecord
    Deleted        []uint32
    StorageCleared []uint32
}
```

The first six fields follow EIP-7928, except that slots and storage values are 32-byte hashes. `AccountRecords`, `Deleted`, and `StorageCleared` are added by this KIP. The kinds of change are:

- **Balance, nonce, code**: the value after the step, with the index of the step.

  ```go
  type BalanceChange struct {
      BlockAccessIndex uint32 // the index of the step
      PostBalance      *big.Int
  }
  type NonceChange struct {
      BlockAccessIndex uint32
      NewNonce         uint64
  }
  type CodeChange struct {
      BlockAccessIndex uint32
      NewCode          []byte
  }
  ```

- **Storage slot**: the same, with one list for each slot, sorted by slot. A slot with no change is left out.

  ```go
  type SlotChanges struct {
      Slot    common.Hash
      Changes []StorageChange
  }
  type StorageChange struct {
      BlockAccessIndex uint32
      NewValue         common.Hash
  }
  ```

- **Account record**: the Kaia account fields that Ethereum accounts do not have. They change rarely, so one record holds them all.

  ```go
  type AccountRecord struct {
      BlockAccessIndex uint32
      Type             uint8  // 0: legacy, 1: externally owned, 2: smart contract
      HumanReadable    bool
      Key              []byte // the RLP encoding of the AccountKey; empty for a legacy account
      CodeInfo         uint8  // code format and VM version; 0 if the account has none
  }
  ```

- **Deletion**: the step deleted an account that existed. Only the index is held. Every earlier value of the account, including its storage, no longer applies, and changes with the same index come from creating it again later in the step.
- **Storage clear**: the step created again an account that existed, without deleting it, so its storage starts empty. Only the index is held. Every slot the step writes is recorded, even with its earlier value, and so is the account record.

An account that does not exist has no account record, so a new account always has an account record change.

Every list of changes, `Deleted`, and `StorageCleared` is sorted by index, with at most one entry per index.

### Generation

Every node that executes a block MUST generate its BAL as follows. Block `0` is built from the genesis allocation, not executed, and has no BAL.

`bal` holds the `AccountChanges` of each account; the BAL is these, sorted as in Definition. Only values that end a step different from their base are recorded. A node records each step `i`, from `0` to `n+1`, in three stages:

1. Execute step `i`, noting each account it touches: whether it deleted the account or created it again, and which storage slots it wrote.

   ```go
   touched := execute(i)
   ```

2. At the end of step `i`, take each account it touched and record it.

   ```go
   for account, touch := range touched {
       record(i, account, touch)
   }
   ```

3. Compare the account at the end of step `i` with its base, and record each value that differs. The base is the account at the end of step `i-1`: empty after a deletion, and without storage or account record after a storage clear.

   ```go
   func record(i int, account Address, touch Touch) {
       base, now := stateAt(i-1, account), stateAt(i, account) // stateAt(-1, ·) is the parent state
       if touch.Deleted && base.Exists() {
           bal[account].Deleted = append(bal[account].Deleted, i)
           base = Account{} // later values in the step come from creating it again
       }
       if touch.Recreated && base.Exists() {
           bal[account].StorageCleared = append(bal[account].StorageCleared, i)
           base.Storage, base.Record = nil, nil // nil differs from any value, so these are always recorded
       }
       for _, v := range values(touch) { // balance, nonce, code, account record, each slot in touch.Slots
           if now.Get(v) != base.Get(v) {
               bal[account].Append(v, i, now.Get(v)) // to the list of v, e.g. BalanceChanges
           }
       }
   }
   ```

### Validation

```
bal_hash = keccak256(rlp(bal))
```

The BAL of a block that changes nothing encodes to `0xc1c0`, and its hash is `0x959684cc863003d5ac5cb31bcf5baf7e1b4fc60963fcc36fbc1bf4394a0e2e3c`.

**Checks.** A BAL that fails either check is invalid:

- **Form.** The BAL MUST follow the rules in Definition: the sort orders, no slot without a change, and an empty `StorageReads`. A decoder MUST reject a BAL that does not.
- **Size.** For a block from `FORK_BLOCK`, the BAL MUST have at most `32,768` write entries: one for each account, and one more for each slot in its `StorageChanges`, however many steps changed it. The value is provisional: it allows 16,000 value transfers between distinct accounts, two entries each, and is fixed once every block before `FORK_BLOCK` is checked to stay within it.

**Header.** From `FORK_BLOCK`, the header has `BlockAccessListHash`, the BAL hash of the block. The block is valid only if the BAL that executing it produces passes the checks and its hash equals `BlockAccessListHash`. A block producer leaves out a transaction that would make the BAL fail the Size check. The field is appended after `VRank` ([KIP-227](#references)) and is RLP-encoded like the other optional fields added at hard forks.

```go
type Header struct {
    ParentHash          common.Hash
    // ... existing fields ...
    VRank               []byte
    BlockAccessListHash common.Hash // new field
}
```

**Computation cost.** From `FORK_BLOCK`, the computation cost of the opcodes that the transactions of a block execute MUST total at most `400,000,000`. A block producer leaves out a transaction that would cross it. The value is provisional: it scales the per-transaction limit of `150,000,000`, set for 150 ms, to the 400 ms a proposer spends executing a block, and is to be set again from measurements.

**Before the hard fork.** For a block before `FORK_BLOCK`, the state root does not prove the BAL: it proves only the end state, and two BALs that differ after intermediate steps can give the same root. A node uses such a BAL only if it passes the checks and one of the following holds:

1. **Its own production**: the node executed the block and produced the BAL.
2. **The Kaia Foundation**: its hash equals one that the foundation publishes through a trusted channel, for example a signed list shipped in the client release. How the list is built and shipped is not part of this KIP.

A node that applies a BAL instead of executing the block SHOULD check, as a sanity check, that the resulting state root equals the one in the header.

### Propagation

A BAL is not part of the block. Nodes exchange BALs with messages added to the Kaia p2p protocol from `kaia/69`, and MUST NOT send them to a peer on a lower version.

**Past blocks.**

| Message | Code | Body |
| :--- | :--- | :--- |
| `BALsRequest` | to be assigned | `List[Hash32]`: block hashes |
| `BALs` | to be assigned | `List[bytes]`: one entry per requested hash, in order |

- Each entry of `BALs` is the RLP encoding of the BAL of the requested block, so its keccak256 is the BAL hash.
- An empty entry means the node does not have that BAL.
- A node SHOULD stop adding entries once the response exceeds 2 MiB, and a receiver MUST accept a response with fewer entries.
- A receiver validates each BAL as defined in Validation.

**New blocks.** A node that sends a whole block from `FORK_BLOCK` to a peer SHOULD send its BAL with it, so that the peer can apply the BAL instead of executing the block, after checking it against `BlockAccessListHash`. The message is to be defined.

### Consensus

From `FORK_BLOCK`, validators also agree on the reads of a block, so that they can load state ahead and execute transactions in parallel.

**Full BAL.** The full BAL of a block is its BAL with the reads added:

- every account the block reads without changing it, with an `AccountChanges` that holds no changes;
- in `StorageReads` of each account, every slot the block reads without changing it, sorted by slot.

It follows the Form check, except that `StorageReads` may be non-empty. Removing the reads gives the BAL. What counts as a read follows EIP-7928; the Kaia-specific cases, such as fee payers, `AccountKey` checks, and system contracts at steps `0` and `n+1`, are to be defined.

```
full_bal_hash = keccak256(rlp(full_bal))
```

**Rules.**

- `PRE-PREPARE` MUST carry `full_bal_hash` in `Parts`, a field appended after its existing optional fields, as a part of kind `1` with 32 bytes of data. A node ignores parts of a kind it does not know; the kinds a node needs to get the block are enabled by a hard fork. Before `FORK_BLOCK`, `Parts` is empty and not encoded.

  ```go
  type Preprepare struct {
      View                   *View
      Proposal               Proposal
      RoundChangeCertificate []*Message
      PreparedMessages       []*Message
      Parts                  []Part // new field
  }
  type Part struct {
      Kind uint64
      Data []byte
  }
  ```

- A proposal is valid only if executing the block gives the full BAL whose hash is `full_bal_hash`. A validator MUST NOT send `COMMIT` for a proposal that is not.
- The proposer MAY send BAL data with the proposal, such as in proposal fragments, so that validators can load state ahead and execute in parallel. BAL data has the form of a full BAL, but its content is left to implementations: validators agree only on `full_bal_hash`.
- A validator does not vote in the round for a proposal unless:
  - its BAL data has at most `65,536` entries, counted as in the Size check, with each slot in `StorageReads` and each account only read counting as one more;
  - the RLP encodings of its transactions and of its BAL data total at most `11,534,336` bytes, 1 MiB under the largest consensus message.
- The reads are not committed in the header and not stored with the block.

## Rationale

### Differences from EIP-7928

| | EIP-7928 | This KIP |
| :--- | :--- | :--- |
| Values kept | after each block access index | after each block access index |
| Encoding | a list of account changes; slots and values as integers | a struct holding that list; slots and values as 32-byte hashes |
| Kaia-only fields | none | `AccountRecords`, `Deleted`, `StorageCleared` |
| Kinds recorded | writes and reads | writes; reads only in consensus |
| Size bound | `bal_items <= block_gas_limit // ITEM_COST` | at most 32,768 write entries, from `FORK_BLOCK` |
| Header commitment | the BAL hash in the header | the BAL hash in the header, from `FORK_BLOCK` |

### Kaia-specific contents

The contents must differ from EIP-7928 in two ways:

- **Deletions and storage clears.** Ethereum uses BALs only after EIP-6780, from which `SELFDESTRUCT` no longer deletes an existing account. Kaia BALs start at block `1`, so they also cover blocks before Kaia adopted EIP-6780, where accounts were deleted and created again. Without these, applying such a BAL would not give the state.
- **Writes only.** Rebuilding a state needs no reads. Leaving them out makes the BAL smaller and keeps read rules, which depend on execution details, out of the chain. Validators still agree on reads, as defined in Consensus.

JSON-RPC stays compatible with Ethereum tools:

- `eth_getBlockAccessList` returns a BAL in the JSON form of the Ethereum execution APIs, without `AccountRecords`, `Deleted`, and `StorageCleared`, which that form has no place for, and with `storageReads` empty.
- `kaia_getBlockAccessList` returns the same JSON with `accountRecords`, `deleted`, and `storageCleared` added.

### Reads in consensus

- **Exact match.** The full BAL must match exactly, so a proposer cannot claim reads or writes the block does not make.
- **Hash only.** Validators agree on `full_bal_hash`, not on the BAL data sent with a proposal. The data only helps execution, and what helps most changes as clients improve, for example leaving out changes a validator can predict, such as those of value transfers.

### Foundation hashes

A node that answers past state queries from the current state and BALs can take past BALs from peers, instead of executing from genesis, only if it trusts their hashes. Blocks before `FORK_BLOCK` do not commit them. The foundation already ships the client, so a hash list in the same release adds no new trust.

## Backwards Compatibility

Only the header field, the Size and computation cost checks, and Consensus need the hard fork, from `FORK_BLOCK`. Everything else applies as soon as a node implements it, for every block from block `1`, and changes no block, header, transaction, or state transition. Nodes on `kaia/68` or lower keep working and are not sent the new messages. From `FORK_BLOCK`, nodes that do not implement the hard fork rules cannot follow the chain.

The encoding, the contents, and the BAL hash MUST NOT change once BAL hashes of past blocks are published or committed.

## Test Cases

To be added: encoded BALs and their hashes for an empty block, a value transfer, a fee-delegated transaction, a contract deployment, an `AccountKey` update, a deleted account, an account created again in the same block, and system changes at steps `0` and `n+1`.

## Implementation

To be linked.

## Security Considerations

- **Foundation hashes.** A node that uses foundation hashes trusts the foundation for intermediate values. A node that does not want this executes the blocks itself.
- **Form.** A block with more than one valid BAL encoding would have more than one BAL hash, and a correct BAL could fail the comparison with a trusted hash.
- **Size.** Before `FORK_BLOCK`, a block producer is not bound by the entry limit. Decoders SHOULD stop decoding a BAL from a peer once it exceeds the limit.
- **BAL data.** BAL data that is wrong, slow to use, or missing only slows validators, within the limits above: they still execute the block and check `full_bal_hash`.
- **Equivocation.** `full_bal_hash` in `PRE-PREPARE` binds the proposal to one full BAL, so a proposer cannot send different lists to different validators unnoticed.

## References

- [KIP-227: Candidate and Validator Evaluation](https://kips.kaia.io/KIPs/kip-227).
- [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928), as of commit `d4c575521d99ec881a444ab3af604e684b5f0743`.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
