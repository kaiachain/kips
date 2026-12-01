---
kip: <to be assigned>
title: Kaia History Node
description: Defines a node that keeps every past block and its block access list, and answers state queries at any past block without an archive state trie.
author: Yumiel (@yoomee1313)
discussions-to: <URL>
status: Draft
type: Standards Track
category: Storage
created: 2026-11-23
---

## Abstract

This KIP defines the Kaia history node: a node that keeps every block from genesis, the block access list (BAL) of every block, and the current state. From these it answers state queries at any past block, and at any transaction within it, with the same results as an archive node, without keeping the state trie of past blocks.

It also defines what a history node serves to peers, and one p2p message, `HistoryRange`, with which every node announces the past data it holds.

The BAL, its hash, and when a node may trust a BAL are defined in the [Kaia block access list KIP](#references). This KIP needs no hard fork.

## Motivation

An archive node answers state queries at past blocks by keeping the state trie of every block. It grows by every trie node each block rewrites, which makes it the largest and slowest node to run. A full node is smaller but answers state queries only near the head.

A BAL records every change of a block, so the current state and the BALs of all blocks are enough to answer the same queries as an archive node. Kaia intends this to be the default node. This KIP fixes what such a node must hold and answer, so that applications, operators, and peers can rely on it independently of the client.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### Node types

| Node | Past blocks and receipts | BALs | State |
| :--- | :--- | :--- | :--- |
| Archive | all | not required | the state trie of every block |
| Full | all | not required | state tries at intervals |
| History | all | all | the current state |
| Light | a recent window | a recent window | the current state |

Light nodes are meant for consensus nodes. Only the history node is defined by this KIP. The others are listed for comparison.

### What a history node keeps

A history node MUST keep, from genesis to its head:

- every header, body, and receipt;
- the BAL of every block from block 1, each one trusted as required by the BAL KIP;
- the current state.

It MAY keep more, such as indexes that make past lookups faster. How it stores the data is not part of this KIP.

### What a history node answers

For any block `N` up to its head, a history node MUST answer every API method that reads the state at a block with the same result as an archive node. This covers balances, nonces, code, storage, and calls at block `N`.

Because a BAL records the values after each transaction, a history node can also give the state after any transaction of a block. It SHOULD support methods that need the state before a transaction, such as transaction tracing.

A history node is not required to return Merkle proofs of the state at a past block, since it does not keep past state tries. It MAY build them on request.

### What a history node serves

A history node MUST answer requests from `kaia/69` peers for the header, body, receipts, and BAL of any block it keeps.

### HistoryRange

Every `kaia/69` node, of any type, announces the past data it holds with one message:

| Message | Code | Body |
| :--- | :--- | :--- |
| `HistoryRange` | to be assigned | `[earliest_block, bal_first, bal_last]` |

- `earliest_block`: the lowest block whose header, body, and receipts the node holds.
- `bal_first`, `bal_last`: the range of blocks whose BALs the node holds. Both are `0` if it holds none.

A node sends `HistoryRange` to a peer right after the handshake, and again when `earliest_block` or `bal_first` changes. `bal_last` is a lower bound: the node holds at least the BALs up to it, and need not resend the message as it grows with the head. A history node announces `[0, 1, head]`.

A node MUST answer requests within the range it announced. For a block outside it, the node returns an empty entry, as it does for an unknown block hash, and the request is not an error.

### Becoming a history node

A node becomes a history node by syncing every block from genesis, each by either executing it or applying a trusted BAL as defined by the BAL KIP.

A full node can become a history node by recording the BALs of past blocks again. Until it holds every BAL, it announces the BAL range it holds and is not a history node.

## Rationale

### Same answers as an archive node

Applications should not need to know whether a node keeps tries or BALs. Requiring the same results makes a history node a drop-in replacement for an archive node, except for past Merkle proofs.

### No past Merkle proofs

A Merkle proof at a past block needs the state trie of that block, which is exactly what a history node does not keep. A client can rebuild a past trie from the current state and the BALs, but that is too costly to require for every request.

### One message for every node type

Peers need to know which past data a node holds, whatever its type. A light node holds a recent window, and a full node that is still recording past BALs holds only part of them. One message with explicit ranges covers all cases, and a peer does not have to guess from the node type.

### Separate BAL range

BALs can cover less than the blocks a node holds: a node can start recording BALs later than it started keeping blocks. So the BAL range is announced on its own.

## Backwards Compatibility

This KIP needs no hard fork. `HistoryRange` is sent only to `kaia/69` peers. Nodes on `kaia/68` or lower are not affected.

## Test Cases

Not applicable.

## Implementation

To be linked.

## Security Considerations

- **Trusted BALs only.** A history node answers past state from its BALs. A BAL with wrong intermediate values would make it answer wrongly while the state root still matches, so a history node MUST use only BALs it trusts, as defined by the BAL KIP.
- **Unverified ranges.** A peer can announce data it does not hold. A node that requests within an announced range and gets empty entries MAY disconnect that peer.

## References

- Kaia block access list KIP (`kip-draft_kaia_bal.md`, number to be assigned).

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
