# oaap.apps.stacks — Guest Stacks: Found, Adopted, Exposed

- **ID:** `oaap.apps.stacks`
- **Version:** 0.1
- **Maturity:** draft. 0.1 is RFC-0122 stage 1 as built in oaap-reference
  0.1.440 (0.1.441: the view file goes with the profile; the portal reads a
  missing view file as empty). Built: the profile, discovery from Docker's
  own report, adoption with one tenant, exposures with `tenant` / `roles` /
  `public`, healing in the minute sweep, tiles with the mark, the page
  `/stacks` for the `server_admin`. **Not built yet** from stage 1: the
  package `portainer` and the `portainer` adapter (reading); adoption and
  exposure are command-line only (`oaap stacks`), the portal shows them.
  Backup (stage 2) and the eye (stage 3) are not part of 0.1.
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

## 8. Conformance

Covered in 0.1 (test `test_guest_stacks`, each line with a bait): RFC-0122
§12 lines 1 (no foreign container without the profile; the package
`portainer` is not built), 2 (no route before adoption), 3 (list and tile),
4, 5 (the gate of a `roles` exposure), 6, 12, 13. Lines 7–11 are backup
(stage 2).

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

**Noch nicht gebaut:** das Paket `portainer` und der lesende
Portainer-Adapter. Übernehmen und Freigeben gehen in 0.1 nur über die
Kommandozeile (`oaap stacks …`). Sicherung (Stufe 2) und Beobachtung
(Stufe 3) folgen.
