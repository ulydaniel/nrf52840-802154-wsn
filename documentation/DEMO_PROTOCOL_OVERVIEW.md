# Demo Study Guide — How Our Data Collection Tree Works

**Code:** `src/main.c`  
**Purpose:** One place to study before the demo and conceptual questions.  
**Tone:** Plain language. Every major behavior points at the function that does it.

---

## 0. What we built (one sentence)

We built a **wireless tree of nRF52840 boards** on IEEE 802.15.4. One board is the **root**. Other boards **discover neighbors**, **join** to get a unique address, then **send sensor DATA up the tree** until it reaches the root.

```text
        Root 1:254
         /      \
      1:1        1:2          ← direct children (network 1)
       |
    (router)
       |
    2:254                     ← child cluster head (when root is full)
     /    \
  2:1     2:2                 ← cluster head can allocate N:1…N:253
```

Flash role with one `#define` near the top of `main.c`:

```c
#define NODE_ROLE         ROLE_ROOT      /* or ROLE_JOINING */
```

---

## 1. Addressing (who am I?)

Addresses are packed as **network:node** in 16 bits:

| Macro | Meaning |
|-------|---------|
| `MAKE_ADDRESS(net, node)` | Build `0xNNMM` |
| `ADDRESS_NETWORK(addr)` | High byte |
| `ADDRESS_NODE(addr)` | Low byte |

| Name | Value | Who uses it |
|------|------:|-------------|
| `ROOT_ADDRESS` | **1:254** (`0x01FE`) | Only the root; hard-coded |
| Assignable | **1:1 … 1:253** | Joining nodes after root allocation |
| Child cluster head | **N:254** (`N ≥ 2`) | Late joiner after NETID grant |
| Child members | **N:1 … N:253** | Joining nodes after **cluster-head** allocation |
| `UNASSIGNED_ADDRESS` | **255:254** (`0xFFFE`) | Joiner before registration |
| `BROADCAST_ADDRESS` | **255:255** (`0xFFFF`) | Discovery / MAC broadcast |

**Why `0xFFFE`?** An unregistered node has no unique ID yet, but must still send PROBEs. Using a reserved “not associated” address (IEEE style) avoids colliding with live members `1:1…1:253`. Because *all* joiners share `0xFFFE`, the protocol uses a **join nonce** in `JOIN_REQUEST.value` to tell them apart.

Helpers: `address_is_for_me()`, `set_local_address()`, `ieee802154_apply_short_address()`.

---

## 2. Packet frame (the common OZ header)

Every application message starts with the same **17-byte** little-endian header (`PROTOCOL_VERSION` **2**):

```text
Byte  0-1   Signature "OZ"
Byte  2     Protocol version (= 2)
Byte  3     Message type (1..9)
Byte  4-5   Source address
Byte  6-7   Destination address
Byte  8-9   Parent address
Byte  10-11 Assigned address
Byte  12    Hop count (0xFF = unknown)
Byte  13-14 Value / sensor / type-specific int16
Byte  15-16 Sequence
```

Struct in code:

```c
struct oz_packet {
    uint8_t  signature[2];
    uint8_t  version;
    uint8_t  message_type;
    uint16_t source_id;
    uint16_t destination_id;
    uint16_t parent_id;
    uint16_t assigned_id;
    uint8_t  hop_count;
    int16_t  value;
    uint16_t sequence;
};
```

| Function | Job |
|----------|-----|
| `build_packet()` | Fill signature/version/type/src/dst from `local_address` |
| `serialize_packet()` | Write 17 LE bytes |
| `deserialize_packet()` | Require `"OZ"` + version 2 |
| `send_oz_packet()` | Serialize header → enqueue TX |
| `send_oz_packet_with_body()` | Header + body (HEARTBEAT) |
| `process_frame()` | Decode → destination filter → `dispatch_message()` |

### Message types

| Type | Value | Handler |
|------|------:|---------|
| PROBE | 1 | `handle_probe` |
| HEARTBEAT | 2 | `handle_heartbeat` |
| JOIN_REQUEST | 3 | `handle_join_request` |
| JOIN_RESPONSE | 4 | `handle_join_response` |
| JOIN_ACKNOWLEDGE | 5 | `handle_join_acknowledge` |
| DATA | 6 | `handle_data` |
| NETID_REQUEST | 7 | `handle_netid_request` |
| NETID_RESPONSE | 8 | `handle_netid_response` |
| JOIN_ACTIVE_CONFIRM | 9 | `handle_join_active_confirm` |

Table: `message_handlers[]` → `dispatch_message()`.

### How shared fields are used per type

| Type | `value` | `parent_id` | `assigned_id` | `hop_count` | `sequence` |
|------|---------|-------------|---------------|-------------|------------|
| PROBE | K (seconds) | unassigned | unused | unknown | probe seq |
| HEARTBEAT | probe RSSI (dBm) | responder’s parent | unused | responder hop | echoes PROBE seq |
| JOIN_REQUEST | **join nonce** | selected parent | unused | proposed child hop | request seq |
| JOIN_RESPONSE | **echo nonce** | parent to install | **granted address** | child hop | echoes request seq |
| JOIN_ACKNOWLEDGE | **echo nonce** | installed parent | accepted address | installed hop | ack seq |
| JOIN_ACTIVE_CONFIRM | **echo nonce** | table parent | ACTIVE address | table hop | echoes ACK seq |
| DATA | sensor reading | originator’s tree parent | unused | sender hop | data seq |
| NETID_REQUEST | joiner nonce | router (member) | unused | proposed hop | member seq |
| NETID_RESPONSE | echo nonce | router | **granted `N:254`** | child hop | echo req seq |

### HEARTBEAT body (extra 15 bytes after the header)

| Body bytes | Field |
|-----------:|-------|
| 0–7 | Device GUID (`hwinfo`) |
| 8–9 | Battery mV |
| 10 | Battery % (`0xFF` = unknown) |
| 11–12 | Heartbeat sequence |
| 13 | **`capacity_reached`** (`0` = available, `1` = full) |
| 14 | **`priority`** (`0` = CH, `1` = router/member, `2` = root) |

Total HEARTBEAT frame = **32** bytes. Parsed by `deserialize_heartbeat_body()` inside `handle_heartbeat()`.

Filled by `local_capacity_reached()` / `local_heartbeat_priority()` in `handle_probe()`. Details: `HEARTBEAT_CAPACITY_PRIORITY.md`.

**Flash note:** All boards must use this body size. Mixed 13-byte / 15-byte firmware will drop HEARTBEATs.

---

## 3. Node FSM (what phase am I in?)

```text
UNREGISTERED → PROBING → WAITING_FOR_JOIN_RESPONSE → REGISTERED
```

| State | Meaning | Gate helpers |
|-------|---------|--------------|
| `NODE_UNREGISTERED` | No address; no DATA | Boot for joiners |
| `NODE_PROBING` | Broadcast PROBE; collect HEARTBEATs | `node_can_send_probe()` |
| `NODE_WAITING_FOR_JOIN_RESPONSE` | Parent chosen; waiting for grant | join timer |
| `NODE_REGISTERED` | Has address + parent; can DATA after ACTIVE confirm | `node_can_send_data()`, `node_can_reply_heartbeat()` |

| Function | Transition |
|----------|------------|
| `node_fsm_init()` | Boot; joining → `node_enter_probing()` |
| `node_enter_probing()` | Clear join context → PROBING |
| `node_enter_waiting_for_join_response()` | After parent pick |
| `node_enter_registered()` | Install short address → REGISTERED (still awaiting ACTIVE) |
| `node_revert_to_unregistered()` | Timeout / give-up → unassigned → usually re-PROBE |

**Root** boots already `REGISTERED` at `1:254` with hop `0`.

**Important:** `node_can_send_data()` stays false while `join_ack_awaiting_confirm` is true. DATA starts only after `JOIN_ACTIVE_CONFIRM`.

---

## 4. End-to-end protocol (how the tree forms)

### Step A — Discovery (PROBE ↔ HEARTBEAT)

1. Joiner in `PROBING` runs `probe_timer_expired()` every **K** seconds (starts at 2 s; grows by 2 s up to 30 s if no reply).
2. Sends broadcast PROBE: src `0xFFFE`, dest `0xFFFF`.
3. **Any** `REGISTERED` node answers (`node_can_reply_heartbeat()`): root, members, routers, **and** cluster heads — including when at capacity. `handle_probe()` builds HEARTBEAT with:
   - `value` = RSSI of the PROBE
   - `parent_id` / `hop_count` = responder’s tree info
   - body = GUID + battery + **`capacity_reached`** + **`priority`**
4. MAC destination uses `mac_dest_for_unassigned_peer()` (broadcast when peer is still `0xFFFE`, because unicasting to `0xFFFE` is unreliable on 802.15.4).
5. Joiner `handle_heartbeat()` records candidates via `record_parent_candidate()` and opens a **2 s** selection window (`PARENT_SELECTION_WINDOW_MS`).

```text
Joiner (PROBING) --PROBE broadcast--> Registered neighbor
Joiner             <-HEARTBEAT------- Registered neighbor
                   (capacity + priority in body; collect for 2 s)
```

### Step B — Parent selection

When the window expires → `parent_selection_window_expired()` → `select_best_parent()`.

Policy in `select_best_parent()` / `parent_candidate_better()`:

1. **Skip** `capacity_reached == 1` (hear them, do not JOIN them)
2. **Lowest priority** (cluster head `0` > router/member `1` > root `2`)
3. Else **lowest hop** (closer to root wins)
4. Else **strongest RSSI**
5. Else **lowest address**

If every candidate is full, clear the table and stay in `PROBING`.

Then `start_join_with_parent()` → `node_enter_waiting_for_join_response()` → `send_join_request()`.

### Step C — Join handshake (three-way + ACTIVE confirm)

```text
Joiner                         Allocator (root or cluster head)
------                         --------------------------------
JOIN_REQUEST (nonce, parent)
  -------------------------->  allocate() → PENDING address
JOIN_RESPONSE (assigned, nonce echo)
  <--------------------------  send_join_response_for_record() / ch_*
set_local_address(assigned)
→ REGISTERED
JOIN_ACKNOWLEDGE
  -------------------------->  mark ACTIVE
JOIN_ACTIVE_CONFIRM
  <--------------------------  send_join_active_confirm() / ch_*
start_data_collection()
```

| Side | Functions |
|------|-----------|
| Joiner TX request | `send_join_request()` |
| Root RX / allocate | `handle_join_request()` → `address_table_allocate()` |
| Cluster head RX / allocate | `handle_join_request()` → `ch_address_table_allocate()` |
| Joiner RX grant | `handle_join_response()` → `node_enter_registered()` → ACK retries |
| Allocator RX ACK | `handle_join_acknowledge()` → ACTIVE + confirm |
| Joiner RX confirm | `handle_join_active_confirm()` → stop ACK retries → `start_data_collection()` |

**ACK destination** (`send_join_acknowledge()`):

| Assigned address | ACK goes to |
|------------------|---------------|
| `1:n` or cluster head `N:254` | Root |
| Child member `N:1…N:253` | Parent (the allocating cluster head) |

**Nonce demux:** Concurrent joiners both still look like `0xFFFE` and often use the same sequence number. Responses are often **broadcast**, so both hear both grants. Matching on **`value` = join nonce** (echoed through RESPONSE / ACK / CONFIRM) stops a joiner from installing the wrong address. See `JOIN_RESPONSE_NONCE_DEMUX.md`.

**Duplicate JOIN_REQUEST:** Same nonce → allocator **retransmits the same** `JOIN_RESPONSE`; never allocates a second address.

### Step D — DATA collection (the tree in use)

After ACTIVE confirm:

1. `start_data_collection()` arms `data_timer` every **`TX_PERIOD_MS` (1000 ms)**.
2. `data_timer_expired()` → `send_sensor_data()`:
   - `value` = 1, 2, 3, …
   - dest / MAC = **parent**
   - `source_id` = this node’s assigned address
3. Intermediate parent: `handle_data()` → `forward_data_to_parent()`:
   - rewrite `destination_id` to *this* node’s parent
   - **keep** original `source_id`, `sequence`, `value`, `parent_id`
   - cluster heads also `ch_touch_member_lease()` for their children
4. Root: `handle_data()` → `root_collect_data()`:
   - track per-originator sequences
   - log gaps (“missing packets”) via `track_sequence_gap()`

```text
Child 2:1  --DATA dest=2:254-->  CH 2:254  --DATA dest=1:1-->  Router 1:1  --DATA--> Root
           source stays 2:1
```

That is the **data collection tree**: each node only knows its parent; DATA walks hop-by-hop to the root; the root attributes samples by originator address.

---

## 5. Cluster tree (when the root network is full)

Config today:

```c
#define ROOT_MAX_DIRECT_CHILDREN            1
#define CLUSTER_HEAD_MAX_DIRECT_CHILDREN    1
```

`root_network_at_capacity()` / `ch_network_at_capacity()` count **ACTIVE + PENDING** rows.

When root is full:

1. Root **still HEARTBEATs** with `capacity_reached=1` and `priority=2` (joiners see it, but skip it for JOIN).
2. Root rejects new network-1 `JOIN_REQUEST` allocations.
3. Ordinary registered members still HEARTBEAT (`priority=1`).
4. Late joiner picks a **member** as parent and sends `JOIN_REQUEST` **to that member** (`send_join_request()`).
5. Member `handle_join_request()` → `send_netid_request()` to root.
6. Root `handle_netid_request()` → `netid_table_allocate()` → `NETID_RESPONSE` with `assigned_id = N:254`.
7. Member becomes **router** (`handle_netid_response()`), sends cluster `JOIN_RESPONSE`.
8. Late joiner becomes **cluster head** `N:254`, then ACK/ACTIVE confirm as usual (ACK still to root for NETID activation).
9. Cluster head HEARTBEATs with `priority=0` and may allocate **`N:1…N:253`** up to `CLUSTER_HEAD_MAX_DIRECT_CHILDREN`.
10. When the CH is full it keeps HEARTBEATing with `capacity_reached=1`; joiners prefer other available parents.

Cluster-head DATA still reaches root via `forward_data_to_parent()` through the router.

Full detail: `HEARTBEAT_CAPACITY_PRIORITY.md`, `CLUSTER_TREE_MULTIHOP.md`.

---

## 6. Threads — yes, TX and RX run concurrently in software

**Yes.** The program uses **two Zephyr application threads** so protocol work is not blocked while a radio send waits on the stack.

```text
Radio / Zephyr net stack
        │
        ▼
packet_receive_callback()     ← interrupt / net callback context
   copy frame + RSSI
   k_msgq_put(receive_queue, K_NO_WAIT)   ← never blocks
        │
        ▼
app_rx  (prio 5)  — RX / protocol thread
   run_probe_sender()  or  run_probe_receiver()
   process_frame → handlers → FSM / timers
   send_oz_packet*() → tx_queue_submit()
        │
        ▼
tx_queue
        │
        ▼
app_tx  (prio 6)  — TX thread
   k_msgq_get(tx_queue)
   radio_send_buffer() → net_context_sendto(..., 100 ms)
```

| Piece | Function / object |
|-------|-------------------|
| Start threads | `main()` → `k_thread_create` for `rx_thread_entry` / `tx_thread_entry` |
| RX entry | `rx_thread_entry()` → role loop |
| TX entry | `tx_thread_entry()` forever drain |
| Enqueue TX | `tx_queue_submit()` |
| Actual air send | `radio_send_buffer()` **only** from TX thread |

### What “simultaneous” means here

- **Software:** While the TX thread is inside `net_context_sendto()`, the RX/protocol thread can still dequeue frames, run handlers, advance timers, and queue more TX jobs.
- **Radio hardware:** IEEE 802.15.4 is still **half-duplex**. The radio cannot transmit and receive RF at the exact same instant. Threads fix **application concurrency**, not physics.

### Ownership (why no protocol mutex)

| Resource | Owner |
|----------|--------|
| FSM, probe/join/DATA timers, address tables, candidates | **RX/protocol thread only** |
| `tx_queue` payload copies | RX submits; TX sends private `struct tx_request` |
| `net_context_sendto` | **TX thread only** |

Joining loop poll: `run_probe_sender()` waits up to 100 ms on `receive_queue`, then checks timers (and `ch_address_table_check_timeouts()` when this node is a cluster head). Root loop: `run_probe_receiver()` + `address_table_check_timeouts()`.

---

## 7. Reliability (what we do when packets are lost)

| Situation | Behavior | Code |
|-----------|----------|------|
| No HEARTBEAT | Retransmit PROBE; bump K | `probe_timer_expired()` |
| No JOIN_RESPONSE | Retry JOIN_REQUEST ≤ 3, then revert → PROBING | `join_response_timeout()` |
| No JOIN_ACK at root / CH | Release PENDING after 10 s | `address_table_check_timeouts()` / `ch_address_table_check_timeouts()` |
| ACTIVE node silent | Reclaim address after 20 s (no DATA/ACK) | `root_touch_member_lease()` / `ch_touch_member_lease()` |
| Lost JOIN_ACK / confirm | Joiner retries ACK ≤ 4 until ACTIVE confirm | `join_ack_confirm_timeout()` / `handle_join_active_confirm()` |
| Duplicate JOIN_REQUEST | Retransmit same grant | `address_table_find_by_nonce()` / `ch_address_table_find_by_nonce()` |
| All HEARTBEATs at capacity | Stay PROBING; retry next PROBE | `select_best_parent()` |
| Bad signature / version | Ignore + log | `process_frame()` / `deserialize_packet()` |
| DATA gaps | Root logs missing sequences | `root_collect_data()` |

Lab hooks (set back to 0 after demos):

| Flag | Effect |
|------|--------|
| `TEST5_DROP_FIRST_JOIN_RESPONSE` | Root suppresses first RESPONSE |
| `TEST6_DROP_FIRST_JOIN_ACK` | Root ignores first ACK |
| `TEST8_FORCE_NON_ROOT_PARENT` | Joiner refuses root as parent (multi-hop same network) |

---

## 8. How everything works *together* (big picture)

Think of three planes running at once:

1. **Radio plane** — callback copies frames into `receive_queue` without blocking.
2. **Protocol plane (`app_rx`)** — FSM + handlers decide “who am I / who is my parent / should I forward?” and *queue* packets.
3. **TX plane (`app_tx`)** — sole speaker on the air; drains the queue.

Formation timeline for a typical joiner:

```text
boot → UNREGISTERED → PROBING
  PROBE storms + HEARTBEATs (capacity + priority)
  2 s window → pick joinable parent
→ WAITING → JOIN_REQUEST ↔ JOIN_RESPONSE
→ REGISTERED (address installed)
  JOIN_ACK ↔ JOIN_ACTIVE_CONFIRM
→ DATA every TX_PERIOD_MS up the parent chain
  (answers PROBEs for later joiners; at-capacity nodes
   still HEARTBEAT with capacity_reached=1)
```

Root is always collecting: HEARTBEAT replies, address table, NETID table, DATA collectors. Cluster heads maintain a local child address table once formed.

---

## 9. Potential flaws and limitations (know these for Q&A)

Be honest in the demo — these are real design limits of *this* milestone.

### Protocol / tree

1. **One pending sponsored cluster join per member** (`pending_cluster`). A second late joiner picking the same member while a grant is in flight sees that member as `capacity_reached=1` / is ignored for a second sponsorship.
2. **Control plane often assumes desk range.** `JOIN_ACK` / `NETID_*` / many confirms are unicasts. Multi-hop *DATA* forwarding exists; multi-hop *join control* through a chain of parents is only partially covered (Test 8 still sends JOIN_REQUEST to the root when the force-non-root flag is on).
3. **ACTIVE reclaim is lease-based (DATA keepalive).** Root frees `1:n` / cluster-head `N:254` if no DATA/ACK for `ACTIVE_LEASE_TIMEOUT_SECONDS` (20 s). Cluster heads reclaim their `N:k` children the same way. A returning board must rejoin and usually gets a **new** address.
4. **Child-network cascade.** Reclaiming a router also drops NETID rows that named it as `router_address`. Orphaned cluster heads still on air must rejoin.
5. **Demo capacities are tiny** (`ROOT_MAX_DIRECT_CHILDREN` and `CLUSTER_HEAD_MAX_DIRECT_CHILDREN` are currently **1**). Easy to trigger cluster / CH-full paths; raise the macros for larger trees.
6. **JOIN_RESPONSE / HEARTBEAT often use MAC broadcast** for unassigned peers → every nearby joiner hears them; demux depends on nonce/sequence.
7. **Mixed HEARTBEAT body sizes do not interoperate.** Flash every board after the 15-byte body change.

### Concurrency / queues

8. **RX or TX queue full → silent drop** (`K_NO_WAIT`). Depth is 8. Under PROBE storms or heavy logging, packets can vanish without retry at the queue layer.
9. **Submit success ≠ air success.** `send_oz_packet()` returning 0 means “queued.” Radio failure is logged in the TX thread; some link counters still bump on queue accept.
10. **TX send timeout is 100 ms.** A busy stack can drop sends rather than block forever — good for liveness, can lose control packets under load.
11. **Half-duplex radio.** Software concurrency does not eliminate collisions on channel 11 / PAN `0x1234`.

### Reliability gaps

12. **DATA has no end-to-end ACK / retransmit.** Root only *detects* gaps; it does not request retransmission.
13. **No MAC-level association** beyond our app protocol. We piggyback on short addresses + SOCK_DGRAM; we are not a full Zigbee stack.
14. **Docs vs code drift.** Always trust `main.c` for the live demo (e.g. `TX_PERIOD_MS` is currently **1000**).

### Engineering / demo hazards

15. **Role is compile-time.** Wrong `NODE_ROLE` on a board = wrong behavior; you must rebuild/flash each board.
16. **Mixed PROTOCOL_VERSION peers drop each other** (v1 vs v2 header size).
17. **Battery ADC** may report regulated VDD, not true cell voltage — HEARTBEAT battery is informational.
18. **Verbose printk of raw TX/RX** can slow the RX thread under load (demo noise vs timing).
19. **Test hooks left at 1** after lab work will break “happy path” demos (`TEST5` / `TEST6` / `TEST8`).

### What is *not* a flaw (common confusion)

- Two nodes selecting the **same parent** is normal. Trees allow many children under one parent; the allocator still issues unique addresses.
- Threads do **not** mean full-duplex RF. Say: “application RX processing and TX stack calls run in parallel; the radio remains half-duplex.”
- A full root/CH still HEARTBEATing is intentional: presence advertisement ≠ join invitation (`capacity_reached` separates those).

---

## 10. Quick “who does what” cheat sheet

| Question | Answer |
|----------|--------|
| Who assigns `1:n`? | Root (`address_table_allocate`) |
| Who assigns `N:254`? | Root (`netid_table_allocate`) via member NETID |
| Who assigns `N:1…N:253`? | Cluster head (`ch_address_table_allocate`) |
| Who picks my parent? | Joiner (`select_best_parent`: capacity → priority → hop → RSSI → addr) |
| Who forwards DATA? | Registered non-root (`forward_data_to_parent`) |
| Who collects DATA? | Root (`root_collect_data`) |
| Who may answer PROBE? | Any `REGISTERED` node (including at-capacity root/CH) |
| Who runs FSM? | `app_rx` only |
| Who calls `sendto`? | `app_tx` only (`radio_send_buffer`) |
| When does DATA start? | After `JOIN_ACTIVE_CONFIRM` |

---

## 11. Suggested demo talking order (2–3 minutes)

1. **Addressing:** root fixed `1:254`; others start `0xFFFE`; CH can later mint `N:k`.
2. **OZ frame:** 17-byte header; HEARTBEAT body adds capacity + priority.
3. **FSM:** UNREGISTERED → PROBING → WAITING → REGISTERED.
4. **Flow:** PROBE → HEARTBEAT → select parent (capacity/priority first) → JOIN → ACTIVE → DATA up tree.
5. **Full networks:** still HEARTBEAT with `capacity_reached=1`; joiners skip them.
6. **Threads:** callback → RX queue → protocol thread → TX queue → radio.
7. **If asked “what’s new?”:** capacity/priority metrics; CH child allocation. Detail doc: `HEARTBEAT_CAPACITY_PRIORITY.md`.

---

## Related docs

| Doc | Focus |
|-----|--------|
| `HEARTBEAT_CAPACITY_PRIORITY.md` | **New:** capacity/priority fields + CH child alloc |
| `SECTION1_ADDRESSING.md` | Address model |
| `SECTION2_NODE_FSM.md` | States |
| `SECTION3_MESSAGE_TYPES.md` | Frame fields |
| `SECTION4_PROTOCOL_FLOW.md` | Join + DATA |
| `SECTION5_ADDRESS_ALLOCATION.md` | Root table |
| `SECTION6_RELIABILITY.md` | Timeouts / duplicates |
| `RX_TX_THREADS.md` | Thread architecture |
| `CLUSTER_TREE_MULTIHOP.md` | NETID / Test 9 |
| `JOIN_RESPONSE_NONCE_DEMUX.md` | Concurrent join fix |
| `DESIGN_QUESTIONS.md` | Written design Qs |
| `TEST_CASES_HOWTO.md` | Lab procedures |
