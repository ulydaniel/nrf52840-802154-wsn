# HEARTBEAT Capacity + Priority — Child-Network Allocation

**Code:** `src/main.c`  
**Related:** `DEMO_PROTOCOL_OVERVIEW.md`, `CLUSTER_TREE_MULTIHOP.md`  
**Status:** Implemented (flash all boards together — HEARTBEAT body size changed)

This note documents the CompE 662 updates that:

1. Advertise **capacity** and **role priority** inside every HEARTBEAT
2. Keep root / cluster-head HEARTBEATs alive even when full
3. Let cluster heads allocate **child-network members** (`N:1…N:253`)
4. Fix parent selection when a joiner must choose among root, router, and cluster head

---

## 1. Why we changed it

### Problem A — silent full networks

Previously, when the root hit `ROOT_MAX_DIRECT_CHILDREN`, it **stopped HEARTBEAT**. Cluster heads also stayed silent. Late joiners could not tell whether those nodes were still on air; they only heard ordinary members.

### Problem B — cluster heads were leaves

A child network stopped at `N:254`. The cluster head could not admit `N:1…N:253`, so the tree could not grow under a CH the way network 1 grows under the root.

### Problem C — ambiguous parent choice

When a newly formed cluster head and a router (or root) both answered PROBE, selection used only:

1. Lowest hop  
2. Strongest RSSI  
3. Lowest address  

That could pull a joiner onto the wrong network (e.g. prefer a hop-closer router/root over an available cluster head that should absorb the join).

---

## 2. HEARTBEAT body layout (15 bytes)

Header is unchanged (17-byte OZ). Body grew from **13 → 15** bytes. Total HEARTBEAT frame = **32** bytes.

```text
Body  0-7     GUID
Body  8-9     Battery mV
Body  10      Battery %
Body  11-12   Heartbeat sequence
Body  13      capacity_reached
Body  14      priority
```

| Field | Values | Meaning |
|-------|--------|---------|
| `capacity_reached` | `0` / `1` | `HB_CAPACITY_AVAILABLE` / `HB_CAPACITY_REACHED` |
| `priority` | `0` / `1` / `2` | cluster head / router-or-member / root |

Macros in `main.c`:

```c
#define HB_CAPACITY_AVAILABLE       0
#define HB_CAPACITY_REACHED         1
#define HB_PRIORITY_CLUSTER_HEAD    0
#define HB_PRIORITY_ROUTER          1
#define HB_PRIORITY_ROOT            2
```

Filled by `local_capacity_reached()` and `local_heartbeat_priority()` inside `handle_probe()`.

**Compatibility:** All boards must run this build. Older 13-byte HEARTBEATs fail `deserialize_heartbeat_body()` length check and are ignored.

---

## 3. Who advertises what

| Responder | `priority` | `capacity_reached = 1` when |
|-----------|------------|-----------------------------|
| Root `1:254` | `2` | `root_network_at_capacity()` (ACTIVE+PENDING ≥ `ROOT_MAX_DIRECT_CHILDREN`) |
| Cluster head `N:254` | `0` | `ch_network_at_capacity()` (ACTIVE+PENDING ≥ `CLUSTER_HEAD_MAX_DIRECT_CHILDREN`) |
| Router / ordinary member | `1` | `pending_cluster.active` (one NETID sponsorship in flight) |

`node_can_reply_heartbeat()` is now simply: **REGISTERED → reply**. Capacity no longer silences HEARTBEAT; it only flips the body flag and blocks new allocations in `handle_join_request()`.

---

## 4. Parent selection policy

Joiner path: `handle_heartbeat()` → `record_parent_candidate()` → window → `select_best_parent()` → `parent_candidate_better()`.

```text
1. Skip candidates with capacity_reached != 0
2. Lowest priority byte   (CH=0 beats router=1 beats root=2)
3. Lowest hop
4. Strongest RSSI
5. Lowest address
```

If every heard responder is full, the selection window ends with **no joinable parent**, candidates are cleared, and the node stays in `PROBING` for the next PROBE cycle.

### Simultaneous join intuition

When a late joiner hears both a **new cluster head** and the **router** that sponsored it:

- CH advertises priority `0` and (if under cap) capacity available → preferred  
- Router advertises priority `1` → used when the CH is full or not heard  
- Root advertises priority `2` and, once full, `capacity_reached=1` → presence only

---

## 5. Cluster-head child allocation

Config (mirrors root):

```c
#define ROOT_MAX_DIRECT_CHILDREN            1
#define CLUSTER_HEAD_MAX_DIRECT_CHILDREN    1
```

### Data structures / helpers

| Piece | Role |
|-------|------|
| `ch_address_table[]` | Local `N:1…N:253` rows (PENDING / ACTIVE / lease) |
| `ch_address_table_allocate()` | Lowest free node ID in the CH’s network |
| `ch_network_at_capacity()` | Gate new joins + HEARTBEAT flag |
| `ch_send_join_response_for_record()` | Grant to joiner |
| `ch_send_join_active_confirm()` | After ACK |
| `ch_touch_member_lease()` / `ch_address_table_check_timeouts()` | DATA keepalive + reclaim |

### Join path under a cluster head

```text
Joiner                         Cluster head N:254
------                         -------------------
PROBE / HEARTBEAT (priority=0, capacity=0|1)
JOIN_REQUEST (parent=N:254)
  -------------------------->  ch_address_table_allocate() → PENDING N:k
JOIN_RESPONSE (assigned=N:k)
  <--------------------------
JOIN_ACKNOWLEDGE (dest=N:254)   ← not root
  -------------------------->  mark ACTIVE
JOIN_ACTIVE_CONFIRM
  <--------------------------
DATA → CH → … → root
```

`send_join_acknowledge()` routes by assigned address:

| Assigned | ACK destination |
|----------|-----------------|
| `1:n` or cluster head `N:254` | Root (root owns network-1 + NETID grants) |
| Child member `N:1…N:253` | Parent (the allocating cluster head) |

Duplicate JOIN_REQUEST with the same nonce retransmits the same CH grant (same rule as root).

---

## 6. Unchanged cluster formation (NETID / Test 9)

When root is full (`capacity_reached=1` on root HEARTBEAT):

1. Joiner skips root (capacity filter).  
2. Picks a member/router (priority `1`, available).  
3. Member still opens `NETID_REQUEST` → root grants `N:254`.  
4. Joiner becomes cluster head; member becomes router.  
5. New CH begins HEARTBEATing with priority `0` and its own child capacity.

That path is unchanged except: root/CH keep advertising presence while full, and joiners use the new selection metrics.

---

## 7. Code map (quick)

| Concern | Functions / macros |
|---------|-------------------|
| Body fields | `struct heartbeat_body`, `serialize_heartbeat_body()`, `deserialize_heartbeat_body()` |
| Advertise | `local_capacity_reached()`, `local_heartbeat_priority()`, `handle_probe()` |
| Always reply | `node_can_reply_heartbeat()` |
| Select parent | `record_parent_candidate()`, `parent_candidate_better()`, `select_best_parent()` |
| Root cap | `ROOT_MAX_DIRECT_CHILDREN`, `root_network_at_capacity()` |
| CH cap + alloc | `CLUSTER_HEAD_MAX_DIRECT_CHILDREN`, `ch_*` helpers, `handle_join_request()` CH branch |
| ACK routing | `send_join_acknowledge()` |
| CH leases | `handle_data()` → `ch_touch_member_lease()`, `run_probe_sender()` → `ch_address_table_check_timeouts()` |

---

## 8. Demo talking points

1. Full networks still HEARTBEAT so joiners know the tree is alive.  
2. `capacity_reached` blocks JOIN without hiding the node.  
3. `priority` prefers cluster heads over routers over root when capacity allows.  
4. Cluster heads allocate like a mini-root for their network ID.  
5. Flash every board — mixed HEARTBEAT sizes will not interoperate.

---

## 9. Limits still open

- Multi-hop join *inside* a child network (Test-8 style under a CH) is only partially covered; CH accepts parents that are itself or an ACTIVE child, but join control is still mostly desk-range.  
- One `pending_cluster` sponsorship per member at a time.  
- Demo caps are intentionally small (`1`); raise the macros for larger trees.
