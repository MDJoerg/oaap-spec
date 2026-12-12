# RFC-0150: OData Services as MCP Tools — One App Reads `$metadata`, the Person Reaches SAP as Themselves

- **Status:** **Accepted (2026-12-12)**. D1–D3 decided by Jörg on 2026-12-11, D4–D12 on
  2026-12-12 as recommended (§9). A first look at five services on a4h was measured on 2026-12-11 (§10). Stage 0 started
  2026-12-11: chain test, V2 annotation coverage, platform read as one person and the CSRF gap
  measured (§10.3); stage 0 done except a second person (moved to stage 1). Stage 1 (read) built 2026-12-12 as
  `oaap-apps/apps/odata-mcp` 0.1.0 (§10.4); not yet measured on the platform.
- **Date:** 2026-12-11
- **Authors:**
  - Jörg: the idea (I-39, 2026-11-02: „schauen wir uns auf jeden Fall an“), the direction of
    2026-12-11:
    - „V4 und V2 unterstützen“.
    - „Eigene App“.
    - „Erst einmal nur deployment als OAAP App, aber es könnte später tatsächlich
      erforderlich sein, die app auch standalone oder in anderen umgebungen zu deployen
      […] als Container in der SAP BTP mit vorgeschaltetem XSUAA SSO Service. Wir sollten
      uns das nicht verbauen.“
  - Claude: inventory, measurement, design.
- **Depends on:**
  - RFC-0065 / `oaap.ai.mcp-gateway`: keys, views, effect classes, schema check (A1), size cap
    (A2).
  - RFC-0073: apps as MCP sources (`mcp:` door, procedure I).
  - RFC-0066 / `oaap.net.destinations`: principal propagation, Form A.
  - RFC-0033: destinations and the connector.
- **Relates to:**
  - I-39 (REST and OData services as MCP tools). This RFC answers its five questions.
  - I-89 (mobile UIs from OData and RAP). §8 keeps its path open.
  - I-88 / RFC-0147 §2 ("an MCP server modelled on … OData `$metadata`", named for later).
  - RFC-0149 (the opposite direction: the twin *serves* OData).
  - RFC-0134 (SAP case with lead agent). It uses hand-made ABAP MCP tools for ERC today.

## Summary

Many SAP systems have dozens of OData services: Fiori apps run on them, and RAP creates one
with every service binding. Each MCP server for SAP is written by hand today, either inside
ABAP or as an external program.

This RFC adds an app, **`odata-mcp`**. An instance is bound to **one OData service (V2 or V4)
behind one destination**. The app reads the service's `$metadata` and annotations once. The
tenant administrator then **chooses** which entity sets, fields and operations become tools.
Nothing is exposed by default.

The app registers as an MCP source through its `mcp:` door (RFC-0073). The MCP gateway keeps
doing what it does: keys, views, effect classes, schema check and limits.

Every call reaches SAP **as the person**:

```
MCP client ─► gateway (key, view) ─► odata-mcp (procedure I: person + assertion)
           ─► connect (Form A: certificate for sap_user) ─► SAP OData ─► SY-UNAME = person
```

There is no technical user, so SAP authorizations, DCL and feature control stay where they are.

The core of the app knows neither OAAP nor BTP. Identity, backend access and configuration
are three small ports. OAAP is the first adapter. A standalone container with OIDC, or BTP with
XSUAA and the destination service, can follow without a rebuild (D3).

The normalized service model the app builds is the same input I-89 needs for masks. Stage 4
uses it for MCP Apps: a curated *task* becomes a tool for the agent and a mask for the human.

## 1. Motivation

- **Hand-made MCP servers do not scale.**
  - a4h alone has 136 V2 services and 82 V4 service groups (§10).
  - Every tool written by hand in ABAP (`zmcp2`) or outside duplicates what `$metadata`
    already says: entity sets, keys, types, labels, value helps, actions, restrictions.
- **The person must arrive in SAP.** The platform measured this on 2026-11-18: the chat
  reached a4h as JMUELLER through procedure P. An OData bridge must keep this. A shared
  service user would cost authorizations, audit and, with indirect use, licence clarity.
- **Annotations carry what a model needs.** On a4h, a RAP UI service ships 896–1 052
  annotations in `$metadata`: `Common.Label`, `Common.QuickInfo`, `UI.LineItem`,
  `UI.HeaderInfo`, value lists, `Core.OperationAvailable` and the
  `Capabilities.*Restrictions`. V2 services carry `sap:label`, `sap:filterable`,
  `sap:creatable` and similar attributes inline.
- **Raw OData is too big for a model.**
  - The four measured `$metadata` documents of real services weigh 42–183 KB.
  - A job-run row has 48 fields, an ERC incident row 75.
  - The application log has 178 863 entries.
  - Tools must therefore be curated, shaped and limited. A model cannot be handed the raw
    service.

## 2. The app

### 2.1 Instance and binding

- One instance = one service. Example instance names: `sap-joblog`, `sap-erc`, `sap-aipc`.
  Several services means several instances, each with its own view in the gateway (D12).
- **Binding to a destination** with the separate grant `principal_propagation` (RFC-0066
  §3.3). The instance knows only the destination name and the service path below it, for
  example `/sap/opu/odata4/sap/zui_erc_incident_o4/srvd/sap/zui_erc_incident_o4/0001/`. It
  never learns host, port or credential.
- **Version detection:** `$metadata` with `edmx:Edmx Version="1.0"` is V2 and `"4.0"` is V4.
  Both run through one parser into one normalized model (§3).

### 2.2 Curation (default deny)

- The app has its own page (an app UI, not only a CLI, because integrators have no CLI). It
  shows the service as a tree: entity sets → fields, navigation, operations. The tenant
  administrator ticks what becomes a tool.
- **Proposals from annotations:**
  - Default fields for search results come from `UI.LineItem` (V4) or the first *n*
    `sap:label` fields with `sap:filterable` (V2).
  - The title field comes from `UI.HeaderInfo`.
  - Operations are offered only where `Capabilities.*Restrictions`, `Core.OperationAvailable`
    or `sap:creatable/updatable/deletable` allow them.
  - Value-help entity sets (`…VH`) are proposed as hidden helpers, not as tools.
- **Each operation gets an effect class:**
  - `read` for search, get and functions.
  - `write` for create, update and actions.
  - `destructive` for delete and actions the administrator marks.
  The gateway's view uses these classes. A write tool is never `read` by default (lesson of
  CS 913).
- **Descriptions** come from labels and quick infos. They are foreign text in the model's
  context (RFC-0065 §4.2). The page shows each one before approval. The administrator may
  shorten it or override it.
- The approved set is stored as a **curation file** per instance (JSON, versioned). The app
  generates tools only from it. If `$metadata` later changes (§3.3), the page shows the
  difference. Nothing new is exposed until it is approved again.

### 2.3 Tools generated per approved entity set `E`

| Tool | OData | Effect | Notes |
|---|---|---|---|
| `e_search` | `GET E?$filter&$select&$orderby&$top&$skip&$count` | read | structured filter (§2.4); `top` ≤ limit (default 20, max 200); `$count` always |
| `e_get` | `GET E(key)` with optional `$expand` of approved navigations | read | all approved fields; long texts in full |
| `e_create` | `POST E` | write | required fields from `Nullable=false`/`sap:creatable`, computed ones omitted |
| `e_update` | `PATCH E(key)` with `If-Match` | write | reads the ETag first if the caller gave none |
| `e_delete` | `DELETE E(key)` with `If-Match` | destructive | |
| `e_<action>` | V4 bound action / V2 function import with `sap:action-for` | write or destructive | parameters become the input schema |
| `<function>` | V4 function or V2 function import (GET) | read | |

- **Names:** `<set>_<op>` in lower snake case, ≤ 64 characters, prefix configurable per
  instance (D4).
- **Input schema** from EDM types: `Edm.String` with `MaxLength` → `string` with `maxLength`;
  `Edm.Int*` → `integer`; `Edm.Decimal` → `string` with a pattern (precision; D9);
  `Edm.Date`/`DateTime*` → `string` with `format`; `Edm.Guid` → `uuid`; `Edm.Boolean` →
  `boolean`. Fixed value lists (`Common.ValueListWithFixedValues`, ≤ 50 entries) are read
  once and become `enum` with their texts in the description.
- **Results:** `structuredContent` holds the rows with the selected fields plus `@count`. The
  `content` text is a short table or line per row for clients without structured content.
  Strings longer than 1 000 characters are cut in `e_search` with a marker
  (`…[cut, 5509 chars, use e_get]`), never in `e_get`.
- **Errors:** OData error bodies, `sap-message` headers (V2) and `SAP__Messages` (V4) are
  returned as tool results with `isError: true` and the SAP text. A model can read a refusal
  and react, as RAP intends.

### 2.4 Filter for models

The model never writes `$filter` syntax. `e_search` takes:

```json
{ "filter": [ { "field": "Status", "op": "eq", "value": "N" },
              { "field": "LastSeen", "op": "ge", "value": "2026-12-01" } ],
  "search": "dump", "orderby": [ { "field": "LastSeen", "desc": true } ],
  "select": ["IncidentNumber", "Title"], "top": 20 }
```

- Fields only from the approved list and only if filterable (`sap:filterable`,
  `Capabilities.FilterRestrictions`).
- Operators `eq ne gt ge lt le in contains startswith`. They are compiled to the V2 dialect
  (`substringof`, `datetime'…'`) or the V4 dialect (`contains`, ISO literals) by the
  normalized model.
- Conditions are combined with AND; `in` covers the common OR. `search` maps to `$search` (V4)
  or `search=` (V2), only where the service allows it.
- Required filters (`sap:requires-filter`, `RequiredProperties`) are part of the input
  schema. The app also refuses with a readable sentence, so the model learns the rule
  instead of getting an SAP error.

### 2.5 Writes: CSRF (D6)

SAP Gateway expects `X-CSRF-Token` on every modifying request. The token is tied to the
session cookie. connect drops `Cookie`/`Set-Cookie` and never reuses a connection, because a
TLS session carries the person (RFC-0066, 0.5). **So writes through Form A do not work today.**
That is the one real gap of this RFC.

Options (D6):

- **(a) A token pair in connect.** The app sends the write with
  `X-OAAP-Csrf: fetch`. connect then runs `HEAD` with `X-CSRF-Token: Fetch` and the write
  inside **one** TLS connection for **one** person, keeps the cookie only between the two,
  and drops it afterwards. No session outlives the call.
- **(b) A short cookie jar per (destination, person)**, for example 60 s. This saves one round
  trip per write, but it breaks "no reuse" and is harder to audit.
- **(c) CSRF off on the SAP side** for the service (`~CHECK_CSRF_TOKEN=0` in SICF). Not
  recommended: it changes the customer's system and its protection against foreign pages.

*Recommended:* (a). It is a change in `oaap.net.destinations` with its own measurement
(stage 2).

### 2.6 Draft-enabled RAP services

A V4 service with draft (AIPC: `IsActiveEntity`, `Edit`, `Activate`, `Discard`) needs care.

- Reads add `IsActiveEntity eq true` by default.
- Writes have two options (D10):
  - (a) Only through a non-draft Web API binding of the same BO, where there is one (AIPC has
    `ZAPI_AIPC_PROJECT_O4`).
  - (b) The app runs the draft cycle inside one tool call: `Edit` → `PATCH` draft →
    `Activate`. On a refusal it runs `Discard` and returns the messages.

*Recommended:* (a) first; (b) in stage 3. AIPC's own client (`tools/aipc_client.py`) is a
reference for the cycle.

## 3. The normalized service model

### 3.1 Content

One JSON per instance, written by the parser and read by the tool generator, the curation
page and, later, the mask renderer (§8):

- `entity_types`: key, properties (name, EDM type, max length, precision, nullable, label,
  quick info, computed, immutable, upper case, field control, text property, value list,
  multi-line), navigation (target, cardinality, containment/composition).
- `entity_sets`: type, restrictions (insert, update, delete, filter, sort, search, required
  filters), draft flags, `UI.LineItem`, `UI.HeaderInfo`, `UI.SelectionFields`,
  `UI.FieldGroup`/`UI.Facets` (kept for §8).
- `operations`: bound/unbound, binding set, parameters, return type, `OperationAvailable`.
- `source`: version (V2/V4), service path, `$metadata` hash, fetch time, language.

### 3.2 What the parser does not do

- It does not evaluate path expressions in annotations at runtime (for example dynamic field
  control per row). These are kept as data; the server decides at write time anyway.
- It does not merge annotation files that live in a Fiori app.
- **It does merge the gateway's annotation model of a V2 service** (stage 0, §10.3 item 3:
  41 of 110 V2 services on a4h keep UI annotations there, 31 of them only there). The catalog
  names the models of a service (`/IWFND/CATALOGSERVICE;v=2/Annotations` → `Services`); the
  parser reads each `…/Annotations(TechnicalName=…,Version=…)/$value` and merges it before
  the service's own `$metadata`, which wins on conflict. Without catalog access the model
  stays inline-only and the curation page says so.

### 3.3 Fetch and refresh

- `$metadata` is fetched when the administrator opens or refreshes the curation page, as the
  administrator. It is cached per instance and language (`sap-language`, D11).
- Runtime calls never wait for `$metadata`.
- A changed hash shows "service changed" on the page and in the instance's health (RFC-0142).
  Tools whose fields vanished are switched off until they are approved again.

## 4. Identity

- **Persons:** the gateway calls the app through procedure I. The app receives the person's
  six headers, among them `X-OAAP-User-Assertion` with `aud` = this instance. It copies the
  assertion onto its destination call (Form A). connect checks audience against the calling
  instance and issues the certificate for `sap_user`. A person without `sap_user` gets
  connect's readable refusal as a tool error.
- **Agents (D7):** procedure I produces assertions only for persons (`oaap.core.identity`
  §2.11). RFC-0134's agents reach SAP today through a gateway server entry with
  `propagate` and the agent's key (D10 there, `oaap machine propagate`). For an app source,
  this needs an assertion for a machine principal with `sap_user`.
  *Recommended:* persons only in stages 1–3; agents as their own stage using the existing
  agent assertion (`/platform/assertion`).
- **Never:** a fallback to a technical user, Basic credentials stored in the app, or a
  person's assertion reused for another person (the app keeps nothing between calls).

## 5. Ports: OAAP first, other places later (D3)

The core (`odata_mcp/core`) imports nothing from OAAP. Three ports carry the differences:

| Port | OAAP adapter (stage 1) | Standalone container (later) | SAP BTP (later, unmeasured) |
|---|---|---|---|
| **Caller** — who calls, may they | `X-OAAP-*` headers after `/verify`, procedure I | OIDC bearer validated against a configured issuer | JWT from XSUAA via an approuter |
| **Backend** — how to reach the service as the caller | connect with Form A (`X-OAAP-User-Assertion`) | direct URL with a configured method (Basic for a test system, OAuth2 SAML bearer, client certificate) | destination service + connectivity proxy; principal propagation through Cloud Connector |
| **Store** — curation file, model cache | instance storage, curation page in the app | a mounted volume | a mounted volume or a BTP service |

- MCP transport (Streamable HTTP, stateless) is the same everywhere.
- The test suite runs the core against fake ports. A second adapter is a new file, not a
  change in the core.
- In stage 1 the BTP column only checks that the port shapes fit. That XSUAA and the
  destination service fit these shapes is an assumption from documentation, not measured.

## 6. Security

- **Default deny.** No tool exists before the administrator approves it. Approval is per
  operation and is versioned.
- **Effect classes** per tool reach the gateway's view. Writes and deletes are never `read`.
- **No query injection.** Field names come from the approved list. Values are typed and
  escaped per dialect. The app never forwards raw `$filter`, `$expand` or URL fragments from
  a client.
- **Limits:** `top` max 200; `$expand` one level and only approved navigations; answer size
  cap in the app (default 256 KB) below the gateway's A2; time limit per SAP call (default
  30 s). A cut is always visible, never silent.
- **Foreign text:** labels and quick infos are shown before approval and can be overridden
  (RFC-0065 §4.2). Field *values* are data and are never interpreted.
- **Audit:** per call the instance, tool, person (UUID), SAP user (from connect's line), HTTP
  status and duration. No field values by default.

## 7. Not in this RFC

- Exposing OData to the outside: that is the twin's OData face (RFC-0149) or the API gate
  (RFC-0147).
- REST/OpenAPI services as MCP tools (the other half of I-39). The model in §3 is built so
  that an OpenAPI parser can feed it later; this RFC does not write that parser.
- `$batch` for writes, change sets, delta queries, media streams (`Edm.Stream`) beyond reading
  a link.
- MCP inside ABAP. Jörg pursues it separately.

## 8. Toward I-89: tasks and masks

I-89 wants, from the same metadata, a mobile mask, an MCP tool and an MCP App in the chat
("the task as a contract"). This RFC keeps that path open in three ways:

1. **The normalized model keeps the UI annotations** (`HeaderInfo`, `LineItem`,
   `FieldGroup`, `Facets`, `MultiLineText`, value lists). In stages 1–3 they only feed
   proposals. A renderer finds them later without a second parser.
2. **A task is a curated object above the generated tools.** It names an entity set, a field
   subset with order, defaults and required fields, and one final operation (create, update
   or action). The app derives from it:
   - an MCP tool `task_<name>` with exactly those fields: the agent pre-fills it;
   - an MCP App resource `ui://<instance>/task/<name>` (stage 4): the human checks and
     confirms in a mask. Only the confirmation triggers the write.
3. **Markdown and nesting.** AIPC's `Document.Content` is Markdown (5 509 characters in the
   measured row) below `Project` → `Document` → `Revision`. Fiori elements shows this poorly.
   A mask can render Markdown and nested lists, so AIPC is the measurement service for
   stage 4.

The UI configuration format itself stays neutral and outside this RFC (I-89: own repository,
English, no platform terms). `odata-mcp` is a host for that format, next to the ABAP host and
a container host.

## 9. Decisions

### Decided (Jörg, 2026-12-11)

- **D1 Versions:** V2 and V4, both from the start, through one normalized model.
- **D2 Form:** an own app (`odata-mcp`), not a new server kind inside the MCP gateway. The
  gateway stays generic and sees the app like any other source.
- **D3 Deployment:** an OAAP app first. The core stays free of OAAP through the ports of §5,
  so that a standalone container or a BTP container with XSUAA can follow.

### Decided (Jörg, 2026-12-12: „ja, wie empfohlen“)

- **D4 Tool names:** `<set>_<op>` without a prefix; the view already separates instances. A
  prefix can be set on the curation page.
- **D5 Curation place:** the app's own page, linked from the instance page.
- **D6 Writes and CSRF:** (a) a token pair in connect: fetch and write in one TLS connection
  for one person, the cookie kept only between the two (§2.5). Stage 0 confirmed the gap
  (§10.3).
- **D7 Agents:** persons first; agents get a stage of their own (stage 5).
- **D8 Search defaults:** `UI.LineItem` when it exists, else key + title + 5 labelled fields;
  always editable.
- **D9 Decimals:** `Edm.Decimal` as JSON string (exact), with the scale in the description.
- **D10 Draft writes:** (a) only through a Web API binding first; (b) the draft cycle in the
  app in stage 3.
- **D11 Language:** `sap-language` fixed per instance, English default.
- **D12 One service per instance:** yes: clearer grants, health and limits.

## 10. Measurement

### 10.1 First look on a4h (2026-12-11, Claude)

**Setup:** read only, as JMUELLER with Basic over HTTP :50000. This is the access of the AIPC
project, **not** the platform path. It shows what the services offer, not that Form A carries
them.

Catalogs: 136 V2 services (`/IWFND/CATALOGSERVICE;v=2`) and 82 V4 service groups
(`/iwfnd/config/…/catalog/0002/ServiceGroups`).

| Service | Kind | `$metadata` | Sets | Ops | Annotations | Rows (count) | First page |
|---|---|---|---|---|---|---|---|
| `APL_LOG_MANAGEMENT_SRV` (Application Logs) | V2, SAP standard | 42 KB | 9 | 0 | `sap:*` inline, 3 `UI.LineItem`, 7 `ValueList` | 178 863 logs | 0.8 s, 18 fields |
| `APJ_JOB_MANAGEMENT_SRV` (Application Jobs) | V2, SAP standard | 138 KB | 41 | 13 function imports (`ScheduleJob`, `CancelJob`, `RestartJob`, `CopyJob` …) | `sap:*` inline, 5 `ValueList` | 2 894 runs, 21 templates | 1.0 s, 48 fields |
| `ZUI_ERC_INCIDENT_O4` (Error Center) | V4 RAP UI, no draft | 159 KB | 13 | 13 bound actions with parameters, 1 function | 896 (`Label`, `QuickInfo`, `LineItem`, `HeaderInfo`, `MultiLineText` …) | 378 incidents | 1.0 s, 75 fields |
| `ZUI_AIPC_PROJECT_O4` (AIPC) | V4 RAP UI, draft | 183 KB | 25 | 13 (`Edit`, `Activate`, `publish`, `importDocument` …) | 1 052 (`LineItem`, `Chart`, `FieldControl` …) | 42 active projects | 0.1 s, 33 fields |
| `ZAPI_AIPC_PROJECT_O4` (AIPC) | V4 Web API, draft | 111 KB | 19 | 13 | 678, no `UI.*` | 43 projects | 0.2 s; `$expand=_Document` gives Markdown `Content` of 5 509 chars |

**Findings:**

1. **Both standard services are enough to read.** "What failed last night" and "which jobs
   ended with errors" are covered. `APJ` also has the job actions for stage 2.
   - They are the services behind the Fiori apps *Application Logs* and *Application Jobs*.
     They are not released APIs, and on a4h they are registered under Z aliases
     (`ZAPL_…`, `ZAPJ_…`).
   - That is fine for measuring. For customers, a released API from the SAP Business
     Accelerator Hub is the better contract; to be checked per release.
2. **V4 RAP UI services carry rich annotations inline. Web API bindings do not carry `UI.*`.**
   For tool proposals the UI binding is better; for writes without draft the Web API binding
   is (D10).
3. **Curation is necessary, not optional.** There are 41 sets in one service, 48–75 fields
   per row and 178 863 log entries.
4. **ERC has hand-made MCP tools today** (`zmcp2/erc`, RFC-0134). Generating tools from
   `ZUI_ERC_INCIDENT_O4` and comparing them with the hand-made ones is the fairest test of
   this RFC.

### 10.2 Proposed measurement services

| Stage | Service | Why |
|---|---|---|
| 1 | `APL_LOG_MANAGEMENT_SRV` | V2, small, standard, huge data → limits and required filters |
| 1 | `ZUI_ERC_INCIDENT_O4` | V4, rich annotations, compared with the hand-made `zmcp2/erc` tools |
| 2 | `APJ_JOB_MANAGEMENT_SRV` | V2 function imports as actions, effect classes (`CancelJob` = destructive) |
| 2 | `ZUI_ERC_INCIDENT_O4` actions | V4 bound actions with parameters (`setPriority`, `assignToMe`) |
| 3–4 | `ZAPI_AIPC_PROJECT_O4` / `ZUI_AIPC_PROJECT_O4` | draft, composition, Markdown → I-89 masks |

### 10.3 Stage 0

1. **The platform path.** An instance on `oaap-test` or in bec, bound to `sap-a4h` (HTTPS
   :50001, Form A), reads `APL…/$metadata` and three rows as two persons. The question: which
   SAP user does each get? First check `RZ11 login/certificate_mapping_rulebased` (it is lost
   after a restart).
2. **The CSRF gap.** A harmless write chosen by Jörg, sent through connect, is expected to
   fail. That confirms D6 before anything is built.
3. **Annotation coverage of V2.** How many V2 services on a4h have UI annotations only outside
   `$metadata`?

**Measured 2026-12-11 (Claude):**

- **Item 1, prerequisite:** `oaap destination check sap-a4h --tenant bec` on oaapx01: all five
  links hold (reachable, pin, CA trusted, certificate mapped, `OAAP_CHECK` 200). The
  rule-based mapping is active, so no RZ11 visit is needed now.
- **Item 1, platform read as one person:** `oaap-lab/sso-probe` 0.2.0 as instance
  `bec-bec-ssoprobe` in bec on oaapx01, bound to `sap-a4h` with `--propagate`. Jörg signed in
  as `bec.jmueller`; connect issued a certificate for backend user `JMUELLER` (audit
  `destination.propagation.issue`). Results:
  - `start_up`: 200, signed in as `JMUELLER`.
  - `ApplicationLogOverviewSet?$top=1&$inlinecount=allpages`: 200, `__count` 179636, 228 ms.
  - `$metadata`: **406**, because the probe sent `Accept: application/json`. The tool must
    ask for `application/xml` on `$metadata`.
  - The payload carries **absolute backend URLs** (`__metadata.uri`, `__deferred.uri`:
    `https://DEMO.BRANDEIS.DE:50001/…`). The tool must not hand them to the model as
    links to follow; it strips them or maps them to tool arguments (same for `__next` and
    `@odata.nextLink`).
  - Together with the chain test (`OAAP_CHECK`), two different backend users came out of
    two different callers on the same destination. A second *person* with different
    `sap_user` and different authorizations is **not measured yet**; it moves to stage 1
    (a test person in bec, e.g. one with `sap_user` `ERC_SPZ_LEAD`).
- **Item 2, the CSRF gap: confirmed.** The write that cannot change anything is a `POST` to
  a name the service does not have. 403 means the CSRF check refused; 404 means CSRF passed
  and only routing failed. Same three steps for V2 `APL_LOG_MANAGEMENT_SRV` and V4
  `ZUI_ERC_INCIDENT_O4`:

  | Step | Direct, Basic, no cookie | Direct, Basic, with cookie | Through connect (Form A, `bec.jmueller` → `JMUELLER`, `sso-probe` 0.3.0) |
  |---|---|---|---|
  | `POST` without token | 403 | 403 | 403 |
  | `GET` with `X-CSRF-Token: Fetch` | 200, token | 200, token | 200, token (24 chars); no `Set-Cookie` reaches the app |
  | `POST` with that token | 403 (V4: "CSRF token is invalid") | **404** | **403** (V4: "CSRF token is invalid") |

  - The token is bound to `SAP_SESSIONID_<SID>_<client>` alone; `MYSAPSSO2` or
    `sap-usercontext` alone do not carry it. Two fetches without cookie give two different
    tokens, so a4h has no stateless token. connect passes `X-CSRF-Token` both ways but drops
    `Cookie`/`Set-Cookie` and closes every connection (§2.5), so writes through Form A fail
    today, as expected. D6 stands; (a) keeps fetch and write in one connection with the
    cookie only between them.
  - **Reads are touched too:** a V2 `$batch` holding only `GET`s needs no token (202), but a
    V4 `$batch` holding only a `GET` does (403 "CSRF token is missing"). Until D6 is built,
    the tool reads V4 with single `GET`s, never with `$batch`.
- **Item 3, V2 annotation coverage** (read only, Basic as JMUELLER; catalog + every
  `$metadata` + every annotation model):

  | V2 services in the catalog | 136 |
  |---|---|
  | `$metadata` readable | 110 (26 answer 500: backend or provider missing) |
  | annotation models in the catalog | 72, linked to 47 services |
  | UI annotations only inline | 21 |
  | UI annotations only in the annotation model | **31** |
  | both | 10 |
  | no UI annotations | 48 |
  | `sap:label` present | 104 of 110 |

  - The models are the `…_VAN` models of CDS-based V2 services (`@OData.publish`, SEGW with
    CDS reference).
  - Inline terms use either the alias `UI.` or the full `com.sap.vocabularies.UI.v1.`; the
    parser must resolve both. `APL…` (3 `LineItem`) and `APJ…` (1) are inline-only.
  - Labels are nearly everywhere; UI annotations are not. For V2, tool descriptions rest on
    `sap:label`/`sap:quickinfo`; default columns (D8) fall back to key + title + 5 labelled
    fields in 48 of 110 services.
  - Consequence: §3.2 now merges the gateway annotation model.

### 10.4 Stage 1: built (2026-12-12, Claude)

`oaap-apps/apps/odata-mcp` 0.1.0, standard library only. The core (`odata_mcp/`) imports
nothing from OAAP; `oaap_adapter.py` is the first adapter of the three ports (§5).

- **Parser:** V2 and V4 into one model; aliases (`SAP__common`, `SAP__UI`, full namespaces)
  resolved to `Common.`, `UI.` …; V2 `sap:*` attributes and associations; V2 annotation models
  from the catalog merged first, the service wins (§3.2). The catalog names a service by
  `Title`; `ServiceCollection('<ID>')/Annotations` lists its models.
- **Curation page** (tenant_admin/admin): `$metadata` read as the administrator; tree of sets
  with fields, columns, navigations; value helps folded; writing operations shown, not
  offered. Saved as `curation.json` with revision and person. A changed `$metadata` hash shows
  „Dienst geändert“ on the page and `service_changed` in `/healthz`; sets with vanished fields
  are switched off.
- **Tools:** `<set>_search`, `<set>_get` (optional `$expand`, one level, ≤ 50 rows),
  reading functions (V2 `GET` function imports, V4 unbound and bound functions). All
  `readOnlyHint: true`. Structured filter compiled per dialect; values type-checked; raw
  `$filter`/`$expand` refused. Draft sets read `IsActiveEntity eq true`. V4 with
  `IEEE754Compatible=true` (D9). No `$batch`, no cookie.
- **Results:** `structuredContent` plus the same JSON as text; no `__metadata`, `__deferred`,
  `@odata.*`, `__next`; V2 `/Date()/` as ISO; search cuts texts at 1 000 characters with a
  marker; answer cap 256 KB, visible. SAP errors (V2/V4 JSON, XML, `sap-message`) and
  connect's refusals come back as readable tool results.
- **Audit:** `/data/calls.jsonl` per call: tool, person id, status, duration; no values.
- **Tests:** `test_core.py` 93 checks against fake ports (plus the five real a4h `$metadata`
  documents of §10.1 when given), `test_app.py` 26 checks end to end with a fake destination
  that checks the assertion. `check-store`, `check-shared`, `check-design` green.
- **Core against a4h directly** (Basic as JMUELLER, read only, not through the platform):
  `APL…` search with the required filter `SearchDatetime` 200; `in` on `Severity` 200;
  `ZUI_ERC_INCIDENT_O4` search with `in`/`orderby`/`$search` 200, `get` with
  `$expand=_Occurrence` 200, the bound function `getMyPseudonym` 200; `APS_OM_LOGO_SRV`
  (V2) took `HeaderInfo` and `LineItem` from its annotation model.

**Open for stage 1:** the measurement on the platform (an instance in bec at `sap-a4h`
with `APL…` and `ZUI_ERC…`, through the MCP gateway as a person); the second person (§10.3);
generated against hand-made ERC tools.

## 11. Stages

| Stage | What | Measured by |
|---|---|---|
| **0** | §10.3 by hand: platform path, CSRF gap, V2 annotation coverage | sentences in §10 |
| **1** | Read: parser V2+V4 → normalized model; curation page; `e_search`/`e_get`/functions; limits; `mcp:` door; procedure I + Form A; ports with the OAAP adapter and fakes | tests; oaap-test or bec with `APL…` and `ZUI_ERC…`; generated vs hand-made ERC tools |
| **2** | Write: CSRF pair in connect (D6); create/update/delete with ETag; actions and function imports; messages as tool results; effect classes | tests; `APJ…` (e.g. copy a job), ERC actions on test incidents |
| **3** | Value-help tools, draft cycle (D10 b), `$expand` reads, Markdown fields | `ZAPI/ZUI_AIPC…` |
| **4** | Tasks (§8): `task_*` tools and MCP App masks from the neutral I-89 format | a mask in the chat for an AIPC document or an ERC solution |
| **5** | Agents (D7) | an RFC-0134 agent with its own SAP user through `odata-mcp` |
| later | standalone adapter (OIDC + direct backend); BTP adapter (XSUAA, destination service) | a container outside OAAP against a4h |

## Deutsche Zusammenfassung

- **Worum es geht:** Eine neue App **`odata-mcp`** macht aus einem OData-Dienst (V2 oder V4)
  MCP-Tools. Je Instanz ein Dienst hinter einer Destination.
  - Die App liest `$metadata` samt Annotationen.
  - Der Mandantenverwalter hakt auf einer Seite der App an, welche Entitätsmengen, Felder und
    Operationen Tools werden. Ohne Freigabe gibt es kein Tool.
  - Die App meldet sich über ihre `mcp:`-Tür beim MCP-Gateway an. Schlüssel, Sichten,
    Wirkungsklassen und Grenzen bleiben im Gateway.
- **Als Person bis ins SAP:**
  - Das Gateway ruft die App mit Verfahren I. Die App gibt die Zusicherung an die
    Destination weiter (Form A), und connect stellt das Zertifikat für `sap_user` aus.
  - Damit gelten die Berechtigungen, die DCL und die Feature Control des SAP-Systems. Einen
    technischen Benutzer gibt es nicht.
- **Für Modelle zugeschnitten:**
  - Filter kommen als Liste `{Feld, Operator, Wert}`. Die App übersetzt sie in V2- oder
    V4-Syntax, nur für freigegebene, filterbare Felder.
  - Die Standardspalten kommen aus `UI.LineItem`.
  - Grenzen: höchstens 200 Zeilen, lange Texte in der Suche gekürzt (sichtbar markiert),
    SAP-Meldungen als lesbarer Tool-Fehler.
- **Die eine echte Lücke ist Schreiben.** SAP verlangt ein CSRF-Token, das an ein
  Sitzungs-Cookie gebunden ist. connect behält heute keine Sitzung. Vorschlag D6 (a): connect
  holt Token und schreibt in **einer** Verbindung für **eine** Person und verwirft danach
  alles.
- **Später auch außerhalb von OAAP:** Der Kern kennt weder OAAP noch BTP. Drei kleine
  Anschlüsse (Aufrufer, Backend, Ablage) machen den Unterschied. OAAP ist der erste;
  Standalone mit OIDC und BTP mit XSUAA und Destination Service können folgen. Für die BTP
  ist das eine Annahme aus der Doku, nicht gemessen.
- **I-89 mitgedacht:**
  - Das normalisierte Modell behält die UI-Annotationen.
  - Eine *Aufgabe* (Felder, Vorgaben, eine Operation) ergibt ein Tool für den Agenten und ab
    Stufe 4 eine Maske als MCP App für den Menschen. Erst die Bestätigung schreibt.
  - AIPC mit Markdown und Verschachtelung ist dafür der Messdienst. Das Format selbst bleibt
    neutral außerhalb von OAAP.
- **Heute gemessen (nur lesend, als JMUELLER mit Basic, nicht über die Plattform):**
  - Die Standarddienste für Application Logs (V2, 9 Mengen, 178 863 Logs) und Application
    Jobs (V2, 41 Mengen, 13 Funktionen wie `ScheduleJob` und `CancelJob`) reichen zum Lesen,
    Jobs auch für Aktionen.
  - Sie sind aber die internen Dienste der Fiori-Apps, keine freigegebenen APIs.
  - `ZUI_ERC_INCIDENT_O4` (V4, 13 Aktionen, 896 Annotationen) erlaubt den Vergleich mit den
    handgeschriebenen ERC-Tools aus RFC-0134.
  - AIPC liefert Draft, Verschachtelung und Markdown (5 509 Zeichen in einem Dokument).
- **Entschieden (11.12.):** V2 und V4 (D1), eigene App (D2), zuerst als OAAP-App mit offenem
  Kern (D3).
- **Entschieden (12.12., „ja, wie empfohlen“), RFC damit Accepted:**
  - D4 Werkzeugnamen `<menge>_<op>` ohne Präfix, Präfix auf der Auswahlseite einstellbar.
  - D5 Auswahlseite in der App, verlinkt von der Instanzseite.
  - D6 Schreiben: connect holt Token und schreibt in einer Verbindung für eine Person (a).
  - D7 erst Personen, Agenten in Stufe 5.
  - D8 Standardspalten aus `UI.LineItem`, sonst Schlüssel, Titel und 5 beschriftete Felder.
  - D9 Dezimalzahlen als Text, Nachkommastellen in der Beschreibung.
  - D10 Draft zuerst nur über ein Web-API-Binding, Draft-Zyklus in Stufe 3.
  - D11 Sprache fest je Instanz, Standard Englisch.
  - D12 ein Dienst je Instanz.
- **Stufe 0 (11.12.):**
  - Kettentest `sap-a4h` in bec hält in allen fünf Gliedern; die regelbasierte Zuordnung in
    a4h ist aktiv.
  - V2-Annotationen: Von 110 lesbaren V2-Diensten haben 31 ihre UI-Annotationen **nur** im
    Annotationsmodell des Gateways (`…_VAN`), 21 nur inline, 10 beides, 48 keine.
    `sap:label` haben 104. Folge: Der Parser liest das Annotationsmodell aus dem Katalog mit
    (§3.2 geändert).
  - Lesen über die Plattform als eine Person hält: Als `bec.jmueller` kam der Aufruf als
    `JMUELLER` in SAP an, die Datenabfrage lieferte 200 mit 179636 Einträgen. `$metadata` gab
    406, weil die Sonde JSON verlangte; das Werkzeug muss dort XML anfordern. Die Antworten
    enthalten absolute SAP-Adressen, die das Werkzeug nicht an das Modell weitergeben darf.
  - CSRF-Lücke bestätigt, mit einem POST an einen Namen, den es nicht gibt (403 = CSRF lehnt
    ab, 404 = CSRF ist durch; geschrieben wird nie). Direkt mit Cookie: 404. Durch connect als
    JMUELLER: Token kommt an, POST mit Token trotzdem 403, weil connect den Sitzungs-Cookie
    verwirft. Das Token hängt allein an `SAP_SESSIONID_…`. D6 (a) bleibt die Empfehlung.
  - Auch Lesen ist betroffen: V4-`$batch` braucht schon für ein reines GET ein Token, V2 nicht.
    Bis D6 gebaut ist, liest das Werkzeug V4 mit einzelnen GETs.
  - Offen: eine zweite Person mit anderem SAP-Benutzer (verschoben in Stufe 1).
- **Stufe 1 gebaut (12.12., nur lesend):** App `odata-mcp` 0.1.0 in oaap-apps.
  - Parser V2+V4 in ein Modell, V2-Annotationsmodelle aus dem Katalog, Auswahlseite für die
    Mandanten-Administration, Werkzeuge `<menge>_search`, `<menge>_get` und lesende
    Funktionen, alle lesend.
  - Filter als Liste, typgeprüft, je Dialekt übersetzt; keine SAP-Adressen, kein `$batch`,
    kein Cookie; Fehler als lesbare Sätze; Prüfspur ohne Werte.
  - 93 + 26 Tests grün; der Kern liest a4h direkt (Basic, lesend) für APL, ERC und einen
    V2-Dienst mit Annotationsmodell richtig.
  - Offen: Messung über die Plattform in bec (APL und ERC, als Person über das
    MCP-Gateway), zweite Person, Vergleich mit den handgeschriebenen ERC-Werkzeugen.
