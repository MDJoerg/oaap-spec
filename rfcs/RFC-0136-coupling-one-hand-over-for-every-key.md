# RFC-0136: Coupling — One Hand-Over for Every Key

- **Status:** **Accepted (2026-11-26)** — D1–D8 decided by Jörg one at a
  time, all as recommended (§9). **Stage 0 measured 2026-11-26 on oaap-test
  (§11)**: curl, Python and Node-RED 4.1 redeem; findings F1–F3. **Stage 1
  built and measured 2026-11-26 (§12)**: reference 0.1.386, identity 0.6.19,
  portal 0.3.66 -- on oaap-test through the edge; findings F4–F6. Not pushed,
  not rolled out. **Stage 2, first part (platform keys) built and measured
  2026-12-05 (§13)**: reference 0.1.459, identity 0.6.28, portal 0.3.90 --
  only on oaap-test. **Stage 2, second part (`fleet-node`) built
  2026-12-07 (§14)**: reference 0.1.486, tests. **Stage 2, third part
  (a destination from a coupling, across tenants and nodes) decided and
  built 2026-12-09 (§15)**: D9–D13 as recommended, reference 0.1.503.
- **Date:** 2026-11-26
- **Authors:** Jörg (the need, I-76: couplings — destinations, Node-RED, SAP,
  AI gateways in a cascade, across tenants and nodes — "angenehm aber sicher",
  one procedure for the whole platform, "auch so, dass eine App Schlüssel
  anfordern kann, auch eigene"; the model is the SAP BTP service key), Claude
  (design)
- **Depends on:** RFC-0027 (machine principals and API keys), RFC-0085 A3
  (fleet pairing, `OAAP-PAIR1`, the pattern this generalises), RFC-0135 (gates
  and their accesses, the first user), RFC-0062 (instance keys), RFC-0054
  (broker access), RFC-0033 (connector offers), RFC-0028 (terminal pairing)
- **Changes (when accepted):** identity (coupling tickets and their
  redemption), the portal (a coupling instead of a shown key, a page
  „Kopplungen“), the gateway (a redemption door on the tenant's place); later
  the manifest (`coupling`) and the fleet pairing on the same procedure

## Summary

Today a key is handed over by **showing it once** (RFC-0027, the gate page of
RFC-0135): a person copies a secret from a page into a mail, a chat, a ticket
or SM59. The secret then lives wherever it was pasted, for as long as it is
valid — 90 days for a gate access. The fleet already does it better
(RFC-0085 A3): a **pairing file** that carries no secret but a **one-time
code**, valid 15 minutes, with the server's certificate fingerprint; the
receiver redeems the code and only then gets its key.

This RFC makes that **one procedure for every key of the platform**:

- A **coupling** is a ticket: one line `OAAP-COUPLE1.<base64url>` (the same
  content as a JSON file and as a QR code) with the address, the kind, the
  target, the user name, the certificate fingerprint, the expiry of the
  ticket, links to ping and template — and a **redemption code**, never the
  secret.
- **Redeeming** (`POST /platform/couple/redeem`, on the address in the
  ticket) creates the key **at that moment** in identity and answers it once,
  with everything the receiver needs. The code works once and only within its
  window (15 minutes by default). A ticket that was redeemed, expired or
  revoked is worthless; one that leaked after redemption gives nothing.
- **Who redeems:** a program (Node-RED, another OAAP node, a script, an app)
  calls the door itself. A **person** (SAP, where SM59 takes only user and
  password) opens the ticket's short-lived **link** in a browser and sees the
  key once, to paste it — the same as today, but the key is born on that page,
  not when the administrator clicked, and the link dies after use.
- Every ticket and every redemption is **audited** and listed on a portal page
  „Kopplungen“ (issued by, for what, until when, redeemed when and from which
  address); an open ticket can be withdrawn.
- **Kinds:** stage 1 the gate access (RFC-0135); stage 2 platform keys
  (RFC-0027, page „Zugänge“) and the fleet pairing on the same procedure
  (`OAAP-PAIR1` stays readable); stage 3 a door for **apps**: an app declares
  `coupling` in its manifest and has the platform issue keys for its *own* API,
  which the platform holds, expires, revokes and checks.

## 1. Words

- **Coupling ticket** — what is handed over: no secret, a redemption code and
  the parameters. Text form `OAAP-COUPLE1.<base64url(JSON)>`.
- **Redemption** — the one call that turns a code into a key.
- **Window** — how long a ticket can be redeemed (default 15 minutes).
- **Kind** — what the key is for: `gate-access`, `platform-key`,
  `fleet-node`, `app-key` (stage 3).
- **Issuer** — the person (or, stage 3, the app) who made the ticket.

## 2. The ticket

```json
{"v": 1, "kind": "gate-access",
 "address": "https://bec.brandeis.de/gate/sap-support",
 "label": "SAP A4H 001", "user": "sap-support",
 "redeem": "https://bec.brandeis.de/platform/couple/redeem",
 "code": "c1_7Hq…(32 bytes base64url)",
 "until": "2026-11-26T19:15:00Z", "key_days": 90,
 "pin": "sha256 of the server certificate, only for a non-public address",
 "links": {"ping": "…/gate/sap-support",
           "template": "…/gate/sap-support/template?form=placeholders",
           "browser": "https://bec.brandeis.de/platform/couple/<uuid>"},
 "issuer": "bec.carl", "issued": "2026-11-26T19:00:00Z"}
```

- One content, three forms: the **line** (copy and paste, a mail wraps it —
  whitespace is ignored as in `fleet_pair.decode`), the **file** (`.json`,
  download and upload), the **QR code** (a phone, a second screen). The line
  is what the portal shows first.
- Nothing in it is a secret by itself: the code is worth something only
  within the window and only once. identity stores only its hash.
- `pin` is set when the address is not publicly trusted (an internal node, a
  self-signed gateway); the redeeming program checks the certificate against
  it, as `fleet_pair` does. For a public address the normal chain applies.
  After stage 0 (§11, F1) such a ticket carries **two** forms of the same
  trust: `pin` as `sha256//<base64 of the SHA-256 of the public key>` -- what
  `curl --pinnedpubkey` takes, and it survives a renewed certificate with the
  same key -- and `ca`, the server's certificate as PEM, for clients that
  cannot pin but trust a CA file (Node-RED's TLS configuration, SAP STRUST).

## 3. Redemption

`POST <redeem>` with `{"code": "…"}` (JSON or form field), no login:

- **valid code, in the window, not used** → `200` with the key and the
  parameters (`{"kind", "key", "user", "address", "expires", "label",
  "sm59": {…}}` for a gate access); the ticket is marked redeemed with time
  and caller address in the same transaction (a second call with the same
  code gets `410`);
- **expired, redeemed, withdrawn** → `410` with one sentence („Diese
  Kopplung ist abgelaufen oder schon eingelöst — bitte eine neue anfordern.“);
- **unknown code** → `404`, the same short sentence for every unknown code;
  failures count per caller address (the identity throttle), so guessing is
  bounded (and a 32-byte code is not guessed).

The **key is created at redemption**, not when the ticket is made: before,
there is nothing to steal; the principal (for a gate: `gate-<name>-<n>`) is
created with the ticket, inactive, and activated by the redemption — so the
page shows the access as „wartet auf Einlösung“ from the start.

**The browser link** (`links.browser`, a random UUID, same window): a page on
the tenant's place that shows the label, the target and a button „Schlüssel
jetzt erzeugen“ — only the click redeems (a link preview of a mail or chat
program must not use the ticket up). After the click: the key once, with the
SM59 parameters (as GATE_KEY_BODY today), and a note that the page cannot be
opened again.

## 4. Issuing

On the gate page (RFC-0135), „Zugang ausstellen“ becomes two buttons:
**„Kopplung erzeugen“** (default) and **„Schlüssel sofort zeigen“** (today's
way, kept for the administrator who stands at SM59 themselves). The coupling
shows the line, a download, a QR code and the browser link, with the window
counting down. The platform-key page (RFC-0027) gets the same in stage 2.

The window: 15 minutes by default; the issuer may choose up to 7 days for a
hand-over by mail to someone who will act later (D3). The key's own validity
(90 days for a gate) is separate and starts at redemption.

## 5. The page „Kopplungen“

Per tenant: open tickets (kind, target, issuer, window left, withdraw),
redeemed ones (when, from which address, which key — a link to the access),
expired ones (30 days). A server_admin sees every tenant. The tenant log
records `coupling.issue`, `coupling.redeem`, `coupling.withdraw`,
`coupling.refused` (with the reason, never the code).

## 6. Kinds and stages

| Kind | What redemption creates | Stage |
|---|---|---|
| `gate-access` | key limited to `oaap.gate:<tenant>/<gate>`, principal activated | 1 |
| `platform-key` | an RFC-0027 key with its scope and label | 2 |
| `fleet-node` | the node key of RFC-0085 A3 (today `OAAP-PAIR1` node code) | 2 |
| `twin-share` | the key of a partner's share client, scoped `oaap.twin`, redeemed by the partner's platform only (RFC-0145) | 2 |
| `twin-client` | the key of an integration client, scoped `oaap.twin`; the ticket names the twin's REST, OpenAPI and MCP (RFC-0147 §6, D8) | 2 |
| `app-key` | a key for an app's own API, held by the platform | 3 |

**Stage 3, the app door.** An app declares in its manifest

```yaml
coupling:
  issue: [app-key]          # the app may have keys for its own API issued
  scopes: [read, write]     # what such a key may be limited to
```

and gets a platform door `/platform/coupling/v1` with its instance key:
`issue` (a ticket for a key of this app, with a scope and a label; the
redemption creates the key in identity, limited to `app:<instance>:<scope>`),
`list`, `withdraw`, and `verify` (the app asks whether a presented key is one
of its own and which scope it has — or, simpler, the gateway checks it on the
app's site as it checks every key today, and the app gets the scope in a
header). The platform holds every key, so expiry, revocation and the audit
are one place for all apps (D7).

The coupling across tenants and nodes (an AI gateway in a cascade, a
destination to another tenant) is a `platform-key` ticket redeemed by the
other side's connector or destination; its form (who redeems on the
receiving node) is a stage-2 question, measured first. **Answered in §15:**
the receiving node redeems the ticket into a destination (D9).

## 7. Security

- No secret in the ticket; code stored as hash; one use; short window; the
  redemption is atomic; the key is born at redemption.
- Redemption is rate-limited per caller address; a refusal says the same for
  every unknown code.
- A ticket names its address; a ticket redeemed elsewhere does nothing (the
  code exists only on the issuing node).
- The browser link redeems only on a click (no prefetch, `POST`), and the
  page is `no-store`.
- Pinning where the address is not publicly trusted.
- Every step in the tenant log; the page lists what is open.

## 8. Relation to what exists

- `fleet_pair.py` (`OAAP-PAIR1`): the same idea for the fleet; stage 2 lets it
  produce `OAAP-COUPLE1` tickets of kind `fleet-node` and keeps reading
  `OAAP-PAIR1` (one node of the fleet may be older than the hub).
- RFC-0028 (terminal pairing), RFC-0033 (connector offers), RFC-0062
  (instance keys), RFC-0134 D10 (agent keys) keep their own forms for now;
  each is named in §6 when it moves.
- RFC-0135 §8 already said the coupling file "will plug in here".

## 9. Decisions

Each with a recommendation; to be decided one at a time.

- **D1 Form of the ticket.** (a) one line `OAAP-COUPLE1.<base64url(JSON)>`,
  the same content as a JSON file and a QR code (recommended — copy, file and
  phone carry one thing, as `OAAP-PAIR1`); (b) a JSON file only.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D2 Where the secret comes from.** (a) a one-time redemption code in the
  ticket, the key handed out at redemption (recommended — a leaked ticket is
  worthless after use or expiry); (b) the key in the ticket, encrypted with a
  passphrase that travels separately.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D3 Window.** (a) 15 minutes by default, the issuer may choose up to 7 days
  (recommended — a hand-over by mail to someone who acts tomorrow); (b) always
  15 minutes.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D4 When the key is born.** (a) at redemption, by identity; until then the
  access exists inactive, „wartet auf Einlösung“ (recommended — before
  redemption there is nothing to steal, also not on the platform); (b) at
  issue, kept until redeemed.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D5 A person as receiver (SAP).** (a) the ticket's browser link: a page
  that creates and shows the key once after a click (recommended — SM59 takes
  only user and password; the link is single-use, a mail preview does not
  spend it); (b) only the administrator's direct display, as today.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D6 Kinds in the first stage.** (a) gate accesses only, then platform keys
  and the fleet pairing (recommended — one user, measured, then widened);
  (b) all kinds at once.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D7 Keys of an app's own API (stage 3).** (a) the platform holds them
  (identity, limited to the app's instance and a scope; the gateway checks;
  the app gets the scope in a header) (recommended — expiry, revocation and
  audit in one place for every app); (b) the app keeps its own keys, the
  platform only hands over the ticket.
  → **Decided 2026-11-26: (a)** (Jörg).
- **D8 Certificate pinning.** (a) the fingerprint in the ticket only when the
  address is not publicly trusted; the redeemer checks it then (recommended —
  internal nodes and self-signed gateways work, public ones keep the normal
  chain); (b) always pinned.
  → **Decided 2026-11-26: (a)** (Jörg).

Stage 2, third part (§15) -- decided 2026-12-09, all as recommended (Jörg):

- **D9 Who redeems across tenants and nodes.** (a) the receiving node, when a
  destination is made from the ticket (recommended -- the key lands in the
  secret store and is never shown; every consumer of a key already speaks
  `destination:`); (b) the portal, as for `twin-share`; (c) each app itself.
  → **Decided 2026-12-09: (a).**
- **D10 Which kinds.** (a) every kind whose key is a Bearer key:
  `platform-key`, `app-client`, `twin-client` (recommended); (b)
  `platform-key` only. → **Decided 2026-12-09: (a).**
- **D11 Expiry and renewal.** (a) the destination shows when its key ends;
  the situation picture and the weekly report warn 14 days ahead; „Neu
  koppeln“ takes a new ticket of the same issuer and kind and changes only
  the key, the bindings stay (recommended); (b) nothing extra.
  → **Decided 2026-12-09: (a).**
- **D12 Who may.** (a) whoever adds destinations today: the server_admin, the
  tenant_admin only where allowed (destinations 2.7.1) (recommended); (b)
  every tenant_admin. → **Decided 2026-12-09: (a).**
- **D13 An address without a publicly trusted certificate.** (a) the ticket's
  certificate and pin become the destination's; redemption and every call
  trust only them (recommended); (b) publicly trusted addresses only at
  first. → **Decided 2026-12-09: (a).**
## 10. Stages

- **Stage 0 — measure:** what the receivers can do: Node-RED (`http request`
  node, a flow that redeems and stores the key in its credentials), curl, an
  OAAP node's connector, ABAP (`cl_http_client`, whether a program could
  redeem instead of a person); how a mail and a chat client (Teams, the
  platform's chat) preview a link (D5's click).
- **Stage 1 — gate accesses:** tickets and redemption in identity, the door
  on the tenant's place, the browser page, the two buttons on the gate page,
  the page „Kopplungen“, the audit.
- **Stage 2 — platform keys and the fleet:** the page „Zugänge“; `fleet-node`
  tickets; the cross-node and cross-tenant coupling, measured first.
- **Stage 3 — apps:** the manifest block `coupling`, the door
  `/platform/coupling/v1`, app keys checked by the gateway.

## 11. Stage 0 measured (2026-11-26)

On oaap-test, in a throwaway Docker network: a stub of the redemption door
(`POST /platform/couple/redeem`, the browser page `/platform/couple/<uuid>`)
behind a **self-signed** certificate, and against it the clients a coupling
is for. Dummy keys only; everything removed afterwards (containers, network,
the Node-RED image).

| Client | Trust | Result |
|---|---|---|
| curl 8.14 | none | refused (certificate) |
| curl | `--pinnedpubkey sha256//<SPKI>` with `-k` | 200, key |
| curl | wrong pin | refused |
| curl | `--cacert` the server's certificate | 200, key |
| curl | the same code again / an unknown code | 410 / 404 |
| curl | the code as a form field | 200, key |
| Python (`http.client`, as `fleet_pair`) | SHA-256 of the certificate compared | 200; a wrong fingerprint stops before the request |
| Node-RED 4.1.12, `http request` node | TLS configuration with the certificate as CA | 200, the key reaches the flow |
| Node-RED | without TLS configuration | refused: `DEPTH_ZERO_SELF_SIGNED_CERT` |
| a link preview (GET and HEAD of the browser link) | -- | the page is shown, **nothing redeemed** |
| the click (POST) | -- | 200 with the key; the second click 410 |

**Findings:**

- **F1 Pinning has two forms.** curl pins the public key
  (`sha256//base64`), Python compares whatever it is told, Node-RED cannot pin
  at all -- it trusts a CA file, and a self-signed certificate works as one;
  SAP imports a certificate into STRUST. A ticket for a non-public address
  therefore carries `pin` (public key, base64) **and** `ca` (the certificate
  as PEM) -- amended in §2; `fleet_pair`'s hex fingerprint of the whole
  certificate stays readable in `OAAP-PAIR1`.
- **F2 Where Node-RED keeps the key.** A flow can redeem, but it cannot write
  its own node credentials at runtime: what it receives lands in the message
  and, if kept, in the flow or global context (memory, or plain on disk with
  the file store). For Node-RED the coupling therefore says how to use the
  key: either the redeeming flow keeps it in a context store the operator
  chose, or a person redeems through the browser link and pastes the key into
  the `http request` node's credentials (Basic or Bearer). The platform's
  own Node-RED (I-74) will want a door of its own.
- **F3 A link preview spends nothing** -- by construction (GET and HEAD show
  the page; only the POST of the button redeems). Not measured: what Teams,
  Outlook (Safe Links) and other mail scanners really do with a link; a
  scanner that submits forms would spend it. The platform's own chat makes
  no previews (read in its code). To measure with Jörg once the door is on a
  public address (stage 1).

**Not measured (Jörg's side):** ABAP redeeming itself (`cl_http_client`,
whether a program could take the place of a person at SM59).

## 12. Stage 1 built and measured (2026-11-26)

**Built** (reference 0.1.386): `platform/services/coupling.py` (the ticket,
code and link, states, `pin` over the public key and `ca`, shared by host,
identity and portal); identity 0.6.19 §2.15.1 (tickets with the hashes of
code and link, the inactive principal, redemption under the user store's
lock, the browser page, withdraw, the list, audit `coupling.*`); the
gateway's block `/platform/couple/*` on a tenant's place where the tenant has
a gate (stage 1), the tenant and the client address set by the gateway;
`oaap gate couple` / `oaap gate withdraw` and the portal's request
`gate-admin` ops `couple` / `withdraw` (German sentences); portal 0.3.66
(two buttons, the ticket page, „wartet auf Einlösung“ at the gate, the page
„Kopplungen“). `test/test_coupling.py` (89 checks; real identity, the real
spool worker).

**Measured on oaap-test** -- tenant `vuebung`, gate `sap-support`, the
request through the edge (oaap-demo) to the node's gateway and identity:

| What | Result |
|---|---|
| `oaap gate couple`, window 15 min | a ticket line of 939 characters (no `pin`/`ca`: the address is publicly trusted) |
| POST the code (JSON) | 200, `oaapk_…`, SM59 host/path/user, expiry from redemption |
| the gate's ping with that key (Basic) | 200 |
| the same code again / an unknown code / a client-sent `X-OAAP-Couple-Tenant` | 410 / 404 / 404 |
| the browser link: GET (a Teams user agent), HEAD | 200, the button, no key -- the ticket stays open |
| the click (POST) / a second click / the page afterwards / the ticket's code | 200 with key and SM59 / 410 / 410 / 410 |
| withdraw, then redeem / withdraw again | 410 / refused „not open (withdrawn)“ |
| the portal as the tenant admin (`vuebung.carl`): „Kopplung erzeugen“, 60 min, 7 days | through the real spool: the ticket page with line, file, link and `curl`; its code redeemed through the edge: 200, key until +7 days |
| the page „Kopplungen“ | open, redeemed and ended tickets; no code on it |
| `couplings.json` | no code or link in plain text |
| the tenant log | `coupling.issue`, `.redeem` (from the client's address, via code or link), `.refused` (with the reason), `.withdraw` |

Measurement accesses revoked and open tickets withdrawn afterwards.

**Findings:**

- **F4 Caddy orders a bare `handle`.** The first build put `uri
  strip_prefix` and `rewrite` side by side in the `handle` block; Caddy sorts
  them by its directive order, `rewrite` first, and identity got
  `/couple-door/platform/couple/redeem` -- a 404 from Flask on every request.
  The gate blocks already used `route { … }`; the door does now too, and the
  test holds the order. A unit test of the generated text could not have seen
  it; only the request through the gateway did.
- **F5 Every unredeemed ticket left an inactive principal.** By design (D4)
  the principal is made with the ticket; a withdrawn or expired one stayed in
  the user store for good. Now a ticket that ended unredeemed more than 30
  days ago leaves the store with its principal, if that never held a key.
- **F6 The QR code waits.** A ticket without `ca` is about 940 characters, with
  `ca` about 2 KB -- a QR code of that size is hard to scan. Stage 1 offers
  line, file and link; the QR code (D1) comes with a short form (for
  instance only the browser link, or the redemption URL with the code).
  **Done 2026-11-26 (reference 0.1.387, portal 0.3.67):** the short form is
  the **browser link** -- a QR code beside it on the ticket page (74–100
  characters, version 5–6, made in the portal by the encoder of the app
  wegweiser, checked bit for bit against segno), with the sentence that
  scanning redeems nothing. Not the redemption URL with the code: a phone
  that scans opens a page, and only the click on it redeems -- the rule of
  the link (§3). Measured on oaap-test: the SVG on the page is exactly the
  encoding of the link shown there; three tickets made, all withdrawn.

**F3 measured with Jörg (2026-11-26, 21:53–22:05 UTC):** two browser links
of real tickets on oaap-test, one sent by Jörg to himself in **Teams**, one
by mail from a private account to **Gmail**, both opened and looked at,
neither clicked; the gateway's access log and the tickets read afterwards.

| Channel | What reached the link | Ticket |
|---|---|---|
| Teams (chat with oneself) | one `GET` 7 s after sending, from 52.112.x (Microsoft), user agent `SkypeUriPreview Preview/0.5` -- the link preview | open |
| Gmail (first mail) | nothing -- the mail did not arrive in the inbox (filtered; a `duckdns.org` link is a phishing signal) | open |
| Gmail (forwarded again, arrived, opened) | nothing in 12 minutes -- Gmail fetches no link ahead (it proxies images only) | open |

So a preview GETs once and spends nothing, as designed; nobody POSTed.
**F7 Mail may not deliver a ticket link at all** when the address is a free
dynamic-DNS name: a tenant's own domain is the address to hand over by mail.
Both tickets withdrawn afterwards.

**Not measured in stage 1:** a ticket with `pin` and `ca` against a real
non-public address (every tenant on oaap-test is behind the edge with a
public certificate; the pin form is held by the test against openssl);
Outlook / Microsoft 365 Safe Links (no such mailbox here -- a customer's);
ABAP redeeming itself (Jörg).

## 13. Stage 2, first part: platform keys (2026-12-05)

**Built** (reference 0.1.459): ticket kind `platform-key`.

- identity 0.6.28 §2.15.2: `POST /internal/couplings` with the rules of the
  people's key door (RFC-0027 D4, RFC-0120 §1.6), asked once at issue and
  **again at redemption** -- a ticket that waits seven days carries the
  rights its issuer holds then, not the ones they held. The principal is
  there before the ticket (a person or a machine) and is never made,
  deactivated or cleaned up by it. Withdraw at
  `POST /internal/couplings/<id>/withdraw`.
- The redemption door `/platform/couple/*` now stands at **every** tenant's
  place, not only where the tenant has a gate (stage 1).
- `coupling.key_ticket` and `coupling.probe_trust` (the certificate check,
  shared by the host and the portal).
- portal 0.3.90: „Schlüssel ausstellen“ with „Kopplung erzeugen“ (default)
  and „Schlüssel sofort zeigen“, the ticket page of a platform key, the page
  „Kopplungen“ with both kinds.
- `test/test_coupling_keys.py` (real identity and portal); nine deliberate
  faults (the second check at redemption, the tenant boundary, the actor's
  ceiling, the platform principals, an inactive principal, the withdraw and
  clean-up guards, the door for tenants without a gate, the pin) each turn
  it red.

**The ticket of a platform key:**

```json
{"v": 1, "kind": "platform-key", "address": "https://ws375.<node>",
 "label": "Node-RED Halle 2", "user": "ws375-nu", "roles": ["user"],
 "scope": "", "redeem": "https://ws375.<node>/platform/couple/redeem",
 "code": "c1_…", "until": "…", "key_days": 1,
 "links": {"browser": "https://ws375.<node>/platform/couple/<uuid>"},
 "issuer": "ws375-ta", "issued": "…"}
```

Redemption answers `{"kind": "platform-key", "key", "principal", "roles",
"instance", "address", "expires", "label", "use": "Authorization: Bearer
<key>"}`.

**Measured on oaap-test** (tenant `ws375`, which has no gate; the portal in
its container with the gateway's headers as the tenant admin `ws375-ta`;
redemption and use from the node through the edge to the public name):

| What | Result |
|---|---|
| the coupling door after the update | at all 17 tenant places, `ws375` included (no gate) |
| „Kopplung erzeugen“ for `ws375-nu`, 15 min | the ticket page: line (697 characters, no `pin`: publicly trusted), file, link, `curl` |
| POST the code | 200, `oaapk_…`, principal, roles, address, expiry, `use`; `no-store` |
| the same code again | 410 |
| the place `/` with the key / without / with a wrong key | 200 / 303 to the login / 401 |
| `/keys` with the key (`ws375-nu` is no admin) | 403 |
| the browser link: GET, HEAD | 200, the button, no key, no SM59 |
| the click / a second click | 200 with the key and „Authorization: Bearer“ / 410 |
| „Kopplungen“: a third ticket, „Zurückziehen“ | the row says „Plattformschlüssel“ and posts to `/kopplungen/withdraw`; 303 „Kopplung … zurückgezogen.“; its code then 410; `ws375-nu` still active |
| a principal of another tenant (`vuebung.anna`) | 403 „Dieser Prinzipal gehoert zu einem anderen Mandanten.“, no ticket; `coupling.refused` in `vuebung`'s log |
| `couplings.json`, the tenant logs | none of the three codes |
| the tenant log of `ws375` | `coupling.issue`, `.redeem` (via code / via link, from the client's address), `.refused`, `.withdraw` |

Both measurement keys revoked afterwards.

**Not measured:** the second check at redemption on the node (an issuer who
loses the role between issue and redemption -- held by the test, five
cases); a ticket with `pin`/`ca` (every place on oaap-test is publicly
trusted). **Still open in stage 2:** `fleet-node` tickets (the pairing of
RFC-0085 A3 in this form, which needs a second node on the new version)
and the coupling across nodes and tenants.

## 14. Stage 2, second part: the fleet pairing as `fleet-node` (2026-12-07)

**Built** (reference 0.1.486, `fleet_pair.py`):

- The hub hands a node code over as **`OAAP-COUPLE1.<base64url(json)>`** of
  kind `fleet-node` (`oaap fleet pair code`, the page „Flotte“). Its content
  is the node code of RFC-0085 A3 itself (type, hub, entry, node, nonce,
  expires, pin `fp`) plus `kind`, `redeem` (`https://<entry>/fleet/pair/claim`),
  `until` and `issuer` -- all under the code's HMAC, so a ticket whose
  redemption address is rewritten is refused.
- The pairing keeps its own secret model: the code is signed by the hub with
  the secret it shares with the entry, and the entry spends the nonce once.
  That is RFC-0085's answer to D2 already (nothing in the code is a key; the
  key is born at the entry's claim), so `fleet-node` takes the form, not
  identity's ticket store.
- **Older nodes:** a node reads `OAAP-COUPLE1` from 0.1.486 on; for an older
  one the hub writes `OAAP-PAIR1` with `--old-form` (`old_form` on the page's
  job). The node passes the code on to the entry in `OAAP-PAIR1` form --
  the same object, the same mac -- so an entry of an older version checks it
  unchanged.
- A coupling ticket of another kind (`platform-key`, `gate-access`,
  `twin-share`) pasted where a node code belongs is refused with a sentence:
  it is redeemed at its issuer, not by the fleet.
- Tests: `test_fleet_pair` A2 (form, fields, line breaks, preview, the entry
  checks both forms, rewritten `redeem` refused, other kinds refused) and D2/D11
  end to end (hub writes `OAAP-COUPLE1`, node passes `OAAP-PAIR1`, `--old-form`).

**Not built here:** the page „Kopplungen“ does not list fleet codes (they
live in the hub's pairing file, not identity's); the coupling across nodes
and tenants (a `platform-key` redeemed by the other side's connector) stays
the open part of stage 2. **Not measured on a node:** pairing a real node
with the new form -- each pairing re-keys a node's sender, so it is left to
a scenario.

## 15. Stage 2, third part: a destination from a coupling (2026-12-09)

The coupling across tenants and nodes -- an AI gateway in a cascade, an app
of one tenant calling the API of another, a node calling another node's
twin -- needs a receiver. Every consumer of a key on the receiving side
already takes it from a **destination** (oaap.net.destinations; an AI
gateway's source is `destination:<name>/…`). So the receiver is the
destination, and the receiving **node** redeems (D9).

**Built** (reference 0.1.503, oaap.net.destinations 0.16 §2.12):

- `oaap destination couple <name> [--path /p] --tenant <t>` (the ticket on
  standard input or at a prompt, never an argument) and the card
  „Destination aus Kopplung“ on the page „Destinationen“ (the ticket in the
  spool request, 0600, removed with the claim). The host
  - reads the ticket and asks **every check that can fail before the code
    is spent**: the kind (D10), the redemption address = the issuer's door
    on the ticket's own address, a code, the window, the name, the target
    rules of `destination add` (2.1) and, for a tenant_admin, 2.7.1;
  - posts the code to the issuer's door itself (D9). The key passes through
    that one process: into the secret store, never into a page, a result, a
    log line or `destinations.json`;
  - makes an http destination: target = the ticket's address (an
    `app-client`: the app's address) plus an optional path below it, auth
    `bearer`; and records `coupled` -- kind, issuer place, issuer, principal,
    roles, scope, label, expiry, when and by whom, the ticket's addresses
    (`twin`, `openapi`, `mcp`; an app's `apis`).
- `oaap destination recouple <name>` and „Neu koppeln“ on the row (D11): a
  new ticket of **the same issuer place and the same kind**, else nothing is
  redeemed; only the key and the trust change, target and bindings stay. The
  old key stays valid at the issuer until it ends -- withdraw it there.
- D13: a ticket that carries `ca` and `pin` (a non-public address, §2, D8)
  is redeemed over a connection that trusts only that certificate and checks
  the pin; the certificate is written next to the gateway's listener
  (`apps-caddy/dest-trust/<tenant>-<name>.pem`, public) and the call trusts
  only it (`transport http { tls_trust_pool file … }`) -- a pin. A target
  that renews its certificate fails loudly; a new ticket carries the new one.
  Removing the destination removes the file.
- D11: `couplings_due` (keys ending within 14 days, or ended) feeds the
  situation picture (*coming*: yellow, red from 3 days and when ended, a link
  to the page) and the weekly report (section „Gekoppelte Destinationen“,
  only when there is one).
- `test/test_destination_couple.py` (the issuer is the real identity, the
  receiver the real host and its spool worker; a real TLS server for D13).

**Not built here:** the connector offers of RFC-0033 keep their own keys;
the issuer does not see where a ticket was redeemed into (its log names the
address the redemption came from).

## Non-goals

- A secret store for the receiver (where Node-RED or SAP keeps the key is
  theirs).
- Client certificates instead of keys (possible later; RFC-0135 non-goal too).
- Moving the existing pairing forms of §8 before their stage.

## Deutsche Zusammenfassung

Heute wird ein Schlüssel übergeben, indem er **einmal angezeigt** wird. Dann
liegt er dort, wo er hineinkopiert wurde: in einer Mail, einem Chat oder
einem Ticket, und das so lange, wie er gilt (bei einem Tor 90 Tage). Die
Flotte macht es schon besser (RFC-0085 A3): Eine Kopplungsdatei enthält kein
Geheimnis, sondern einen **Einmalcode** mit 15 Minuten Gültigkeit und dem
Fingerabdruck des Zertifikats.

Dieses RFC macht daraus **ein Verfahren für alle Schlüssel der Plattform**:

- Eine **Kopplung** ist ein Ticket: eine Zeile `OAAP-COUPLE1.…`, gleich als
  Datei und QR-Code. Es enthält Adresse, Art, Ziel, Benutzername, bei Bedarf
  den Zertifikats-Fingerabdruck, die Frist, Links zu Ping und Vorlage und
  einen **Einlösecode**, nie das Geheimnis.
- **Einlösen** (`POST /platform/couple/redeem`) erzeugt den Schlüssel **erst
  in diesem Moment** und gibt ihn einmal heraus. Der Code gilt einmal und nur
  in seiner Frist (15 Minuten, auf Wunsch bis 7 Tage). Danach ist das Ticket
  wertlos.
- Ein **Programm** (Node-RED, ein anderer OAAP-Knoten, eine App) löst selbst
  ein. Ein **Mensch** (SAP, SM59 kennt nur Benutzer und Passwort) öffnet den
  Link des Tickets und erzeugt den Schlüssel dort mit einem Klick. Er sieht
  ihn einmal, der Link verfällt danach. Eine Linkvorschau im Mailprogramm
  verbraucht ihn nicht.
- Jede Ausgabe und Einlösung steht im Protokoll und auf einer Portalseite
  **„Kopplungen“** (offen, eingelöst von wo und wann, abgelaufen). Offene
  Tickets lassen sich zurückziehen.
- **Stufen:** 1 Tor-Zugänge, 2 Plattformschlüssel und die Flottenkopplung im
  selben Verfahren, 3 eine Tür für **Apps**. Eine App erklärt `coupling` im
  Manifest und lässt Schlüssel für ihre **eigene** API ausstellen. Die
  Plattform hält, prüft, lässt ablaufen und widerruft sie.

**Stufe 0 gemessen (26.11., oaap-test, Stub mit selbstsigniertem Zertifikat):**
curl, Python und Node-RED 4.1 lösen ein. Einmal 200, danach 410, unbekannt
404, Formularfeld geht. Eine Linkvorschau (GET/HEAD) verbraucht nichts, erst
der Klick (POST). Befunde:
- **F1:** curl nagelt den öffentlichen Schlüssel fest, Node-RED kann gar nicht
  festnageln und vertraut nur einer CA-Datei, SAP importiert ein Zertifikat.
  Deshalb trägt ein Ticket für eine nicht öffentliche Adresse beides: `pin`
  und `ca` (Zertifikat als PEM).
- **F2:** Node-RED kann einlösen, aber seine eigenen Zugangsdaten nicht zur
  Laufzeit schreiben. Der Schlüssel landet im Kontext (Speicher oder Datei).
  Sonst löst ein Mensch über den Link ein und trägt ihn in den Knoten ein.
- **F3:** Was Teams, Outlook und Mail-Scanner wirklich mit einem Link tun, ist
  noch nicht gemessen. Das messen wir mit dir, sobald die Tür öffentlich
  erreichbar ist. ABAP als Einlöser misst du.

**Entschieden am 26.11. (Jörg, einzeln, alle wie empfohlen):**
- D1 Zeile, Datei und QR mit gleichem Inhalt;
- D2 Einlösecode statt Geheimnis;
- D3 15 Minuten, bis 7 Tage wählbar;
- D4 Schlüssel entsteht erst beim Einlösen;
- D5 Browser-Link für Menschen;
- D6 zuerst nur Tor-Zugänge;
- D7 App-Schlüssel hält die Plattform;
- D8 Zertifikat nur bei nicht öffentlicher Adresse festnageln.

**Stufe 1 gebaut und gemessen (26.11., Referenz 0.1.386, nicht gepusht):**
Auf der Seite „Tore“ ist **„Kopplung erzeugen“** jetzt der Standard,
„Schlüssel sofort zeigen“ bleibt als zweiter Knopf. Das Portal zeigt das
Ticket einmal: als Zeile, als Datei, als Link für einen Menschen und als
`curl`-Aufruf für ein Programm. Eine offene Kopplung steht beim Tor als
„wartet auf Einlösung“, die neue Seite **„Kopplungen“** listet alles. Auf
oaap-test über den Edge gemessen: Einlösen 200 mit Schlüssel, der Ping mit
diesem Schlüssel 200, danach 410. Ein unbekannter Code bekommt 404, der
Browser-Link bei GET/HEAD verbraucht nichts, der Klick löst ein,
Zurückziehen geht. Das Portal erzeugt Kopplungen über den echten Spool.
Befunde:
- **F4:** Caddy sortiert Anweisungen in einem `handle`-Block selbst. Der
  erste Bau schickte jede Anfrage an die falsche Adresse. Jetzt steht die Tür
  in einem `route`-Block, wie die Tore.
- **F5:** Jedes nie eingelöste Ticket ließ einen inaktiven Prinzipal zurück.
  Jetzt räumt das 30-Tage-Aufräumen ihn mit weg.
- **F6 (erledigt 26.11., 0.1.387):** Der QR-Code trägt den Browser-Link,
  nicht das Ticket – Scannen öffnet die Seite, erst der Knopf löst ein.
  Ursprünglich: Ein Ticket ist rund 940 Zeichen lang, mit Zertifikat rund 2 KB. Das
  ist zu groß für einen guten QR-Code. Der QR-Code kommt später mit einer
  kurzen Form.
**F3 mit dir gemessen (26.11. abends):** Teams holt den Link einmal per GET
für die Vorschau (Microsoft, `SkypeUriPreview`) und verbraucht nichts. Gmail
holt gar nichts, weder beim Zustellen noch beim Öffnen. Die erste Mail kam
gar nicht erst im Posteingang an. **F7:** Ein Link auf eine kostenlose
`duckdns`-Adresse kann per Mail herausgefiltert werden; per Mail besser die
eigene Domain des Mandanten verwenden.
Noch nicht gemessen: ein Ticket mit `pin`/`ca` an einer echten nicht
öffentlichen Adresse; Outlook/Microsoft 365 (kein solches Postfach hier);
ABAP (du).

**Stufe 2, erster Teil gebaut und gemessen (05.12., Referenz 0.1.459, nur
oaap-test):** Auch ein gewöhnlicher **Plattformschlüssel** lässt sich jetzt
als Kopplung übergeben. „Schlüssel ausstellen“ hat dafür „Kopplung erzeugen“
(Standard) und „Schlüssel sofort zeigen“. Die Regeln sind dieselben wie beim
angezeigten Schlüssel, und sie werden **beim Einlösen noch einmal
geprüft**. Wer inzwischen keine Rechte mehr hat, bekommt keinen Schlüssel.
Die Tür zum Einlösen steht jetzt an jedem Ort eines Mandanten, nicht nur bei
Mandanten mit Tor. Gemessen in ws375, durch den Edge:
- Einlösen 200, danach 410.
- Mit dem Schlüssel öffnet sich die Startseite (200), `/keys` bleibt
  gesperrt (403). Ohne Schlüssel kommt die Anmeldung, ein falscher Schlüssel
  bekommt 401.
- Der Link für Menschen verbraucht bei GET und HEAD nichts, erst der Klick.
- Zurückziehen auf der Seite „Kopplungen“ geht.
- Ein Prinzipal eines fremden Mandanten wird abgewiesen.
- Kein Code steht in der Ablage oder im Protokoll.

**Stufe 2, zweiter Teil (07.12.2026, §14):** Die Zentrale gibt den Code
für einen neuen Flottenknoten jetzt als Kopplung `OAAP-COUPLE1` der Art
`fleet-node` aus. Die alte Form `OAAP-PAIR1` bleibt lesbar. Für Knoten
vor 0.1.486 gibt es `--old-form`. Der Knoten reicht den Code in alter Form
an den Eingang weiter, mit derselben Unterschrift. Deshalb prüft auch ein
älterer Eingang ihn unverändert. Eine umgeschriebene Einlöseadresse bricht
die Unterschrift. Eine Kopplung für einen Schlüssel wird an dieser Stelle
mit einem Satz abgelehnt.

Noch offen in Stufe 2 ist die Kopplung über Knoten und Mandanten hinweg.
Auf einem echten Knoten ist die neue Form noch nicht gemessen, denn jede
Kopplung richtet den Sender eines Knotens neu ein. Das übernimmt ein
Szenario.

**Stufe 2, dritter Teil (09.12.2026, §15): Destination aus Kopplung.**
Jörg hat D9–D13 wie empfohlen entschieden.

- **D9:** Der empfangende Knoten löst das Ticket selbst ein, wenn daraus
  eine Destination wird.
- **D10:** Erlaubt sind alle Arten mit Bearer-Schlüssel: `platform-key`,
  `app-client` und `twin-client`.
- **D11:** Die Destination zeigt, wann der Schlüssel abläuft. Lagebild und
  Wochenbericht warnen 14 Tage vorher. „Neu koppeln“ nimmt ein Ticket
  desselben Ausstellers und derselben Art an und tauscht nur den Schlüssel.
- **D12:** Es darf, wer heute Destinationen anlegt.
- **D13:** Zertifikat und Pin aus dem Ticket gelten für das Einlösen und für
  jeden Aufruf.

Gebaut in Referenz 0.1.503:

- `oaap destination couple|recouple` und auf der Seite „Destinationen“ die
  Karte „Destination aus Kopplung“ sowie „Neu koppeln“ an der Zeile.
- Bevor der Code verbraucht wird, prüft der Knoten alles, was scheitern
  kann.
- Der Schlüssel landet nur im Geheimnisspeicher, nirgends sonst.
- Ein KI-Gateway bindet die Destination als Quelle
  (`destination:<name>/…`). Damit ist die Kaskade über Mandanten und Knoten
  derselbe Weg.
