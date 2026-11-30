# JOIN_ACK Retry Until ACTIVE Confirmed (Q6)

**Design question:** What happens if the join acknowledgment is lost?  
**Goal:** Prevent joiner / root inconsistency that can create duplicate `1:n` nodes.  
**Code:** `src/main.c`  
**Related:** `DESIGN_QUESTIONS.md` §6, `SECTION6_RELIABILITY.md` §6

---

## 1. Problem (before this change)

The handshake used to stop after a single `JOIN_ACKNOWLEDGE`:

```text
JOIN_REQUEST → JOIN_RESPONSE → JOIN_ACK → root marks ACTIVE
```

If the ACK was lost:

| Side | Belief |
|------|--------|
| Joiner | Already `REGISTERED` at `1:n`, sending 1 Hz DATA |
| Root | Row still pending → after 10 s `address_table_release()` frees `1:n` |

A later joiner could then be allocated the same `1:n` while the first board still used it → **duplicate node identity**.

---

## 2. Solution overview

Make membership a confirmed four-way handshake and keep DATA off until the root says ACTIVE:

```text
Joiner                         Root
  |                              |
  |-- JOIN_REQUEST ------------->|
  |<- JOIN_RESPONSE -------------|  (allocate PENDING 1:n)
  |  install 1:n, REGISTERED     |
  |  DATA blocked                |
  |-- JOIN_ACKNOWLEDGE --------->|  (may be lost)
  |-- JOIN_ACKNOWLEDGE (retry) ->|  (every 2 s, ≤ 4 retries)
  |                              |  mark ACTIVE
  |<- JOIN_ACTIVE_CONFIRM -------|
  |  start 1 Hz DATA             |
```

If confirm never arrives before retries are exhausted, the joiner **reverts and re-PROBEs** instead of keeping a stale address the root may have released.

---

## 3. Protocol addition

| Item | Value |
|------|------:|
| New message type | `MSG_TYPE_JOIN_ACTIVE_CONFIRM` **9** |
| Direction | Root → joiner (`destination` / MAC = assigned `1:n`) |
| Fields | `assigned_id`, `parent_id`, `hop_count`, `sequence` (echo of ACK) |

`MSG_TYPE_LAST` and `message_handlers[]` were extended so type 9 dispatches to `handle_join_active_confirm()`.

---

## 4. New / changed constants

```c
#define JOIN_ACK_RETRY_INTERVAL_SECONDS  2
#define JOIN_ACK_MAX_RETRIES             4
#define MSG_TYPE_JOIN_ACTIVE_CONFIRM     9
#define TEST6_DROP_FIRST_JOIN_ACK        0   /* root lab hook */
```

Timing is aligned with the existing root pending lease (`JOIN_ACK_PENDING_TIMEOUT_SECONDS` = 10):

- ACK at t≈0, then retries at 2 / 4 / 6 / 8 s  
- Give-up at ≈10 s ≈ when root would release an unacked pending row  

---

## 5. Code changes in `src/main.c`

### 5.1 Joiner state (`ROLE_JOINING`)

New globals (reuse `join_timer`; mutually exclusive with `JOIN_REQUEST` wait):

| Symbol | Role |
|--------|------|
| `join_ack_awaiting_confirm` | True after `JOIN_RESPONSE` until confirm / give-up |
| `join_ack_retries` | Retransmit count |
| `join_ack_sequence` / `join_ack_assigned` / `join_ack_parent` / `join_ack_hop` | Stable ACK payload |

Helpers:

| Function | Behavior |
|----------|----------|
| `clear_join_ack_state()` | Clear wait + stop `join_timer` (also from revert / PROBING) |
| `start_join_ack_confirm()` | First `JOIN_ACKNOWLEDGE` TX + start 2 s timer |
| `join_ack_confirm_timeout()` | Retransmit or revert → `node_enter_probing()` |
| `handle_join_active_confirm()` | Match assigned + sequence → clear wait → `start_data_collection()` |

### 5.2 DATA gating

`node_can_send_data()` now requires `!join_ack_awaiting_confirm`.

`node_enter_registered()` no longer starts DATA; collection begins only after ACTIVE confirm.

### 5.3 `handle_join_response()`

After a successful `node_enter_registered()`, calls `start_join_ack_confirm(...)` instead of a fire-and-forget `send_join_acknowledge()`.

### 5.4 Root (`ROLE_ROOT`)

| Function | Behavior |
|----------|----------|
| `send_join_active_confirm()` | Unicast type 9 to the assigned address |
| `handle_join_acknowledge()` | Mark ACTIVE (or detect already ACTIVE), always TX confirm |

Idempotent path: duplicate ACK for an ACTIVE row logs and **retransmits** `JOIN_ACTIVE_CONFIRM` (recovers lost confirm without reallocating).

Unknown assigned address (pending already released): log and ignore — joiner will exhaust retries and rejoin with a new nonce.

### 5.5 Joining loop

In `NODE_REGISTERED`, poll `join_timer` while `join_ack_awaiting_confirm` and call `join_ack_confirm_timeout()`.

### 5.6 Lab hook

`TEST6_DROP_FIRST_JOIN_ACK` (root only): ignore the first `JOIN_ACKNOWLEDGE` to force a visible retry on RTT, then process later ACKs normally.

---

## 6. Expected serial evidence

### Happy path

```text
Joiner: JOIN_RESPONSE RX ... assigned=1:1
Joiner: STATE ... -> REGISTERED
Joiner: JOIN_ACKNOWLEDGE TX ...
Joiner: JOIN_ACK confirm wait started ...
Root:   JOIN_ACKNOWLEDGE RX ...
Root:   Address 1:1 marked ACTIVE ...
Root:   JOIN_ACTIVE_CONFIRM TX ...
Joiner: JOIN_ACTIVE_CONFIRM RX ...
Joiner: ACTIVE confirmed by root for 1:1 ...
Joiner: DATA collection started ...
```

### Lost first ACK (`TEST6_DROP_FIRST_JOIN_ACK = 1` on root)

```text
Root:   TEST6: dropped first JOIN_ACKNOWLEDGE for 1:1 ...
Joiner: JOIN_ACTIVE_CONFIRM timeout; retransmitting JOIN_ACKNOWLEDGE (1/4)
Root:   Address 1:1 marked ACTIVE ...
Root:   JOIN_ACTIVE_CONFIRM TX ...
Joiner: ACTIVE confirmed by root ...
```

### Confirm never arrives (radio / root down)

```text
Joiner: JOIN_ACTIVE_CONFIRM timeout; retransmitting ... (1/4) ... (4/4)
Joiner: JOIN_ACK confirm timeout after 4 retries; revert to avoid duplicate address 1:1
Joiner: STATE REGISTERED -> UNREGISTERED
Joiner: STATE UNREGISTERED -> PROBING
Root:   JOIN_ACK timeout for pending 1:1; releasing   (if ACK never seen)
```

---

## 7. How this prevents duplicate nodes

1. **No DATA until both sides agree** — child does not occupy the data plane with an unconfirmed `1:n`.  
2. **ACK retransmission** — lossy first ACK still activates the pending row before the 10 s lease ends.  
3. **Confirm retransmission** — lost confirm is recovered via duplicate-ACK → confirm again.  
4. **Give-up + rejoin** — if the root never activates (or already released), the joiner drops `1:n` and obtains a fresh allocation via a new join nonce instead of colliding with a later joiner.

---

## 8. Files touched

| File | Change |
|------|--------|
| `src/main.c` | Message type 9, timers, joiner retry FSM, root confirm TX, TEST6 hook |
| `documentation/DESIGN_QUESTIONS.md` | §6 rewritten for implemented mitigation |
| `documentation/SECTION6_RELIABILITY.md` | Timers + ACK/confirm reliability map |
| `documentation/JOIN_ACK_RETRY.md` | This change description |

---

## 9. How to test on hardware

1. Flash root (`ROLE_ROOT`) and one joiner (`ROLE_JOINING`) with `TEST6_DROP_FIRST_JOIN_ACK = 0` — confirm normal ACTIVE + DATA.  
2. Rebuild root with `TEST6_DROP_FIRST_JOIN_ACK = 1`, flash root, reset joiner — capture retry + confirm logs.  
3. Set the flag back to `0` after the demo.  
4. Optional stress: shield / power-cycle root during ACK wait and verify joiner reverts to PROBING rather than keeping a stale address.
