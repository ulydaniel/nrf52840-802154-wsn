# JOIN_RESPONSE Nonce Demux for Concurrent Joiners

**Problem:** Two boards joining at once often share the same `JOIN_REQUEST` / `JOIN_RESPONSE` sequence and can install the wrong assigned address.  
**Goal:** Ensure each joiner accepts only the `JOIN_RESPONSE` meant for its own join transaction and installs the correct `1:n` (or cluster-head) ID.  
**Code:** `src/main.c`  
**Related:** `DESIGN_QUESTIONS.md` §2–3, `SECTION5_ADDRESS_ALLOCATION.md`, `JOIN_ACK_RETRY.md`

---

## 1. Problem (before this change)

Joiners share IEEE / application short address `0xFFFE` until registered. Root allocation is already keyed by **join nonce** in `JOIN_REQUEST.value`:

```text
JOIN_REQUEST (new nonce)  → allocate distinct pending 1:n
JOIN_REQUEST (same nonce) → retransmit same JOIN_RESPONSE
```

Delivery of `JOIN_RESPONSE` is usually **broadcast** (`mac_dest_for_unassigned_peer()`), because unicasts to `0xFFFE` are unreliable. Both waiting joiners therefore hear **both** responses.

Before this fix, `JOIN_RESPONSE` carried:

| Field | Content |
|-------|---------|
| `assigned_id` | Correct per-nonce grant |
| `sequence` | Echo of that request’s sequence |
| `value` | Always **0** (nonce not echoed) |

The joiner accepted a response if `sequence == join_request_sequence` only.

Lab observation: after boot, both boards typically take:

1. First **PROBE** → sequence **1** (`tx_sequence` starts at 1)  
2. First **JOIN_REQUEST** → sequence **2**

So both wait for `JOIN_RESPONSE` with `seq=2`. Either board can accept either grant → wrong or duplicate node ID.

```text
        Root
       /    \
  RESP 1:1   RESP 1:2     ← both broadcast, both seq=2, value=0
       \    /
    Joiner A and B both may install 1:1 (or swap)
```

---

## 2. Solution overview

Echo the join nonce in `JOIN_RESPONSE.value` and require the joiner to match **nonce and sequence** before installing `assigned_id`.

```text
Joiner A (nonce=Na, seq=2)          Root          Joiner B (nonce=Nb, seq=2)
        |                             |                    |
        |-- JOIN_REQUEST Na --------->|                    |
        |                             |<-- JOIN_REQUEST Nb-|
        |                             |                    |
        |<- JOIN_RESPONSE 1:1 Na seq=2 (broadcast) ------->|
        |   accept (nonce match)      |   ignore (Na≠Nb)   |
        |                             |                    |
        |<- JOIN_RESPONSE 1:2 Nb seq=2 (broadcast) ------->|
        |   ignore (Nb≠Na)            |   accept           |
```

Root bookkeeping was already correct (distinct nonces → distinct table rows). This change fixes **joiner-side demux** of broadcast responses.

---

## 3. Protocol field change

| Message | Field | Before | After |
|---------|-------|--------|-------|
| `JOIN_RESPONSE` | `value` | `0` | Echo of `join_nonce` from the matching `JOIN_REQUEST` / address-table (or pending-cluster) row |
| `JOIN_RESPONSE` | `sequence` | Echo request seq | Unchanged |

Joiner accept rule:

```text
join_request_outstanding
AND packet.sequence == join_request_sequence
AND (uint16_t)packet.value == join_request_nonce
```

Foreign responses (same seq, other nonce) are logged and ignored.

---

## 4. Code changes in `src/main.c`

### 4.1 Message-body comment

Document that `JOIN_RESPONSE.value` echoes the join nonce for concurrent demux, and that `sequence` echoes the request.

### 4.2 Root TX — `send_join_response_for_record()`

```c
build_packet(
    &response,
    MSG_TYPE_JOIN_RESPONSE,
    UNASSIGNED_ADDRESS,
    (int16_t)record->join_nonce,   /* was 0 */
    request_sequence
);
```

### 4.3 Cluster TX — `send_cluster_join_response()`

Same echo using `pending_cluster.join_nonce` so Test 9 / NETID path joiners demux correctly. Log line includes `nonce=`.

### 4.4 Joiner RX — `handle_join_response()`

- Log `nonce=` on RX.
- Reject unless sequence **and** nonce match the outstanding join.
- Warning format: `JOIN_RESPONSE seq=… nonce=… ignored (expected seq=… nonce=…)`.

No change to nonce generation (`start_join_with_parent`), address-table allocation, or `JOIN_ACK` / `JOIN_ACTIVE_CONFIRM` flow.

---

## 5. Expected serial evidence

### Concurrent happy path (same sequence, different nonces)

```text
Joiner A: JOIN_REQUEST TX ... seq=2 nonce=41201 ...
Joiner B: JOIN_REQUEST TX ... seq=2 nonce=18344 ...
Root:     Allocated pending 1:1 ... nonce=41201 seq=2
Root:     Allocated pending 1:2 ... nonce=18344 seq=2
Root:     JOIN_RESPONSE TX ... value=41201 assigned=1:1 seq=2
Root:     JOIN_RESPONSE TX ... value=18344 assigned=1:2 seq=2
Joiner A: JOIN_RESPONSE RX ... nonce=18344 ... → ignored (expected nonce=41201)
Joiner A: JOIN_RESPONSE RX ... nonce=41201 assigned=1:1 → REGISTERED
Joiner B: JOIN_RESPONSE RX ... nonce=41201 ... → ignored
Joiner B: JOIN_RESPONSE RX ... nonce=18344 assigned=1:2 → REGISTERED
```

### Single joiner (unchanged behavior)

```text
Joiner: JOIN_REQUEST TX ... seq=2 nonce=N
Root:   Allocated pending 1:1 ... nonce=N
Root:   JOIN_RESPONSE TX ... value=N assigned=1:1
Joiner: JOIN_RESPONSE RX ... nonce=N assigned=1:1 → REGISTERED
```

---

## 6. How to test on hardware

1. Rebuild and flash **root** and **both** joiners (all must carry this change; old joiners expect `value=0` and will reject new responses).  
2. Power both joiners so they PROBE / join overlapping in time.  
3. Confirm root allocates two pending rows with **different** `nonce=` and addresses `1:1` / `1:2`.  
4. Confirm each joiner ignores the foreign `JOIN_RESPONSE` and installs only its matching assignment.  
5. Confirm both reach ACTIVE + DATA with distinct `source_id`s at the root.

---

## 7. Files touched

| File | Change |
|------|--------|
| `src/main.c` | Echo nonce in root/cluster `JOIN_RESPONSE`; joiner match on nonce + sequence |
| `documentation/JOIN_RESPONSE_NONCE_DEMUX.md` | This change description |

---

## 8. Commit message (for future GitHub push)

```
fix: demux concurrent JOIN_RESPONSE by echoed join nonce

Broadcast JOIN_RESPONSE frames to 0xFFFE joiners often share the same
request sequence after boot (PROBE=1, JOIN_REQUEST=2). Echo the join
nonce in JOIN_RESPONSE.value and require joiner match on nonce+sequence
so each node installs only its assigned address.
```
