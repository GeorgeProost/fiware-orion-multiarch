# Runbook: Orion v2 + Orion-LD on a Raspberry Pi 4 (x86 emulation)

The official Orion and Orion-LD images are x86 only. Instead of building them
for ARM, the Pi runs the x86 images through QEMU emulation. MongoDB runs natively.

Tested completely on a real Raspberry Pi 4 and works well: newdata,
updatedata, subscribe and webhooks all work for both Orion-LD and Orion v2.
This runbook is specifically for the Pi 4; on a Pi 5 the setup is
straightforward. Each step has a check; stop at the first check that fails.

## 1. Check the OS is 64-bit

    uname -m

Must print `aarch64`. If it prints `armv7l`, reinstall Raspberry Pi OS **64-bit**.

## 2. Install Docker (skip if `docker version` already works)

    curl -fsSL https://get.docker.com | sh
    sudo usermod -aG docker $USER
    # log out and back in, then:
    docker version
    docker compose version

## 3. Turn on x86 emulation (persists across reboots)

    sudo apt update
    sudo apt install -y qemu-user-static binfmt-support

Check:

    ls /proc/sys/fs/binfmt_misc/ | grep x86_64
    docker run --rm --platform linux/amd64 alpine uname -m

The second command must print `x86_64`.

If the check fails, use Docker's helper instead. It has to be run again after
every reboot:

    docker run --privileged --rm tonistiigi/binfmt --install amd64

## 4. Start the stack

Copy `docker-compose.yaml` to a folder on the Pi, then in that folder:

    docker compose pull
    docker compose up -d
    docker compose ps

All four services should be `running`. The brokers can need 20-30 seconds to
start under emulation.

## 5. Smoke tests

Versions:

    curl -s http://localhost:1026/version
    curl -s http://localhost:1027/version

NGSI v2: create an entity and read it back:

    curl -s -X POST http://localhost:1026/v2/entities \
      -H 'Content-Type: application/json' \
      -d '{"id":"Room1","type":"Room","temperature":{"value":21,"type":"Number"}}'
    curl -s http://localhost:1026/v2/entities/Room1

NGSI-LD: create an entity and read it back:

    curl -s -X POST http://localhost:1027/ngsi-ld/v1/entities \
      -H 'Content-Type: application/json' \
      -d '{"id":"urn:ngsi-ld:Room:1","type":"Room","temperature":{"type":"Property","value":21}}'
    curl -s http://localhost:1027/ngsi-ld/v1/entities/urn:ngsi-ld:Room:1

## 6. Troubleshooting

| Symptom | What to do |
|---|---|
| `exec format error` | Emulation is not active: redo step 3. |
| Orion v2 log says the MongoDB version is not supported | Change the image to `telefonicaiot/fiware-orion:3.10.1`, then `docker compose up -d`. |
| mongo exits with `Illegal instruction` | A mongo newer than 4.4 slipped in: keep `mongo:4.4.18`. |
| Broker very slow | Expected under emulation. Fine for demos; don't load-test. |

Logs:

    docker compose logs -f orion
    docker compose logs -f orion-ld

## 7. Stop / remove

    docker compose down          # stop, keep data
    docker compose down -v       # stop and delete all broker data

## The cell concept

This Pi setup exists to test a pattern that also runs in production: the
**broker cell**.

A cell is one context broker (Orion-LD recommended; Orion v2 where an
organisation already runs it) with its own database, serving a bounded set
of organisations, one tenant per organisation. Cells are added as demand
grows instead of growing one broker without limit, so no single broker
carries every tenant, and a problem in one cell affects only its
organisations.

Points that make the pattern work:

- **One tenant per organisation**, created only when that organisation
  actually activates — never pre-provisioned for everyone.
- **A router in front.** Organisations use one stable address; the router
  resolves organisation -> cell -> tenant, authenticates the caller, and
  applies rate limits. Brokers accept traffic only from the router,
  because Orion itself has no real authentication.
- **Cells are sized by measurement**, not by counting organisations:
  entity counts, request rates and latency, monitored with Prometheus and
  Grafana. When thresholds say a cell is full, new organisations go to a
  new cell; a heavy organisation can be migrated to its own broker.
- **The broker is an integration surface**, not the system of record. Keep
  the master copy in your own database and sync to the tenant; then a cell
  can be rebuilt or moved without data loss.

The Pi 4 setup above is for testing exactly this: tenant creation,
entity create/update, subscriptions and webhooks, on a desk, for the price
of a Pi. It proves the mechanics. Under x86 emulation it says nothing
about production performance — do not load-test on it.

## A production example

The same cell, in production, on native x86 hardware (no emulation):

- One Kubernetes namespace per cell (k3s is enough), containing Orion-LD,
  its MongoDB with persistent storage, and nothing else.
- Network policy: only the router may reach the broker port. The broker is
  never exposed directly to the internet.
- Secrets (database credentials, router credentials) in the cluster secret
  store, never in manifests or images.
- Prometheus scraping broker and MongoDB metrics; Grafana dashboards per
  cell with thresholds on tenants, entities, latency and error rate.
- Backups of the cell database on a schedule, and a rehearsed restore —
  even though the master copy lives elsewhere, a fast restore beats a
  full resync.
- Migration path when a cell fills: export the organisation's tenant,
  import it into the target cell, repoint the router, verify entity
  counts. The organisation changes nothing.

That is deliberately all: a cell is a small, boring, repeatable unit.
Boring is the point — it is what lets you run many of them.

## Native ARM64 findings (2026-12-18)

Official images checked on Docker Hub 2026-12-18:
`fiware/orion-ld:1.14.0`, `fiware/orion-ld:latest`,
`telefonicaiot/fiware-orion:4.7.0` and
`telefonicaiot/fiware-orion:latest` are **amd64 only**.
A Raspberry Pi 5 does not change that; it only makes
QEMU emulation faster. There is no official native
ARM64 Orion or Orion-LD download.

Community image `letsfiware/orion:4.0.0` is native
arm64 and was proven on a Raspberry Pi 4 on 2026-12-18:
`/version` reports `"machine": "aarch64"`, and tenant
isolation works (entity created with
`Fiware-Service: ES_04093` is visible in that tenant,
default tenant stays empty). Limits: Orion **v2 only**
(no NGSI-LD), version 4.0.0 is older than the pinned
4.7.0, and it is community-maintained.

MongoDB pin matters on Pi 4: `mongo:4.4.18` runs
natively, while the moving `mongo:4.4` tag dies with
exit 132 (ARMv8.2 instruction requirement; Pi 4 is
ARMv8.0, Pi 5 is ARMv8.2 and can run MongoDB 6+).

Entrypoint trap, same as official images: the
letsfiware entrypoint already adds `-fg -multiservice`;
adding `-multiservice` again crashes startup with a
usage error. Pass only `-dbURI mongodb://<mongo>:27017`.

Production direction for an ARM64-only cluster
(e.g. Raspberry Pi 5 nodes): build Orion-LD and
Orion v2 natively for ARM64 from official source
(aarch64 build is supported upstream), publish
multi-arch images to a registry, and prove tenant
isolation plus exact entity counts before use.
Until that build exists, native ARM64 means the
community v2 image above, and Orion-LD on ARM means
QEMU emulation.
