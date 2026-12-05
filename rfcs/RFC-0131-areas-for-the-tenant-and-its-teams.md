# RFC-0131: Areas for the Tenant and Its Teams

- **Status:** **Accepted (2026-11-25)** — D1–D8 decided by Jörg the same day,
  one at a time (§8): D1–D7 as recommended, D8 (b): every team also gets a
  realm group. **Stages 0–2 built (2026-12-05, §10):** reference 0.1.430,
  forgejo 15.0.11+oaap.4, chat 0.32.0; stage 0 and 1 measured on `oaap-test`.
  **Stage 3 for the wiki built (2026-12-05, §11):** D9 decided by Jörg (the
  first owner goes into the team's realm group once); reference 0.1.456,
  bookstack 0.3.1; measured on `oaap-test`. **Rights for a team (2026-12-05, §12):**
  identity names the teams and what their group gives, the page shows it and links
  to „Rollen & Rechte“; reference 0.1.457/0.1.458, rollen-rechte 0.5.0; measured on
  `oaap-test`.
- **Date:** 2026-11-25
- **Authors:** Jörg (the need, 2026-11-25: "wenn ich jetzt für das Unternehmen
  oder für einzelne Teams eine eigene Organisation anlegen würde … Das
  Unternehmen würde bei mir im Forgejo den Namen des Tenants bekommen. Alle
  weiteren Teams/Gruppen eine eigene Organisation mit einem Präfix des Tenants.
  Die Organisationen sollen sich selbst verwalten und haben einen eigenen
  Owner. Das könnten wir auch tief in unsere Tools integrieren."), Claude (design)
- **Depends on:** RFC-0121 (stores, `oaap.work.stores`: a store system already
  has **areas** — Forgejo: the person and their organisations), the Forgejo
  connector (`forgejo` 15.0.11+oaap.2, service `oaap`)
- **Related:** RFC-0045 (realm groups, `oaap authz setup`), RFC-0129
  (connecting an app afterwards), RFC-0118 (one face for all apps)
- **Changes (when accepted):** `oaap.work.stores` (a verb `stores_create_area`,
  declared in `about`), `oaap.core.portal` (a tenant page "Organisation"),
  `oaap.work.workspaces` (stage 2: "Neu…" chooses the area), `oaap.core.identity`
  (a realm group per team, through the realm connector's verb `groups`, RFC-0045)
- **Not part of this RFC:** members of a team kept by the platform (D1: the
  organisation keeps them; the realm group is created, not filled); rights in
  other apps hung on the realm group (RFC-0045 can use it later); renaming or
  deleting an organisation (done in the product).

## Summary

A tenant wants one organisation for the company and one per team in its
store systems — in Forgejo an *organisation*, named after the tenant
(`pxx`) or with its prefix (`pxx-vertrieb`), each with its own owner, and
from then on **managing itself**. Today this works by hand in Forgejo but
nothing keeps the names apart, the owner must exist first, and the chat's
"Neu…" always creates a repository under the person.

This RFC gives the store contract a verb **`stores_create_area`** (an area
is what `stores_areas` already lists), lets the tenant admin create such an
area on a portal page "Organisation" with a name the platform checks and an
owner, and — in stage 2 — lets "Neu…" in the chat put a new store into an
area. The platform creates the organisation and hands it over; it does not
keep its members.

## 1. Facts (2026-11-25)

- `oaap.work.stores` 0.2 has `stores_areas` (list) and `stores_create_store`
  with `area?`. The Forgejo connector lists the person and their
  organisations as areas (`/user/orgs`) and creates a repository in an
  organisation where the person may (`/orgs/{a}/repos`).
- The connector holds an administrator token and sends every content call
  with `Sudo: <login>`: Forgejo decides as the person.
- A person exists in Forgejo only after their first sign-in through the
  tenant's realm.
- The chat 0.24.1 sends no `area` with "Neu…": a new repository lands under
  the person.
- In `pxx` the Forgejo (`pxx-projects`) belongs to the tenant; one Forgejo can
  also serve several tenants (`projects.joomp.de`) — there the prefix is what
  keeps tenants apart.

## 2. The verb (stage 1)

| Verb | Arguments | Answer |
|---|---|---|
| `stores_create_area` | `name`, `title?`, `owner` (platform login), `visibility?` (`private` default) | `area` (id), `title`, `owner` — only if `create_area` is declared |

- `about` gains `create_area` (bool) and `area_word` (e.g. "Organisation",
  "Regal") so pages can say it in the product's word.
- The connector refuses with a sentence: a name that exists, a name the
  product does not allow, an owner who has never signed in ("… muss sich
  einmal angemeldet haben").
- **Forgejo:** an organisation whose only member is `owner` in the team
  *Owners* — created through the administrator route for that user
  (`POST /admin/users/{owner}/orgs`, to be measured on `ws375-git`, D4) so the
  platform's account does not stay in it. Visibility `private` unless asked.
  There is no commit to carry a trailer; the organisation's description says
  "Angelegt über OAAP von <admin> für <owner>", and the gateway's audit has it.
- From then on the owner manages members and teams in Forgejo (D1).

## 3. Names (D5)

- The company area is named exactly like the tenant (`pxx`).
- A team area is `<tenant>-<slug>`: lower-case letters, digits, hyphen,
  at most 40 characters together; the page proposes the slug from the title.
- The platform checks the name before the connector is called; a tenant can
  never create an area with another tenant's prefix on a shared product.

## 4. The page "Organisation" (stage 1, D2)

On the tenant's pages in the portal (tenant admin): the company and its teams
as rows — title, name, owner, and per store system that declares
`create_area` whether the area exists there (read through `stores_areas` as
the admin) with a button "In <system> anlegen". "Neues Team" asks title,
slug, owner (chosen from the tenant's persons). Creating a team also creates
the realm group `/Teams/<slug>` (D8) through the realm connector's verb
`groups` (RFC-0045: GET/POST only, creates groups, only when the connector's
address is the tenant's issuer) — once, and a group that exists is taken as
it is. The platform does not fill or sync it: the organisation keeps its
members (D1); the group is there for rights other apps may hang on it later.
The company area gets no group of its own (the tenant is the company).
Every creation is written to the audit. The page stores only what it needs to show the rows: title, name,
owner at creation, created where and when — no members.

## 5. "Neu…" into an area (stage 2)

The chat's "Neu…" offers the areas the person sees (`stores_areas`) — "unter
dir" or an organisation — and sends `area`; the product decides whether the
person may create a repository there.

## 6. Who may do what

| Who | May |
|---|---|
| tenant admin | create the company area and team areas, name the first owner (D3) |
| owner | everything in the product: members, teams, repositories, hand over |
| person | create stores in an area where the product lets them (stage 2) |

## 7. Security requirements

1. No area without a person behind the request; the admin's act is audited.
2. The name rule holds before any call (no foreign prefix).
3. The platform's account is not a member of the new organisation.
4. The owner must exist in the product; no account is created on their behalf.
5. Visibility is private unless chosen.
6. The realm group gives no platform role (RFC-0045: a group never grants
   one); it is created only in the tenant's own realm.

## 8. Decisions

- **D1 Who keeps the members?** (a) the organisation itself — the platform
  creates it and names the first owner. **Decided by Jörg 2026-11-25: (a).**
  (b) the platform, products follow at sign-in.
- **D2 Where?** (a) the portal, tenant page "Organisation" (recommended:
  several apps need the same teams); (b) the MCP-Gateway page "Ablagen".
  **Decided by Jörg 2026-11-25: (a).**
- **D3 Who may create?** (a) the tenant admin (recommended); (b) also a role
  the tenant grants. **Decided by Jörg 2026-11-25: (a).**
- **D4 How in Forgejo?** (a) the administrator route for the owner, the
  platform's account not in it (recommended, measured first); (b) as the owner
  with `Sudo` — needs "may create organisations" for every person.
  **Decided by Jörg 2026-11-25: (a).**
- **D5 Names enforced?** (a) tenant / `<tenant>-<slug>` enforced (recommended);
  (b) free names. **Decided by Jörg 2026-11-25: (a).**
- **D6 Visibility?** (a) private (recommended); (b) limited (all signed-in
  persons of the product). **Decided by Jörg 2026-11-25: (a).**
- **D7 Owner not yet in the product?** (a) refuse with a sentence (recommended);
  (b) create the account beforehand. **Decided by Jörg 2026-11-25: (a).**
- **D8 Also a realm group per team?** (a) not now (recommended; RFC-0045 can
  add it); (b) yes, `/Teams/<slug>`. **Decided by Jörg 2026-11-25: (b)** —
  created with the team, not filled by the platform (§4).
- **D9 How does a team's shelf in the wiki get its rights?** (asked
  2026-12-05, after measuring that BookStack grants rights only per role and
  ownership alone grants none) (a) the door makes a wiki role for
  `/Teams/<slug>`, the shelf is for that role only, and the platform puts the
  team's first owner into the group once (recommended); (b) the same, the
  group stays empty (D8 literally); (c) an open shelf. **Decided by Jörg
  2026-12-05: (a).** This narrows D8: the platform fills the group with the
  first owner, once, and nobody else.

## 9. Stages

0. Measure on `oaap-test` (`ws375-git`, Forgejo 15): the administrator route
   for another user, who ends up in *Owners*, refusals (name taken, unknown
   user), visibility; the realm connector creating `/Teams/<slug>` in the
   test realm.
1. Verb in the contract and the Forgejo connector; page "Organisation".
2. "Neu…" in the chat chooses the area.
3. Further products (BookStack shelves, BDT projects) as their connectors
   declare `create_area`.

## 10. Stages 0–2 (2026-12-05)

**Stage 0, measured on `ws375-git`:** `POST /admin/users/{owner}/orgs` makes a
private organisation whose only member is the owner in *Owners*; the
technical account is in none. Name taken 422, unknown user 404, bad name 422.
The key needs `write:admin` for it and `read:organization` to read an
organisation and its owners (without it 403 -- found only in stage 1, the
stage-0 key had `write:organization`). `GET /users/{login}` shows an admin
`source_id` and `login_name`: a realm account is told from a local one.

**Stage 1, built:**
- The verb is **not** an MCP tool: only the tenant admin creates (D3), so it
  lives in the connector's **setup door** (RFC-0104) as the kind `area`
  (`{kind, id, title, owner, visibility}`; `GET ?kind=area` lists with
  owners; `present` is never changed; `remove` refused). `about` declares
  `create_area` and `area_word`. Forgejo: route `/oaap` (admin) to the
  service `oaap` so the gateway's internal listener reaches the door (an
  account or organisation named `oaap` is hidden by it).
- Platform: `services/teams.py` (rules, rows), `tenant_org_apply` (team with
  realm group through `realm_groups_ensure`, factored out of `oaap authz
  setup`; area through the setup door), `org-view.json` (written after a
  change and on „Neu lesen“), spool `tenant-org` (`acting_tenant`), CLI
  `oaap tenant org <t> show|refresh`. Portal `/tenant/org`.
- Realm persons are `<tenant>.<name>` on the platform and `<name>` in
  Forgejo; the platform drops the prefix before the call.
- A team whose realm group cannot be made (no connector) is still kept, with
  the reason on the page.

**Stage 2, built:** the gateway and the chat's server already carried
`area`; chat 0.32.0's „Neu…“ asks `stores_areas` and offers „unter dir“ or an
organisation.

| Measured on `oaap-test` (ws375, 0.1.430, forgejo +oaap.4) | Result |
|---|---|
| team with owner `ws375.anna375` | kept, owner `anna375`, group `/Teams/vertrieb` made |
| same slug again; a plain user | refused with a sentence |
| area for the team, then again | made (private, owner only, description names the admin); present, unchanged |
| company area | `ws375`, owner `bert375` |
| owner without account; local account `fjadmin` | refused with a sentence, in the tenant log |
| an app whose door does not know `area` (wiki) | its sentence |
| setup door without or with a wrong key; route from outside without sign-in; forged headers | 403; 403; 303 to sign-in; 401 |
| page `/tenant/org` as tenant admin / plain user | renders with groups, owners, buttons / 403 |

Tests: `test_teams.py` (reference), `test_setup.py` 11 (connector), chat
`test_chat.py`. **Not measured:** „Neu…“ into an organisation in a real chat
(ws375 has none); the page in a browser.

## 11. Stage 3: shelves in the wiki (2026-12-05)

**Measured first (stage 0 for the wiki), `ws375-wiki`, BookStack v26.09.3:**
a shelf with owner `X` and no rights for anybody else is seen by nobody, not
even by `X` (404) -- in BookStack rights hang on roles, ownership grants
none. A book put into a shelf does **not** take the shelf's rights: a book
in a private shelf was read by everybody (200). Tags on shelves are found by
the search `[oaap-area]`.

**Built:**
- Verb `team_owner` at the realm connector (D9, `oaap.core.tenant` 1.34): the
  first owner into `/Teams/<slug>` once, by the subject of their binding.
- `area_fields` (`oaap.work.stores` 0.4): the wiki's door wants `group` and
  `owner_idp`; the platform sends them only to it.
- `bookstack` 0.3.1: setup door kind `area` -- a shelf tagged
  `oaap-area=<name>`, owner = the account with that subject; for a team only
  the group's role (made like „Editor“ with API access when missing) sees and
  changes it; the company's shelf follows the wiki's usual roles (the company
  is the tenant). `present` never changed; no removal. „Neu…“ into such a
  shelf copies its rights onto the new book (done by the service, which only
  copies), or removes the book again. `about`: `create_area`, `area_word`
  „Regal“.
- Portal: „Owner darin“ under the group (`oaap.core.portal` 0.3.88).

| Measured on `oaap-test` (ws375, 0.1.456, bookstack 0.3.1) | Result |
|---|---|
| team „Dokumentation“ with owner `ws375.anna375` | group `/Teams/doku` made, anna375 its only member (read in Keycloak), „Owner darin“ |
| shelf for the team before anna's first wiki sign-in | refused: „Der Owner muss sich einmal im Wiki angemeldet haben.“ |
| after it (account with her subject, as BookStack makes it) | shelf „Dokumentation“, role „Dokumentation“ for `/Teams/doku`, owner anna375; again: present |
| company shelf, owner bert375 | made, the wiki's usual roles |
| Forgejo area for the same team | made with the five fields as before |
| team whose owner is no person of the tenant | refused before the door, in the tenant log |
| anna with the team's role / bert (Editor with API, not in the group) | shelf 200 / 404; „Neu…“ by anna into the shelf: book 200 for her, 404 for bert, the book carries the role's rights |
| first run of „Neu…“ before the fix | bert read the book (200) -- the reason for copying the rights (0.3.1) |

**Not measured:** a real wiki sign-in through the realm (the accounts were
made with the subjects, as BookStack makes them at the first sign-in, and the
team role was given as its group sync would); the page in a browser. BDT
projects as areas: BDT-TEAM declares no `create_area` yet.

## 12. Rights for a team (2026-12-05)

The realm group `/Teams/<slug>` was made "for rights other apps may hang on it
later" (D8). Hanging one was already possible: a mapping of
`oaap.core.authorization` §2.9 gives a collection to a group, read at every
sign-in. What was missing was that anyone knew the teams: the tenant admin typed
the path by hand in „Rollen & Rechte“, and the page „Organisation“ did not say
what a team may do.

**Built (no decision needed: the tenant admin keeps the mapping, RFC-0045
decision 2):**

- Identity names the tenant's teams with what their group gives
  (`oaap.core.authorization` 0.6 §2.14, also at the admin door). Read only, own
  tenant only, no members.
- The page „Organisation“ has a column „Rechte“ and a link „Paket zuordnen“ to
  the tenant's admin app with the group filled in (`oaap.core.portal` 0.3.89).
- „Rollen & Rechte“ 0.5.0 lists the teams under „Gruppen“ with their group and
  packages, names the team next to a mapping of its group, and offers the teams'
  groups when a mapping is made. With an older platform it says so and still
  takes a typed path.

**What a team's right is not:** a context. A group says "is in Vertrieb", not
"for which customer"; a collection that needs a context still cannot be mapped
(§2.9). The members are the realm's; who joins gets the package at the next
sign-in, who leaves loses it then.

**Measured on `oaap-test` (ws375, reference 0.1.458, rollen-rechte 0.5.0 as
`ws375-rechte`):**

| step | result |
|---|---|
| a collection from `chat`'s template „Assistenten des Teams benutzen“ to `/Teams/doku` | refused: it needs a context (`team`) -- the limit above, as designed |
| collection „Doku liest Buchladen“ (cap-bookshop, viewer) to `/Teams/doku` | mapped |
| page „Organisation“ as ws375-ta | column „Rechte“: Dokumentation „Doku liest Buchladen“, the other teams „keine“; „Paket zuordnen“ per team to `https://rechte.ws375.<node>/mappings/new?group=Teams/<slug>` |
| first run (0.1.457) | no link: the instance has no own name, only the automatic address -- fixed in 0.1.458 |
| „Rollen & Rechte“ through the real admin door, as ws375-ta | „Teams des Mandanten“ with the four teams, the mapping named „Dokumentation“; the form filled with `Teams/doku` and the teams' groups offered |

**Not measured:** a real sign-in of anna375 that turns the mapping into an
assignment (the sync at sign-in is older and tested, §2.9); the pages in a
browser.

## Deutsche Zusammenfassung

Ein Mandant soll in seinen Ablagesystemen eine **Organisation für das
Unternehmen** (Name = Mandant, z. B. `pxx`) und **je Team eine** (`pxx-vertrieb`)
bekommen, jede mit eigenem Owner, danach **selbstverwaltet** (D1, von Jörg
entschieden). Der Ablagen-Vertrag bekommt ein Verb `stores_create_area` (ein
Bereich ist, was `stores_areas` heute schon auflistet; bei Forgejo die
Organisationen), im `about` angekündigt. Der Mandanten-Admin legt Unternehmen
und Teams auf einer Portalseite „Organisation“ an; die Plattform prüft den
Namen (kein fremdes Präfix), der Konnektor legt in Forgejo die Organisation für
den Owner an (über den Admin-Weg, ohne dass das Plattformkonto Mitglied
bleibt), privat. Mitglieder führt danach der Owner in Forgejo; die Plattform
merkt sich nur Titel, Name, ersten Owner und wo angelegt. Stufe 2: „Neu…“ im
Chat wählt den Bereich (unter dir oder eine Organisation).

**Angenommen am 25.11.2026**, alle Entscheidungen von Jörg einzeln: D1 die
Organisation führt ihre Mitglieder selbst; D2 Seite im Portal; D3 nur der
Mandanten-Admin legt an; D4 Forgejo über den Admin-Weg für den Owner (vorher
an `ws375-git` messen); D5 Namensregel erzwungen; D6 privat; D7 Owner ohne
Konto wird mit Satz abgelehnt; D8 **jedes Team bekommt gleich eine Gruppe
im Realm** `/Teams/<kurzname>` (über das Verb `groups` aus RFC-0045, nur
angelegt, nicht befüllt — die Gruppe ist für Rechte, die andere Apps später
daran hängen; sie vergibt keine Plattformrolle). Nichts gebaut; zuerst
Stufe 0, die Messung.

**Nachtrag 05.12.2026 -- Stufen 0–2 gebaut:** Der Admin-Weg in Forgejo ist
gemessen. Das Anlegen läuft über die Einrichtungstür des Konnektors (Art
`area`), nicht als MCP-Werkzeug: Nur der Mandanten-Admin legt an. Die Seite
„Organisation“ im Portal legt Teams samt Realm-Gruppe `/Teams/<kurzname>` an
und die Organisationen in Forgejo für den ersten Owner. „Neu…“ im Chat
0.32.0 wählt „unter dir“ oder eine Organisation. Der Konnektor braucht dafür
`write:admin` und `read:organization` (Forgejo +oaap.4).

**Nachtrag 05.12.2026 abends -- Stufe 3 für das Wiki:** Vorher gemessen: In
BookStack hängen Rechte nur an Rollen. Ein Regal, das nur seinem Owner gehört,
sieht niemand, auch der Owner nicht. Bücher erben die Rechte ihres Regals
nicht. Deshalb entschied Jörg **D9**: Die Tür legt für `/Teams/<kurzname>` eine
Wiki-Rolle an (wie „Editor“), das Team-Regal sehen nur diese Rolle und die
Wiki-Admins, und die Plattform nimmt den ersten Owner **einmal** in die Gruppe
auf (Verb `team_owner`). Weitere Mitglieder pflegt der Mandanten-Admin im
Realm. Ein Buch, das „Neu…“ in so ein Regal legt, bekommt die Rechte des
Regals, sonst wird es wieder entfernt. Gemessen in ws375 auf oaap-test
(0.1.456, Wiki 0.3.1). Nicht gemessen: eine echte Anmeldung im Wiki über den
Realm und die Seite im Browser.

**Nachtrag 05.12.2026 -- Rechte für Teams (§12):** Ein Paket an die Gruppe
`/Teams/<kurzname>` zu hängen ging schon (RFC-0045, Abbildung Gruppe → Paket,
bei jeder Anmeldung gelesen), nur kannte niemand die Teams. Jetzt nennt Identity
die Teams samt den Paketen ihrer Gruppe. Die Seite „Organisation“ zeigt sie in
der Spalte „Rechte“ und verlinkt „Paket zuordnen“ in die App „Rollen & Rechte“,
mit der Gruppe vorbelegt. Die App 0.5.0 listet die Teams unter „Gruppen“. Keine
neue Entscheidung nötig: Die Abbildung pflegt der Mandanten-Admin (RFC-0045).
Plattform 0.1.457.
