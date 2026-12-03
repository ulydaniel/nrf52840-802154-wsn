# Design Questions — IEEE 802.15.4 Data Collection Tree

**Assignment reference:** COMPE 662 §15 Design Questions  
**Code:** `src/main.c`  
**Supporting docs:** `SECTION1_ADDRESSING.md`, `SECTION2_NODE_FSM.md`, `SECTION3_MESSAGE_TYPES.md`, `SECTION4_PROTOCOL_FLOW.md`, `SECTION5_ADDRESS_ALLOCATION.md`, `SECTION6_RELIABILITY.md`, `10- Multi Hop Cluster Tree – Creati.txt`

This writeup answers the ten design questions using (1) the join / allocation / reliability behavior implemented in this project and (2) standard wireless sensor network (WSN) tree-routing concepts.

---

## 1. Why should an unregistered node use a special address?

An unregistered node has **not yet been granted a unique identity** by the network authority (the root). Until that happens it must still transmit discovery traffic, so it needs a well-known placeholder that every listener can recognize as “not a member yet.”

In this project that placeholder is:

| Symbol | Value | Meaning |
|--------|------:|---------|
| `UNASSIGNED_ADDRESS` | **255:254** / `0xFFFE` | Application + IEEE short address before join |
| `BROADCAST_ADDRESS` | **255:255** / `0xFFFF` | Discovery / pre-registration MAC destination |

### Why a dedicated unassigned address (not a random or fixed node ID)?

1. **Avoid collisions with live members.** Assignable IDs are `1:1` … `1:253`. If a joining board used one of those at boot, its PROBE / JOIN traffic could be mistaken for an already-registered node, or two joiners could impersonate the same `1:n` before the root allocated anything.

2. **Keep the only hard-coded identity at the root.** The assignment rule is: only `ROOT_ADDRESS` (`1:254`) is compile-time fixed. Every other node starts unassigned and receives an address through `JOIN_RESPONSE` → `set_local_address()`.

3. **Enable broadcast discovery.** Unregistered nodes cannot yet unicast to a known parent. They broadcast PROBE with source `0xFFFE` and destination `0xFFFF` so any `REGISTERED` neighbor can answer with HEARTBEAT. The RX filter accepts local address **or** broadcast, so discovery works before association.

4. **Match IEEE 802.15.4 practice.** Short address `0xFFFE` is the conventional “not associated” value at the MAC layer. Using the same value at the application layer keeps OZ `source_id` and the radio short address consistent until registration.

5. **Force concurrent-join disambiguation elsewhere.** Because *all* joiners share `0xFFFE`, MAC source alone cannot identify them. The protocol therefore uses a **join nonce** in `JOIN_REQUEST.value` (Section 5). The special address makes that design necessity explicit.

**WSN takeaway:** Bootstrapping nodes need a reserved identity class so control-plane discovery is possible without polluting the allocated address space or requiring a priori topology knowledge.

---

## 2. Why must the root prevent duplicate address allocation?

In a data-collection tree, the **16-bit network address is the routing and attribution key**. The root collects DATA keyed by originator `source_id`. If two live nodes share the same `1:n`:

| Failure mode | Consequence |
|--------------|-------------|
| Ambiguous DATA | Root sequence-gap tracking (`root_collect_data`) attributes samples to the wrong device |
| Ambiguous JOIN_ACK / control | Pending vs active rows cannot decide which physical node owns the slot |
| Forwarding confusion | Intermediate parents cannot reliably decide whose child is speaking |
| Tree inconsistency | Parent tables, hop counts, and future reclaim logic become undefined |

IEEE 802.15.4 loss and retransmission make the problem worse: a joiner may send the same `JOIN_REQUEST` several times (`JOIN_REQUEST_MAX_RETRIES`). Without duplicate detection, each retry would allocate a **new** address while the previous pending row still existed—pool waste and identity chaos.

### How this project prevents duplicates

```text
JOIN_REQUEST (new nonce)  → allocate lowest free 1:n → PENDING
JOIN_REQUEST (same nonce) → retransmit same JOIN_RESPONSE (no new row)
JOIN_ACKNOWLEDGE          → mark ACTIVE
ACK timeout (10 s)        → release PENDING so 1:n may be reused
```

Key mechanisms (`SECTION5` / `SECTION6`):

- `address_table_address_taken()` — never issue an address already `in_use`
- `address_table_find_by_nonce()` — concurrent `0xFFFE` joiners keyed by nonce, not MAC
- Pending reservation until ACK — address is held during the three-way handshake
- Active rows stay unique while the member keeps refreshing its lease via DATA (or JOIN_ACK); after `ACTIVE_LEASE_TIMEOUT_SECONDS` of silence the root reclaims the address

**WSN takeaway:** Centralized address authorities (like a Zigbee coordinator or this root) must treat allocation as a **transaction**: reserve → confirm → activate, and treat duplicate requests as idempotent retransmits of the same grant.

---

## 3. What happens if two nodes select the same parent?

Selecting the same parent is **normal and expected**. A tree is not a spanning path; many children may attach under one parent (especially under the root, hop 0).

### Protocol behavior in this project

1. Each joiner independently collects HEARTBEATs during `PARENT_SELECTION_WINDOW_MS` (2 s) and runs `parent_candidate_better()` (lowest hop → strongest RSSI → lowest address).
2. Both may choose the same parent address (often `1:254`).
3. Each sends its own `JOIN_REQUEST` to the root with:
   - `parent_id` = that shared parent  
   - a **distinct** `join_nonce`
4. The root allocates **distinct** addresses (`1:1`, then `1:2`, …), records the same `parent` field in each `address_record`, and returns separate `JOIN_RESPONSE`s.
5. After registration, both children send DATA hop-by-hop to that parent. The parent forwards toward the root (or is the root and collects directly).

```text
        Root 1:254
         /      \
      1:1        1:2     ← both selected parent 1:254
```

### What does *not* break

- Address uniqueness — still enforced by the root table  
- Sequence matching — each joiner matches `JOIN_RESPONSE.sequence` to its own request  
- DATA attribution — each child’s `source_id` remains distinct  

### Practical limits (WSN / this code)

- **RF contention:** Many children under one parent increase collision probability on the shared 802.15.4 channel (especially PROBE storms and 1 Hz DATA).
- **Parent load:** Intermediate parents must forward every child’s DATA; duty cycle and queue depth matter (`tx_queue` / RX processing).
- **No explicit child-capacity check** in this milestone — the root only validates that the nominated parent is root or an **active** table entry (`address_table_parent_ok`). A production tree might cap children per parent or bias selection by degree.

**WSN takeaway:** Shared parents are how trees fan in toward the sink. Correctness depends on unique child addresses and hop-by-hop forwarding, not on exclusive parent ownership.

---

## 4. How can RSSI improve parent selection?

Hop count alone prefers the **shortest path in hops**, which is usually good for latency and energy (fewer relays). It does not guarantee a **usable radio link**. A one-hop parent that is barely above the noise floor will cause constant DATA loss and join churn.

### Policy in this project (`parent_candidate_better`)

1. **Lowest hop count** (unknown hop sorts last)  
2. **Strongest RX RSSI** of the HEARTBEAT frame (`frame->rssi_dbm`) on a hop tie  
3. **Lowest 16-bit address** as a deterministic tie-break  

HEARTBEAT also carries the **probe RSSI at the responder** in `value` (how loudly the joiner was heard). The selection window primarily uses the joiner’s receive RSSI of the HEARTBEAT—the quality of the reverse path the child will use for DATA toward that parent.

### Why RSSI helps

| Benefit | Explanation |
|---------|-------------|
| Link quality | Prefer parents the child can hear well → higher DATA delivery ratio |
| Asymmetry awareness | Combined with probe RSSI in the HEARTBEAT body, both directions of the link can be considered |
| Spatial reuse / stability | Avoid “greedy” attachment to a distant root when a nearer multi-hop parent is stronger |
| Deterministic fallback | Address tie-break prevents oscillation when RSSI samples are equal or missing (`INT8_MAX` sentinel) |

### Caveats (WSN literature)

- RSSI is noisy and environment-dependent; a short selection window (2 s) is a snapshot, not a long-term ETX estimate.
- Strong RSSI does not always equal low packet error (interference, hidden terminals).
- Advanced trees (CTP, RPL) often use **link estimators** (ETX, LQI averages) rather than a single RSSI sample. This project’s hop-then-RSSI policy is a practical classroom approximation of that idea.

**WSN takeaway:** Combine topological cost (hops) with physical-layer quality (RSSI/LQI/ETX) so parent choice optimizes both path length and link reliability.

---

## 5. How should a node rejoin after losing contact with its parent?

Loss of a parent partitions the subtree: children can no longer forward DATA to the root, and descendants become orphaned. A clean rejoin should **not** assume the old address or old parent remain valid.

### Recommended procedure (aligned with this FSM)

```text
Detect parent failure (see Q9)
        │
        ▼
Stop DATA collection
Clear parent / hop / join context
Revert local identity if policy requires
        │
        ▼
node_revert_to_unregistered()
  → local_address = UNASSIGNED (0xFFFE)
  → parent = unassigned, hop = unknown
  → STATE UNREGISTERED
        │
        ▼
node_enter_probing()
  → broadcast PROBE again
  → collect HEARTBEATs / select new parent
  → JOIN_REQUEST → JOIN_RESPONSE → JOIN_ACK → REGISTERED
  → restart 1 Hz DATA
```

This project already implements the **failure / abort** half for join timeouts (`join_response_timeout` → `node_revert_to_unregistered` → `node_enter_probing`). The same path is the right template for post-registration parent loss.

### Design choices

| Choice | Rationale |
|--------|-----------|
| Return to `UNASSIGNED` / re-PROBE | Old parent may be dead; old next hop is invalid |
| Obtain a fresh address (or re-claim via nonce policy) | Root may have timed out a pending row; ACTIVE reclaim is a future extension |
| Prefer parents that are still `REGISTERED` | Only registered nodes answer PROBE (`node_can_reply_heartbeat`) |
| Backoff PROBE K | Avoid storming the channel while the neighborhood recovers (`PROBE_K_*`) |

### What this milestone does not yet do

- Automatic parent-loss detection while `REGISTERED` (no keep-alive watchdog on the child→parent link after join).  
- Root reclaim of **ACTIVE** addresses when a node disappears.  
- Subtree invalidation (children of a failed intermediate parent must each rejoin independently today).

**WSN takeaway:** Orphan recovery in collection trees is “leave → rediscover → reattach,” often with soft-state address leases at the sink so abandoned IDs return to the free pool.

---

## 6. What happens if the join acknowledgment is lost?

The join handshake is four-way (Q6 mitigation):

```text
JOIN_REQUEST         →  root allocates PENDING 1:n, sends JOIN_RESPONSE
JOIN_RESPONSE        →  joiner installs address, enters REGISTERED, sends JOIN_ACK
JOIN_ACKNOWLEDGE     →  root marks ACTIVE, sends JOIN_ACTIVE_CONFIRM
JOIN_ACTIVE_CONFIRM  →  joiner stops ACK retries, starts 1 Hz DATA
```

If **JOIN_ACK is lost** on the air:

### On the joiner

- It accepted a sequence-matched `JOIN_RESPONSE`, called `node_enter_registered()` / `set_local_address(1:n)`, and started the ACK-confirm wait (`join_ack_awaiting_confirm`).
- DATA is **blocked** until `JOIN_ACTIVE_CONFIRM` arrives (`node_can_send_data()`).
- Every `JOIN_ACK_RETRY_INTERVAL_SECONDS` (2 s) it retransmits the same `JOIN_ACKNOWLEDGE` (same assigned / parent / hop / sequence).
- After `JOIN_ACK_MAX_RETRIES` (4) without confirm it **reverts** → `UNREGISTERED` → `PROBING` so it cannot keep using an address the root may have released.

### On the root

- While ACK never arrives: row stays pending until `JOIN_ACK_PENDING_TIMEOUT_SECONDS` (10 s), then `address_table_release()` frees `1:n`.
- When a retried ACK arrives in time: mark ACTIVE and send `JOIN_ACTIVE_CONFIRM`.
- Duplicate ACK for an already-ACTIVE row: **idempotent** — retransmit `JOIN_ACTIVE_CONFIRM` (covers lost-confirm as well as lost-ACK).

### Inconsistency avoided

| Failure | Mitigation |
|---------|------------|
| ACK lost, retry succeeds | Root activates; joiner gets confirm; no duplicate |
| ACK never delivered | Root releases pending; joiner give-up rejoins with a new nonce |
| Confirm lost after ACTIVE | Duplicate ACK → root resends confirm; joiner then starts DATA |
| Joiner held 1:n after root release | Blocked: no DATA + forced re-PROBE before another allocation can collide in use |

### Mitigations

| Mechanism | Status in project |
|-----------|-------------------|
| Pending timeout + release | **Done** — prevents permanent pool leak |
| Duplicate REQUEST with same nonce → retransmit RESPONSE | **Done** |
| Explicit ACK retry from joiner until ACTIVE confirmed | **Done** — `JOIN_ACKNOWLEDGE` retries + `JOIN_ACTIVE_CONFIRM` |
| Idempotent ACTIVE + confirm retransmit | **Done** — duplicate ACK path |
| Soft-state / DATA-driven activation | Not required once confirm handshake is present |

Lab hook: `TEST6_DROP_FIRST_JOIN_ACK` (root) ignores the first ACK so retries are visible on RTT. See `JOIN_ACK_RETRY.md`.

**WSN takeaway:** Soft-state leases beat hard state after lossy links. Confirm membership with retransmission, and always free unconfirmed reservations on a timer.

---

## 7. Should registered nodes respond to probes, transmit periodic heartbeats, or use both approaches?

**Short answer: both roles are useful; this project uses on-demand PROBE responses, and would benefit from light periodic heartbeats (or child keep-alives) for failure detection.**

### On-demand HEARTBEAT (what we implement)

- Only `REGISTERED` nodes may reply (`node_can_reply_heartbeat()`).
- Reply is triggered by a received PROBE (discovery / rejoin).
- Carries parent, hop, probe RSSI, GUID, battery, sequences.

**Pros:** Low idle traffic; scales better when few nodes are joining; natural fit for “who is around right now?”  
**Cons:** Silent registered nodes do not announce liveness; parent failure is invisible until a child probes or DATA stalls.

### Periodic HEARTBEAT / beacon (not the primary path here)

- Registered nodes emit unsolicited status on a slow period (or parents beacon to children).

**Pros:** Neighborhood awareness, easier failed-parent detection, support for mobile / duty-cycled joiners that miss a single probe window.  
**Cons:** Channel load, energy cost, collision with DATA; needs careful period and jitter.

### Child→parent keep-alive via DATA

- After registration this project already sends DATA every `TX_PERIOD_MS` (1 s). That is a **de facto heartbeat** toward the parent/root: sequence gaps at the root (`DATA missing from …`) signal loss.

### Recommended hybrid for a full tree

| Mechanism | Purpose |
|-----------|---------|
| PROBE → HEARTBEAT | Discovery and parent selection (required) |
| Periodic / sparse parent beacon *or* child DATA / ping | Detect failed parents and dead children |
| Exponential PROBE backoff | Limit discovery storms |

**WSN takeaway:** Solicited replies optimize join; unsolicited soft-state (beacons or data-plane keep-alives) optimizes maintenance. Purely one or the other leaves either discovery or failure detection weak.

---

## 8. How could the protocol support multiple network IDs?

Addresses are already structured as `network_id:node_id` (`MAKE_ADDRESS` / `ADDRESS_NETWORK` / `ADDRESS_NODE`). Today `NETWORK_ID_ROOT = 1` is the only live network; `address_is_assignable()` rejects other network bytes. Message types `NETID_REQUEST` (7) and `NETID_RESPONSE` (8) exist as stubs (`handle_netid_*` decode-and-log only).

Multiple network IDs are not “several unrelated PANs.” In this assignment they form a **multihop cluster tree**: the root network stays ID `1`, and when that network’s direct capacity is exhausted, a new **child cluster** is created under an existing member that becomes a **router**.

### Address layout (unchanged wire format)

```text
 bits 15..8 = network ID    bits 7..0 = node ID

 Network 1: root 1:254, members 1:1..1:253   (root cluster — what we implement today)
 Network 2: cluster head 2:254, pool 2:1..2:253
 Network N: cluster head N:254, …
 Unassigned / broadcast stay 255:254 / 255:255 (global well-known)
```

Each network ID is its own address pool. The root of the whole tree remains `1:254`; a **cluster head** is the authority inside network `N` (address `N:254`). A **router** is a registered node in an upstream network that bridges DATA (and control) between its children / child cluster and the path toward `1:254`.

### When a new cluster is created (assignment §10 / Test 9)

Test 9 forces cluster formation by **capping how many nodes may join the root network** (root must not accept further joins once **two** members are already ACTIVE). With the root full:

- The root **does not answer** further `JOIN_REQUEST`s (and, for discovery, may also stop answering PROBE with HEARTBEAT so joiners do not keep selecting `1:254`).
- Ordinary registered members **still** reply to PROBE with HEARTBEAT.
- A late joiner therefore selects a **member** (not the root, not a cluster head) as parent — that is the trigger for the NETID handshake.

```text
        Root 1:254          ← network 1 (max 2 direct children for Test 9)
         /      \
      1:1        1:2        ← ordinary members; still HEARTBEAT when root is full
       |
    (router after NETID)
       |
    Cluster head 2:254      ← new network ID 2 (the late joiner)
```

### Formation sequence (serial evidence expected in §12.2)

```text
1. Unregistered node          PROBE broadcast
2. Registered member (≠ root, ≠ cluster head)
                              HEARTBEAT reply
3. Unregistered node          JOIN_REQUEST
                              (parent = that member)
4. Registered member          NETID_REQUEST → root
5. Root                       receives NETID_REQUEST
6. Root                       NETID_RESPONSE (grants next free network ID)
7. Member                     receives NETID_RESPONSE → becomes router
8. Late joiner                assigned into the new network → becomes cluster head
```

Role split after a successful exchange:

| Actor | Packet it initiated | New role |
|-------|---------------------|----------|
| Late joiner | `JOIN_REQUEST` | **Cluster head** of the granted network ID (`N:254`) |
| Intermediate member | `NETID_REQUEST` | **Router** between that child cluster and the root path |
| Root `1:254` | `NETID_RESPONSE` | Authority that allocates network IDs (like it already allocates node IDs in network 1) |

### Protocol pieces still needed (design only; not coded yet)

1. **Root child-capacity gate** — once two ACTIVE rows have `parent == ROOT_ADDRESS`, ignore further `JOIN_REQUEST`s that nominate the root (Test 9). Optionally suppress root HEARTBEAT so parent selection prefers members.
2. **NETID_REQUEST fields** — member → root: identify the pending joiner (nonce / MAC), nominated parent, and that a **new network ID** is required because the parent is not allowed to mint `N:*` addresses itself.
3. **NETID_RESPONSE fields** — root → member: granted `network_id` (e.g. next free `2, 3, …`), carried in `assigned_id` as `MAKE_ADDRESS(N, 254)` or as the network byte in `value` / `assigned_id` (exact packing TBD; header already has those fields — see `SECTION3`).
4. **Cluster-head join completion** — after the member has a granted network ID, complete join for the late node with a `JOIN_RESPONSE` that installs `N:254` (or first assignable in `N`) and records the member as parent/router.
5. **Per-network tables** — root tracks allocated network IDs; each cluster head later runs an address table for `N:1..N:253` the same way today’s root does for `1:1..1:253`.
6. **Forwarding** — DATA from a child-cluster node reaches the root by hop-by-hop parent forwarding across network boundaries at the router (preserve origin `source_id`, as today’s multi-hop DATA already does inside one network).
7. **Idempotency** — duplicate `NETID_REQUEST` with the same joiner nonce must retransmit the same `NETID_RESPONSE` (same rule as join-nonce allocation in Q2/Q6).

### Why the `network:node` split exists

- **Network ID** = one cluster / administrative domain (root cluster or a child cluster).  
- **Node ID** = member identity inside that domain.  
- Reserved patterns (`N:0`, `N:254`, `255:*`) stay consistent across every network.  
- Only the **global** root (`1:254`) mints new network IDs; cluster heads mint node IDs inside their own network.

**WSN takeaway:** This is a classic cluster-tree / hierarchical address scheme (Zigbee-like): capacity limits on the coordinator force child clusters; `NETID_REQUEST` / `NETID_RESPONSE` are the control plane that grows the tree without flattening every node under a single network ID.

**Status in this project:** Implemented in `src/main.c` (capacity gate, `NETID_REQUEST` / `NETID_RESPONSE`, router / cluster-head roles). See `documentation/CLUSTER_TREE_MULTIHOP.md` and Test 9 in `TEST_CASES_HOWTO.md`.

---

## 9. How can the tree detect a failed parent?

A parent has failed when it no longer forwards or acknowledges traffic that children (and the root) expect. Detection must be **soft-state**: absence of expected messages within a timeout. In a **single-network** tree that means the next hop toward `1:254`. In a **cluster tree** (Q8) it also means the router uplink or the cluster head that owns a child network.

### Signals available in / near this design

| Signal | Who observes | How |
|--------|--------------|-----|
| Missing DATA sequences | Root | `root_collect_data()` / `track_sequence_gap()` logs gaps per originator |
| No HEARTBEAT to PROBE | Joining / orphaned node | Probe K backoff; never opens selection window |
| Child DATA TX failures / no progress | Child | Optional: count failed forwards or lack of any parent traffic |
| Parent stop answering child probes | Child | After REGISTERED, occasional PROBE or ping to `parent_address` |
| Intermediate forward stall | Mid-tree parent / router | No child DATA for T seconds → suspect child; no ability to reach own parent → suspect uplink |
| Cluster-head silence | Members of network `N` | No HEARTBEAT / forward progress from `N:254` → entire child cluster is orphaned |
| Router silence | Cluster head of a child network | Uplink to root network is gone even if local cluster members are healthy |

### Practical detection algorithm (recommended)

```text
While REGISTERED:
  Expect some indication of parent liveness every T seconds
    (parent beacon, ACK, or successful DATA path)

  On M consecutive misses:
    declare parent failed
    stop DATA
    revert → UNREGISTERED → PROBING (Q5)
    rejoin via a different HEARTBEAT responder
      (may reattach under root network if capacity allows,
       or trigger another NETID / cluster path — Q8)
```

Root-side complement:

```text
If no DATA from active address for lease interval L:
  mark address inactive / reclaim (future)
  if the missing node was a router or cluster head:
    treat its dependent subtree / network ID as suspect until those nodes re-PROBE
  optionally wait for that node to re-PROBE
```

### Cluster-tree failure modes (Q8)

| Failed node | Effect | Recovery |
|-------------|--------|----------|
| Ordinary parent in network 1 | Direct children lose next hop | Re-PROBE; may select root or another member |
| Router (member that sponsored a child cluster) | Cluster head can no longer reach root | Cluster head (and its members) must re-PROBE; may need a fresh NETID path under a live member |
| Cluster head `N:254` | All `N:*` members lose their network authority | Members revert and rediscover; root may later reclaim network ID `N` |

### What works today vs. gap

- **Today:** Loss during *join* is well covered (PROBE miss, JOIN_RESPONSE retry, JOIN_ACK pending release). DATA gaps are **reported** at the root but do not yet trigger child rejoin or ACTIVE reclaim.  
- **Gap:** No dedicated parent-liveness FSM for registered children; no router / cluster-head lease reclaim (cluster tree itself is design-only — Q8).

**WSN takeaway:** Collection trees detect failures by watchdog timers on soft state (beacons, ACKs, or periodic DATA), then locally repair by re-parenting—similar in spirit to CTP’s beaconing and RPL’s DAO/DIO freshness. Hierarchical clusters make uplink (router) failure as important as immediate-parent failure.

---

## 10. What security problems exist in this joining protocol?

This protocol is an **open classroom join** on a shared IEEE 802.15.4 channel. It prioritizes clarity and reliability over adversarial resistance. Major issues:

### 1. No authentication or authorization

- Any radio that speaks the OZ format (`'O''Z'`, version 2) can PROBE, HEARTBEAT, JOIN, or inject DATA.
- There is no MAC-layer security (no 802.15.4 frame encryption / CCM*), no join key, and no certificate or pre-shared secret.
- A malicious node can join and obtain a real `1:n`.
- Once NETID is enabled (Q8), the same open channel lets an attacker request **new network IDs** or claim to be a cluster head / router without proof of membership.

### 2. Spoofing and identity theft

- After learning or guessing an assigned address, an attacker can source DATA as that `source_id` and poison root collection.
- HEARTBEAT spoofing can advertise fake hop count `0` or strong metrics and **attract orphans** (sinkhole / blackhole).
- JOIN_RESPONSE spoofing (forged assigned address) could trick a joiner into installing an attacker-chosen identity if the joiner only checks sequence + assignable range.
- **NETID_RESPONSE spoofing** could convince a member it was granted network `N`, creating a **rogue cluster** that never exists in the root’s table — joiners then attach under a fake cluster head and their DATA never reaches `1:254`.
- **NETID_REQUEST spoofing** can promote an attacker to “router” for a fabricated joiner and pollute the root’s network-ID map.

### 3. Replay and nonce weaknesses

- Sequence numbers and join nonces provide **duplicate suppression**, not cryptographic freshness.
- An attacker who captures a `JOIN_REQUEST` / `JOIN_RESPONSE` exchange may replay fragments; the root’s nonce table offers limited protection if rows were released.
- Captured `NETID_REQUEST` / `NETID_RESPONSE` pairs are likewise replayable unless network-ID grants are bound to a fresh nonce and a pending join transaction (same soft-state lesson as Q6).
- Nonces derived from uptime / cycle counters are predictable enough for a local adversary.

### 4. Denial of service

- PROBE floods force registered nodes to emit HEARTBEATs (amplification / energy drain).
- Exhaust the address table (`ADDRESS_TABLE_CAPACITY` = 16) or the pool `1:1..1:253` with bogus JOIN_REQUESTs.
- Exhaust the **network-ID space** (or root bookkeeping) with bogus `NETID_REQUEST`s once cluster formation is live — especially easy if Test 9’s “root full → spawn cluster” path has no admission control.
- Jam the channel or selectively drop JOIN_ACK to desynchronize joiner vs root (Q6); similarly drop NETID_RESPONSE to leave a member half-promoted to router while the joiner never becomes cluster head.

### 5. Privacy and metadata

- GUID in HEARTBEAT body, stable addresses, and 1 Hz DATA patterns reveal topology and device identity to any sniffer (Wireshark on the same channel/PAN).
- Multiple network IDs make the **cluster hierarchy** visible on the air (who is `N:254`, who forwards across networks).
- No payload confidentiality for sensor `value`.

### 6. Trust in parent selection metrics

- Hop count and RSSI are attacker-influenced. Without authenticated metrics, greedy or malicious parents can dominate selection (classic WSN routing attacks: sinkhole, selective forwarding, Sybil if one radio pretends many GUIDs/addresses).
- In the cluster-tree path, attracting PROBEs as an ordinary member is enough to trigger NETID and become a **router** — a low-cost way to sit on the path between a new cluster and the root (selective forwarding / blackhole at the cluster boundary).

### Hardening directions (out of scope for the assignment, but standard WSN practice)

| Control | Effect |
|---------|--------|
| 802.15.4 MAC security + network key | Confidentiality / integrity of frames |
| Authenticated join (JPAKE, DTLS-like, or PSK join token) | Only authorized devices get `1:n` (or `N:n`) |
| Authenticated NETID grants (bound to join nonce + member identity) | Only real members can open child clusters |
| Signed HEARTBEAT / hop advertisements | Limit sinkhole attraction |
| Address ownership proof (challenge–response) | Resist spoofed DATA |
| Rate limiting + table / network-ID admission policy | Soften allocation and cluster-spawn DoS |
| Encrypted payloads | Protect sensor readings |

**WSN takeaway:** Unauthenticated tree join is acceptable for lab demos on a controlled PAN; it is unsafe on an open RF medium. Real deployments treat joining — and network-ID / cluster creation — as a key-establishment problem, not only an address-allocation problem.

---

## Cross-reference summary

| Question | Primary project anchors |
|----------|-------------------------|
| 1 Unassigned address | `UNASSIGNED_ADDRESS`, Section 1, PROBE broadcast |
| 2 Duplicate allocation | `address_table_*`, join nonce, Section 5–6 |
| 3 Same parent | Parent selection + per-nonce allocation, Section 4 |
| 4 RSSI | `parent_candidate_better()`, HEARTBEAT `value` / `rssi_dbm` |
| 5 Rejoin | `node_revert_to_unregistered()` → `node_enter_probing()` |
| 6 Lost JOIN_ACK | ACK retry + `JOIN_ACTIVE_CONFIRM`; pending release |
| 7 Probe vs periodic HB | `handle_probe` on-demand; DATA as soft keep-alive |
| 8 Multiple network IDs | Cluster tree via `NETID_REQUEST`/`NETID_RESPONSE`; Test 9 root capacity=2 |
| 9 Failed parent | DATA gaps today; watchdog + re-PROBE; router/cluster-head cases in Q8 |
| 10 Security | Open OZ join; no auth / crypto; NETID spoof / rogue cluster risks |

---

## Related documents

- `SECTION1_ADDRESSING.md` — address vocabulary and unassigned boot  
- `SECTION2_NODE_FSM.md` — UNREGISTERED → … → REGISTERED  
- `SECTION4_PROTOCOL_FLOW.md` — end-to-end join and parent policy  
- `SECTION5_ADDRESS_ALLOCATION.md` — pending / active / nonce  
- `SECTION6_RELIABILITY.md` — timeouts, duplicates, retries  
- `JOIN_ACK_RETRY.md` — Q6 ACK retry / ACTIVE confirm code changes  
- `ASSIGNMENT_CHECKLIST.md` §11 — checklist items for these questions  
