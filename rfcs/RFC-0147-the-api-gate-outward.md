# RFC-0147: The API Gate Outward — Offerings, Subscriptions, and the Twin First

- **Status:** **Accepted (2026-12-08)** — D1–D8 decided as recommended (§9),
  with Jörg's rule on paths (§9.1). Stage 0 measured on `oaap-test`, stages 1,
  2 and 3 built and measured there (§10: reference 0.1.495, 0.1.496 and
  0.1.497, `oaap.data.twin` 0.28–0.30, `oaap.core.portal` 0.3.95–0.3.97,
  `oaap.ai.mcp-gateway` 0.47.0 with mcp-gateway 0.55.0). All stages of this
  RFC are built. After them, the row "a gate" of §2: its OpenAPI from the
  field list (§10.5, reference 0.1.498). **Stage 4** (§11): an app's own API as an
  offering, D9–D15 decided as recommended 2026-12-09, built and measured
  (§10.6, reference 0.1.500, `help` 0.10.0).
- **Date:** 2026-12-08
- **Authors:** Jörg (the need, I-88 of 2026-11-28 and its widening on
  2026-12-08: „die Hauptverwendung ist ein API Gateway nach außen und damit ein
  Weg, wie man die Komplexität und Sicherheit nach außen kontrollieren kann.
  Interne Nutzung ist dabei ein Beifang“; „eine einfache Lösung, die normale
  Anwender verstehen und bedienen können“; MCP, event subscriptions,
  monitoring and billing, MCP servers modelled on standard interfaces, UI from
  annotated metadata and hosted artefacts for MCP Apps), Claude (design)
- **Depends on:** `oaap.data.twin` (§2.17 clients and `/twin/v1`, §2.16/§2.28
  the MCP source, §2.25 webhooks, §2.29 share clients), `oaap.ai.mcp-gateway`
  (keys, views, usage, report), RFC-0136 (coupling), RFC-0127 (events as
  CloudEvents), RFC-0135 (gates), RFC-0146 stage 4 (`may_be_public`, targets),
  RFC-0107 (client templates), RFC-0027 (platform keys)
- **Idea:** I-88 in `program/capability-ideas.md`

## Summary

A tenant offers things to the outside world: a REST interface, an MCP server,
a stream of events, later screens. Today each of them has its own way out —
the twin's door `/twin/v1` with a client key, the MCP gateway with its own
keys, webhooks of a client, a gate with a gate access, a public route of
Node-RED. Each works; together they are hard to oversee for a normal tenant
administrator, and nothing says in one place *who outside may do what, and
how much they did*.

This RFC names that one place, the **API gate outward**, in three plain terms
— an **offering** (what goes out), a **subscription** (who may use it, with one
key, handed over by coupling) and **usage** (what they did, the base for
limits and billing) — and builds it first for the **twin**: its REST door gets
an **MCP face** at `/twin/v1/mcp` with the same key and exactly the same
rights, calls are counted per client, and the portal shows the twin as an
offering with its three faces REST, MCP and events.

The twin comes first because it is already the most used interface (BDT,
`bestand`, the games, partners after RFC-0145) and because everything around
it exists: clients, OpenAPI per caller, webhooks, share clients, the external
name. The MCP face is useful at once: a partner's agent, Jörg's own Claude, a
team in a game reach the tenant's twin with one key and no gateway in between.

## 1. Motivation

- **Outward is the main use** (Jörg). Inside the platform the parts already
  talk to each other; the gate matters where a partner, a customer system or
  an agent outside comes in. That is where complexity and security must be
  controlled.
- **More than REST.** Partners come with agents (MCP), want to be told when
  something happens (events), and will want screens (MCP Apps, UI from
  metadata). An API gate that only knows REST is half a gate.
- **Normal users.** The tenant administrator, not an integrator with a shell,
  decides what goes out and sees what happened (the rule „Schnittstellen im
  Portal“, 2026-11-25).
- **Monitoring and billing return.** The MCP gateway counts calls per key
  and has a report; `/twin/v1` counts nothing and limits nothing per client
  (`oaap.data.twin` §2.18: „not in this version: limits per client“).

## 2. Scope: what can be an offering (the catalog, point 1 of 2026-12-08)

| Kind of offering | Faces | Exists today | In this RFC |
|---|---|---|---|
| **The twin** | REST `/twin/v1` (OpenAPI per caller), events (webhooks, CloudEvents), MCP | REST, events | **MCP face, usage, portal** (stages 1–3) |
| **A gate** (RFC-0135) | REST for cases, OpenAPI from the field list | gate access, template, check | named; OpenAPI from the field list **built** (§10.5) |
| **An app's own API** | REST (`apis:` in the manifest), MCP (`mcp:`) | MCP sources, keys limited to an instance | **stage 4 (§11)** |
| **A view of the MCP gateway** | MCP (proxy to tools of several servers, SAP included) | keys, views, usage, report | shown in the catalog (stage 3), nothing new |
| **Node-RED HTTP services** | REST | `may_be_public`, targets | shown as public routes (stage 3) |
| **A public route** | REST/web without sign-in | RFC-0146 stage 4 | shown as „ohne Anmeldung“ (stage 3) |
| **An MCP server modelled on a standard interface** | MCP from OpenAPI or OData `$metadata` | — | later RFC; the twin's tools are its reference |
| **Screens** | MCP App artefacts (`ui://`) hosted by the platform; UI from annotated metadata (I-89) | MCP Apps views in the gateway | later RFC |
| **Foreign backends** (SAP at the customer, SaaS) | REST/MCP through the gate | destinations, WireGuard (RFC-0044) | later; targets only from a list |

Internal use (a flow of the tenant calls an offering) is a side catch: the
same subscription works inside.

## 3. Terms

- **Offering** (*Angebot*) — one thing that goes out, with a title, an owner
  (the tenant), a source (twin, gate, app, gateway view, public route) and one
  or more **faces** (REST, MCP, events, screens). The source decides the
  rights; the offering never widens them.
- **Subscription** (*Abo*) — a principal outside (a `client:` of the twin, a
  gateway key, a gate access) with **one key** that works on every face of its
  offering, handed over by **coupling** (RFC-0136), revocable, with an expiry.
  A gate access and a twin client are subscriptions of their offering, not a
  second mechanism.
- **Usage** (*Nutzung*) — what a subscription did: counted calls per day,
  face, operation and result class, never arguments or bodies. Limits and
  billing read it.

Rules that hold for every offering:

1. **The partner never sees a backend's credentials.** The gate or the source
   sets them.
2. **Targets only from a list** — never an open proxy into the network.
3. **Default deny.** An offering with no subscription reaches nobody; a public
   route is the only offering without one, and it says so.
4. **Not intended:** a policy language as in APIM, transforming payloads in
   the gate (Node-RED or n8n behind it), monetisation logic inside the gate.

## 4. Stage 1 for the twin: the MCP face `/twin/v1/mcp`

**Where.** `POST /twin/v1/mcp` on the twin service — JSON-RPC over Streamable
HTTP, JSON answers only, no session, like the platform source (§2.16). It is
under `/twin/v1/*`, so the node's own address and the generated external
sites already pass it with the same identity check (RFC-0127 D15): at the
external name only a `client:`.

**Who.** Exactly the callers of `/twin/v1` (`require_caller`): a `client:`
(also a share client, RFC-0145), an `instance:` or `remote:` on the node. The
tenant comes from the client's record, never from the request. A person's
session is not a caller here; persons keep the platform source behind the MCP
gateway (§2.16, §2.28).

**Rights.** The REST rights, unchanged: the client's bound types (`consumes`
read, `produces` write), a share client only in its subtree, writing only for
a writing client. One function per operation serves both faces („one rule,
two doors“, §2.15); a tool never reaches further than the route.

**Reading tools (stage 1).**

| Tool | REST it calls | Note |
|---|---|---|
| `twin_types` | `GET /twin/v1/types` | the caller's types with groups, attributes, relations |
| `twin_list` | `GET /twin/v1/objects` | `type`, `where`, `fields`, `limit` (≤100), `cursor`, `at` |
| `twin_object` | `GET /twin/v1/objects/{id}` and `…/by-key/{key}` | `id` or `key` |
| `twin_graph` | `GET /twin/v1/objects/{id}/graph` | neighbourhood with depth |
| `twin_paths` | `GET /twin/v1/paths` | paths between two objects |
| `twin_periods` | `GET /twin/v1/objects/{id}/periods` | values with a period |
| `twin_series` | `GET /twin/v1/series…/latest|range` | measurement series |
| `twin_changes` | `GET /twin/v1/changes` | change feed after `since` |

All `readOnlyHint: true`, descriptions fixed (D4) so an MCP gateway that
registers the face pins them once.

**Writing tools (stage 2, writing clients only; D5).** `twin_upsert`
(by key), `twin_set_group`, `twin_add_period`, `twin_set_status`,
`twin_batch` — the REST writes of §2.22–§2.27 with their checks and
sentences. Retire stays REST only. A reading client sees no writing tools in
`tools/list`.

**Instructions** of the server name the tenant, the client's types and which
tools write.

**One key** (D3): the client's `oaap.twin` key works on REST, MCP and its
webhooks. Revoking it ends all three.

**Through the MCP gateway (optional, no change there).** An operator may
register `/twin/v1/mcp` in a tenant's gateway as a server by hand with access
`bearer` and a client key (procedure T): the gateway then adds views, effect
classes, light, approvals and its own keys for several partners — the
„proxy“ use. The platform source for persons (§2.16) stays as it is.

## 5. Usage and limits for twin clients (stages 1–2)

- **Counting (stage 1).** Per client and day: face (`rest`, `mcp`),
  operation (route name or tool), result class (`2xx`, `4xx`, `429`, `5xx`)
  and count — in the twin's store, kept 400 days (D6). No arguments, bodies,
  object ids or addresses.
- **Limit (stage 2).** Per client requests per minute, default 120, set per
  client in the portal; above it `429` with a sentence and `Retry-After`
  (D7). The MCP face and REST share the one budget.
- **Seeing it (stage 1).** The portal's page for the client shows calls of
  the last 30 days per face and the last refusal in words.
- **Billing** is not built here: the counts are the base a later report
  (as `/report/v1` of the MCP gateway) reads.

## 6. Handover (stage 2)

- Coupling kind **`twin-client`** (RFC-0136 §6): the portal makes the
  client and a ticket; redeeming issues the key once. „Schlüssel sofort
  zeigen“ stays possible (D8).
- The client page gives **ready configuration**: the REST address with the
  OpenAPI link and a `curl` line, and for MCP the entry for Claude Code,
  Claude Desktop and VS Code — the key only as the variable `OAAP_TWIN_KEY`,
  never its value (as RFC-0107).

## 7. Stage 3: the page „Schnittstellen“ in the portal

*Zugänge → Integration* becomes **Schnittstellen**: one list of the tenant's
offerings with their faces, subscriptions, usage and state.

- The twin with REST, MCP and events (subscriptions = clients, share clients).
- The tenant's gates with their accesses (read, link to the gate page).
- The MCP gateway's views that accept keys, with their keys (read, link to the
  gateway's page).
- Public routes (RFC-0146 stage 4) marked „ohne Anmeldung“.
- The OpenAPI of the twin rendered as a readable page, served by the platform
  itself (no CDN); „Ausprobieren“ in the browser is a later step.

## 8. Stages

| Stage | What | Measured by |
|---|---|---|
| 0 | Measure: an external MCP client (Claude Code with a header, an MCP inspector) at `oaap-test`'s external name with a twin client key; does the external site pass `/twin/v1/mcp`; JSON-only without session accepted | sentences in §10 |
| 1 | MCP face with the reading tools; counting per client; portal shows usage and the MCP configuration | tests + oaap-test |
| 2 | Writing tools for writing clients; limit per client; coupling `twin-client` | tests + oaap-test |
| 3 | Page „Schnittstellen“: twin, gates, gateway views, public routes; OpenAPI as a page | oaap-test, R-scenario |

Later RFCs (named, not planned here): event subscriptions for partners beyond
the twin (broker, MQTT); MCP servers modelled on OpenAPI or OData
`$metadata`; hosting MCP App artefacts and UI from annotated metadata (I-89);
billing from usage; foreign backends through the gate.

## 9. Decisions (decided 2026-12-08, all as recommended)

- **D1 Words in the portal.** (a) „Schnittstellen“ (page), „Angebot“, „Abo“,
  „Nutzung“; (b) the English words API, subscription, usage.
  *Recommendation: (a).*
- **D2 Where the twin's MCP face runs.** (a) in the twin at `/twin/v1/mcp`,
  same door and key; (b) only through a tenant's MCP gateway (a gateway
  instance becomes mandatory); (c) a generic OpenAPI→MCP converter in the
  gateway now. *Recommendation: (a) — works without a gateway, rights stay in
  one place; (b) remains possible on top; (c) follows with the twin's tools as
  reference.*
- **D3 One key for REST, MCP and events of a client.** (a) yes; (b) a key per
  face. *Recommendation: (a).*
- **D4 Tool descriptions.** (a) fixed, the types come from `twin_types`;
  (b) generated per caller with the types in the schema.
  *Recommendation: (a) — a gateway pins them, a change would lock the tools.*
- **D5 Writing over MCP.** (a) stage 2: upsert, set group, add period, set
  status, batch for writing clients; retire REST only; (b) reading only.
  *Recommendation: (a).*
- **D6 Counting.** (a) per day/client/face/operation/result class, 400 days,
  no content; (b) one row per call as in the MCP gateway.
  *Recommendation: (a) — enough for limits and billing, nothing personal.*
- **D7 Limit per client.** (a) 120 per minute by default, changeable in the
  portal, shared by REST and MCP; (b) no limit until billing exists.
  *Recommendation: (a).*
- **D8 Handover.** (a) coupling `twin-client` as the default, showing the key
  at once stays; (b) showing the key only. *Recommendation: (a), as RFC-0136.*

### 9.1 Paths stay English (Jörg, 2026-12-08)

„Achte aber darauf, dass unsere Pfade in den URLs englisch bleiben. Das ist
unser Tor in die ‚andere Welt‘. Im Portal sollten wir bei den verständlichen
Begriffen bleiben.“ So:

- Every path of an offering is English (`/twin/v1/mcp`, `/platform/couple/*`).
- New portal paths of this RFC are English as well; the labels stay German and
  plain (D1).
- Present German portal paths (`/zugaenge/integration`) stay until aliases
  exist; English main paths with German aliases and an English portal are idea
  I-93, not this RFC.

## 10. Measurement

### 10.1 Stage 0 (2026-12-08, `oaap-test` 0.1.494)

- `https://games.oaap-test.oaap-demo.duckdns.org/twin/v1/types` with the key of
  `client:sascha`: 200, the client's ten types. TLS ends at the edge; the
  external site's block `/twin/v1/*` checks the key at identity and sets the
  door header.
- `/twin/v1/mcp` with the same key: 404 from the twin service itself -- the
  path reaches the twin with the client's identity; no gateway change needed.

### 10.2 Stage 1 (2026-12-08, reference 0.1.495 copied onto `oaap-test`)

Built: `twin/v1_mcp.py` (nine reading tools, each one GET of the door,
run through the door's route in a nested request), `twin/client_usage.py`
(counting per day, client, face, operation, result class; the last refusal;
a flush thread per process), the tables `client_usage` and `client_refusals`
in every twin schema (`migrate-twin` migrated 10 schemas), the person route
`/internal/twin/usage`, the OpenAPI entry `/mcp`, and on the portal page
*Integration* the column „Nutzung (30 Tage)“ and the section „So verbindet
sich ein Client“.

Measured from outside, over https, key of `client:sascha`:

| # | What | Result |
|---|---|---|
| M1 | `initialize` with `2025-06-18` | version agreed, server `oaap-twin-v1` 0.28, English instructions |
| M2 | `tools/list` | the nine tools |
| M3 | `twin_types` | the ten types `t.games.*` |
| M4 | `twin_list` `t.games.Ort`, limit 3 | Bernburg, Burg, Dessau |
| M5 | no key / wrong key | 401 / 401 (before the twin) |
| M6 | usage after the calls | counted per tool and REST route; a REST refusal with its sentence |
| M7 | six `twin_list` calls spread over both gunicorn workers | 6 counted |
| M8 | `/internal/twin/usage` from the portal container | tenant_admin 200 (total, faces, last refusal), user 403 |
| M9 | the page's template with these numbers | column, refusal and the three MCP entries rendered, key only as variable |

**Finding F1 (fixed before the measurement ended):** with only a flush on the
next call, a gunicorn worker that got no further call kept its counts in
memory (M6 first showed four of ten calls). Each process now starts a small
thread that writes every ten seconds (M7).

Not measured here: a real AI client (Claude Code, VS Code) -- scenario R42
(`program/testszenarien-2026-12-08.md`); the MCP face registered in a
tenant's MCP gateway as a procedure-T server.

Tests (Linux runner on `oaap-test`): `test_twin_v1_mcp` (new, 31 checks,
green), `test_twin_clients` (the OpenAPI path set now has `/mcp`),
`test_twin_v1_reads`, `test_twin_mcp`, `test_twin_mcp_write`, `test_twin_sync`,
`test_twin_share`, `test_key_pages`, `test_coupling_keys` green;
`test_data_twin` has one red check that is red without this change too
(„the E1 key is minted only when the app actually talks to the twin“).

### 10.3 Stage 2 (2026-12-08, reference 0.1.496 copied onto `oaap-test`)

Built: five writing tools in `twin/v1_mcp.py` (`twin_upsert`, `twin_set_group`,
`twin_add_period`, `twin_set_status`, `twin_batch`; a write runs through the
door's own route as a nested request with a JSON body, an object named by key
is resolved by the door's own `GET /objects/by-key/{key}` first), listed only
for a client with a writable type; the instructions name tenant, read and
written types. The limit per client (`client_usage.over_limit`, the UNLOGGED
table `client_rate`, one row per client and minute, `before_request` for every
`/twin/v1/*` call of a `client:`; `rate` in the client's record, default 120,
appctl `twin_client_rate` and the host job `twin-client-rate`). The coupling
kind `twin-client` in `coupling.py` (`client_ticket`), identity (issue with the
rules of `twin-share`: a `client:`, scope `oaap.twin`, role `user`; the
redemption answers `twin`, `openapi`, `mcp`; the browser page shows the key
once with the three addresses) and the portal (*Integration*: „Koppeln“ with a
window, „Schlüssel sofort zeigen“, the column „Grenze“; *Kopplungen*: „Client
des Zwillings“).

Measured from outside, over https at `ws375.oaap-test.oaap-demo.duckdns.org`
(tenant ws375, „Messung 0.1.375“), with a throwaway modelling client
`client:s2messung`, limit 4 a minute; the redemption code made on the
measuring machine, identity got only its SHA-256; the key stayed in the
measuring process (14/14):

| # | What | Result |
|---|---|---|
| K1 | identity issues a `twin-client` ticket (issuer the tenant's `tenant_admin`) | 201 |
| K2 | the browser link at the external name | a button, „REST und MCP“, no key |
| K3 | redemption by POST of the code | 200: key, `twin`, `openapi`, `mcp` of the external name |
| K4 | the same code again | 410 |
| M1 | the client creates its type `t.ws375.Messpunkt` over REST | 201 |
| W1 | `tools/list` | 14 tools -- after F2 |
| W2 | `twin_upsert` by key | created |
| W3 | `twin_set_group` by key (the 4th call of the minute) | written |
| L1 | the 5th call (MCP) | 429, `Retry-After`, the sentence |
| L2 | REST `GET /types` right after | 429 -- one budget |
| W4 | after `Retry-After`: `twin_object` by key | the new value |
| W5 | retire over REST | 200 |
| N1 | usage | `mcp twin_upsert`, `mcp twin_set_group`, `mcp limit`; `limited` 2; the last refusal in words |
| C1 | the client removed, then its key | refused |

**Finding F2 (fixed, test 57):** the MCP face first took the written types
from the record's `writes`. A modelling client (`models`, as `client:sascha`)
writes the object types it created without naming them there, so it would
have got no writing tool. The face now asks the door's own bindings
(`client_bindings`), as every write route does.

**Finding F3 (fixed):** `GET /twin/v1/mcp` answered 405 before asking who
calls; `test_twin_partner_doors` holds that no route of `/twin/v1` answers
without a key. It now answers 403 with a sentence first.

**Note N1 (no change):** on `oaap-test` the `server_admin` `oaap-admin` holds
no role `user`, so identity refuses it any key for a client (also „Schlüssel
sofort zeigen“: no role one does not hold). The measurement issued as the
tenant's `tenant_admin`, as the portal does.

The limit costs one more short connection per call of a client; the MCP face
one more for the bindings per MCP request. Fine at 120 a minute; a pool is a
later step if a tenant needs more.

Tests (Linux runner on `oaap-test`): `test_twin_v1_mcp` (57 checks: writing
32-48, 57; limit 49-55; `write_for` 56), `test_coupling_keys` (the
`twin-client` section: issue, refusals, browser page, redemption, ticket,
portal „Koppeln“, *Kopplungen*, the page's column „Grenze“, the job, appctl),
`test_key_pages` (the shown key is the second way, the coupling hands identity
only the hashes), `test_twin_partner_doors`, and every `test_twin_*`,
`test_coupling*`, `test_identity*`, `test_gates*` green; `test_data_twin` keeps
its one old red check; `test_recipe_request` needs `oaap-docs` beside the tree.

### 10.4 Stage 3 (2026-12-09, reference 0.1.497 copied onto `oaap-test`)

Built: the page „Schnittstellen“ at `/interfaces` (`portal/interfaces_view.py`,
`oaap.core.portal` 0.3.97 §2.32) with the twin (faces, subscriptions, usage),
the gates (`gates_view`), the views of the tenant's MCP gateways with the keys
that open them and the routes without login; the twin's OpenAPI as a readable
page per client at `/interfaces/twin/openapi` (and as a download), from the
twin's new `GET /internal/twin/openapi` (`oaap.data.twin` 0.30 §2.39, the same
`openapi_doc` the client gets). The portal cannot call a setup door, so the
host job `interfaces-gateways` (appctl `interfaces_gateways_read`) reads `GET
?kind=view` of every gateway of the tenant and keeps a snapshot in
`interfaces.json`; mcp-gateway 0.55.0 names per view the valid keys with
label, owner and calls of 30 days (`oaap.ai.mcp-gateway` 0.47.0). *Zugänge*
and *Integration* link the page.

Measured on `oaap-test` in tenant ws375 („Messung 0.1.375“), the portal asked
in its container with the gateway's identity headers, `ws375-werkzeuge`
redeployed as mcp-gateway 0.55.0 from a directory; a throwaway twin client
`s3messung` (no key issued) and a throwaway gateway key `s3messung` (its value
never printed), both removed at the end (22/22):

| # | What | Result |
|---|---|---|
| M1–M2 | `/interfaces` as the tenant's `tenant_admin` | 200, four offerings, the gateway before its first read |
| M3–M6 | „Gateways jetzt lesen“ | a job, „1 Gateway(s) gelesen.“, the view `wiki-lesen` with `s3messung (messung) -- 0`, the time of the snapshot |
| M7–M8 | `interfaces.json` on the host | labels and counts, no key, no digest; mode 0644 |
| M9–M11 | the door's description for `s3messung` | types and operations, no script, no CDN; the JSON names exactly its type, `read` |
| M12 | a client of another tenant (`sascha`) | 404 |
| M13 | without a client | the paths, no types |
| M14 | the `tenant_admin` of another tenant (inv1) at ws375's place | 403 |
| M15–M16 | without an admin role | 403, no job |
| M17 | *Zugänge* | links the page |
| C1–C3 | cleanup | client removed, key revoked, the next read no longer names it |

**Finding F4 (fixed, test C1b):** the page printed „<built-in method keys of
dict object>“ for the twin's valid keys -- Jinja reads `x.keys` (as
`x.items`) as the dict's method, the same trap as F16 of RFC-0146. The fields
are named `valid_keys` and, for a view's keys, `subs`; the test now checks the
rendered text for every number on the page.

**Finding F5 (wording fixed):** in ws375 the section „Ohne Anmeldung“ lists
Forgejo's `/` and the gateway's `/mcp` -- public by the package, but each app
checks who comes itself (its sign-in, its keys). The page first said such
routes answer everyone; it now says the platform passes them without its own
login, and that the app checks or answers everyone.

**Note N2:** the step around the MCP gateway needs a host job: the setup key
stays on the host. So the gateways' views are a snapshot with its time, read
on the button, not live. A periodic read is possible later; nothing needed it.

**Note N3:** `ws375-werkzeuge` now runs 0.55.0 from the directory
`~/gw055/mcp-gateway` on `oaap-test`; after the push of `oaap-apps` it goes
back to its Git source.

Tests: `test_interfaces_page` (new, 31 checks: the job's tenant and role, the
snapshot without foreign fields, the pure view functions, both templates,
English paths), `test_twin_v1_mcp` 58–61 (the internal OpenAPI), the gateway's
`test_setup` (0.55.0: keys of a view, not a revoked one, no digest); in the
Linux runner on `oaap-test` together with `test_gates_portal`,
`test_key_pages`, `test_twin_clients`, `test_coupling_keys`,
`test_twin_partner_doors` green; `test_data_twin` keeps its one old red check.

### 10.5 After the stages: a gate's OpenAPI (2026-12-09, reference 0.1.498 copied onto `oaap-test`)

Built: the row "a gate" of §2. A new pure module `gate_openapi` (reference,
beside `gates`) turns a gate's field list into OpenAPI 3.1: ping, delivery
(the field list as the body's schema -- type, length, pattern or choices per
field, the required ones as listed, `additionalProperties: false`, an example),
reading by `ref`, templates, Basic with the gate's user or Bearer, `servers` the
place, `info.version` from the field list. Two readers, one list: identity
answers `/gate/<name>/template?form=openapi` to a caller with a key of the gate
(`oaap.core.identity` 0.6.29) -- a fourth form, not a path, so no `ref` is
hidden and the gateway is unchanged; the portal renders it at
`/interfaces/gate/<name>/openapi` with a download (`oaap.core.portal` 0.3.98),
linked from „Schnittstellen“ and *Tore*.

Measured on `oaap-test` at the gate `sap-support` of `vuebung`, through the
edge on oaap-demo and the node's gateway, with a throwaway access whose key
never left the measuring process on the node and was revoked at its end:

| # | What | Result |
|---|---|---|
| G1 | Basic (gate user, key as password) | 200 JSON, OpenAPI 3.1.0 |
| G2 | `servers` | the tenant's place as the caller came |
| G3 | fields and required | exactly the gate's field list |
| G4 | the description's example | passes the gate's own check |
| G5 | Bearer | the same document |
| G6, G7 | no credential; an unknown gate | 401, the same answer (RFC-0135 D6) |
| G8 | the old forms | sample 200, unknown form 400 (names `openapi`), ping 200 |
| G9 | a key in the document | none |
| G10 | after the revocation | 401 |
| P1, P4 | „Schnittstellen“ and *Tore* | link to the gate's description |
| P2, P3 | the page; the download | operations and fields; the same document as at the gate |
| P5, P8 | unknown gate; a name that is no gate name | 404 |
| P6 | the admin of another tenant (`ws375`) | 404 |
| P7 | a person without an admin role | refused |

19/19 after two corrections: **F6** -- the generated example used gates'
sample, which gives `...` for a `ref` field without a sample of its own, and
`REF_RE` refuses that (found by the local test D3 before the measurement). The
description now gives `REF-0001` there. The template `form=sample` has the same
flaw since RFC-0135; it was left for a later version, because `gates.py` is copied byte
for byte into `vorgaenge`. **Closed the same day** (reference 0.1.499, `vorgaenge` 0.25.1):
`gates._sample` itself gives `REF-0001` to a `ref` whose sample is missing or fails
`REF_RE`, and the description takes its example from there. Measured on `oaap-test` 7/7
with a throwaway gate `f6probe` (a `ref` without a sample): the template's sample, unchanged,
delivered 201 and read back 200; the description's example equals it; `sap-support`, which
has its own sample, is unchanged; the gate removed, 401 after. `vorgaenge` uses no template;
its new version only carries the copy (its test 6 now delivers the platform's sample). **F7** -- an
unknown gate gave 500 on the portal page: the 404 was wrapped around `page()`,
which already returns its status (now `status=404`, test D12). Not a flaw but a
lesson of the measurement: `oaap-test` behind the edge answers its place only
through the edge, and from the node itself only over IPv4.

Tests: `test_interfaces_page` 44 (D1-D12 new: the schema per field type, the
example against the check, the version, `origin_of`, the page, the links, the
scope), `test_gates` (the form `openapi` at identity's door: 3.1, `servers` from
the caller's place, no non-origin host, 401 without a valid access);
`test_coupling` and `test_gate_stats` green; `test_gates_portal` keeps its one
check that is red on Windows only.

### 10.6 Stage 4: an app's own API (2026-12-09, reference 0.1.500 copied onto `oaap-test`, `help` 0.10.0)

Built as §11 describes: manifest 0.30 `apis` (`oaap.apps.runtime` 2.51), the
shared pure module `app_apis` (the declaration, the segment match, the copy of
the description), keys with `paths`, the app clients and the coupling
`app-client` in identity (`oaap.core.identity` 0.6.31), the card *Apps* and the
page `/interfaces/app/<instance>` in the portal (`oaap.core.portal` 0.3.99).
`help` 0.10.0 declares `/api/v1` with an `openapi.json`.

Measured on `oaap-test` at `vuebung-help` (redeployed from the package, the node
handed the description to the portal), through the edge on oaap-demo, with two
throwaway app clients `s5messung` (`/api/v1`) and `s5mcp` (`/api/v1` and
`/mcp`) made for `vuebung.carl`; their keys never left the measuring process on
the node, and both clients were removed at its end:

| # | What | Result |
|---|---|---|
| M0, M1 | two app clients; a key shown at once | instance `vuebung-help`, paths `/api/v1` |
| M2, M3 | `/api/v1/status`, `/api/v1/search` | 200, version 0.10.0, hits |
| M4 | `/`, `/admin`, `/api/v10`, `/api/v1/%2e%2e/admin` | 403 `insufficient_scope` each |
| M5, M6 | `/mcp` not chosen; chosen | 403; `tools/list` 200 with `help_search` |
| M7 | the key at `vorgaenge` of the same tenant | 403 |
| M8 | no key at all | **303 to the login form** (F8) |
| M9 | limit set to 3 per minute | the fourth call 429 with `Retry-After` |
| M10 | the count | passed, refused, limited; the last refusal in words |
| M11 | the clients removed | keys revoked, 401 after |
| P1, P2 | „Schnittstellen“, the app's page | the row *Apps*; faces, form, configuration with `$OAAP_APP_KEY` |
| P3, P4 | the description; the download | the operations; `servers` = the instance's address + `/api/v1` |
| P5, P6, P7 | unknown instance; admin of `ws375`; a person without admin | 404; 404; refused |

21/22. **F8** -- a script that sends no key at all is redirected (303) to the
login form, as on every route of the platform; only a cross-origin request
gets the 401 the gateway section "A refusal must be readable across origins"
describes. RFC-0027 warned of exactly this for machines: a client that follows
the redirect sees 200 and HTML. Not new in this stage and not changed here; a
fix would answer 401 under a declared `apis` prefix (the gateway knows the
prefixes from the record) -- open, for Jörg to weigh. **Closed the same day**
(Jörg: „Ja, 401 bauen“; reference 0.1.501, `oaap.core.gateway` 0.2.32,
`oaap.core.identity` 0.6.32): the gateway writes `&apis=<prefixes>` on the
route that serves them (external sites and, after the install, the LAN site),
and identity answers a request without any credential there 401 with a
sentence; a browser navigation still gets the login form, other paths are
unchanged. Measured again with the same script: **24/24** through the edge
(M8 401 with the sentence, M8b a navigation 303, M8c `/admin` without a key
303), and at the instance's LAN port 401 on `/api/v1/status`, 303 on `/admin`.

Tests: `test_app_apis` 64 (the declaration and its counter-probes, the
segment match, `..` and encoded slashes, the copy, identity's key with
`paths`, the limit, the count, the doors, the coupling), `test_interfaces_page`
53 (E1-E9 new); `test_coupling`, `test_coupling_keys`, `test_api_keys`,
`test_instance_keys`, `test_key_pages`, `test_manifest_version`, `test_gates`,
`test_gate_stats`, `test_app_templates`, `help`'s tests green.

## 11. Stage 4 (2026-12-09): an app's own API as an offering

The row "an app's own API" of §2, so far "named, later". Jörg chose it as the
next step on 2026-12-09.

### 11.1 What exists, and what is missing

Most of it is built already, for other reasons:

- **Machine principals and keys** (RFC-0027): a principal of kind `machine`
  with no password, keys `oaapk_<id>_<secret>` with roles, expiry and
  **`instance`** -- a key limited to one instance is refused on every other
  one (D5 there). Identity's `/verify` checks it on every route of every
  site, the external ones included.
- **The brake** (RFC-0010 reused) per key id and per client.
- **Coupling** `platform-key` (RFC-0136): a ticket that hands a key for a
  principal that exists once.
- **An app's MCP door** (`mcp:`, manifest 0.11, RFC-0073): it answers as the
  principal the platform passes through, with the rights of the site. A
  machine principal is such a principal.

So a partner could call an app's REST today: a machine principal and a key
limited to the instance. What is missing makes the difference between "it
works" and "an offering":

1. **The platform does not know which paths are the API.** A key limited to an
   instance reaches **the whole app**, its pages included. That is more than
   an integration needs, and RFC-0027 §3.8 already says that the reach of a key
   is what bounds it.
2. **Nobody counts.** `last_used` is kept per hour, nothing else.
3. **No limit per subscription.** The brake only counts failures.
4. **No description.** The page „Schnittstellen“ cannot list an app's API,
   and a partner gets no OpenAPI.

### 11.2 The manifest declares the API (manifest 0.30)

```yaml
apis:
  - name: docs                 # [a-z][a-z0-9-]{1,30}, unique in the app
    title: Hilfe lesen         # German, as the portal shows it
    path: /api/v1              # a prefix under one of the app's routes, never "/"
    openapi: api/openapi.json  # optional: a file in the package, OpenAPI 3.x
    writes: false              # optional: true if any operation writes
```

- At most four entries. `path` must lie under a route with roles: not under a
  `public` route and not under one marked `may_be_public` -- a route without
  sign-in has no subscription to count (§3 rule 3).
- `openapi` is a **file in the package**. The node copies it at install, as
  it copies docs (RFC-0094), and the portal shows it without asking the app.
  The document is reviewed with the package, like everything else in it.
  The platform fills in `servers` from the instance's addresses when it shows
  the document; the file names only paths.
- The existing `mcp:` door is the offering's MCP face. No second declaration.
- The top-level key `openapi` stays reserved for I-39 (REST or OData as MCP
  tools), as RFC-0073 D1 decided.

### 11.3 A subscription is a key limited to paths

A subscription to an app is an **app client**: a machine principal of the
tenant, made by the portal, with **one key** that carries `instance` and, new,
**`paths`** -- the prefixes of the chosen APIs and, if chosen, the MCP door.

- `/verify` refuses a key with `paths` on every request whose path (the
  gateway's `X-Forwarded-Uri`) does not lie under one of them: `403
  insufficient_scope`, with the sentence naming the prefixes. Without a
  forwarded path it refuses (fail closed, as for `instance`).
- The prefix match is by whole segments: `/api/v1` covers `/api/v1` and
  `/api/v1/…`, never `/api/v10`. `..` and encoded slashes are refused before
  matching.
- Roles stay as RFC-0027: two ceilings, the principal's live roles at every
  call. The app checks them as it checks a person's.
- A key without `paths` behaves as before. Nothing in the field changes.

### 11.4 Usage and limit

- **Counting** at `/verify`, for keys with `paths`: per day, key, API name
  (or `mcp`), class (`read` for GET/HEAD, `write` otherwise) and result at
  the gate (`passed`, `refused`, `limited`), kept 400 days as D6. No paths
  below the prefix, no query, no body, no address. What the app answered is
  not seen there (§11.7 D12).
- **Limit** per key, default 120 calls per minute, set per client in the
  portal; above it `429` with a sentence and `Retry-After`, as D7.

### 11.5 Handover and the page

- Coupling kind **`app-client`** (RFC-0136): the portal makes the principal,
  the key with `instance` and `paths`, and a ticket. „Schlüssel sofort zeigen“
  stays possible, as D8.
- „Schnittstellen“ gets one row per app instance that declares `apis` (its MCP
  door, if any, is a second face of that row): its faces, its app clients with usage over 30 days and the last
  refusal in words. The OpenAPI is shown as a page at
  `/interfaces/app/<instance>/<api>/openapi` with a download, as for a gate.
- The client page gives ready configuration: the base address, the OpenAPI
  link, a `curl` line, and for the MCP door the entry for Claude Code, Claude
  Desktop and VS Code, with the key only as the variable `OAAP_APP_KEY`.

### 11.6 The first app

`help` already serves `/api/v1/search`, `…/products`, `…/docs/…`,
`…/topics` and `…/status`, all reading, and has an MCP door. It gets `apis`
with one entry and an `openapi.json`. `marketplace` (`/api/v1/assets`,
`…/reviews`, `…/releases`) follows when someone needs it.

Measured on `oaap-test` with a throwaway app client on `help`: the API passes,
a page of the app refuses, another instance refuses, the MCP door passes only
if chosen, the counts appear, the limit gives 429, the key revoked gives 401.

### 11.7 Decisions (decided 2026-12-09, all as recommended)

- **D9 Where the API is declared.** (a) `apis` in the manifest, with the
  OpenAPI as a file in the package; (b) the platform fetches the OpenAPI from
  the running app. *Recommendation: (a) -- reviewed with the package, shown
  without asking the app, and an app that does not answer still has a
  description.*
- **D10 Reach of a subscription key.** (a) only the declared prefixes and, if
  chosen, the MCP door; (b) the whole instance, as a key limited to an
  instance does today. *Recommendation: (a) -- the pages of an app are not an
  integration.*
- **D11 Who the partner is.** (a) a machine principal per partner and app
  instance, made by the portal; (b) one principal per partner across several
  apps. *Recommendation: (a) -- revoking one offering touches no other; (b)
  can follow when a partner really holds several.*
- **D12 Where the counting happens.** (a) at identity's check: passed,
  refused, limited -- what the app answered is not counted; (b) the gateway
  writes the key id into its access log and the counting reads the status
  there. *Recommendation: (a) now -- one place, no new log. (b) if billing
  ever needs the app's answers.*
- **D13 Limit.** (a) 120 per minute by default, changeable per client, as D7;
  (b) none until billing exists. *Recommendation: (a).*
- **D14 Handover.** (a) coupling `app-client`, showing the key at once stays;
  (b) only showing it. *Recommendation: (a), as D8.*
- **D15 The first app.** (a) `help`, reading only; (b) `marketplace`,
  reading and writing. *Recommendation: (a) -- small and reading only, on many
  tenants; writing is covered by the rule, not by a second app.*

## Deutsche Zusammenfassung

Ein Mandant gibt heute vieles nach außen, aber jedes auf einem eigenen Weg:
den Zwilling über `/twin/v1` mit einem Client-Schlüssel, das MCP-Gateway mit
eigenen Schlüsseln, Webhooks, Tore mit Tor-Zugängen und öffentliche Routen von
Node-RED. Jeder dieser Wege funktioniert. Es fehlt aber eine Stelle, an der
der Mandanten-Admin sieht, **wer draußen was darf und wie viel er getan hat**.

Dieser RFC nennt diese Stelle das **API-Tor nach außen** und arbeitet mit drei
einfachen Begriffen:

- **Angebot:** das, was hinausgeht.
- **Abo:** wer es nutzen darf. Jedes Abo hat einen Schlüssel, übergeben per
  Kopplung.
- **Nutzung:** was das Abo getan hat. Das ist die Grundlage für Kontingente und
  Abrechnung.

Den Anfang macht der **Zwilling**:

- **Stufe 1:** Neben der REST-Tür entsteht ein **MCP-Eingang**
  `/twin/v1/mcp`. Er nutzt denselben Schlüssel und hat genau dieselben Rechte:
  gebundene Typen, bei Partnern nur den freigegebenen Teilbaum, Schreiben nur
  für schreibende Clients. Dazu kommen lesende Werkzeuge, das Zählen der
  Aufrufe je Client und die Anzeige im Portal.
- **Stufe 2:** schreibende Werkzeuge, eine Ratenbegrenzung je Client und die
  Kopplungsart `twin-client`.
- **Stufe 3:** eine Portalseite **„Schnittstellen“** mit allen Angeboten. Dazu
  gehören Zwilling, Tore, die Sichten des MCP-Gateways und die öffentlichen
  Routen.

Der Umfang (§2) reicht weiter als ein übliches API-Gateway: MCP, Abos auf
Ereignisse, MCP-Server auf Basis von OpenAPI oder OData, gehostete Artefakte
für MCP Apps und Oberflächen aus annotierten Metadaten. Diese Punkte sind
benannt und folgen in eigenen RFCs. Interne Nutzung ist Beifang.

Entscheidungen D1–D8 (§9), am 08.12. alle wie empfohlen angenommen. Dazu Jörgs Regel:
Pfade in URLs bleiben englisch; im Portal bleiben die verständlichen deutschen
Begriffe (§9.1, Mehrsprachigkeit als I-93).

- **D1:** deutsche Begriffe im Portal.
- **D2:** Der MCP-Eingang läuft im Zwilling selbst. Ein Proxy über das
  MCP-Gateway bleibt zusätzlich möglich.
- **D3:** ein Schlüssel für REST, MCP und Ereignisse.
- **D4:** feste Beschreibungen der Werkzeuge.
- **D5:** Schreiben über MCP in Stufe 2, Stilllegen nur über REST.
- **D6:** Zählen je Tag, Client, Eingang, Operation und Ergebnisklasse, ohne
  Inhalte.
- **D7:** standardmäßig 120 Aufrufe pro Minute, im Portal änderbar.
- **D8:** Übergabe per Kopplung.

**Stand 08.12.:** Stufe 0 auf oaap-test gemessen: Der Weg über den externen
Namen trägt den Client-Schlüssel bis in den Zwilling. Stufe 1 ist gebaut und
gemessen (§10.2): `/twin/v1/mcp` mit neun lesenden Werkzeugen, die Zählung je
Client und die Anzeige auf der Seite *Integration*. Befund F1: Ein
Worker-Prozess behielt seine Zählung, bis ihn der nächste Aufruf erreichte.
Behoben mit einem Thread, der alle zehn Sekunden schreibt. Offen ist der
Test mit einem echten KI-Client (Szenario R42).

**Stufe 2, ebenfalls am 08.12. gebaut und gemessen (§10.3):** Ein schreibender
Client bekommt fünf schreibende Werkzeuge. Die Grenze je Client liegt
standardmäßig bei 120 Aufrufen pro Minute, REST und MCP zusammen, darüber kommt
429. Der Schlüssel wird mit der Kopplung `twin-client` übergeben. Gemessen über
den externen Namen mit einem Wegwerf-Client in `ws375`, 14 von 14 Punkten.
Zwei Befunde, beide behoben: Ein modellierender Client wie `sascha` hätte keine
schreibenden Werkzeuge bekommen (F2). Und `GET /mcp` antwortete ohne Schlüssel
mit 405 statt 403 (F3). Hinweis N1: Auf oaap-test hat `oaap-admin` nicht die
Rolle `user` und darf deshalb keinem Client einen Schlüssel ausstellen. Das ist
die bestehende Regel.

**Stufe 3, am 09.12. gebaut und gemessen (§10.4):** Die Portalseite
„Schnittstellen“ unter `/interfaces` zeigt alle Angebote eines Mandanten:

- den Zwilling mit Eingängen, Abos und Nutzung,
- die Tore,
- die Sichten der MCP-Gateways mit den Schlüsseln, die sie öffnen,
- die Routen ohne Anmeldung der Plattform.

Die OpenAPI-Beschreibung des Zwillings steht als lesbare Seite daneben,
wahlweise so, wie ein bestimmter Client sie sieht. Weil nur der Host die
Einrichtungstür eines Gateways öffnen darf, liest ein Auftrag die Sichten auf
Knopfdruck und legt einen Stand ab. Dafür nennt das MCP-Gateway ab 0.55.0 je
Sicht die gültigen Schlüssel, ohne Geheimnis. Gemessen in `ws375` mit
Wegwerf-Client und Wegwerf-Schlüssel, 22 von 22 Punkten. Zwei Befunde, beide
behoben: Jinja las `twin.keys` als Methode des Wörterbuchs (F4), und der Satz
zu „ohne Anmeldung“ war für Apps zu streng, die selbst prüfen (F5). Damit sind
alle Stufen dieses RFC gebaut. Offen bleiben die Szenarien R42 bis R44 für
Jörg.

**Nachtrag am 09.12., die OpenAPI eines Tors (§10.5):** Die Zeile „Tor“ aus §2 ist gebaut. Jedes
Tor beschreibt sich jetzt als OpenAPI, erzeugt aus seiner Feldliste. Das ist dieselbe Liste, gegen
die es jede Lieferung prüft. Ein Absender mit Schlüssel holt die Beschreibung unter
`/gate/<name>/template?form=openapi`; das Portal zeigt sie auf „Schnittstellen“ und „Tore“ und
bietet sie zum Herunterladen an. Gemessen am Tor `sap-support` in `vuebung` durch den Edge, mit
einem Wegwerf-Zugang, dessen Schlüssel den Messvorgang auf dem Knoten nie verlassen hat: 19 von 19
Punkten. Zwei Befunde, beide behoben. Das Beispiel der Beschreibung hätte die Prüfung des Tors nicht
bestanden, wenn das ref-Feld kein eigenes Beispiel hat (F6). Dieselbe Schwäche hat die alte Vorlage
`form=sample`; sie ist noch am selben Tag behoben (Referenz 0.1.499, `vorgaenge` 0.25.1, auf
`oaap-test` mit einem Wegwerf-Tor 7 von 7). Und ein unbekanntes Tor gab im Portal 500 statt 404 (F7).

**Stufe 4 am 09.12.: die eigene API einer App als Angebot (§11):** Die Zeile „App“
aus §2 kommt als Nächstes, so hat Jörg am 09.12. entschieden. Vieles davon gibt es schon:

- Maschinen-Benutzer und Schlüssel, die auf eine Instanz begrenzt sind (RFC-0027),
- die Bremse,
- die Kopplung `platform-key`,
- die MCP-Tür der Apps.

Ein Partner könnte die REST-Schnittstelle einer App also heute schon aufrufen. Dabei gibt es aber
vier Lücken:

- Der Schlüssel erreicht die **ganze App** samt ihren Seiten.
- Niemand zählt die Aufrufe.
- Es gibt keine Grenze je Abo.
- Es gibt keine Beschreibung.

Der Vorschlag schließt diese Lücken:

- **Manifest 0.30:** ein Abschnitt `apis` mit Name, Titel und Pfad-Präfix. Optional kommen eine
  OpenAPI-Datei im Paket und `writes` dazu. Das Präfix darf nur unter einer Route mit Anmeldung
  liegen.
- **Schlüssel mit `paths`:** Ein Abo-Schlüssel gilt nur für die gewählten Präfixe und, wenn
  gewählt, für die MCP-Tür, nie für die Seiten der App. Auf allen anderen Pfaden antwortet die
  Plattform mit 403.
- **Zählen und Grenze:** Die Identitätsprüfung zählt je Tag, Schlüssel, API, lesend/schreibend
  und Ergebnis am Tor (durchgelassen, abgewiesen, gebremst). Standardmäßig gelten 120 Aufrufe
  pro Minute.
- **Kopplung `app-client`** und eine Zeile je App auf „Schnittstellen“, mit OpenAPI-Seite und
  fertiger Konfiguration.
- **Erste App:** `help`. Sie hat schon `/api/v1` (nur lesend) und eine MCP-Tür.

Entscheidungen D9–D15 (§11.7), am 09.12. alle wie empfohlen angenommen:

- **D9:** Die API wird im Manifest erklärt, die OpenAPI liegt als Datei im Paket.
- **D10:** Der Schlüssel reicht nur bis zu den Präfixen.
- **D11:** ein Maschinen-Benutzer je Partner und Instanz.
- **D12:** Gezählt wird an der Identitätsprüfung, ohne die Antwort der App.
- **D13:** standardmäßig 120 Aufrufe pro Minute.
- **D14:** Übergabe per Kopplung.
- **D15:** `help` zuerst.

**Gebaut und gemessen am 09.12. (§10.6):** Referenz 0.1.500 und `help` 0.10.0 laufen auf
oaap-test. Gemessen an `vuebung-help` durch den Edge, mit zwei Wegwerf-Abos, deren Schlüssel den
Messvorgang auf dem Knoten nie verlassen haben: 21 von 22 Punkten.

- Die API antwortet, die Seiten der App, `/api/v10`, `..` und eine andere Instanz geben 403.
- MCP geht nur, wenn das Abo es gewählt hat.
- Die Grenze greift mit 429, gezählt wird mit Gründen.
- Das Portal zeigt die Karte „Apps“, die Seite der App und die Beschreibung mit der Adresse der
  Instanz.

**Befund F8**, nicht neu und nicht behoben: Wer ganz ohne Schlüssel kommt, wird wie überall auf die
Anmeldeseite weitergeleitet (303). Ein 401 gibt es nur bei fremder Herkunft. Eine Behebung wäre
ein 401 unter erklärten `apis`-Präfixen. Das liegt bei Jörg.

**F8 am 09.12. geschlossen** (Jörg: „Ja, 401 bauen“, Referenz 0.1.501): Das Gateway nennt der
Anmeldung auf der Route mit einem API-Präfix die Präfixe. Ein Aufruf ganz ohne Schlüssel bekommt
dort 401 mit einem Satz statt der Umleitung, ein Browser weiter die Anmeldeseite. Auf oaap-test noch
einmal gemessen: 24 von 24 über den Edge, am LAN-Port 401 und 303 wie erwartet.
