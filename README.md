# FIWARE Orion Context Broker (Multi-Arch / ARM64)

Reproducible multi-stage Docker builds for **FIWARE Orion (NGSI-v2)** and **FIWARE Orion-LD (NGSI-LD)** on native `aarch64` / `arm64` hosts (such as Raspberry Pi 5 running Debian Bookworm).

## Builds
- `orion-v2/` — Orion `3.11.0` (`contextBroker`)
- `orion-ld/` — Orion-LD `1.13.0` (`orionld` with GEOS, Kafka, and PostgreSQL client libraries)

All builds use `-j2` by default to keep memory usage and thermals safe on Raspberry Pi 5.
