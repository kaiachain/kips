---
kip: <to be assigned>
title: Proposal Fragments in KaiaBFT
description: Proposers send the transactions of a proposal in parts ahead of PRE-PREPARE, so that validators can start executing before the whole proposal arrives.
author: Yumiel (@yoomee1313)
discussions-to: <URL>
status: Draft
type: Standards Track
category: Core
created: 2026-12-02
requires: 334
---

## Abstract

The proposer of a block sends its body contents to the validators in parts while executing it, ahead of `PRE-PREPARE`. Validators can prepare the block before the proposal arrives, for example by checking signatures and loading state. `PRE-PREPARE` still decides the proposal, and validators vote only on it.

## Motivation

KaiaBFT produces a block every second. Within that second, the proposer builds the block and sends it whole in `PRE-PREPARE`, and only then can validators execute it and vote.

Sending takes much of that second. The [BAL KIP](#references) sizes its block limit for 16,000 value transfers, and such a block carries 1.9 MB of transactions and 1.5 MB of block access list, which validators need to execute in parallel. With at most 50 active validators by default, the proposer sends this to 49 others: 168 MB, or 0.45 s at 3 Gbps, about what a cloud VM allows per external connection.

The proposer need not wait for the finished block to start sending. It knows each transaction once it has executed it, and only `PRE-PREPARE` needs the state root. If it sends the block contents in parts while executing:

- sending overlaps building;
- validators check signatures and load state while the parts arrive;
- validators are ready to execute when the last part arrives, at about 0.6 s instead of 1.1 s.

Sizes are RLP encodings; times include 100 ms in flight between regions.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

These rules apply from `FORK_BLOCK`, the first block of the hard fork that activates this KIP.

### Definition

A proposer sends a block as a sequence of `ProposalFragment` messages, a KaiaBFT message with code `5`, each in the consensus message envelope that carries the signature of the sender, as other KaiaBFT messages are. It sends at least one fragment, even for a block without transactions, and sends them all again in a new `view`:

```go
type ProposalFragment struct {
    View    View                 // the sequence and round of the proposal
    Index   uint32               // the position of the fragment, from 0
    Last    bool                 // whether it is the last fragment
    Context *BlockContext        // in the fragment with Index 0 only
    Txs     []*types.Transaction // the next transactions of the block, in block order
    BAL     []byte               // RLP-encoded BAL data, if the BAL KIP is active
}
```

`BlockContext` holds the header fields that execution reads and that only the proposer can choose. `Time` is read by `TIMESTAMP`, and `RandomReveal` gives the `MixHash` that `PREVRANDAO` reads:

```go
type BlockContext struct {
    Time         *big.Int
    RandomReveal []byte
}
```

A node MAY pre-execute the transactions of the fragments before `PRE-PREPARE` arrives, with `Context` and the other header fields that it derives from the parent block and the proposer.

If the [Kaia block access list KIP](#references) (BAL KIP) is active, `BAL` holds BAL data, as that KIP defines it. Its content, and how it is split across fragments, is left to implementations, and validators agree only on the hash of the full BAL in `PRE-PREPARE`.

A node that receives fragments MAY prepare the block before `PRE-PREPARE` arrives, for example by checking signatures and loading state. It MUST NOT vote before `PRE-PREPARE` arrives.

### Validation

1. A validator assembles the block from the fragments as they arrive, in index order. It accepts only fragments signed by the proposer of their `view`, at most one for each index and none after the last, with transactions and BAL data of at most `11,534,336` bytes in total for one `view`.
2. After the last fragment, the proposer sends `PRE-PREPARE` with the block with an empty transaction list; one with transactions is invalid. The block hash is the hash of the header, so it does not change.
3. A validator that has every fragment up to the last one puts their transactions into the block and validates it as before. It also checks that the header holds the values of `Context`.
4. A validator missing any fragment handles the proposal as not received, and the round changes as usual.

## Rationale

### PRE-PREPARE still decides

Fragments only let a validator start early. The proposal is still the signed header in `PRE-PREPARE`, so the voting rules and their safety do not change, and a validator never votes on fragments alone.

### No recovery for missing fragments

Fragments travel on the same connection as `PRE-PREPARE`, so a validator rarely misses one without missing `PRE-PREPARE` too. KaiaBFT already handles a missed `PRE-PREPARE` by changing the round, so a missed fragment is handled the same way, without a new request message. The same holds across rounds: a prepared certificate ([KIP-334](#references)) holds only the header, as `PRE-PREPARE` does, and a proposer that must propose a prepared block again without its transactions does not propose, so the round changes again.

## Backwards Compatibility

This KIP changes the consensus messages from `FORK_BLOCK` and needs the hard fork that activates it. Validators that do not implement it cannot take part in consensus after `FORK_BLOCK`. Non-validator nodes are not affected.

## Security Considerations

- **Withheld fragments.** A proposer can withhold fragments from some or all validators. They handle the proposal as not received, as when a proposer withholds `PRE-PREPARE`.
- **Mismatched fragments.** Fragments that do not match the header waste the work done on them, but validators vote only on `PRE-PREPARE`.
- **Size.** A proposer can send fragments and never send `PRE-PREPARE`. Validators accept at most `11,534,336` bytes of fragments for one `view`, so this costs them at most one proposal of work.

## References

- Kaia block access list KIP (`kip-draft_kaia_bal.md`, number to be assigned).
- [KIP-334: Prepared Certificates Across Rounds](https://kips.kaia.io/KIPs/kip-334).

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
