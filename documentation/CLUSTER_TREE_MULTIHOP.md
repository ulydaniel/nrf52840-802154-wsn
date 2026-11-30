# Multihop Cluster Tree — Creating Child Networks

**Assignment:** §10 / §12.2 / §13 Test 9  
**Code:** `src/main.c`  
**Related:** `DESIGN_QUESTIONS.md` Q8, `TEST_CASES_HOWTO.md` Test 9, `10- Multi Hop Cluster Tree – Creati.txt`

This note explains how the project grows beyond a single root network (`1:*`) into a **multihop cluster tree** using `NETID_REQUEST` (7) and `NETID_RESPONSE` (8).

---

## 1. What we implemented

When the root network is full, new nodes no longer receive `1:n` addresses. Instead:

1. The root stops answering PROBE with HEARTBEAT and ignores **new** network-1 joins.
2. Ordinary registered members still HEARTBEAT.
3. A late joiner selects a member as parent and sends `JOIN_REQUEST` **to that member**.
4. The member asks the root for a new network ID (`NETID_REQUEST`).
5. The root grants the next free network (`NETID_RESPONSE`, cluster head = `N:254`).
6. The member becomes a **router** and finishes the joiner with `JOIN_RESPONSE`.
7. The joiner becomes the **cluster head** of the child network.

```text
        Root 1:254
         /      \
      1:1        1:2          ← max ROOT_MAX_DIRECT_CHILDREN (2) ACTIVE
       |
    (router after NETID)
       |
    Cluster head 2:254        ← late joiner
```

---

## 2. Wire / field packing (existing OZ header)

No new header fields were added. NETID reuses the common 17-byte OZ packet:

| Message | `value` | `parent_id` | `assigned_id` | `hop_count` | `sequence` |
|---------|---------|-------------|---------------|-------------|------------|
| `NETID_REQUEST` | joiner **nonce** | router (member) | unused | proposed child hop | member seq |
| `NETID_RESPONSE` | echo **nonce** | router | **`N:254`** cluster head | child hop | echo req seq |

Join completion after a grant is still normal `JOIN_RESPONSE` / `JOIN_ACKNOWLEDGE` / `JOIN_ACTIVE_CONFIRM`, with `assigned_id = N:254`.

---

## 3. Code changes in `src/main.c`

### Constants / capacity

- `ROOT_MAX_DIRECT_CHILDREN` **2** — Test 9 root-network cap (ACTIVE rows only).
- `NETWORK_ID_FIRST_CHILD` **2** … `NETWORK_ID_LAST_CHILD` **254**
- `NODE_ID_CLUSTER_HEAD` **254**
- `NETID_TABLE_CAPACITY` **8** — root bookkeeping for child networks

### Addressing helpers

- `address_is_cluster_head_addr()` — true for `N:254` with `N != 1`
- `address_is_assignable()` — accepts root-network `1:1..1:253`, any `N:1..N:253`, and child cluster heads `N:254`

### Root

| Piece | Role |
|-------|------|
| `address_table_count_active()` / `root_network_at_capacity()` | Gate HEARTBEAT + new `JOIN_REQUEST` allocs |
| `netid_table[]` / `netid_table_allocate()` | Allocate next free network ID; store router + nonce |
| `handle_netid_request()` | Validate active member router; grant or retransmit |
| `send_netid_response_for_record()` | `NETID_RESPONSE` with `assigned_id = N:254` |
| `handle_join_acknowledge()` | Also activates `netid_table` rows for cluster heads |
| `send_join_active_confirm_netid()` | Confirm to `N:254` |

Duplicate `NETID_REQUEST` with the same join nonce retransmits the **same** grant (same rule as join-nonce allocation).

### Joining members / late joiners

| Piece | Role |
|-------|------|
| `is_router` / `is_cluster_head` | Role flags after NETID / cluster join |
| `pending_cluster` | One outstanding sponsored join on a member |
| `send_join_request()` | Non-root parent → address request **to parent** (cluster path). Root parent (and Test 8 hook) still talk to root |
| `handle_join_request()` (member) | If `parent_id == local` and node is ACTIVE (not cluster head) → `NETID_REQUEST` |
| `handle_netid_response()` | Set `is_router`, then `send_cluster_join_response()` |
| `handle_join_response()` | If assigned `N:254`, set `is_cluster_head` |
| `node_can_reply_heartbeat()` | Root at capacity → silent; cluster heads → silent |

### Test 8 coexistence

`TEST8_FORCE_NON_ROOT_PARENT` still forces parent selection away from the root but keeps `JOIN_REQUEST` addressed to the **root** so same-network multi-hop (`1:2` under `1:1`) continues to work. For Test 9 that flag must be **0**.

---

## 4. End-to-end sequence (serial evidence)

Matches assignment §12.2:

```text
1. Unregistered node              PROBE broadcast
2. Registered member              HEARTBEAT
   (not root, not cluster head)
3. Unregistered node              JOIN_REQUEST → member
4. Registered member              NETID_REQUEST → root
5. Root                           NETID_REQUEST RX
6. Root                           NETID_RESPONSE (grant N)
7. Member                         NETID_RESPONSE RX → becomes ROUTER
8. Member                         JOIN_RESPONSE (assigned N:254)
9. Late joiner                    becomes CLUSTER HEAD
10. Late joiner → root            JOIN_ACK / ACTIVE confirm
```

Key RTT strings:

- `Root network at capacity (2 ACTIVE); suppressing HEARTBEAT…`
- `PROBE … ignored (root at capacity…)`
- `Registered member initiating NETID_REQUEST…`
- `Allocated network ID 2 cluster head 2:254…`
- `becomes ROUTER for cluster head 2:254`
- `becomes CLUSTER HEAD (2:254)`
- `Cluster head 2:254 marked ACTIVE`

---

## 5. How it fits the existing program

| Existing mechanism | Cluster-tree use |
|--------------------|------------------|
| `network:node` addresses | Child clusters are new high bytes (`2:254`, …) |
| PROBE / HEARTBEAT discovery | Capacity-silent root steers joiners onto members |
| Join nonce in `value` | Keys both address-table and netid-table duplicates |
| Parent DATA forwarding | Router forwards cluster-head DATA toward `1:254` (unchanged `forward_data_to_parent`) |
| ACTIVE confirm (Q6) | Cluster heads still ACK to root; root confirms via `netid_table` |

Root remains the only authority that **mints network IDs**. Cluster heads own `N:254` for their child network; further members inside that network (allocating `N:1…`) are a later extension.

---

## 6. Lab / Test 9 checklist

1. Flash root + two joiners; wait until both are ACTIVE (`1:1`, `1:2`).
2. Confirm capacity log on root.
3. Bring up a third joiner with `TEST8_FORCE_NON_ROOT_PARENT = 0`.
4. Capture the §12.2 progression on RTT (root + member + joiner).
5. Optional: verify `DATA` from `2:254` reaches the root through the router.

Full procedure: `documentation/TEST_CASES_HOWTO.md` → **Test 9**.

---

## 7. Limitations (current milestone)

- One pending sponsored cluster join per member (`pending_cluster`).
- Cluster heads do not yet run their own address table for `N:1…N:253`.
- Control-plane `JOIN_ACK` / `NETID_*` still unicast assuming the root is in radio range (same desk assumption as today’s join ACK path).
- No lease / reclaim of unused network IDs yet.
