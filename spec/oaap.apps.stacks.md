# oaap.apps.stacks — Guest Stacks: Found, Adopted, Exposed

- **ID:** `oaap.apps.stacks`
- **Version:** 0.2
- **Maturity:** draft. 0.2 completes RFC-0122 stage 1 (oaap-reference
  0.1.442-0.1.444): the package `portainer` with the Docker socket
  (`oaap.apps.runtime` 2.46), the reading adapter `portainer` (§8), and
  adoption and exposure from the page `/stacks` (§7). 0.1 (0.1.440/0.1.441)
  was the profile, discovery, adoption, exposures, healing, tiles and the
  page as a list. Backup (stage 2) and the eye (stage 3) are not part of 0.2.
- **Based on:** RFC-0122 (D1–D16), RFC-0011 (node profiles), RFC-0008
  (`server_admin`), `oaap.core.gateway` (the site body of an instance, the
  gate), `oaap.core.tenant` (one name space per tenant)

## 1. Purpose

A guest stack is a Compose project on a node that OAAP did not create and
does not keep. The operator keeps it (with Portainer or by hand). OAAP puts
its door in front: a name, a certificate and the tenant's sign-in. OAAP
never writes into a stack (D8). Every tile and page of a guest stack says so
with the mark „Gast-Stack — gepflegt vom Betreiber dieses Knotens, nicht von
der Plattform“.

## 2. The profile

1. A node reads nothing about foreign containers without the profile
   `stacks` (set on the machine, `oaap profile add stacks`). Without it,
   `oaap stacks list` lists nothing and the portal page has nothing to show.
2. The profile cannot be removed while a stack is adopted. Removing it
   deletes the portal's view file (`stacks-view.json`).

## 3. Discovery

1. The contract is `docker inspect` of every container (D7). A container is
   OAAP's own, and never listed, when its compose project is `oaap`, or it
   carries the label `oaap.instance` (every app container since 0.1.440),
   or its name is one the registry records. A name prefix alone never makes
   a container OAAP's.
2. Foreign containers are grouped by `com.docker.compose.project`. Per
   service: container (the first by name when scaled), image, state, health,
   networks, socket mount, ports open on all interfaces. Per stack: named
   volumes, bind mounts.
3. A port open on all interfaces is shown as „OFFEN AM GATEWAY VORBEI“.
4. A foreign container without a compose project is listed as a single and
   cannot be adopted in 0.1.
5. Everything a stack reports is foreign text and is shown as text.

## 4. Adoption

1. `oaap stacks adopt <project> --tenant <label> [--title] [--description]`
   gives a found stack exactly one tenant (D4). The record is
   `/var/lib/oaap/stacks.json`.
2. `oaap stacks retire <project>` removes every exposure, the gateway leaves
   the stack's networks, and the record goes. The stack keeps running.

## 5. Exposures

1. `oaap stacks expose <project> --name <n> --service <s> --port <p>
   [--access tenant|roles|public] [--roles ...] [--identity]
   [--confirm-public]`.
2. Refused: a service that is not part of the running stack; a service that
   mounts the Docker socket or is Portainer; a service in no network of its
   own (only `bridge`/`host`); `roles` without valid roles (`user`,
   `keyuser`, `admin`, `support`); `public` without `--confirm-public` (D9).
3. The name shares the tenant's name space with its instances: an exposure
   cannot take an instance's name, and an instance cannot take an
   exposure's.
4. The gateway joins the stack's network and routes to the **container
   name**, never to a service name another network could also answer to.
5. The site is written into `guest-stacks.caddy` with the site body of an
   instance (the tenant check, the roles, the host names of the tenant's
   domains). The identity headers `X-OAAP-*` are removed before the stack,
   unless the exposure was made with `--identity`.
6. When the container does not answer, the gateway answers 503 with the
   platform's own text.
7. Every adoption, exposure, removal and retirement is written to the
   tenant's log.

## 6. Healing

The minute sweep (`access sweep`) joins the gateway again to a stack's
network when the stack was redeployed with a new network, and rewrites the
portal's view file. Measured: within one minute, nobody touching OAAP.

## 7. The portal

1. A tile per exposure on the launchpad of the owning tenant, with the
   mark; never on another tenant's launchpad.
2. `/stacks` for the `server_admin` only: found stacks, singles, adopted
   stacks with state (`running` / `partial` / `down` / `gone`) and exposures.
   A tenant admin gets 403.
3. From 0.2 the page adopts a found stack (tenant, title), exposes a service
   of an adopted one (name, service, port, access, roles, identity, the
   second confirmation for `public`), removes an exposure and retires a
   stack (with a tick "wirklich"). The portal hands the request to the host
   as action `stacks`; the host takes the role from the acting person's own
   record, never from the request, and runs the same functions as
   `oaap stacks`, with every check they make.
4. With a connected adapter the page names Portainer's version and, per
   stack, Portainer's id, Git reference and commit, and the number of
   variables.

## 8. The adapter `portainer` (reading)

1. **The package.** `portainer` (Portainer CE, pinned) installs only on a
   node with the profile `stacks` and only with `--confirm-docker-socket`
   (runtime 2.46). Its door is the `server_admin`'s; behind it Portainer
   asks for its own local admin. The first admin is made from the
   instance's generated secret `PORTAINER_ADMIN_PASSWORD` through
   `--admin-password-file` at the first start, so there is no window in
   which someone else could create it (RFC-0122 §1.5 M1). No port is
   published.
2. **Connecting.** `oaap stacks portainer connect <instance>` (root):
   generates the password if it is empty, waits for Portainer, signs in as
   the local admin, turns Portainer's telemetry off, finds the environment
   that is this node's Docker (`unix://`), deletes the token it made
   before (first: a fresh database gives the new token the old number) and
   makes an access token. The token is kept in
   `/var/lib/oaap/data/stacks/portainer.json`, mode 0600, never shown and
   never logged. `status`, `password` (the local admin's, shown to root at
   the machine on purpose, written to the log as shown) and `disconnect`.
3. **Reading.** Every minute with the view: `GET /api/stacks` with the
   token. Per stack of this node's environment: id, name, state, Git (URL,
   reference, path, commit) and the **names** of its variables. A
   variable's value never leaves the adapter. A stack's compose project is
   Portainer's stack name in lower case. Portainer away or refusing is a
   state on the page, not a failure.
4. **The definition.** `oaap stacks definition <project>` prints the
   Compose file Portainer keeps, with the names of the variables.
5. **Adoption** records `adapter: portainer` when Portainer knows the
   stack, else `docker`.
6. **Honest limit.** Portainer's access tokens carry the rights of the user
   who made them; OAAP uses the token for reading only (RFC-0122 §8, until
   stage 5) -- the token itself could write.

## 9. Conformance

Covered (test `test_guest_stacks`, 0.1, and `test_guest_stacks_portainer`,
0.2, each line with a bait): RFC-0122 §12 lines 1 (no foreign container and
no socket without the profile), 2 (no route before adoption), 3 (list and
tile), 4, 5 (the gate of a `roles` exposure), 6, 12, 13; the socket grant
(only true, only with the profile, only confirmed, never a rehearsal, the
`server_admin` door); the adapter (names of variables only, the order of
the tokens on connect). Lines 7–11 are backup (stage 2).

## Deutsche Zusammenfassung

**Was gebaut ist (oaap-reference 0.1.440/0.1.441, RFC-0122 Stufe 1).** Mit
dem Profil `stacks` listet ein Knoten fremde Compose-Projekte. Eigene
Container erkennt OAAP am Projekt `oaap`, am Label `oaap.instance` und an
den Namen aus der Registry, nie am Namenspräfix. Der server_admin
**übernimmt** einen Stack für genau einen Mandanten und **gibt Dienste
frei**: Zugang `tenant` (Standard), `roles` oder `public` (nur mit
`--confirm-public`). Das Gateway tritt dem Netz des Stacks bei und leitet an
den Containernamen. Identitätsköpfe werden entfernt, außer mit
`--identity`. Fällt der Container aus, kommt 503 mit Plattformtext. Wird
der Stack mit neuem Netz neu ausgerollt, heilt der Minutenlauf das. Der
Mandant sieht eine Kachel mit dem Hinweis „Gast-Stack — gepflegt vom
Betreiber“; der server_admin sieht die Seite `/stacks`.

**Seit 0.2 (0.1.442–0.1.444) auch gebaut:** das Paket `portainer`
(Portainer CE 2.45.4) mit dem Docker-Socket — nur mit Profil `stacks`, nur
nach `--confirm-docker-socket` an der Kommandozeile, die Tür nur für den
server_admin. `oaap stacks portainer connect <instanz>` macht OAAP zum Leser:
Kennwort des lokalen Admins aus dem Geheimnis der Instanz, Telemetrie aus,
ein Zugangs-Token nur für root. Die Seite zeigt je Stack, was Portainer weiß
(Nummer, Git, Commit, Namen der Variablen — nie Werte). Übernehmen,
Freigeben, Entfernen und Nicht-mehr-Übernehmen gehen jetzt auch auf der
Seite `/stacks`. **Offen:** Sicherung (Stufe 2), Beobachtung (Stufe 3),
Anmeldung in Portainer über den Anmeldedienst, ein vorhandenes Portainer
anmelden (Stufe 4).
