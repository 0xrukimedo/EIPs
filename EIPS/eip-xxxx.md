---
eip: XXXX
title: eth/76 - Bounded BAL Exchange
description: Adds advertised availability and requester-controlled budgets to block access list exchange.
author: Vikram Bhattacharjee (@0xrukimedo)
discussions-to: https://ethereum-magicians.org/t/eip-xxxx-eth-76-bounded-bal-exchange/00000
status: Draft
type: Standards Track
category: Networking
created: 2026-12-01
requires: 8159, 8437
---

## Abstract

This EIP extends the Block Access List (BAL) exchange introduced by [EIP-8159](./eip-8159.md). It adds a notification through which peers advertise the contiguous canonical block range for which they retain BALs. Requesters provide a response byte budget and responses use explicit prefix truncation semantics. These changes let clients select suitable peers before requesting BALs and bound each retrieval round without making a large individual BAL unavailable.

## Motivation

EIP-8159 requests BALs by block hash. A requester cannot determine which peers retain the requested BALs before sending requests. It must discover missing data through empty response entries and retry other peers. This is inefficient during synchronization or state migration because many consecutive BALs may be required.

EIP-8159 also recommends a 2 MiB soft response limit but does not let the requester choose a smaller limit. Its request count is implementation defined and its normative response rules do not state how a truncated response maps to the request. Implementations currently stop appending BALs after reaching a local response limit. A requester therefore needs interoperable rules for interpreting a shortened positional response and retrying the unserved suffix.

[EIP-8189](./eip-8189.md) adds a requester-supplied byte limit for BAL retrieval in `snap/2`. The `eth` protocol should provide equivalent resource control without requiring a client to negotiate the state synchronization protocol.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

### Protocol version

This EIP defines `eth/76`. It extends `eth/75` as defined by [EIP-8437](./eip-8437.md), adds one message and changes the `GetBlockAccessLists` message schema. All other inherited message encodings and semantics remain unchanged.

The protocol version is provisional until preceding `eth` protocol proposals stabilize.

The following constants apply:

1. `MAX_BAL_REQUEST_HASHES = 64`
2. `MAX_BAL_RESPONSE_BYTES = 2**21`

### `BlockAccessListRangeUpdate` (`0x1d`)

The next free message code after `eth/75` is assigned to a BAL availability notification. It has two valid forms:

```text
[]
[earliest: P, latest: P, latest_hash: B_32]
```

The empty form means that the peer advertises no canonical BALs. The populated form means that the peer has a BAL for every canonical block in the inclusive range from `earliest` through `latest`. `latest_hash` is the peer's canonical block hash at `latest`.

The populated form MUST satisfy all of the following requirements:

1. `earliest <= latest`.
2. The peer MUST have a BAL for every canonical block in the advertised range.
3. `latest_hash` MUST be the canonical block hash at `latest` according to the sender.

A peer MUST send an initial `BlockAccessListRangeUpdate` after the connection is established. It SHOULD send another update when its advertised BAL range changes materially. It does not need to announce every new head.

An advertisement describes only the peer's contiguous canonical range. It does not assert that BALs outside the range are unavailable. In particular a peer MAY retain BALs for orphaned blocks or older archival data.

A requester SHOULD prefer a peer whose advertised range contains the canonical block associated with a requested hash. A requester MAY still request any hash and MUST treat the advertisement as an untrusted scheduling hint.

### `GetBlockAccessLists` (`0x12`)

In `eth/76` the request has the following form:

```text
[request_id: P, [block_hash_0: B_32, block_hash_1: B_32, ...], bytes: P]
```

The request MUST satisfy all of the following requirements:

1. It contains between 1 and `MAX_BAL_REQUEST_HASHES` distinct block hashes.
2. `bytes` is between 1 and `MAX_BAL_RESPONSE_BYTES` inclusive.

`bytes` is the requested soft limit for the cumulative encoded size of nonempty BAL entries in the response. A responder MAY apply a smaller local serving limit.

### `BlockAccessLists` (`0x13`)

The response retains the EIP-8159 form:

```text
[request_id: P, [block_access_list_0, block_access_list_1, ...]]
```

The response list corresponds to a prefix of the requested hashes. The entry at position `i` is the result for requested hash `i`. The RLP empty string (`0x80`) means that the BAL is unavailable from that peer. An empty list means that no request entries were served.

The responder constructs the response in request order according to the following rules:

1. It MUST append complete entries only.
2. It MUST NOT return more entries than the request contains.
3. It SHOULD stop before appending an available BAL that would make the cumulative encoded size of nonempty entries exceed the effective byte limit.
4. If the first served available BAL alone exceeds the effective byte limit then the responder SHOULD return that complete BAL to guarantee progress.
5. Empty unavailability markers do not count toward the byte limit but do count as served request entries.
6. Once the responder stops it MUST omit the entire remaining suffix. It MUST NOT skip an entry and resume with a later entry.

The effective byte limit is the smaller of the request's `bytes` value and the responder's local serving limit.

The requester processes the response according to the following rules:

1. It MUST reject a response containing more entries than the corresponding request.
2. It MUST associate returned entries positionally with the same-length prefix of the request.
3. It MUST treat hashes after the returned prefix as unserved rather than unavailable.
4. It MAY request the unserved suffix again from the same peer or another peer.
5. It MUST validate every nonempty BAL against the `block_access_list_hash` in the corresponding block header as specified by EIP-8159.
6. It MUST treat an invalid BAL or a response that violates prefix ordering as an invalid response.

Peers MAY return fewer entries than the byte budget permits because of rate limits or other local resource constraints. Requesters SHOULD NOT penalize a peer solely for a truncated or empty response. They MAY score repeated nonresponses or false availability advertisements under local peer management policy.

## Rationale

### Dedicated range notification

`BlockRangeUpdate` advertises which block bodies and receipts a peer can serve. BAL storage can lag the chain head briefly and can have a different retention boundary. A dedicated notification represents both BAL range boundaries and ties the range to its own latest canonical hash without changing the meaning of the existing body range.

A contiguous range represents the common case in which BALs are retained as a rolling window. A bitmap or per-block inventory would add substantial announcement traffic. Peers with gaps advertise one contiguous range and may still serve other BALs when requested directly.

### Soft byte budget

A hard byte limit could make a valid BAL larger than the requested budget impossible to retrieve. Allowing the first available BAL to exceed the limit preserves progress while bounding normal multi-BAL responses. This follows the soft-limit behavior used by other `eth` responses.

### Prefix responses

The response remains positional to preserve EIP-8159's compact encoding. Explicit prefix semantics distinguish an empty marker meaning unavailable from an omitted tail meaning unserved. Returning hashes alongside every BAL would remove positional dependence but repeat information already present in the request.

### Request count

A fixed request count makes allocation and response tracking interoperable. The count limits only one request and does not limit the number of BALs a client may retrieve across multiple rounds.

### Relationship to `snap/2`

EIP-8189 already supplies a byte budget for BAL retrieval during snap synchronization. This EIP applies equivalent resource control to the general `eth` exchange and adds availability advertisement. Clients using `snap/2` for synchronization may continue doing so.

## Backwards Compatibility

This EIP changes a message schema and adds a message. It therefore requires a new negotiated `eth` protocol version. Peers that do not support `eth/76` continue using earlier versions. An implementation supporting both versions MUST encode and decode `GetBlockAccessLists` according to the negotiated version and MUST send `BlockAccessListRangeUpdate` only on `eth/76` connections.

The `BlockAccessLists` wire encoding is unchanged. Its prefix semantics are fully specified for `eth/76` and do not alter how complete EIP-8159 responses are interpreted.

## Test Cases

The following protocol cases are required:

1. `[900, 1000, hash_1000]` advertises BALs for blocks 900 through 1000.
2. `[]` advertises no canonical BALs.
3. A populated range with `earliest > latest` is invalid.
4. A request containing zero hashes or more than 64 hashes is invalid.
5. A request with `bytes = 0` or `bytes > 2**21` is invalid.
6. With three available BALs of 900 KiB each and a 2 MiB budget the response contains the first two BALs and omits the third.
7. With a first available BAL of 3 MiB and a 2 MiB budget the response may contain the complete first BAL.
8. An unavailable marker inside a returned prefix preserves the positions of later returned BALs.
9. A response shorter than the request leaves the unmatched suffix unserved.
10. A response containing more entries than the request or entries that do not match the request prefix is invalid.

## Security Considerations

### Amplification

A small hash request can trigger a large BAL response. The requester supplied byte budget does not replace per-peer or global rate limiting. Responders SHOULD enforce serving quotas and MAY return an empty or truncated response when a quota is exhausted.

### False availability advertisements

A malicious peer can advertise BALs that it does not serve. Advertisements are scheduling hints and do not establish data availability or validity. Clients SHOULD fall back to other peers and MAY lower the score of peers whose recent advertisements repeatedly produce unavailable or unanswered requests.

### Resource allocation

Implementations MUST validate the hash count and byte budget before allocating response buffers or performing database lookups. They SHOULD stream or incrementally encode responses rather than allocate the full requested budget eagerly.

### Reorganizations

An advertisement is tied to `latest_hash` but can become stale after a reorganization. Requesters MUST identify blocks by hash and validate every BAL against its header commitment. A stale range advertisement is not proof of malicious behavior. A requester that knows the canonical hash at the advertised height SHOULD disregard a range whose `latest_hash` does not match.

### Oversized individual BALs

The soft-limit exception permits one response to exceed the requested budget. Implementations MUST retain their transport-level message size checks and MUST reject a BAL that exceeds any consensus or transport bound applicable to the negotiated fork.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
