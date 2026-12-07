# FIWARE Orion Context Broker (Multi-Arch / ARM64)

Reproducible multi-stage Docker builds for **FIWARE Orion Context Broker (NGSI-v2)** targeting native `aarch64` / `arm64` hardware (such as the Raspberry Pi 5 running Debian Bookworm).

## Why This Repo Exists

Official FIWARE Orion container images historically targeted `x86_64` (`amd64`). On `aarch64` Debian Bookworm hosts, building Orion from source requires static archives (`.a`) for core C dependencies—most notably `libmosquitto.a`, which Debian's `libmosquitto-dev` package omits in favor of shared objects (`.so`).

This repository solves that cleanly inside a self-contained multi-stage `Dockerfile` without host-level hacks or manual patches.

## Pinned Dependency Versions (`orion-v2`)

| Component | Default Version | Build Method |
| :--- | :--- | :--- |
| **FIWARE Orion (NGSI-v2)** | `3.11.0` | Compiled from source (`BUILD_RELEASE`) |
| **MongoDB C Driver (`libmongoc`)** | `1.24.3` | Compiled from source (`ENABLE_STATIC=ON`) |
| **GNU `libmicrohttpd`** | `0.9.75` | Compiled from source (`>= 0.9.71` for `MHD_Result`) |
| **Eclipse Mosquitto (`libmosquitto`)** | `2.0.11` | Compiled from source (`WITH_STATIC_LIBRARIES=yes`) |
| **Base Image** | `debian:bookworm-slim` | Multi-stage (`builder` + minimal `runtime`) |

## Building on Raspberry Pi 5 (`arm64`)

The `Dockerfile` defaults to `-j2` parallel compile jobs to prevent out-of-memory kills and thermal throttling on 4 GB / 8 GB Raspberry Pi 5 boards.

```bash
cd orion-v2
docker build --progress=plain -t fiware-orion-v2:3.11.0-arm64 .
