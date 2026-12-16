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
