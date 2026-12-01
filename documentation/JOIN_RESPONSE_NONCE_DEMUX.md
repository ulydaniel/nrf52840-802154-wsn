# Join Handshake Nonce Demux (RESPONSE / ACK / ACTIVE_CONFIRM)

**Problem:** Two boards joining at once often share the same join sequence and can accept the wrong grant or confirm.  
**Goal:** Bind every join-handshake message to the joiner’s **join nonce** so each node installs and activates only its own assigned ID.  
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

Before this fix, later handshake messages carried:

| Message | `value` | Joiner / root demux |
|---------|---------|---------------------|
| `JOIN_RESPONSE` | Always **0** | Sequence only |
| `JOIN_ACKNOWLEDGE` | Always **0** | Root keyed by `assigned_id` only |
| `JOIN_ACTIVE_CONFIRM` | Always **0** | Joiner: assigned + sequence only |

Lab observation: after boot, both boards typically take:

1. First **PROBE** → sequence **1** (`tx_sequence` starts at 1)  
2. First **JOIN_REQUEST** → sequence **2**

So both wait for `JOIN_RESPONSE` with `seq=2`. Either board can accept either grant → wrong or duplicate node ID. The same sequence collision can confuse ACK / ACTIVE_CONFIRM matching when confirms are overheard or sequences collide.

```text
        Root
       /    \
  RESP 1:1   RESP 1:2     ← both broadcast, both seq=2, value=0
       \    /
    Joiner A and B both may install 1:1 (or swap)
```

---

## 2. Solution overview

Echo the join nonce in `value` for the full join completion path, and require nonce match on accept:

```text
JOIN_REQUEST.value          = join_nonce          (joiner → root)
JOIN_RESPONSE.value         = echo join_nonce     (root → joiner)
JOIN_ACKNOWLEDGE.value      = echo join_nonce     (joiner → root)
JOIN_ACTIVE_CONFIRM.value   = echo join_nonce     (root → joiner)
```

```text
Joiner A (nonce=Na, seq=2)          Root          Joiner B (nonce=Nb, seq=2)
        |                             |                    |
        |-- JOIN_REQUEST Na --------->|                    |
        |                             |<-- JOIN_REQUEST Nb-|
        |<- JOIN_RESPONSE 1:1 Na -----|---- broadcast ---->|  B ignores (Na≠Nb)
        |-- JOIN_ACK Na, 1:1 -------->|                    |
        |<- JOIN_ACTIVE_CONFIRM Na ---|                    |
        |   DATA                      |                    |
        |                             |<-- JOIN_ACK Nb -----|
        |                             |-- ACTIVE_CONFIRM Nb->|
```

Root bookkeeping was already correct for allocation (distinct nonces → distinct table rows). This change fixes:

1. **Joiner demux** of broadcast `JOIN_RESPONSE`  
2. **Root binding** of `JOIN_ACKNOWLEDGE` to the correct table row’s nonce  
3. **Joiner demux** of `JOIN_ACTIVE_CONFIRM` (assigned + sequence + nonce)

---

## 3. Protocol field changes

| Message | Field | Before | After |
|---------|-------|--------|-------|
| `JOIN_RESPONSE` | `value` | `0` | Echo of row / pending-cluster `join_nonce` |
| `JOIN_RESPONSE` | `sequence` | Echo request seq | Unchanged |
| `JOIN_ACKNOWLEDGE` | `value` | `0` | Echo of joiner’s join nonce (`join_ack_nonce`) |
| `JOIN_ACTIVE_CONFIRM` | `value` | `0` | Echo of address-table / netid-table `join_nonce` |
| `JOIN_ACTIVE_CONFIRM` | `sequence` | Echo ACK seq | Unchanged |

### Accept rules

**Joiner — `JOIN_RESPONSE`:**

```text
join_request_outstanding
AND packet.sequence == join_request_sequence
AND (uint16_t)packet.value == join_request_nonce
```

**Root — `JOIN_ACKNOWLEDGE`:**

```text
row = address_table_find_by_assigned(assigned_id)
   OR netid_table_find_by_cluster_head(assigned_id)
AND (uint16_t)packet.value == row.join_nonce
→ mark ACTIVE, send JOIN_ACTIVE_CONFIRM (with nonce echoed)
```

**Joiner — `JOIN_ACTIVE_CONFIRM`:**

```text
join_ack_awaiting_confirm
AND packet.assigned_id == local_address
AND packet.sequence == join_ack_sequence
AND (uint16_t)packet.value == join_ack_nonce
→ clear ACK wait, start DATA
```

Foreign / mismatched frames are logged and ignored.

---

## 4. Code changes in `src/main.c`

### 4.1 Message-body comments

Document that `JOIN_RESPONSE`, `JOIN_ACKNOWLEDGE`, and `JOIN_ACTIVE_CONFIRM` echo the join nonce in `value`.

### 4.2 Joiner ACK state — `join_ack_nonce`

`node_enter_registered()` calls `clear_join_request_state()`, which zeros `join_request_nonce` before the ACK is sent. The nonce accepted from `JOIN_RESPONSE` is therefore stored in `join_ack_nonce` for ACK TX, ACK retries, and ACTIVE_CONFIRM matching. Cleared in `clear_join_ack_state()`.

### 4.3 Root / cluster TX — `JOIN_RESPONSE`

`send_join_response_for_record()` and `send_cluster_join_response()` put `record->join_nonce` / `pending_cluster.join_nonce` in `value` (was `0`).

### 4.4 Joiner RX — `handle_join_response()`

Reject unless sequence **and** nonce match. Pass `(uint16_t)packet->value` into `start_join_ack_confirm(...)`.

### 4.5 Joiner TX — `send_join_acknowledge()` / `start_join_ack_confirm()`

ACK `value` carries `join_nonce`. Retries reuse `join_ack_nonce`.

### 4.6 Root RX — `handle_join_acknowledge()`

After lookup by `assigned_id`, require `ack_nonce == row.join_nonce` (address table and netid table). Mismatch → warn and ignore (do not activate / do not confirm).

### 4.7 Root TX — `send_join_active_confirm()` / `_netid`

Confirm `value` carries `record->join_nonce` (was `0`).

### 4.8 Joiner RX — `handle_join_active_confirm()`

Require assigned + sequence + `join_ack_nonce` match before starting DATA.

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
Joiner A: JOIN_ACKNOWLEDGE TX ... value=41201 assigned=1:1
Root:     JOIN_ACKNOWLEDGE RX ... nonce=41201 assigned=1:1 → ACTIVE
Root:     JOIN_ACTIVE_CONFIRM TX ... value=41201 assigned=1:1
Joiner A: JOIN_ACTIVE_CONFIRM RX ... nonce=41201 → DATA
Joiner B: ... same path with nonce=18344 / 1:2 ...
```

### Mismatched ACK (should not activate)

```text
Root: JOIN_ACKNOWLEDGE for 1:1 nonce=18344 ignored (expected nonce=41201)
```

### Single joiner (behavior with nonce echoed end-to-end)

```text
Joiner: JOIN_REQUEST TX ... seq=2 nonce=N
Root:   JOIN_RESPONSE ... value=N assigned=1:1
Joiner: JOIN_ACKNOWLEDGE ... value=N
Root:   ACTIVE + JOIN_ACTIVE_CONFIRM ... value=N
Joiner: DATA collection started
```

---

## 6. How to test on hardware

1. Rebuild and flash **root** and **both** joiners (all sides must echo/match nonce; mixed old/new firmware will reject handshake messages).  
2. Power both joiners so they PROBE / join overlapping in time.  
3. Confirm root allocates two pending rows with **different** `nonce=` and addresses `1:1` / `1:2`.  
4. Confirm each joiner ignores foreign `JOIN_RESPONSE` / `JOIN_ACTIVE_CONFIRM` and installs only its matching assignment.  
5. Confirm ACK / ACTIVE logs show matching `nonce=` on both sides.  
6. Confirm both reach ACTIVE + DATA with distinct `source_id`s at the root.

---

## 7. Files touched

| File | Change |
|------|--------|
| `src/main.c` | Echo/match join nonce on `JOIN_RESPONSE`, `JOIN_ACKNOWLEDGE`, and `JOIN_ACTIVE_CONFIRM`; `join_ack_nonce` state |
| `documentation/JOIN_RESPONSE_NONCE_DEMUX.md` | This change description |

---

## 8. Commit message (for future GitHub push)

```
fix: bind join RESPONSE/ACK/ACTIVE_CONFIRM to echoed join nonce

Concurrent 0xFFFE joiners often share the same request sequence after
boot. Echo the join nonce in JOIN_RESPONSE, JOIN_ACKNOWLEDGE, and
JOIN_ACTIVE_CONFIRM value fields, and require nonce match on accept so
each node installs and activates only its assigned address.
```
