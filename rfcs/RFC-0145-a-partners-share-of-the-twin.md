# RFC-0145: A Partner's Share of the Twin — the Provider Lays the Flow, the Partner Owns the Target

- **Status:** **Accepted (2026-12-06)** — D1–D9 decided by Jörg as
  recommended („Wie empfohlen. Weiter“, §10); stage 0 measured on
  `oaap-test` (§12.1), stage 1 built (`oaap.data.twin` 0.17 §2.29,
  reference 0.1.461-0.1.463, §12.2), measured on `oaap-test` (§12.3);
  stage 2 built (`oaap.data.twin` 0.18 §2.30, reference 0.1.464-0.1.467,
  §12.4) and measured with two tenants on `oaap-test` (§12.5) and across
  two nodes, `oaap-test` → `oaap-demo` (§12.6); stage 3 built without
  `object.erased` (`oaap.data.twin` 0.19, reference 0.1.469-0.1.470, §12.7)
  and measured on `oaap-test` (§12.8); `object.erased` built with the
  erasure of RFC-0090 D6 (`oaap.data.twin` 0.20, reference 0.1.471-0.1.472, §12.9)
  and measured on `oaap-test` (§12.10); the erasure note to the bell of
  an ended share (§13, D10–D13 decided, `oaap.data.twin` 0.21, reference
  0.1.473-0.1.474) measured on `oaap-test` (§13.2) and across two nodes
  (§13.3); removing an incoming share at the partner (§13.4,
  `oaap.data.twin` 0.22, reference 0.1.475-0.1.476) measured on `oaap-test`
  (§13.5); RFC-0123 D21 recorded as met by `partner`, with a second fence
  in the twin and a test of every door (§13.6, `oaap.data.twin` 0.23,
  reference 0.1.478). Stage 4: the app `bestand` exists (RFC-0123 §12.7);
  a share follows a relation backwards (`^key`, §14.1, reference 0.1.482,
  measured); the door through which `bestand` lays a share (§14.2,
  D14–D18 decided 2026-12-07 as recommended: „Wie empfohlen“) built and
  measured on `oaap-test` (§14.3, `oaap.data.twin` 0.25 §2.33, manifest
  0.27, reference 0.1.483-0.1.484, `bestand` 0.2.0) and across two nodes
  (§14.4).
- **Date:** 2026-12-06
- **Authors:** Jörg (the need: partners reach no twin data today — „Wäre es
  eine Option, dass wir die relevanten Daten ausleiten analog den
  Gesundheitsdaten? Der Partner muss dann ein Ziel bereitstellen und wir
  legen die Flows … Das Ziel könnte eine eigene OAAP-Plattform sein, die der
  Partner selbst verwaltet“), Claude (design)
- **Depends on:** `oaap.data.twin` 0.16.7 (§2.10 the tree read by level,
  §2.14 remote reader, §2.17–§2.18 clients and `/twin/v1`, §2.24 upsert and
  batches, §2.25 webhooks, §2.26 receivers), RFC-0120 D10 (no values in
  events, `personal` fields left out), RFC-0123 (stock-oriented ordering,
  D1, D14, D21), RFC-0126 (people invited by an app, role `partner`),
  RFC-0136 (coupling), RFC-0090 (lifecycle and erasure, §8 universes),
  RFC-0031 §3.3 / RFC-0033 §6 (a replica never becomes owner), RFC-0068
  (closed tenant), RFC-0085 (the fleet's health data, the pattern)
- **Changes (when accepted):** `oaap.data.twin` (a share: a client scoped to
  a subtree; an incoming share and its replica), `oaap.core.identity` /
  RFC-0136 (a coupling kind `twin-share`), `oaap.core.portal` (pages
  *Freigaben* and *Eingehende Freigaben*), RFC-0123 (D14/D21 restated)

## Summary

A provider keeps its customers' stock in its own twin (RFC-0123 D1). The
customers' contacts hold the role `partner` (RFC-0126), and `partner`
reaches no twin door — read in the code and measured at the portal's tree
page on 2026-12-06 (RFC-0123 §12.5). That is safe, and it means a customer
has no twin of its own stock: no assistant over it, no own apps on it, no
way to join it with what the customer knows itself.

This RFC turns the question around, the way the fleet's health data already
flows: **the holder of the data decides what leaves, and sends it to a
target the receiver owns.** Nobody from outside is let into the provider's
tenant.

- A **share** (*Freigabe*) is laid by the provider's `tenant_admin`: a root
  object (the customer's account), the relations to follow down from it,
  the types and groups that go out, and whether personal fields go along.
- The **target** belongs to the partner: a tenant on the partner's own OAAP
  node, or a tenant the provider hosts for the partner and the partner
  administers. A target without OAAP reads the same share with a key.
- The **flow is a pull with a doorbell**: the partner's node reads the
  share through `/twin/v1` with a key that sees only the share; a webhook
  (which carries no values, RFC-0120 D10) only rings when something
  changed. The key is handed over by a coupling (RFC-0136), never shown.
- On the partner's side the objects land as a **read-only replica** in its
  own twin, with origin `share:<label>`. The partner relates its own
  objects to them, asks its own assistant about them, and builds on them.
- Ordering stays where it is: the cart and the order live in `bestand` at
  the provider. What leaves is the stock, not the ordering.

Almost every piece exists. The one real gap is **a client scoped to a
subtree**: today the twin separates by **type**, so a client that may read
`Knoten` reads every customer's nodes. That gap was RFC-0123's main risk
already; here it becomes one general rule in one function.

## 1. Facts

### 1.1 Read 2026-12-06 (spec and code)

- **Who reaches the twin.** The portal's twin pages and the twin's MCP door
  admit `user`, `keyuser`, `admin`, `tenant_admin`; `/twin/v1` admits keys
  only (`instance:`, `remote:`, `client:`), never a person
  (`oaap.data.twin` §2.16–§2.17, RFC-0123 §12.5). A contact with `partner`
  reaches none of them.
- **Scope is per type.** A client gets one `consumes` binding per type
  (§2.17); every read of `/twin/v1` answers the objects of the caller's
  types (§2.18). Nothing narrows to a subtree, an account or an owner.
- **Webhooks carry no values.** A webhook posts the change feed's entries —
  id, at, kind, object, type, group, origin — never attributes (§2.25,
  RFC-0120 D10). A receiver on the far side cannot build objects from them
  alone; it has to read.
- **Reads carry values.** `GET /twin/v1/objects` and `/export` answer
  attributes and relations; attributes marked `personal` are left out of
  the export (§2.18). `GET /twin/v1/changes?since=` gives every change in
  order with a cursor.
- **Clients work at the node's external name** (§2.17, 0.16.5): a program
  on another node or on the internet reads `/twin/v1` with a client key.
- **Receivers write with a mapping** (§2.26): a signed post becomes a batch
  under a client's rights. They are built for foreign payloads, not for
  replicating another twin.
- **Coupling** (RFC-0136): a ticket `OAAP-COUPLE1.…` carries no secret, the
  receiver redeems a one-time code and only then gets its key. Kinds
  `gate-access` and `platform-key` are built (reference 0.1.459, only
  `oaap-test`); a coupling across nodes is a `platform-key` redeemed by the
  other side, „its form … measured first“ (RFC-0136 §6).
- **The tree by level** (§2.10, reference 0.1.460): one level of a subtree
  in a fixed handful of queries; 1 111 nodes in 0.35 s, 2 000 in 0.58 s on
  `oaap-test`.
- **Universes and wormholes** (RFC-0090 §8): two twins are independent;
  they meet where an object carries the same semantic type and source key.
  Reading from outside uses a reader key.

### 1.2 What follows

1. Delivery with values exists only as a **read**. So the partner's side
   pulls, and a webhook is the doorbell. Pushing values would need a second
   way out of the twin with its own rule for `personal` — two ways, two
   rules.
2. The share needs a **subtree scope** on the reads of `/twin/v1` and on the
   change feed, decided in one function (the same function for every path,
   `export`, `objects`, `graph`, `paths`, `changes`).
3. When an object **leaves** the subtree (a relation ends, a site moves to
   another account), the partner must learn it — the feed needs an entry
   that is not a change of the object itself.
4. The partner's node needs one new thing: an **incoming share** that holds
   the key, reads, and writes the replica. Everything else on that side
   (its twin, its assistant, its apps) exists.

### 1.3 Not read, not measured

- RFC-0085's profiles of what a node discloses to the hub were not re-read
  for this draft; the analogy rests on RFC-0090 §8.
- The cost of deciding membership on **every** read of a large share is not
  measured; the tree's numbers above are for one walk, not for a check per
  object.
- Whether a `platform-key` coupling redeems across two nodes is open in
  RFC-0136 itself.
- The legal frame for personal fields in a share (who is controller, the
  processing contract) is not settled here; §6 only makes it visible.

## 2. Words

| word | meaning |
|---|---|
| **share** (*Freigabe*) | what the provider lays: root, relations, types, groups, personal yes/no, target, state |
| **scope** | the objects a share contains at a moment: the root and everything reached from it along the listed relations, of the listed types |
| **target** | the partner's tenant (own node or hosted), or a program that reads with a key |
| **incoming share** (*eingehende Freigabe*) | on the target: the redeemed share, its key, its cursor, its replica |
| **replica** | the copies of the share's objects in the target's twin, origin `share:<label>`, read-only |

## 3. The share (provider side)

A share is a client of the twin (§2.17) with a **scope**:

```json
{"label": "muster-gmbh",
 "root": "cb79d259-…",
 "relations": ["hasPart", "contains"],
 "types": ["t.prov.Knoten", "t.prov.Person"],
 "groups": ["stock", "status"],
 "personal": false,
 "target": "OAAP node p.example.org, tenant muster"}
```

- **Scope rule:** an object is in the scope at moment `at` when it is the
  root, or the target of a listed relation from an object in the scope,
  valid at `at`, and of a listed type. Merged objects count as their
  canonical id (as the tree does, §2.10). Relations leading **out** of the
  scope (to an object of another account, to an article) are answered only
  if both ends are in the scope — the rule §2.18 already has for types.
- **One function.** `in_share(conn, share, ids, at)` decides for every read
  of `/twin/v1` and for every entry of the change feed and every webhook
  delivery. It reuses the level read of §2.10 (`twin_tree.children`) and may
  keep a membership table the relay updates; which of the two is measured
  in stage 1.
- **Leaving:** when an object drops out of the scope, the feed of that
  share carries `share.left` for it (and for everything below it that left
  with it); when it comes back, `share.entered`. An erasure (RFC-0090 §6)
  is `object.erased`.
- **Groups:** only the listed groups are answered; `personal` attributes
  only if the share says so (§6).
- **Made by** the provider's `tenant_admin` on the page *Freigaben* (later
  by `bestand` per account through a platform door, stage 4). The page shows
  each share: scope size now, last read, objects read, the doorbell's state.
- **Ended** by the provider: the key is revoked, the doorbell stops, the
  target's next read is refused and the target marks its replica ended
  (§7).
- A **closed tenant** (RFC-0068) answers no share read and rings no bell.

## 4. The hand-over

A new coupling kind **`twin-share`** (RFC-0136 §6). The provider's page
issues the ticket for a share; the partner's `tenant_admin` pastes it on
their own platform's page *Eingehende Freigaben*. Redemption creates the
share's key, scoped `oaap.twin` with the share's client, and gives it
straight to the partner node's twin — no person sees it. The ticket shows
before redeeming what the share contains (root title, types, groups,
personal yes/no), so the partner knows what it accepts.

A target without OAAP redeems the same ticket with the documented call
(RFC-0136 stage 0 measured curl, Python and Node-RED) and reads `/twin/v1`
itself.

## 5. The flow (pull with a doorbell)

1. **First load:** the incoming share reads `GET /twin/v1/export` (or
   `objects` page by page) at a moment `at`, then `changes?since=now` for
   the cursor. The replica is written in batches (§2.24) under
   `share:<label>`.
2. **Doorbell:** at redemption the target registers a webhook on the share
   (§2.25) pointing at its own node's external name. A ring makes it read
   `changes?since=<cursor>` and then the changed objects. Without a ring it
   still reads every 15 minutes, so a lost bell costs at most that.
3. **In order, at least once:** the cursor moves only after the replica's
   batch committed; the same change read twice writes nothing (the batch id
   is the change id, §2.24).
4. **Outage:** the target catches up from its cursor; nothing is buffered
   at the provider beyond what the change feed already keeps.

Why not push values: see §1.2 no. 1. Pulling keeps one read rule, one place
for `personal`, revocation by one key, and leaves the provider no queue per
partner.

## 6. Personal fields

A share leaves `personal` attributes out unless it lists them **by name**
with a reason (e.g. „Ansprechpartner des Kunden, Vertrag §…“). The provider's
page and the coupling ticket show them; the partner's page shows them on
every replica object. An erasure at the provider reaches the replica as
`object.erased` and erases there too (RFC-0090 §6), whatever the share's end
rule says.

## 7. The target (partner side)

- **Where:** a tenant on the partner's own node, or a tenant on the
  provider's node that the provider sets up for the partner and hands over
  (the partner becomes its `tenant_admin`). Same mechanism; the hosted
  tenant is the answer for a partner without a server.
- **The replica** lives in the target's twin. The provider's types arrive
  as types of the target under the share's prefix (`s.<label>.Knoten`),
  with their `semantic_iri` and groups, so two shares from two providers do
  not collide and a wormhole (RFC-0090 §8) can still join them by semantic
  type and source key. Each replica object keeps the provider's id as its
  source key.
- **Read-only:** every write route refuses a `share:` object with a
  sentence (as §2.14 refuses remote readers); the partner may relate its own
  objects **to** replica objects, never change them.
- **The partner's people** see the replica through every door of their own
  twin — portal, assistant, apps — with their own roles. Who in the
  partner's company sees what is the partner's business.
- **When the share ends:** the replica stays, marked *Freigabe beendet* with
  the date, and receives nothing more (D6 asks whether instead it is erased).
- **Ordering:** a replica object may carry the link back to `bestand` at the
  provider („hier bestellen“); the order happens there, with the contact's
  login there (RFC-0123 §9.1).

## 8. Security requirements (proposed)

1. `in_share` is the only decision; every `/twin/v1` path, the feed and the
   doorbell call it. Every test carries a **bait**: an object of another
   account under the same types, which no share read may name.
2. The share's key is never shown; it travels by coupling only.
3. Revoking the share refuses the next read (measured).
4. A replica object cannot be written by any door of the target.
5. `personal` attributes leave only by name; an erasure reaches the replica.
6. The provider sees per share what left (count, last read); the target
   sees per incoming share what arrived.
7. Nothing of the provider's tenant (persons, other accounts, articles,
   activities) is reachable from the target beyond the scope.

## 9. Relation to what exists and to RFC-0123

- **Contacts never get a twin role in the provider's tenant.** Their view
  of their stock is their own platform. RFC-0123 D14 (a mark „read only
  through their app“) and D21 (build the mark first) are then recorded as
  met by `partner`, with a test that every twin door refuses `partner`
  (RFC-0123 §12.5).
- **D1 of RFC-0123 stays**: customers remain accounts in the provider's
  tenant, ordering happens there. A share adds a copy outside; it does not
  move the customer.
- **RFC-0125 (AAS)**: the replica is the first place where a partner's twin
  is fed from another twin; an AAS read-out (`…/aas`) of a replica object
  works as for any object.
- **Remote reader (§2.14)**: a reader is the operator's tool per type
  between nodes; a share is the tenant's tool per subtree to a partner. A
  share is a client with a scope, not a new kind of principal.

## 10. Decisions (decided 2026-12-06 as recommended)

Jörg decided all nine as recommended. The column *recommendation* is the
decision.

| | question | recommendation | not chosen |
|---|---|---|---|
| **D1** | Push with values, or pull with a doorbell? | **Pull with a doorbell** (§5): one read rule, revocation by one key, no queue at the provider. | push of whole objects to the target (a second way out, a second rule for `personal`) |
| **D2** | What is the scope? | **Root + listed relations downwards + listed types + listed groups**, at the moment of the read, decided in one function. | per owner or per tag on each object (every write would have to set it right) |
| **D3** | Personal fields? | **Out unless listed by name with a reason**, visible on both sides; erasure always propagates. | all or nothing per share |
| **D4** | Where does the data land at the partner? | **A read-only replica in the partner's twin**, types under the share's prefix, provider id as source key; the partner relates to it. | a separate store beside the twin (the partner's assistant and apps would not see it) |
| **D5** | Hand-over? | **Coupling kind `twin-share`** (RFC-0136); the ticket shows what is shared. | a `platform-key` ticket (the receiving node would not know it is a share) |
| **D6** | When the share ends? | **The replica stays, marked ended**; erasures already done stay done. | erase the replica (the partner loses its history; contract matter) |
| **D7** | Who lays shares? | **The provider's `tenant_admin`** first; `bestand` per account later through a door. | only `bestand` from the start (no share without the app) |
| **D8** | Partners without a server? | **A hosted tenant** on the provider's node, administered by the partner; same mechanism. | partners without own platform read only with a key |
| **D9** | Writing back (the partner changes the provider's stock)? | **Not in this RFC.** Orders stay in `bestand`; a later RFC if a pilot asks. | receivers at the provider fed by the partner's twin |

## 11. Stages

| stage | what | done when |
|---|---|---|
| **0** | Measure with what exists, on `oaap-test`: provider tenant `s0` (stock „Kunde Muster“), a partner tenant; a script on the partner's side with a client key reads `export` + `changes` and writes a replica through its own client. | first load and one change arrive; the finding written down that the client also sees a second customer's nodes (the bait) — the gap of stage 1, measured |
| **1** | Subtree scope (`in_share`) on every `/twin/v1` read and the feed, `share.left`/`share.entered`; the page *Freigaben* | the bait is never named, on every path; leaving and re-entering measured; cost measured on 11 111 nodes |
| **2** | Incoming share on the target: coupling kind `twin-share`, the puller (in the twin's `hooks` service), the replica, read-only, the page *Eingehende Freigaben* | two tenants on `oaap-test`, then two nodes; revocation refuses the next read |
| **3** | Personal fields by name, `object.erased` to the replica, the end of a share | an erasure at the provider is gone at the partner |
| **4** | `bestand` lays a share per account through a platform door; the link back to ordering | a customer's account gets its share without the provider's admin (§14: `^key` built; door built and measured on `oaap-test` and across two nodes, §14.3-§14.4) |

## 12. Progress

### 12.1 Stage 0 measured (2026-12-06, `oaap-test`, reference 0.1.460)

Provider tenant `s0` (stock „Kunde Muster“, 11 111 nodes, type
`t.s0.Knoten`, relation `s0Enthaelt`); partner tenant `inv1`. A bait was
added: „Kunde Köder“ with „Köder-Standort“, same type. A client
`s0-partner0` (reads `t.s0.Knoten`) on the provider's side, a client
`inv1-replika` (`--models`) on the partner's side; the calls went with the
header the gateway sets after checking a key, inside the twin's container
(no key shown).

| step | measured |
|---|---|
| export as `s0-partner0` | 11 113 nodes, 11 111 edges, 0.99 s -- **the bait in it** (both objects) |
| `changes?since=now` | cursor 40232 |
| subtree in the script | 11 111 of 11 113 |
| replica in `inv1` (type `t.inv1.PKnoten`, provider id as key; objects, then relations, batches of 500) | 11 111 objects, 1 111 with relations, **127.8 s** |
| one change at the provider (a room's `s0Art`) | read from the feed and written to the replica 0.6 s after the read (plus the feed's 5 s) |
| the feed after the cursor | also carried the bait's `object.created` / `group.written` -- **the second gap**: a script cannot tell them apart, the replica refused them (no such key) |

So the gap is on two paths, the reads and the feed, as §1.2 expected; the
first load is slow through batches (≈ 87 objects/s) and is stage 2's matter
(a bulk path for the replica). The leaf was set back.

### 12.2 Stage 1 built (2026-12-06, reference 0.1.461, `oaap-test` only)

- `twin_share.py`: `of`, `walk` (level by level with `twin_tree.children`),
  `current` (the scope kept in `share_members`, walked again only after an
  event of the share's types, a merge or unmerge; differences become
  `share.left`/`share.entered` in `share_feed`), `in_share`.
- `twin_read.Snapshot(..., share)` filters the objects and, for a share,
  limits groups and leaves personal attributes out -- every read of
  `/twin/v1` builds one; `twin_read.changes(..., share)` filters the feed
  and merges the share's own entries; `hooks.py` passes the share (and no
  bus events); the time series check before asking.
- `appctl`: `add-client --share-root --share-relations [--share-groups]`,
  the portal's job the same; a share reads only. Tables `share_state`,
  `share_members`, `share_feed` in every twin schema.
- Portal: *Integration* → „Freigaben für Partner“, `GET
  /internal/twin/shares`.
- Test `test_twin_share.py`, a bait on every path; mutations in §12.3.
- 0.1.462: `twin_share.py` was missing from the twin's Dockerfile (every
  file is named there) -- `twin` and `hooks` restarted on `oaap-test` for
  about ten minutes; the test now checks that every module of the service is
  in the Dockerfile.
- 0.1.463: a read with `at` in the past took only the current version of a
  relation (measured: yesterday 10 000 instead of 11 111 nodes after a
  relation was ended and written again); it now builds the scope from the
  relations as recorded then (`walk_past`, the reads' own snapshot). The
  portal's tree page (`twin_tree`, §2.10) has the same limit for a past
  `at` -- a finding for RFC-0123, not changed here.

### 12.3 Stage 1 measured (2026-12-06, `oaap-test`, reference 0.1.463)

Share `client:s0-muster` (root „Kunde Muster“, along `s0Enthaelt`, reads
`t.s0.Knoten`), the bait of §12.1 beside it; calls with the gateway's header
inside the container.

| step | measured |
|---|---|
| first `changes?since=now` (walks and keeps the scope) | 0.61 s |
| export | 11 111 nodes, 11 110 edges, 1.02 s, **bait absent**; without a share 11 113 with the bait |
| `objects/<bait>`, `objects/<bait>/graph`, `paths root→bait`, `series?object=<bait>` | 404 each, 0.05-0.16 s |
| a change at the bait | the share's feed: 0 entries |
| one relation root→site ended today | 1 112 entries: the `group.written` of the root, then 1 111 × `share.left` (the site and everything below), unique `seq`; the same cursor again: the same 1 111; the site `404`; export 10 000 |
| the relation written again from today | 1 111 × `share.entered`; export 11 111 |
| export `at` yesterday (0.1.463) | 11 111 with and without the share |
| a walk of 11 111 nodes | 0.38 s; a read on the kept scope 0.05 s |
| portal *Integration* of `s0` | the section with `client:s0-muster`, 11 111 objects, the form (rendered in the portal container with the place set to `s0`) |

Tests: `test_twin_share` and the twin's neighbours green;
mutations red (16 of 16, among them: the snapshot's filter, the feed's
filter, the share's entries, groups, personal attributes, the webhook, the
series, never/always walking again, types, relations, a merged root, the
end, the past).

### 12.4 Stage 2 built (2026-12-06, reference 0.1.464-0.1.467, `oaap-test` only)

- **Hand-over:** coupling kind `twin-share` (`coupling.share_ticket`,
  identity `coupling_create_key(kind=…)`): a platform-key ticket for the
  share's client, role `user`, scoped `oaap.twin` -- refused for anything
  else; it carries what is shared and `twin`, no browser link, and identity
  refuses to redeem it by link (§4, §8.2). The redemption answers `twin` and
  `share` beside the key. The issuer's rule is the key door's: who issues
  holds `user` (a server_admin without `user` cannot; found while preparing
  the measurement, left as it is).
- **Provider:** `GET /twin/v1/model` -- the types read, the group types met
  on them (attribute definitions), the relation types between them; a share
  answers its groups only, no personal attribute it does not name.
- **Partner:** `twin_share_in.py` in the `hooks` service; tables `share_in`,
  `share_in_left`; `GET/POST /internal/twin/incoming`, `…/{id}/again`; the
  doorbell `POST /twin/v1/inbound/share/<tenant>/<id>` (the gateway's
  inbound block, signature only). First load = cursor, model, export;
  then the feed; more than 200 changed objects read the export again.
- **Deviation from §7:** the replica's types are `t.<tenant>.<Label><Type>`,
  not `s.<label>.<Type>` -- a tenant's types live in its namespace
  (`twin_sync.create_types`). Group and relation types are node-wide and
  attach to one type, one pair, while a provider's group often sits on
  several types and a relation joins several pairs: the replica's are per
  type (`<ns>.<type>.<group>`) and per pair (`<ns><Source><Relation><Target>`),
  derived from the model **and the data**. Attribute keys are reused when
  their meaning is the same.
- **Leaving** (§3): a replica object that left stays as it was, marked in
  `share_in_left`; the relation to it ends with its parent's next write, so
  the replica's tree drops it as the provider's did. What becomes of it when
  a share ends is stage 3.
- **Read-only** (§8.4): `twin_write.replica_refusal` in every group and period
  write, the status change and the merge -- one rule for every door.
- **Portal:** *Integration*: „Kopplung erzeugen“ per share (ticket page
  without link), section „Eingehende Freigaben“ (paste, redeem, list, „erneut
  lesen“); *Kopplungen*: „Freigabe für einen Partner“.
- **Found while measuring, built the same day:** 0.1.465 -- the first load
  added the relations to the replica's group types in a second pass, an
  UPDATE of the registry, which the tenant's role may not make (INSERT
  only, by design): now each group type is registered whole; a group the
  provider widens later is a sentence. The test now writes the replica as
  the partner's role with its real grants, not as a superuser. 0.1.466 --
  the first load into an empty replica in a few statements (§12.5: 4 min
  before). 0.1.467 -- reading the export again sends only what differs
  through the door (§12.5: 245 s before).
- **Not yet:** periodic attributes are not copied; the load runs inside the
  hooks loop (now seconds); two nodes -- the fleet stays on 0.1.434 until
  Jörg's word.
- Tests: `test_twin_share_in.py` (provider and partner in one PostgreSQL, the
  provider's real door, a bait), `test_coupling_keys.py` (the kind, the
  portal's two routes); mutations red 12 of 12, and for 0.1.465-0.1.467
  the bulk load compared row for row with the door's, the second reading
  without change (no row, no door) and with one change (one row, one event)
  -- counter-checks red.

### 12.5 Stage 2 measured (2026-12-06, `oaap-test`, reference 0.1.464-0.1.467)

Provider `s0` (share `client:s0-mess`: root „Kunde Muster“, along
`s0Enthaelt`, reads `t.s0.Knoten`, the bait beside it), partner `inv1`; the
ticket made by the portal's route as a tenant admin of `s0` (a measurement
person without password), redeemed by the portal's route as `ev23-ta` of
`inv1`; changes at the provider with the gateway's header inside the
container. Two tenants on one node -- two nodes need an update of a second
node, the fleet stays on 0.1.434 until Jörg's word.

| step | measured |
|---|---|
| ticket | kind `twin-share`, `twin` = the provider's `/twin/v1`, what is shared, no browser link, 829 characters |
| redeem at the partner | 0.21 s; the same ticket again: „abgelaufen oder schon eingelöst“ |
| first load, 0.1.464 | **failed**: an UPDATE of the registry refused (§12.4, fixed in 0.1.465) -- and the error hid behind the lock's release (fixed too) |
| first load, 0.1.465 (object by object) | 11 111 objects, 11 110 relations, bait 0, about 4 min (objects 130 s, relations 121 s) |
| first load, 0.1.466 (bulk), a second share | redeemed 15:24:07.5, live 15:24:11.7: **≤ 4.2 s** including the wait for the loop; 11 111 objects, 11 110 relations, bait 0, doorbell registered |
| a value changed at the provider | in the replica after 9.5 s (doorbell) |
| a change at the bait | no ring, the cursor stays, bait 0 |
| a person of the partner writes into the replica | `403` (the group belongs to `share:muster`) |
| relation root→site ended | 8.8-10.4 s: 1 111 marked left, objects 10 000, the relation ended in the replica |
| the relation written again | 0.1.466: 245 s (1 111 entered > 200 → export read again, all through the door); **0.1.467: 12.9 s** |
| `remove-client s0-mess` at the provider („3 key(s) revoked“), then „erneut lesen“ | both shares `refused` after 2.0 s: „Der Anbieter lehnt das Lesen ab (HTTP 401) …“; the replica stays (what becomes of it is stage 3) |
| the partner's page *Integration* | both incoming shares, state „vom Anbieter abgelehnt“, the sentence, „erneut lesen“, no key on the page |

Found beside it, not fixed: `twin_sync`'s additive change of a type (a client
widening its own group type or adding a status through `POST
/twin/v1/types`) makes the same UPDATE and is refused the same way for every
client since RFC-0120 stage 3 -- its tests run as a superuser. Either a
narrow grant (an UPDATE only of the tenant's own rows) or a function owned by
a privileged role; that is a decision, left to Jörg.

### 12.6 Stage 2 measured across two nodes (2026-12-06, reference 0.1.467)

Provider `s0` on `oaap-test` (a new share `client:s0-zwei`, same root, same
relation, same bait), partner the tenant `test` on `oaap-demo` (updated
0.1.434 → 0.1.467 on Jörg's word; its twin schema made for the measurement
and dropped afterwards). The ticket left the provider's portal on stdout
straight into a pipe to the partner's portal (no screen, no file); each
measurement script ran in the twin container of its own node, the provider's
printing the moment of the change, the partner's waiting from it. Clocks
both synchronised, offset measured 0.00-0.02 s. Both ways over the nodes'
public names, through the gateways: the partner's puller to
`https://s0.oaap-test.oaap-demo.duckdns.org/twin/v1`, the provider's doorbell
to `https://test.oaap-demo.duckdns.org/twin/v1/inbound/share/…`.

| step | measured |
|---|---|
| redeem at the partner (other node) | 0.20 s; the same ticket again: „abgelaufen oder schon eingelöst“ |
| first load | **5.9 s** from the redeem to `live`: 11 111 objects, 11 110 relations, bait 0, doorbell registered |
| a value changed at the provider | in the replica after 8.1 s (the doorbell rang across the nodes) |
| a change at the bait | 20 s later: no ring |
| a person of the partner writes into the replica | `403` (the group belongs to `share:zwei`) |
| relation root→site ended | 8.3 s: 1 111 marked left, objects 10 000 |
| the relation written again | 10.8 s: left 0, objects 11 111 |
| `remove-client s0-zwei` („2 key(s) revoked“), then „erneut lesen“ | `refused` after 3.2 s with the 401 sentence; the replica stays |

Found while cleaning up: `oaap data store drop` of a twin schema stopped
after `DROP SCHEMA` -- the role holds grants in `oaap_model`, `DROP ROLE`
refused, the role and its credential stayed behind. Fixed in 0.1.468
(`DROP OWNED BY` first; test with the order and the credential, red
without the fix); the leftover on `oaap-demo` removed by hand.

### 12.7 Stage 3 built, without `object.erased` (2026-12-06, reference 0.1.469-0.1.470, `oaap-test` only)

- **Personal fields by name with a reason** (§6, D3): the share's record holds
  `personal: {key: reason}` (`add-client --share-personal 'key=reason; …'`,
  the portal's field one line per attribute); a reason has 8 to 200
  characters, a malformed key or a missing reason is refused. `GET
  /twin/v1/model` answers `personal: {key: reason}` for the personal
  attributes the share sends; the overview of shares and the coupling ticket
  carry them (identity keeps the map), the ticket page shows them.
- **Found while building:** every export left every personal attribute
  out, the named ones too -- the partner's first load (from the export)
  would never have received them, while `objects/{id}` did. An export of a
  share now leaves out only those it does not name; an export without a
  share still leaves all out (RFC-0120 D10).
- **The partner** keeps the reasons in `share_in.personal` (written at
  every load) and shows them with the incoming share and on every replica
  object: the object reads answer `replica: {share, address, personal,
  ended_at}` for an object owned by `share:<label>`, the portal's object page
  shows it.
- **The end** (§7, D6): the first refusal stamps `share_in.ended_at`, a second
  keeps the date; the replica stays with its values and receives nothing
  more, page and objects say *Freigabe beendet am …*; a later successful read
  takes the mark away. 0.1.470: a share refused before 0.1.469 is never read
  again, so the schema's care dates it once from its last read (found on
  `oaap-test`: `muster`, `muster2` in `inv1`).
- **Not built: `object.erased`.** An erasure at the provider that reaches
  the replica needs an erasure in the twin, and there is none: RFC-0090 §6
  is a draft, its D6 (who erases, with what confirmation, the content-free
  trace) is open. Stage 3's *done when* („an erasure at the provider is gone
  at the partner“) is therefore not met. Also open: an erasure after the
  share ended cannot reach the partner by reading -- the key is gone; §6's
  „whatever the share's end rule says“ needs a way that does not depend on
  the key (a signed note to the partner's bell, for instance).
- Tests: `test_twin_share` (model, export and object with and without the
  named attribute, the old list form, the bait's value never, appctl's
  checks, the overview), `test_twin_share_in` (the replica with the named
  attribute, `share_in.personal`, `replica` on the object read, the end once,
  kept values, cleared on a successful read, the later dating),
  `test_coupling_keys` (ticket through identity, the portal's field, the
  pages); mutations red 8 of 8.

### 12.8 Stage 3 measured (2026-12-06, `oaap-test`, reference 0.1.469-0.1.470)

Provider `s0` got a personal attribute: group `s0.kontakt` on `t.s0.Knoten`
with `s0Ansprechpartner` (`personal: true`), written on „Kunde Muster“ and on
the bait „Kunde Köder“ („Herr Köder“). A new share `client:s0-pers` (same
root and relation) names it: `--share-personal "s0Ansprechpartner=Ansprechpartner
des Kunden, Vertrag §3"`. Partner `inv1`, incoming share `pers`, ticket by
the portal's two routes inside the portal container (never shown).

| step | measured |
|---|---|
| the ticket | names `s0Ansprechpartner` with its reason |
| redeem | 0.26 s; the same ticket again refused |
| first load | 5.4 s: 11 111 objects, `share_in.personal` with the reason; in the replica `s0Ansprechpartner` on „Kunde Muster“ only; bait objects 0, values with „Köder“ 0; no other replica of `inv1` carries the attribute |
| object read and pages | `replica` with share, address, the reason, `ended_at` null; the object page and *Integration* show copy, attribute and reason, no key |
| `remove-client s0-pers` („2 key(s) revoked“), no „erneut lesen“ | the partner noticed at its regular read after **878 s** (the 15 minutes; the doorbell stops with the client): `refused`, `ended_at` 17:08:42 UTC; the replica keeps 11 111 objects and the attribute; object read and both pages say *Freigabe beendet am 2026-12-06* |
| 0.1.470 on the node | `muster`, `muster2` (refused at 15:37) dated from their last read |

Left on `oaap-test`: the group `s0.kontakt` in the registry (no removal of a
registered type) with its two values, the ended incoming share `pers` with
its replica beside `muster`/`muster2`.

### 12.9 `object.erased` built (2026-12-06, reference 0.1.471, `oaap-test` only)

Jörg accepted RFC-0090 D6 as recommended („Ja, wie empfohlen“); the erasure
it describes is `oaap.data.twin` 0.20 §2.31 (RFC-0090 §11).

- **At the provider** an erasure (preview, title typed, reason; with or
  without the hull) writes `object.erased` with the type, and `object.erased`
  into the feed of every share whose scope held the object, at the event's
  position -- the scope no longer holds it afterwards, the feed says so all
  the same. A share hears of an erasure only from its own feed; the bait's
  erasure reaches no share.
- **At the partner** `object.erased` erases the copy **whole**, whatever the
  provider kept (a hull at the provider has no groups left; its title would
  come back only with a later full load). It runs first, before the rest of
  the same read, so a reload in the same pass cannot keep what was erased.
  The partner's twin writes its own trace (`share:<label>`, *beim Anbieter
  gelöscht (Freigabe <label>)*) and its own `object.erased`, so whoever reads
  the partner's replica further hears of it too.
- **After the end** a copy cannot hear of an erasure (the key is gone, the
  bell stopped). What is built: once `ended_at` is set the partner's
  `tenant_admin` may erase a copy by hand; while the share is live that is
  refused -- the provider erases, the copy follows. Still open: a way to
  reach an ended share's partner without its key (a signed note to its
  bell); the provider's page cannot yet say which ended shares held an
  erased object.
- Tests: `test_twin_share_in` (erasure at the provider with the hull kept
  and whole -- the copy and the named personal attribute gone at the
  partner, its own trace and event, the bait reaches no share, the feed
  carries `object.erased`), `test_twin_erase` (the erasure itself);
  mutations red 11 of 11.

### 12.10 `object.erased` measured (2026-12-06, `oaap-test`, reference 0.1.471-0.1.472)

A new share `client:s0-loesch` (root „Kunde Muster“, `s0Enthaelt`, the
personal attribute named), redeemed by `inv1` as `loesch` through the
portal's two routes (ticket never shown). Two leaves of the subtree chosen,
„Raum 4210“ given a personal value („Herr Löschprobe …“) before the
coupling. Erased as the provider's `tenant_admin` through the twin's route.

| step | measured |
|---|---|
| ticket, redeem, first load | 0.22 s; 7.4 s for 11 111 objects; „Raum 4210“ with the personal value in the copy |
| preview | counts only (e.g. 6 values with history, 7 events, 7 snapshots), allowed; a wrong title `409` |
| „Raum 9570“, hull kept | erased in 0.07 s (6 rows); at the provider the hull stays with no group and no event but `object.erased`; **gone at the partner after 8.4 s** (the doorbell) |
| „Raum 4210“, whole | erased in 0.09 s (25 rows); **gone at the partner after 9.5 s**; „Herr Löschprobe“ in no attribute row at the provider or the partner; the title nowhere at the provider |
| traces | provider: two rows, `s0-mess-ta`, type, counts, reason; partner: two rows by `share:loesch`, *beim Anbieter gelöscht (Freigabe loesch)* -- no title, key or value in any |
| retained topics | provider's `erasure_clear` emptied at once; the partner's after its relay had published the backlog of the first load (about 16 000 events, some three minutes) |
| the ended share `pers` | still held „Raum 4210“ -- the gap after the end; the partner's `tenant_admin` was allowed to erase it by hand and did; a copy of the live `loesch` by hand was refused with the sentence |

**Found and fixed (0.1.472).** The preview said „in 5 shares, their partners
erase the copy too“ -- four of them had ended long ago (clients removed, the
shares of earlier measurements), and their partners hear nothing. Preview,
result, page and command now name live shares (client present) and ended
ones apart, and say for the ended ones that the copy stays. Measured again:
„In 2 laufenden Freigabe(n) … 3 beendete Freigabe(n) … deren Partner
erfahren von der Löschung nichts“.

**Seen, not changed:** at the update the relay started with the new code a
few seconds before the schemas were migrated and logged `column e.type_key
does not exist` once per tenant; it retried and has run clean since. The
retained messages were emptied by the relay with the broker's confirmation;
no subscriber of our own looked at the broker afterwards.

Left on `oaap-test`: the live share `client:s0-loesch` → `inv1`/`loesch`
(for scenario R31), the erasures of „Raum 4210“ (whole) and „Raum 9570“
(hull) in `s0`, their traces on both sides; the measuring person and the
scripts removed.

## 13. After the end: the erasure note (D10-D13 decided 2026-12-06 as recommended)

**The gap.** §6 says an erasure reaches the replica „whatever the share's end
rule says“; D6 keeps the replica after the end. But after the end the share's
key is revoked, and the partner's bell accepts a ring only while the share
is live (`ring`: `state = 'live'`). Measured in §12.10: the ended share `pers`
still held „Raum 4210“ after the provider had erased it.

**What exists already** (read in the code 2026-12-06):

- **Both sides still share a secret after the end.** At redemption the
  partner registered the doorbell as a webhook of the share's client; the
  provider's `webhooks` row holds the partner's bell URL and the secret, the
  partner's `share_in` holds `bell_url` and `bell_secret`. Removing the
  client stops delivery (`hooks` reads the client's rights at every
  delivery) but leaves the row: nothing sets `removed_at`.
- **The provider knows which shares held the object.** An erasure writes
  `object.erased` into the feed of every share whose scope held it, live or
  ended (0.1.471; §12.10 counted three ended ones).
- **The bell's signature:** `X-OAAP-Signature: t=<unix>,v1=hex(HMAC-SHA256(secret,
  '<t>.<body>'))`, a stale `t` refused; the address checks of `hooks`
  (internet only, the checked address, no redirect, a closed tenant posts
  nothing).

**Proposal.**

1. **The provider sends a note.** After an erasure the `hooks` service posts,
   for every *ended* share in the erasure's list whose webhook row has a URL
   and a secret, a note to that URL: same signature, same address checks,
   same backoff. Body: `{"kind": "share.erased", "share": "<client label>",
   "ids": ["<provider object id>", …], "at": "<time>"}` -- ids only: no type,
   title, key, value or reason. An erasure of a family sends one note with
   all ids.
2. **The partner erases.** Its bell route accepts, for an incoming share with
   `ended_at` set, this one kind and nothing else; checks the signature with
   `bell_secret` and the freshness; finds each id by source key among the
   objects owned by `share:<label>` -- never another share's copy, never the
   partner's own objects -- and erases it whole with the function
   `object.erased` already uses (trace by `share:<label>`, reason *beim
   Anbieter nach Ende der Freigabe gelöscht*, its own `object.erased`).
   Answer `200 {erased, unknown}`; an id it does not hold (already erased by
   hand) counts as done, a repeat erases nothing. For a live share the note
   is refused: the feed carries the erasure.
3. **The provider sees whether it arrived.** Per note: share, number of ids,
   sent, answer, failures. Preview, result and the page *Löschungen im
   Zwilling* say per ended share „Kopie beim Partner gelöscht“ or „nicht
   erreicht (seit …)“ instead of today's „erfahren von der Löschung nichts“.
   The outbox drops the ids once delivered or given up.
4. **Ending a share keeps the path on purpose.** `remove-client` of a share
   marks its webhook `ended_at` (no changes delivered, notes still sent)
   instead of leaving the row by accident. The path closes by an explicit
   act (D11) or when the partner answers that the incoming share is gone
   (`410`, after the partner removed it with its replica).

**Why this is safe enough.**

- **Who can send a note:** only who holds the bell secret -- the provider's
  twin and the partner's twin. No person saw it: the partner's twin got it
  from the registration, the coupling showed it to nobody.
- **What a forged note can do:** erase copies in that one replica -- data the
  partner could not refresh after the end anyway. It cannot write, cannot
  reach another share or the partner's own objects.
- **What it reveals:** provider ids the partner already holds as source keys;
  no value.
- **Replay:** a stale `t` is refused; a fresh repeat erases nothing.

**Limits.**

- A partner whose node is gone or whose bell moved is not reached; the
  provider sees „nicht erreicht“, there is no second channel. The partner's
  `tenant_admin` can still erase by hand (0.1.471).
- A target without OAAP (§4) gets the note only if it registered a webhook;
  what it does with it is its own business.
- Shares ended before this version are reachable: the rows on both sides
  exist (`pers`, `muster`, `muster2` on `oaap-test`).

**Decisions** (Jörg decided all four as recommended on 2026-12-06, „Ja“):

| | question | recommendation | not chosen |
|---|---|---|---|
| **D10** | Which path after the end? | **A signed note to the partner's bell** with the secret both sides already hold (above). | keep a read-only key alive after the end (it could still read the subtree; revocation no longer one act); a note between the platforms with a platform key (RFC-0136 stage 2; not every partner has one, more machinery) |
| **D11** | How long does the provider keep the path? | **Until the partner answers `410`** (its incoming share removed with the replica) **or the provider's `tenant_admin` closes it explicitly**, with the warning that later erasures will not reach the copy. | a fixed period (e.g. 90 days): the duty to pass an erasure on does not expire |
| **D12** | May the partner switch notes off? | **No.** §6 and D3 promise that an erasure propagates; it is the provider's duty to tell the recipients (GDPR Art. 17(2), 19). | an opt-in at the partner |
| **D13** | What does a note carry? | **Ids only.** | id with type or title (more than the partner needs to find its copy) |

**Stage.** Part of stage 3. *Done when* an erasure at the provider after the
end of a share is gone at the partner -- measured with `pers` on `oaap-test`,
then across two nodes (`oaap-test` → `oaap-demo`, which needs an update on
Jörg's word) -- and a note with the wrong secret, a stale `t`, for a live
share or naming an id of another share erases nothing (the bait).

### 13.1 Built (2026-12-06, reference 0.1.473, `oaap-test` only)

`oaap.data.twin` 0.21 §2.31a.

- **Provider:** every erasure writes one row per webhook of every share that
  held the object and whose path is open into `erasure_notes`. The `hooks`
  service sends nothing for a live share and marks the row `feed` once the
  bell's cursor has passed the event; for an ended share it posts
  `share.erased` with the ids (up to 200 per POST) to the bell, signed with
  the webhook's secret. `sent` keeps the partner's counts, `410` closes the
  path (`gone`), ten failures give up; every final state drops the id. A
  removed client's webhook is stopped with `ended_at`; URL and secret stay.
- **Partner:** the bell route answers through `tsin.bell`: a plain ring as
  before; `share.erased` only for an ended incoming share (else `409`), with
  `bell_secret` and a fresh `t` (else `401`), ids looked up among
  `share:<label>` only, erased whole with *beim Anbieter nach Ende der
  Freigabe gelöscht*; a missing incoming share `410`.
- **Seen:** preview and result name `shares_noted` apart from ended shares
  whose path is closed; the trace route answers `notes` and `paths`; the
  portal's *Löschungen* lists the notes to ended shares and the paths, with
  *Weg schließen* (the share's name typed); `oaap data twin erasures
  --close-path <hook>`.
- **Not built:** removing an incoming share at the partner (so a `410` comes
  only from a share whose row is gone, e.g. a dropped twin); the race of a
  live share revoked between the bell and the partner's read.
- Tests: `test_twin_share_in` (§13 section: the outbox per share webhook,
  none for the bait; nothing sent for a live share, `feed` once the bell
  passed; a removed client's webhook stopped with `ended_at`, URL and secret
  kept; the preview's `shares_noted`; forged notes -- wrong secret, stale
  time, a live share, malformed ids, the partner's own object -- erase
  nothing; the real note through `hooks` and the bell route erases the
  ended copies with their trace and leaves the live share's copy of the same
  id; repeat; notes and paths on the trace route; closing a path; `410`),
  `test_coupling_keys` (preview and *Löschungen* pages); mutations red 15 of
  15.

### 13.2 Measured (2026-12-06, `oaap-test`, reference 0.1.473-0.1.474)

`s0` (provider) has three ended shares into `inv1` -- copies `muster`,
`muster2` (both client `s0-mess`) and `pers` (`s0-pers`) -- and the live
`loesch`; a fourth ended share `s0-zwei` leads to oaap-demo (0.1.467, whose
bell does not know the note yet). Its path was closed first with `oaap data
twin erasures --tenant s0 --close-path 3`. Rooms held by all four copies at
`inv1` were erased by the operator's command.

| step | measured |
|---|---|
| preview | live `s0-loesch`, `s0-muster`; ended with a note `s0-mess`, `s0-pers`; ended, path closed `s0-zwei` |
| „Raum 0001“ erased | 1.4 s for the command (with `docker exec`); the notes sent after 2.1 s; **gone at the partner** in `muster` and `muster2` after **3.0 s**, in `pers` after **3.4 s**, in the live `loesch` after **8.2 s** (the feed) |
| „Raum 0000“ (before, without timing) | the same: all four copies gone, partner answers `{erased: 1, unknown: 0}` per note |
| traces at `inv1` | `share:muster`, `share:muster2`, `share:pers` *beim Anbieter nach Ende der Freigabe gelöscht (Freigabe …)*, `share:loesch` *beim Anbieter gelöscht (Freigabe loesch)* |
| outbox at `s0` | three rows `sent` with counts, one `feed`; no id kept |
| forged notes on the bell route (inside the twin; from inside the LAN the external name ends at the router) | wrong signature, the right secret with a time 1000 s old, no signature: `401`; the right signature for the live `loesch`: `409`; an unknown incoming share: `410`; „Raum 0002“ stayed in all four copies |

**Found and fixed (0.1.474):** the webhooks stopped for a removed client
before 0.1.473 had no `ended_at` (the service stamps it only when it sees
the client gone, and it never looks at a stopped webhook again), so the
page's column *beendet* stayed empty for them; the schema's care dates them
from `stopped_at`. Measured: all four dated after the update.

Left on `oaap-test`: the erasures of „Raum 0000“ and „Raum 0001“ (provider
and all four copies), their traces and notes; the path to `s0-zwei` closed;
scenario R32 uses the open paths.

### 13.3 Measured across two nodes (2026-12-06, reference 0.1.474 on both)

On Jörg's word ("Ja") `oaap-demo` went from 0.1.467 to 0.1.474 (11/11 core
services, disk 45 %); the rest of the fleet stays on 0.1.434. Provider `s0`
on `oaap-test` with a new share client `s0-zwei2` (same root, relation and
bait as `s0-zwei`), partner the tenant `test` on `oaap-demo`, its twin made
for the measurement and dropped afterwards. The ticket went portal route to
portal route through a pipe; bell and reads through both nodes' public
names and gateways.

| step | measured |
|---|---|
| redeem, first load | 0.21 s; the same ticket again refused; 11 110 objects live after 5.3 s |
| end (`remove-client s0-zwei2`, 2 keys revoked) | provider stamps `ended_at` on webhook 6 at once; the partner's next read (forced) refused, `ended_at` set after 3.0 s |
| „Raum 9999“ erased (`--whole`) | "6 share(s) told (3 ended, by a note to the bell)"; **gone in the copy on `oaap-demo` after 4.2 s**; trace there `share:zwei2` *beim Anbieter nach Ende der Freigabe gelöscht (Freigabe zwei2)*; the copy keeps 11 109 |
| outbox at `s0` | `s0-zwei2`, `s0-mess`, `s0-pers` `sent` with counts, the live `s0-loesch` `feed`; no id kept |
| forged notes through `oaap-demo`'s gateway, from `oaap-test` | wrong signature, no signature: `401` |

Cleaned up: the path to `s0-zwei2` closed (`--close-path 6`), the twin of
`test` on `oaap-demo` dropped with its role, measurement persons and
scripts removed on both nodes.

### 13.4 Removing an incoming share (2026-12-06, reference 0.1.475-0.1.476, `oaap-test` only)

D11 names the partner's removal as the one way, besides the provider's own
act, that closes a path -- until now the partner could not remove anything.
Built as D11 describes it, no new decision: removing takes the replica with
it, because a copy whose share row is gone would hold the provider's data
with no path left for an erasure.

`oaap.data.twin` 0.22 §2.31b.

- **Partner:** the `tenant_admin` types the share's name (portal
  *Integration → Eingehende Freigaben → entfernen*, `POST
  /internal/twin/incoming/{id}/remove`); refused while the share is being
  read. Every copy of `share:<label>` goes whole (`twin_erase.erase_all`:
  the same rows `erase` takes -- both now run through one function -- each
  object its own `object.erased`, **one** row in the trace with the
  number), then the row with key and bell secret; the replica's types stay
  registered. After the commit a live share's bell is unregistered at the
  provider (`DELETE /twin/v1/webhooks/{id}` with its key, a failure only
  said).
- **Provider:** the bell of a removed share answers `410` to a ring too; the
  `hooks` service stops that webhook at once, dates its end, closes its
  path and marks waiting notes `gone`.
- **Limit:** the partner cannot revoke the provider's key; a live share's
  key stays valid until the provider ends it. The provider's page shows
  the webhook as stopped with *der Partner hat die Freigabe entfernt
  (410)*, not the share itself.
- Tests: `test_twin_share_in` (§13.4: a wrong name, no `tenant_admin`, a
  read in progress remove nothing; the ended share's copies all gone, the
  other shares' copies and the partner's own object stay; one trace row
  by the person with the number, one `object.erased` per object; `410` to
  note and ring; the provider's webhook stops on the `410`, path closed,
  notes `gone`; a live share's bell unregistered; the name redeemable
  again; an empty share without a trace row); `test_twin_erase` unchanged
  and green on the shared function.

### 13.5 Measured (2026-12-06, `oaap-test`, reference 0.1.475-0.1.476)

`s0` (provider) with two new share clients `s0-weg`, `s0-weg2` (same root,
relation and bait as before), partner `inv1` on the same node, redeemed
through the portal's routes; both copies live with the bell on after 3.2 s
and 6.1 s (11 109 objects each). The shares of scenarios R31-R33 left alone.

| step | measured |
|---|---|
| remove `weg` through the portal on 0.1.475 | **aborted after 31.9 s** (the twin's gunicorn worker killed at 30 s); its database session kept deleting and was still at `DELETE FROM groups` after 10 minutes. Cause: the foreign keys from `attributes`, `relations`, `activities` to `groups` had no index on the referencing side, so every deleted group scanned those tables. The transaction rolled back: the copy stayed whole -- but the bell was already unregistered at the provider (0.1.475 did that first) |
| **found and fixed (0.1.476)** | an index for every foreign key's referencing side and for `target_id`; the test now refuses any foreign key without one (red without the index); the bell is unregistered only after the commit |
| the same removal, timed and rolled back | 5.7 s in all; the slowest statements `DELETE FROM objects` 0.93 s, `DELETE FROM groups` 0.77 s; finding the families 1.2 s |
| wrong name; a person without `tenant_admin` | „Zur Bestätigung den Namen der Freigabe genau eintippen.“; the portal refuses the role -- nothing removed |
| remove `weg` (live) through the portal on 0.1.476 | **4.97 s**: „11109 Objekte der Kopie gelöscht. Die Klingel beim Anbieter ist abgemeldet.“ (its webhook had gone with the aborted try, the second `DELETE` found it gone); one trace row by `ev23-ta`, 11 109 objects, 102 196 rows, *eingehende Freigabe entfernt (Freigabe weg)*; the other copies (`loesch`, `muster`, `muster2`, `pers`, `weg2`) and inv1's own 11 121 objects unchanged |
| remove `weg2` as if the provider were unreachable (no `DELETE`) | 4.80 s, the provider's webhook still running |
| „Raum 9998“ erased at `s0` | the ring to `weg2` answered `410`: **the provider's webhook stopped after 5.3 s**, `ended_at` set, path closed *der Partner hat die Freigabe entfernt (410)*, no failure counted |

Cleaned up: clients `s0-weg`, `s0-weg2` removed (keys revoked), the
measurement person and scripts removed; „Raum 9998“ stays erased at `s0`
and in the remaining copies, like the earlier rooms. Scenario R33 lets
Jörg remove `muster2` in the portal.

### 13.6 RFC-0123 D21 recorded as met (2026-12-06, reference 0.1.478, `oaap-test`)

§9 records D21 as met by `partner`, „with a test that every twin door
refuses `partner`“. Writing that test found the gap RFC-0123 §12.5 had
named: the twin's person routes trusted the portal's gate for reads.
Built:

- **A second fence in the twin** (`oaap.data.twin` 0.23 §2.12): every
  `/internal/twin/*` route that carries a person refuses a person holding
  none of `user`, `keyuser`, `admin`, `tenant_admin`, `server_admin` with
  `403`, before any database read, reads and writes alike.
- **The test** (`test_twin_partner_doors.py`, no database): the portal's
  four role gates refuse `partner`; each of the twin's 25 person routes
  answers `partner` and a person without a role `403` without asking the
  database, and lets `user` past the fence; the MCP door has no `partner`
  among its readers; `/twin/v1` answers no request without a key, even
  with a person's headers. The 13 twin tests stay green.

Measured on `oaap-test` after the update to 0.1.478, from inside the
portal's container with the platform key (the key never shown), tenant
`s0`:

| route | `partner` | no role | `user` | `tenant_admin` |
|---|---|---|---|---|
| `GET /internal/twin/types` | 403 | 403 | 200 | 200 |
| `GET /internal/twin/objects` | 403 | 403 | 400 (no `type`) | 400 (no `type`) |
| `GET /internal/twin/shares` | 403 | 403 | 403 (the admin's page) | 200 |
| `GET /internal/twin/incoming` | 403 | 403 | 403 (the admin's page) | 200 |
| `POST /internal/twin/merge` | 403 | 403 | 403 (`tenant_admin` action) | 400 (no ids) |

Every fence answer took 1-18 ms. **Stage 4** (`bestand` lays a share per
account through a platform door) waits for the app `bestand`, which does
not exist yet; its platform door is the share of §3 made by a key instead
of a person, and is built with `bestand`'s first stage.

## 14. Stage 4: `bestand` lays the share

`bestand` 0.1 exists since 2026-12-06 (RFC-0123 §12.7, measured on
`oaap-test`, tenant `inv1`). Building the door showed one gap in the share
itself (§14.1, built) and leaves five questions of authority (§14.2).

### 14.1 A share follows a relation backwards (reference 0.1.482, measured)

`bestand` writes its tree child → parent: a site `stockPartOf` its account
root, a building `stockPartOf` its site (RFC-0123 §3.2). §3 follows the
listed relations **from** an object in the scope **to** their targets, so a
share from an account root reached nothing below it.

- A listed relation `^key` is followed **backwards**: from an object in the
  scope to every object whose relation `key` points at it
  (`twin_tree.referrers`, the same open-at-`at` rule and the same merge
  handling as `children`). `walk_past` turns the snapshot's edges the same
  way.
- Each direction answers only for its own keys. A share listing `hasPart`
  and `^stockPartOf` never climbs: the `stockPartOf` from a site to its
  account, found downwards, does not count for `^stockPartOf`.
- `appctl` and the portal accept `^key` in the share's relations.

Test (`test_twin_share.py`): a customer written child → parent, the bait
in the same shape, a parent above the root. `^stockPartOf` from the root
answers the root, the site and the room, and only the two edges inside;
the same with `at` an hour ago; the mixed share from the site answers the
site and the room, not the account; without `^` the walk climbs. Mutation:
with the backwards direction switched off four checks go red.

Measured on `oaap-test` (0.1.482) inside the twin, on the account
„Kunde Muster (Messung)“ that `bestand` laid during its own measurement:
`^stockPartOf` from its root, types `StockNode`, answers **7** objects
(root, site DE01, buildings Halle 1 and Halle 2, floor EG, the two
contacts) in 7 ms; without `^` only the root; the two other accounts of
the tenant are not reached.

### 14.2 The door (D14–D18 decided 2026-12-07 as recommended)

What stage 4 asks: „a customer's account gets its share without the
provider's admin“. Today a share is made by the `tenant_admin` (D7): a
client record on the host (`twin-clients.json`), then a ticket from
identity (`twin-share`, §4). An app can do neither: it holds a platform
key for `/twin/v1`, and identity issues tickets only for a person with
authority.

**Proposal.**

1. **The manifest declares the shape** an app may share (manifest 0.23):

   ```yaml
   shares:
     from: StockNode            # the root's type; the app must own the root
     relations: ["^stockPartOf"]
     reads: [StockNode]
     groups: [bestand.node, bestand.contact]
     personal:
       stockEmail: "Ansprechpartner des Kunden, für Rückfragen zur Bestellung"
     link: /konto?id={ref}      # the way back to ordering, on the app's own site
   ```

   The install shows it in the D7 sentence („this app may lay shares for
   partners: StockNode along ^stockPartOf, groups …, personal stockEmail
   (reason)“). Nothing outside this shape can be shared by the app.
2. **The tenant switches it on**, like RFC-0126's `people_invite`: the
   `tenant_admin` on the page *Freigaben* („Apps dürfen Freigaben anlegen:
   bestand“), off by default. Switching it off ends no share; it refuses the
   next one.
3. **The door is in the twin**, `POST /twin/v1/shares` with the instance's
   own platform key (the key `bestand` already writes with):
   `{root, ref, label}` → the twin checks the switch, the declared shape,
   that the root is of type `from` and owned by `app:<app id>`, writes the
   share into a table `app_shares` of the tenant's schema (the twin reads
   it beside `twin-clients.json`; `in_share` is unchanged) and asks identity
   for the ticket through a new internal call that trusts only the twin's
   service credential and only for `client:app-<instance>-<n>`. The answer
   carries the ticket line once; `GET /twin/v1/shares` lists the app's own
   shares with state, never a key; `POST /twin/v1/shares/<id>/end` ends one
   (D6: the replica stays, marked ended).
4. **Who gets the ticket:** `bestand` shows it once to the account's
   `account_admin` contact (role `partner`, RFC-0123 §5), with the sentence
   „Geben Sie dieses Ticket Ihrem Plattform-Administrator“. The partner's
   `tenant_admin` redeems it as in §4; the ticket shows the summary and the
   personal fields with their reasons, as today.
5. **The way back:** the share's summary carries `link` resolved for the
   account (`https://<instance site>/konto?id=<aid>`); the partner's object
   page of a replica shows „Beim Anbieter bestellen“ there. Following it
   leads to `bestand`, which asks the contact to sign in as before.
6. **Seen by the provider:** every app share appears on *Freigaben* with
   „angelegt von bestand“; the `tenant_admin` can end it there like any
   other. Removing the app ends all its shares.

| | question | recommendation | not chosen |
|---|---|---|---|
| **D14** | Who consents that an app may lay shares? | **Manifest shape (shown at install) and a tenant switch by the `tenant_admin`**, off by default. | the install alone (a store update could widen it silently); per share by the admin (stage 4's goal is without) |
| **D15** | Where is the door? | **In the twin** (`/twin/v1/shares`, the app's existing platform key); share records of apps in the tenant's schema; ticket from identity via an internal call only the twin may make. | in identity with a third key per app (RFC-0126's pattern; identity cannot write the share record the twin reads); through the host's job spool (asynchronous, the app would poll) |
| **D16** | Who receives the ticket? | **The account's `account_admin` contact in `bestand`**, shown once. | sent by mail (a ticket in a mailbox outlives its window unseen) |
| **D17** | What may the app put into the share? | **Exactly the manifest's shape**; the root per call, nothing else. | the app names relations and groups per call |
| **D18** | Personal fields in app shares? | **Only those the manifest names with a reason**; the reason shown at install, in the ticket and at the partner. | none at all (the partner would not know its own contacts' addresses) |

### 14.3 Built and measured (reference 0.1.483-0.1.484, `bestand` 0.2.0)

Built as §14.2 and `oaap.data.twin` §2.33 say: manifest 0.27 `shares`
(checked by `appctl`, kept in the registry, printed at the install), the
tenant switch `app_shares` (`oaap tenant shares`, portal *Integration*,
management op `app-shares-switch`), the twin's door `POST/GET
/twin/v1/shares` with the rows in the tenant's `app_shares`, identity's
`POST /internal/app-shares` (an `instance:` branch of the coupling checks,
at issue and at redemption), the end by the app, the tenant admin and the
removal of the app, `link`/`by` in the summary and on every replica object,
and in `bestand` 0.2.0 the card „Freigabe für Ihre Plattform“ for the
account's `account_admin` only, with the ticket shown once.

Measured on `oaap-test` 2026-12-07, provider tenant `inv1`
(`inv1-bestand`), partner tenant `s0`; the ticket only ever passed through a
pipe from the app's page to the partner portal's redemption:

| # | what | result |
|---|---|---|
| M1 | a `responsible` contact (Max) posts *Freigabe anlegen* | nothing (404): D16 holds |
| M2 | the `account_admin` (Erika) lays the share of her account | ticket page in 0.38 s; summary with `^stockPartOf`, `StockNode`, both groups, `stockEmail` with its reason, `link`, `by: inv1-bestand` |
| M3 | `s0` redeems it on *Integration* | 302 in 0.23 s; replica of exactly 2 objects (the account root and Erika); the other account (`10c6ccd0`, with an order) never arrives |
| M4 | the partner's object page | „Kopie aus der Freigabe bestand …“ with *Beim Anbieter bestellen* → `bestand …/konto?id=92077968` |
| M5 | Erika ends the share in `bestand`, the partner reads again | `refused` after 2.1 s (HTTP 401); the 2 copies stay, marked ended (as §13 wants) |
| M6 | the switch off, Erika lays again | refused with the switch named; on again |

A first ticket was lost unredeemed (the measuring script failed before the
redemption); ending that share in `bestand` was the first measurement of the
end (`a989f8`, ended). The refusal at a switched-off tenant first named a
page *Freigaben* that does not exist; 0.1.484 names *Zugänge → Integration*.

### 14.4 Across two nodes (2026-12-07)

On Jörg's „Ja, demo messen“ `oaap-demo` went from 0.1.477 to 0.1.484.
Provider `inv1-bestand` on `oaap-test`, partner tenant `test` on
`oaap-demo` (a twin made for the measurement and dropped afterwards). The
ticket passed by pipe from the app's page on one node to the partner
portal's redemption on the other, never shown.

| # | what | result |
|---|---|---|
| Z1 | Erika lays the share, `test` redeems it on `oaap-demo` | ticket 1.49 s, redemption 302 in 0.21 s; first load 2.4 s: 2 objects, bell registered |
| Z2 | Erika orders a Standort „DE77“ in `bestand` | „Auftrag W-000001 übernommen“; the copy at `oaap-demo` 7.7 s after the submission (two clocks and an ssh in between: an upper bound) |
| Z3 | the replica objects at `oaap-demo` | all three carry `link` → `bestand …/konto?id=92077968` and `by: inv1-bestand` |
| Z4 | Erika ends the share, the partner reads again | `refused` after 1.0 s (HTTP 401); the 3 copies stay |
| Z5 | cleanup | incoming share removed at `oaap-demo` (3 copies erased), twin schema and role dropped; the measurement's share in `s0` removed (2 copies) |

Not measured: following the link from outside (from inside the LAN the
external name ends at the router). Open: an order seen by a person in the
partner's portal (scenario R35); the partner portal's preview of a ticket
before redemption does not show the link yet.

## Non-goals

- Letting a partner into the provider's tenant, in any role.
- Writing from the partner into the provider's twin (D9).
- Moving the ordering out of `bestand`.
- A general replication between nodes (the hub, archives): that is RFC-0085
  and RFC-0090's business.

## Deutsche Zusammenfassung

**Stand 2026-12-07 (Stufe 4).** D14–D18 sind wie empfohlen entschieden
und gebaut (Referenz 0.1.483/0.1.484, `bestand` 0.2.0, Manifest 0.27). Die
App `bestand` legt jetzt selbst eine Freigabe je Kundenkonto an. Die Form
steht fest im Manifest. Der Mandanten-Admin muss den Schalter „Apps dürfen
Freigaben anlegen“ einschalten. Das Ticket sieht nur der Konto-Admin des
Kunden, und nur einmal. Auf oaap-test gemessen (inv1 → s0): Es kamen genau
die 2 Objekte des Kontos an, das andere Konto blieb draußen. An der Kopie
steht „Beim Anbieter bestellen“. Nach dem Ende wird der nächste
Lesezugriff in 2,1 s abgewiesen. Über zwei Knoten (oaap-test → oaap-demo,
§14.4): Erstladung 2,4 s, eine Bestellung war nach höchstens 7,7 s in der
Kopie, alle Kopien tragen den Rückweg-Link, nach dem Ende 401 in 1,0 s.
Offen ist nur noch Jörgs Szenario R35.

**Worum es geht.** Ansprechpartner eines Kunden haben die Rolle `partner`
und kommen an keine Tür des Zwillings. Das ist im Code gelesen und am
2026-12-06 an der Baumseite gemessen (403). Das ist sicher. Es heißt aber
auch: Der Kunde hat keinen Zwilling seines Bestands, keinen Assistenten
darüber und keine eigenen Apps darauf. Jörgs Idee ist, die Daten
auszuleiten wie die Gesundheitsdaten der Flotte. Der Dienstleister legt
den Fluss, der Partner stellt das Ziel, und das Ziel kann eine eigene
OAAP-Plattform sein.

**Der Entwurf.**
- **Freigabe:** Der `tenant_admin` des Dienstleisters legt sie an. Sie
  besteht aus einem Wurzelobjekt (dem Kunden), den Beziehungen, denen
  gefolgt wird, den Typen und Gruppen, die hinausgehen, und der Angabe, ob
  personenbezogene Felder mitgehen.
- **Ziel:** ein Mandant auf dem eigenen Knoten des Partners oder ein
  Mandant, den der Dienstleister für ihn betreibt und den der Partner
  selbst verwaltet. Ein Ziel ohne OAAP liest mit einem Schlüssel.
- **Fluss:** Das Ziel holt die Daten über `/twin/v1` ab, mit einem
  Schlüssel, der nur die Freigabe sieht. Ein Webhook klingelt nur. Er
  trägt bewusst keine Werte (RFC-0120 D10). Den Schlüssel übergibt eine
  Kopplung (RFC-0136), niemand sieht ihn.
- **Beim Partner:** Die Daten liegen als nur lesbare Kopie in seinem
  eigenen Zwilling, Herkunft `share:<label>`. Er kann eigene Objekte darauf
  beziehen und seinen Assistenten und seine Apps darauf ansetzen.
- **Bestellen** bleibt beim Dienstleister in `bestand`.

**Die einzige echte Lücke.** Der Zwilling trennt heute nach Typen, nicht
nach Teilbäumen. Ein Client, der `Knoten` lesen darf, sieht die Knoten
aller Kunden. Nötig ist eine Funktion `in_share`, die für jeden Leseweg,
den Änderungsstrom und die Klingel entscheidet. Fällt ein Objekt aus dem
Teilbaum, meldet sie das mit `share.left`. In jedem Test liegt ein Köder:
ein Objekt eines anderen Kunden, das nie genannt werden darf.

**Folgen für RFC-0123.** Ansprechpartner bekommen im Mandanten des
Dienstleisters nie eine Rolle am Zwilling. D14 und D21 gelten durch
`partner` als erfüllt, abgesichert durch einen Test, dass jede Tür
`partner` abweist. D1 bleibt.

**Entschieden am 06.12.2026 wie empfohlen (D1–D9):**
- D1: Abholen mit Klingel statt Schieben mit Werten.
- D2: Teilbaum als Bereich.
- D3: personenbezogene Felder nur einzeln benannt und mit Grund.
- D4: nur lesbare Kopie im Zwilling des Partners.
- D5: Kopplungsart `twin-share`.
- D6: Nach dem Ende bleibt die Kopie, als beendet markiert.
- D7: Freigaben legt zuerst der `tenant_admin` an, später `bestand`.
- D8: Für Partner ohne Server ein gehosteter Mandant.
- D9: kein Zurückschreiben in diesem RFC.

**Stufen:**
- Stufe 0 misst mit vorhandenen Mitteln auf oaap-test zwischen zwei
  Mandanten und belegt dabei die Lücke am Köder.
- Stufe 1 baut den Teilbaum-Bereich.
- Stufe 2 baut die eingehende Freigabe und die Kopie.
- Stufe 3 bringt personenbezogene Felder und Löschung.
- Stufe 4 legt Freigaben aus `bestand` an.

Angenommen am 06.12.2026. Stufe 0 ist gemessen: Der Köder war im Export
und im Änderungsstrom. Die Erstbefüllung der Kopie dauerte 128 s für
11 111 Objekte. Stufe 1 ist gebaut und gemessen (Referenz 0.1.463, nur
oaap-test): Die Freigabe nennt den Köder auf keinem Weg. Ein abgehängter
Standort ergibt 1 111 × `share.left`, das Wiederanhängen 1 111 ×
`share.entered`. Ein Gang über 11 111 Knoten dauert 0,38 s.

Stufe 2 ist gebaut und gemessen (Referenz 0.1.464 bis 0.1.467, nur
oaap-test, zwei Mandanten auf einem Knoten). Der Dienstleister erzeugt im
Portal eine Kopplung `twin-share`, der Partner fügt sie ein, und sein
Zwilling holt die Objekte als nur lesbare Kopie ab. Beim Messen fielen zwei
Dinge auf und wurden am selben Tag behoben: Die Erstladung wollte das
Typregister ändern, was die Rolle des Mandanten nicht darf (0.1.465), und
sie dauerte 4 Minuten. Jetzt dauert sie 4 s für 11 111 Objekte (0.1.466).
Das Neulesen nach einem Wiedereintritt dauerte 245 s, jetzt 13 s
(0.1.467). Eine Änderung ist nach 9,5 s in der Kopie, der Köder nie. Der
Partner kann die Kopie nicht ändern (403). Nach dem Widerruf beim Anbieter
wird das nächste Lesen nach 2 s abgelehnt; die Kopie bleibt stehen.
Über zwei Knoten gemessen (oaap-test → oaap-demo, Mandant `test`):
Erstladung 5,9 s, Änderung nach 8,1 s in der Kopie, Austritt 8,3 s,
Wiedereintritt 10,8 s, Widerruf nach 3,2 s abgelehnt; Abruf und Klingel
laufen über die öffentlichen Namen der Knoten. Beim Aufräumen gefunden und
in 0.1.468 behoben: `oaap data store drop` ließ bei einem Zwilling die Rolle
und ihr Geheimnis zurück. Offen: ein älterer Fehler im Typregister bei
ergänzenden Typänderungen durch Clients (Entscheidung bei Jörg) und
Stufe 3.

Stufe 3 ist ohne Löschung gebaut und gemessen (Referenz 0.1.469 und
0.1.470, nur oaap-test). Ein personenbezogenes Feld geht nur mit, wenn die
Freigabe es mit Begründung nennt. Ticket, Modell, die eingehende Freigabe
und jedes Objekt der Kopie zeigen Feld und Begründung. Beim Bauen fiel auf:
Der Export ließ auch genannte Felder weg, die Erstladung hätte sie also nie
bekommen. Gemessen: Erstladung 5,4 s, das Feld nur bei „Kunde Muster“, der
Köder nie. Nach dem Widerruf merkte der Partner das Ende beim regulären
Lesen nach 878 s, also innerhalb der 15 Minuten. Die Kopie blieb, Seite und
Objekte sagen „Freigabe beendet am 06.12.2026“. Nicht gebaut ist
`object.erased`: Eine Löschung im Zwilling gibt es noch nicht, RFC-0090 ist
Entwurf und dessen D6 offen. Außerdem erreicht eine Löschung nach dem Ende
den Partner nicht mehr übers Lesen, weil der Schlüssel weg ist.

**Nachtrag: `object.erased` gebaut und gemessen** (Referenz 0.1.471 und
0.1.472, nur oaap-test). Jörg hat RFC-0090 D6 angenommen, damit gibt es die
Löschung im Zwilling.

- **Anbieter:** Er löscht nach Vorschau, getipptem Titel und Grund, mit
  oder ohne Hülle. Jede Freigabe, die das Objekt hielt, bekommt
  `object.erased` in ihren eigenen Strom.
- **Partner:** Er löscht seine Kopie dann ganz, vor allem anderen desselben
  Lesens, mit eigener Spur.
- **Gemessen:** Zwei Räume gelöscht, einer mit Hülle, einer ganz. Beim
  Partner waren sie nach 8,4 s und 9,5 s weg (über die Klingel). Der
  personenbezogene Wert war danach auf keiner Seite mehr zu finden. Die
  Spuren nennen weder Titel noch Wert.
- **Befund, behoben in 0.1.472:** Die Vorschau zählte auch längst beendete
  Freigaben zu denen, deren Partner mitlöschen. Jetzt trennt sie laufende
  und beendete und sagt, dass die Kopie bei beendeten bleibt.
- **Offen:** Die Lücke nach dem Ende. Der Partner einer beendeten Freigabe
  erfährt nichts; er darf seine Kopie aber selbst löschen. Dafür bräuchte
  es einen Weg ohne Schlüssel, etwa eine signierte Nachricht an seine
  Klingel.

**Nachtrag: Entwurf für die Lücke nach dem Ende (§13, offen).** Der
Schlüssel ist nach dem Ende weg, aber beide Seiten haben noch das Geheimnis
der Klingel. Beim Anbieter bleibt die Webhook-Zeile beim Entfernen des
Clients stehen, beim Partner `bell_secret` in `share_in`. Darauf baut der
Vorschlag auf:

- **Anbieter:** Nach einer Löschung schickt er an jede *beendete* Freigabe,
  die das Objekt hielt, eine signierte Nachricht an deren Klingel. Sie trägt
  nur die Objekt-IDs, keinen Typ, Titel oder Wert.
- **Partner:** Die Klingel nimmt bei einer beendeten Freigabe nur diese eine
  Nachricht an. Sie löscht die passenden Kopien ganz, nur unter
  `share:<label>`, mit eigener Spur. Wiederholen schadet nicht.
- **Rückmeldung:** Der Anbieter sieht je beendeter Freigabe „Kopie beim
  Partner gelöscht“ oder „nicht erreicht“.
- **Sicherheit:** Fälschen kann nur, wer das Geheimnis hat, und gesehen hat
  es niemand. Eine gefälschte Nachricht könnte höchstens Kopien dieser einen
  Freigabe löschen.

Zu entscheiden:
- **D10:** dieser Weg statt eines weiterlebenden Leseschlüssels.
- **D11:** Der Weg bleibt offen, bis der Partner die Freigabe entfernt hat
  oder der Anbieter ihn ausdrücklich schließt; keine feste Frist.
- **D12:** Der Partner kann die Nachrichten nicht abschalten.
- **D13:** nur IDs.

Fertig ist es, wenn eine Löschung nach dem Ende beim Partner weg ist (mit
`pers` auf oaap-test, dann über zwei Knoten) und falsche Nachrichten nichts
löschen.

**Nachtrag: Löschnachricht gebaut** (Referenz 0.1.473, nur oaap-test). Jörg
hat D10–D13 wie empfohlen angenommen. Der Anbieter legt je Löschung und
Webhook einer Freigabe eine Nachricht in den Ausgang. Der Dienst `hooks`
schickt sie nur an beendete Freigaben, signiert und nur mit Kennungen. Bei
laufenden erledigt der Strom die Löschung. Der Partner löscht nur Kopien
dieser beendeten Freigabe, mit Spur. Auf der Seite „Löschungen“ stehen der
Stand jeder Nachricht und die Wege zu beendeten Freigaben mit „Weg
schließen“. Noch nicht gebaut: Der Partner kann eine eingehende Freigabe
nicht entfernen; ein 410 kommt deshalb nur, wenn ihre Zeile fehlt.

**Gemessen** (Referenz 0.1.473–0.1.474, oaap-test): „Raum 0001“ beim
Anbieter gelöscht; die beendeten Kopien `muster` und `muster2` waren nach
3,0 s weg, `pers` nach 3,4 s, die laufende `loesch` nach 8,2 s über den
Strom. Gefälschte Nachrichten (falsche Signatur, alte Zeit, keine Signatur,
laufende Freigabe) löschten nichts. Den Weg zur Freigabe auf oaap-demo
(dort noch 0.1.467) habe ich vorher geschlossen. Befund, behoben in
0.1.474: Webhooks, die vor 0.1.473 stillstanden, hatten kein Enddatum;
die Schema-Pflege trägt es nach.

**Über zwei Knoten gemessen** (Referenz 0.1.474 auf beiden; oaap-demo auf
Jörgs Wort aktualisiert): Anbieter `s0` auf oaap-test, Partner `test` auf
oaap-demo, neue Freigabe `s0-zwei2`. Erstladung 5,3 s für 11 110 Objekte;
nach dem Ende vermerkt der Partner es nach 3,0 s. „Raum 9999“ beim
Anbieter gelöscht: In der Kopie auf oaap-demo war er nach **4,2 s** weg,
mit Spur. Gefälschte Nachrichten über das Gateway von oaap-demo: 401.
Danach Weg geschlossen, Zwilling von `test` wieder entfernt.

**Nachtrag: Eingehende Freigabe entfernen** (Referenz 0.1.475, nur
oaap-test). Der tenant_admin des Partners tippt den Namen der Freigabe ein.
Die Kopie wird dabei ganz gelöscht, mit einer einzigen Zeile in der Spur. Bei
einer laufenden Freigabe meldet die Plattform danach die Klingel beim
Anbieter ab. Danach antwortet die Klingel mit 410, auch auf ein Klingeln.
Der Anbieter hält den Webhook dann sofort an und schließt den Weg. Den
Schlüssel beim Anbieter kann der Partner nicht widerrufen. Das ist der Weg,
den D11 schon beschrieben hat; eine neue Entscheidung braucht es nicht.

**Gemessen** (Referenz 0.1.475–0.1.476, oaap-test, Partner `inv1`): Der
erste Versuch mit 0.1.475 brach nach 31,9 s ab. Die Fremdschlüssel auf
`groups` hatten keinen Index, deshalb durchsuchte jede gelöschte Gruppe die
ganzen Tabellen. Die Kopie blieb ganz, die Klingel war aber schon
abgemeldet. Behoben in 0.1.476: Jeder Fremdschlüssel hat jetzt einen Index,
und die Klingel wird erst nach dem Commit abgemeldet. Danach dauerte das
Entfernen einer laufenden Kopie mit 11 109 Objekten über das Portal 4,97 s,
mit einer Spurzeile; die anderen Kopien und die eigenen Objekte blieben.
Eine zweite Kopie habe ich entfernt, als wäre der Anbieter nicht
erreichbar. Nach der nächsten Löschung beim Anbieter antwortete die Klingel
mit 410, und sein Webhook stand nach 5,3 s still, mit geschlossenem Weg.

**Nachtrag: D21 erfüllt, zweiter Zaun (§13.6, Referenz 0.1.478).** Wie in
§9 vorgesehen gilt D21 aus RFC-0123 jetzt als erfüllt durch die Rolle
`partner`. Beim Schreiben des Tests fiel die Lücke aus RFC-0123 §12.5 auf:
Beim Lesen verließ sich der Zwilling auf das Portal. Jetzt weist er selbst
jede Person ohne Mandantenrolle ab, vor jedem Datenbankzugriff, beim Lesen
wie beim Schreiben. Der Test prüft Tür für Tür: Portal, alle 25
Personenrouten des Zwillings, die MCP-Tür und `/twin/v1`. Auf oaap-test
gemessen: `partner` und „ohne Rolle“ bekommen überall 403, `user` und
`tenant_admin` kommen wie bisher durch. **Stufe 4** (`bestand` legt je
Kundenkonto eine Freigabe an) wartet auf die App `bestand`, die es noch
nicht gibt.

**Stufe 4 (§14).** Die App `bestand` gibt es jetzt (RFC-0123 §12.7). Beim
Bau der Tür fiel eine Lücke auf: `bestand` schreibt seinen Baum vom Kind
zum Elternknoten (`stockPartOf`), eine Freigabe folgte Beziehungen aber nur
in Pfeilrichtung und fand unter einer Kontowurzel nichts. Seit 0.1.482
folgt `^stockPartOf` einer Beziehung rückwärts. Jede Richtung gilt nur für
ihre eigenen Schlüssel, eine gemischte Freigabe klettert also nie nach
oben. Auf oaap-test am echten Konto gemessen: 7 Knoten in 7 ms, andere
Konten nicht dabei. **Die Tür selbst ist vorgeschlagen, nicht gebaut**
(§14.2). Das Manifest legt die Form fest, die die App freigeben darf (Typ,
Beziehungen, Gruppen, persönliche Felder mit Grund, Rückweg zum Bestellen).
Der `tenant_admin` schaltet „Apps dürfen Freigaben anlegen“ ein. Die Tür
liegt im Zwilling, `bestand` ruft sie mit seinem vorhandenen
Plattformschlüssel auf. Das Ticket sieht der Kontoverwalter des Kunden
einmal in `bestand`, und der Anbieter sieht jede App-Freigabe auf seiner
Seite *Freigaben*. Zu entscheiden sind D14–D18.
