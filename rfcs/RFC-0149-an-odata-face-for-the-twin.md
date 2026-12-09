# RFC-0149: An OData Face for the Twin — the Service Built from the Tenant's Types

- **Status:** **Draft (2026-12-09)**: D1–D9 open (§9), nothing built.
- **Date:** 2026-12-09
- **Authors:**
  - Jörg, who stated the need on 2026-12-09: „Ein dynamischer OData Endpunkt, der sich an
    den verfügbaren Asset Typen aufbaut, wäre interessant für SAP Clients und dynamische
    Datenmodelle.“
  - Claude: inventory and design.
- **Depends on:**
  - `oaap.data.twin` 0.31: the door `/twin/v1`, integration clients, §2.40 lists, §2.41
    versions, §2.42 semantic IDs.
  - `oaap.data.model`: registry, value types, status.
  - RFC-0147: offerings, usage, limits.
- **Relates to:**
  - RFC-0147 §2 ("an MCP server modelled on … OData `$metadata`", named for later).
  - I-39 (REST/OData as MCP tools).
  - I-89 (UI from annotated metadata).

## Summary

The twin has a REST door (`/twin/v1`) with an OpenAPI per client. SAP clients and many
analytics tools do not speak this REST dialect. They speak **OData**: a service with
`$metadata`, entity sets, `$filter`, `$expand`, `$orderby` and paging. Examples are SAPUI5
and Fiori elements, SAP Integration Suite, SAP Analytics Cloud, ABAP OData consumers,
Excel and Power BI.

This RFC adds a second face to the same door: **`/twin/odata/v4/`**. The service is built
**per caller and at request time from the types it may read and write**. Each object type
becomes an entity type with its entity set. Each attribute of the type's groups becomes a
property. Each relation type becomes a navigation property. When a modelling client or an
app adds a type or a group, the next `$metadata` shows it, without a deployment.

It is the same principal, the same key, the same rights, the same counting and the same
limit as REST. The OData face maps every request onto the door's existing functions:
lists (§2.40), object reads, upsert, group writes, retire, status, versions as ETags. No
second write rule exists, and nothing can be reached that REST does not offer.

## 1. Motivation

- **SAP clients expect OData.**
  - Fiori elements builds a list report and an object page from `$metadata` and
    annotations alone.
  - SAP Integration Suite and SAP Analytics Cloud have OData connectors.
  - An ABAP system consumes OData through its client proxy.
  - Today each of them would need a hand-written adapter to `/twin/v1`.
- **Dynamic models.** The twin's model grows at runtime (modelling clients, app manifests,
  the portal's *Typ anlegen*). A generated, fixed service would lag behind. The OData
  service must follow the registry the way the OpenAPI per client already does.
- **The 0.31 groundwork is in place.**
  - Search across types, `any`, status filter, order and count (§2.40).
  - Versions with `If-Match` (§2.41).
  - Semantic IDs on groups and attributes (§2.42).
  These are exactly what `$filter`/`$search`/`$orderby`/`$count`, `@odata.etag` and
  vocabulary annotations need underneath.

## 2. What the service looks like

### 2.1 Address and documents

| Request | Answer |
|---|---|
| `GET /twin/odata/v4/` | service document: the entity sets this caller reads |
| `GET /twin/odata/v4/$metadata` | CSDL XML (and JSON CSDL with `$format=json`), built for this caller; with `ETag` = hash of the model it shows |
| `GET /twin/odata/v4/<Set>` | a collection (§2.3) |
| `GET /twin/odata/v4/<Set>(<guid>)` | one entity, `@odata.etag` = the object's version (§2.41) |
| `GET /twin/odata/v4/<Set>(<guid>)/<Nav>` | the objects a relation points to |

- The namespace is `OAAP.<tenant label>` and the container `Twin`.
- The tenant comes from the key, as on `/twin/v1`.

### 2.2 From the registry to CSDL

| Twin | OData |
|---|---|
| object type `t.acme.Pump` (tenant) or `Site` (app) | `EntityType Pump`, `EntitySet Pump` (short key; collision → D3) |
| object `id` | key property `ID` `Edm.Guid` |
| title, owner, created | `Title` `Edm.String`, `Owner` `Edm.String` (read-only), `CreatedAt` `Edm.DateTimeOffset` (read-only) |
| the client's own key | `ClientKey` `Edm.String`, needed on create (§2.5) |
| status (declared) | `Status` `Edm.String` (read-only), bound action `SetStatus(To, Reason)` |
| attribute of a group of the type | property (D2): `text` → `Edm.String`, `int` → `Edm.Int64`, `decimal` → `Edm.Decimal`, `bool` → `Edm.Boolean`, `date` → `Edm.Date`, `datetime` → `Edm.DateTimeOffset`, `enum` → `Edm.String` with allowed values as annotation, `ref` → `Edm.Guid` |
| periodic attribute | its current value as the property; the periods as a later navigation (stage 4) |
| relation type `from` → `to` | `NavigationProperty` (collection), its inverse when `title_inverse` exists |
| group not owned by the caller | its properties `Core.Computed` (read-only); `Core.Permissions` tell a UI |
| title, unit, semantic ID | `Common.Label`, `Measures.Unit`, and `Core.Description` or a custom term for the semantic IRI (D8) |

### 2.3 Query options mapped onto §2.40

| OData | Twin |
|---|---|
| `$filter` on properties: `eq ne gt ge lt le`, `and or not`, `in`, `contains`/`startswith` on strings, `Status eq '…'` | evaluated by one parser into the door's matching. AND/OR/NOT nest freely, because filtering already runs over the loaded groups. Unknown property → 400 with a sentence |
| `$search` | `q` (words, never personal attributes) |
| `$select` | which groups to load (`fields`) |
| `$orderby` | `Title`, `CreatedAt` asc/desc (others → 400 in stage 1, D6) |
| `$top`, `$skiptoken` in `@odata.nextLink` | `limit`, `cursor` |
| `$skip` | only together with the cursor (refused alone, D6) |
| `$count=true`, `/$count` | `count`, `count_exact` |
| `$expand=<Nav>` | one level in stage 2 |
| `?at=` (custom option) | the moment `at` (§2.18) |

### 2.4 Answers

- JSON per OData 4.01 (`odata.metadata=minimal`).
- Errors: `{"error": {"code", "message"}}`, with the door's sentence as message and the
  same HTTP code.
- `429` with `Retry-After` as on REST.

### 2.5 Writes (stage 3)

| OData | Twin |
|---|---|
| `POST /<Set>` with `ClientKey`, `Title`, properties | upsert by key (§2.24); properties go to the caller's own groups. A property of a group it does not own → 403 with the owner's name |
| `PATCH /<Set>(<guid>)` with `If-Match` | group writes, version check (§2.41) |
| `DELETE /<Set>(<guid>)` with `If-Match` | retire (§2.24) |
| `POST /<Set>(<guid>)/OAAP.SetStatus` | status (§2.27) |
| `$batch` | stage 4; maps onto the batch (§2.24), all or nothing |
| `X-CSRF-Token: Fetch` | answered with a token (D7); a bearer key cannot be sent by a foreign page, so the token is a courtesy for SAPUI5, not a protection |

## 3. What stays the same

- Principal `client:<label>`, scope `oaap.twin`, bindings, `reads`/`writes`/`models`.
- One write rule (§2.15): nobody overwrites anybody.
- Counting per client with a new face `odata` (§2.37).
- The one budget per minute shared with REST and MCP (§2.38).
- At the node's external name, only a client gets in. The gateway passes
  `/twin/odata/v4/*` exactly as it passes `/twin/v1/*`.
- Shares (RFC-0145): a share's client sees its subtree on this face too, through the same
  `Snapshot`.

## 4. Not in this RFC

- OData V2 (D1).
- Server-side aggregation (`$apply`).
- Deep insert.
- Delta links (the change feed exists; mapping it onto `@odata.deltaLink` is a later
  step).
- Media entities.
- An MCP server modelled on this `$metadata` (RFC-0147 §2 names it).
- Fiori launchpad integration.

## 5. Stages

| Stage | What | Measured by |
|---|---|---|
| 0 | A `$metadata` and one collection written by hand for one type on `oaap-test`, read by Excel/Power Query, by a SAPUI5 `ODataModel` V4 list, and by an SAP system (Jörg). The questions: V4 or V2 (D1), how auth reaches it (D5), CSRF (D7) | sentences in §10 |
| 1 | Read: service document, `$metadata` per caller, collections with `$filter`/`$search`/`$select`/`$orderby`/`$top`/`$skiptoken`/`$count`, single entity with `@odata.etag`, counting face `odata` | tests + oaap-test + Excel |
| 2 | Navigation from relations, `$expand` (one level), `SetStatus` | tests + oaap-test |
| 3 | Write: `POST`/`PATCH`/`DELETE` with `If-Match`, CSRF handshake; page *Schnittstellen* shows the OData address and a ready-made connection line | tests + oaap-test + SAPUI5 |
| 4 | Annotations for Fiori elements (`UI.LineItem`, `UI.SelectionFields`, `UI.HeaderInfo` from titles and groups), `$batch`, periods as navigation | a Fiori elements list report against `oaap-test` (Jörg) |

## 6. Security

- **No new principal and no new right.** Every request runs the door's function for the
  same caller, so the OData face cannot see more than REST.
- **`$metadata` names only what the caller reads.** It never lists another tenant's types
  or groups bound elsewhere, the same as the OpenAPI per client.
- **The `$filter` parser is a whitelist grammar.**
  - It has a depth limit (8) and a term limit (32).
  - It never builds SQL from input: filtering runs over loaded rows, as `where` does.
  - It has the same scan cap (20 000 objects) as §2.18.
- **`$expand` keeps the edge rule.** It is one level and limited to 2 000 related objects.
  A relation shows only when both ends are visible.
- **Personal attributes:** `$search` never searches them, as `q` does. Whether `$select`
  may name them follows the object read, see D4.

## 7. Implementation sketch

- A module `twin/odata.py` with three parts:
  - **CSDL from the registry:** the same inputs as `openapi_doc` and `model_doc`.
  - **A `$filter` parser** into a small expression tree. Its leaves reuse `parse_where`'s
    value typing.
  - **Request mapping:** onto `list_objects`, `Snapshot.obj`, `Door.upsert`,
    `write_group`, `retire`, `status`, and the versions of §2.41.
- Routes `/twin/odata/v4/…` in the twin's `app.py` under the same caller frame
  (`v1_read`, `v1_write`).
- No new dependency: CSDL is XML written with the standard library.
- The gateway: the external sites pass `/twin/odata/v4/*` like `/twin/v1/*`
  (`oaap.core.gateway`).

## 8. Open questions for stage 0

1. Which SAP client matters first: Fiori elements, Integration Suite, SAC, or an ABAP
   consumer? This decides V4 vs V2 and the annotations.
2. Can that client send a bearer header? SAP BTP destinations can, with an additional
   header. Excel needs Basic or anonymous. Or is Basic auth with the key as password
   needed?
3. Is a flat property list per type readable enough in Fiori, or are groups better as
   complex types (D2)?

## 9. Decisions (open)

- **D1 Version:** OData **V4 first**. V2 only if stage 0 shows that the first needed
  client cannot use V4. *Recommended:* V4.
- **D2 Groups as properties:**
  - (a) flat: each attribute is a property named by its attribute key (keys are
    node-wide, so no clash within a type; if two groups of one type use the same key,
    `<groupshort>_<key>`).
  - (b) one complex type per group, closer to an AAS submodel.
  - *Recommended:* (a) for stage 1, because SAP UIs and Excel handle flat properties
    best. (b) as a later option per client.
- **D3 Names:** entity set = the type's short key (`Pump`, `Site`). On a clash between a
  tenant type and an app type, the tenant type gets `<label>_<Key>`. *Recommended:* as
  written.
- **D4 Personal attributes:** in `$metadata` and `$select` as in the REST object read
  (the client reads them), never in `$search`. *Recommended:* as written.
- **D5 Authentication:**
  - (a) bearer only, as REST.
  - (b) bearer, and Basic with user = client label and password = key, for clients that
    cannot set a header.
  - *Recommended:* (a) in stage 1, and (b) only if stage 0 needs it. (b) puts the key in
    every request in a form that proxies log more often.
- **D6 Order and skip:**
  - `$orderby` on `Title` and `CreatedAt` only.
  - `$skip` only with the cursor.
  - *Recommended:* as written. Ordering on any property comes when §2.40 orders on
    attributes.
- **D7 CSRF:** answer `X-CSRF-Token: Fetch` with a random token, and accept writes
  without it. *Recommended:* as written (bearer keys are not sent by browsers on their
  own).
- **D8 Semantic IDs in `$metadata`:**
  - (a) a custom vocabulary term `OAAP.SemanticId`.
  - (b) `Core.Description`.
  - *Recommended:* (a), plus `Common.Label` from titles.
- **D9 Counting:** face `odata`. A `$batch` counts each inner request (it is that many
  door calls). *Recommended:* as written.

## 10. Measurement

(empty until stage 0)

## Deutsche Zusammenfassung

- **Worum es geht:** Der Zwilling bekommt neben REST eine zweite Oberfläche,
  **`/twin/odata/v4/`**. Sie baut sich für jeden Client zur Laufzeit aus den Typen auf,
  die er lesen und schreiben darf:
  - Jeder Objekttyp wird ein Entity-Typ mit Entity-Set.
  - Jedes Attribut seiner Gruppen wird eine Eigenschaft.
  - Jede Beziehung wird eine Navigation.
  Kommt ein Typ oder eine Gruppe dazu, zeigt das nächste `$metadata` sie, ohne neue
  Auslieferung.
- **Für wen:** SAP-Clients (Fiori elements, SAPUI5, Integration Suite, SAC, ABAP-Consumer)
  und Werkzeuge wie Excel und Power BI. Sie alle sprechen OData, nicht unseren REST-Dialekt.
- **Nichts Neues an Rechten:**
  - Es gelten derselbe Client, derselbe Schlüssel, dieselbe Zählung und dieselbe Grenze.
  - Jede Anfrage läuft über die Funktionen der REST-Tür: Liste, Lesen, Upsert, Gruppe,
    Stilllegen, Status, Version als ETag.
  - OData kann deshalb nie mehr als REST.
- **Was 0.31 dafür schon liefert:** Suche, mehrere Typen, Oder-Filter, Status, Sortierung,
  Zählung, Versionen und semantische IDs. Das ist genau der Unterbau für `$filter`,
  `$search`, `$orderby`, `$count`, `@odata.etag` und Annotationen.
- **Stufen:**
  - 0: Messung von Hand, mit dir an einem SAP-Client.
  - 1: Lesen.
  - 2: Navigation und `$expand`.
  - 3: Schreiben mit `If-Match`.
  - 4: Fiori-Annotationen und `$batch`.
- **Offen für dich (D1–D9):**
  - Vor allem V4 oder V2 und welcher SAP-Client zuerst.
  - Gruppen flach als Eigenschaften oder als komplexe Typen.
  - Ob ein Client ohne Bearer-Header Basic-Anmeldung mit dem Schlüssel braucht.
  - Empfehlung: V4, flach, nur Bearer, Stufe 0 klärt den Rest.
