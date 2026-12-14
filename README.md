# `nano/spool`

**Native OCSF 1.10.0 Ingest Front Door, Columnar Storage Engine, WAL, Compactor, Tier-0 Real-Time Detections, OTLP Store, and Two-Gear Native-nPL Query Engine** — built in Rust for [nano](https://github.com/nano-rs/nano).

`nano/spool` replaces ClickHouse and external Vector sidecars with a unified, stateless-friendly Rust engine purpose-built for high-throughput security telemetry (validated past 20+ TB/day at a fraction of legacy SIEM vCPU/RAM footprints) and sub-second concurrent agentic hunting.

## Core Architecture

- **Multi-Protocol Ingest Front Door (`src/ingest/`):**
  - Native HTTP JSON/NDJSON (`/ingest`), Splunk HEC (`/services/collector/event`), Direct OCSF, OTLP/HTTP logs/traces/metrics (`/otlp/v1/*`, JSON + Protobuf), Vector Native v2 gRPC over mandatory mTLS (`:6000`), and native Syslog TCP.
  - Embedded VRL 0.38 runtime with 64 built-in OCSF parsers (`deploy/parsers-ocsf/`), live parser registry hot-reload, and integrated [`nano/etch`](https://github.com/nano-rs/etch) schema-drift detection & auto-healing.
- **Columnar `.seg` v3 Storage, WAL & Object-Store Tiering (`src/storage/`):**
  - Per-segment Zstd + FSST compression, deterministic Binary Fuse (`xorf`) IOC/token filters, min-max time/numeric pruning, dictionary-direct encoding, and crash-safe sharded WAL.
  - Hot NVMe + cold object-store tiering (S3, GCS, Azure Blob, MinIO/S3-compatible) with multi-VM stateless ingest HPA and Postgres segment catalog coordination.
- **Two-Gear Native-nPL Query Engine (`src/query/`):**
  - **Gear 1 (Pure Rust):** Vectorized dictionary-direct filter evaluation, binary-fuse segment pruning, top-K rank-map sorting, and native pure-Rust cold-tier Parquet/segment scanning — serving millisecond needle-in-a-haystack and multi-day searches under 100+ concurrent agents.
  - **Gear 2 (Embedded MIT DuckDB):** Zero-copy Arrow C Data Interface bridge for arbitrary analytical aggregations, `stats`, `join`, `subsearch`, `bin`, and SQL over OCSF 1.10.0.
- **Tier-0 Real-Time Detections & OTLP Telemetry (`src/detections/`, `src/storage/otel_store.rs`):**
  - Inline streaming evaluation on the ingest hot path plus native OpenTelemetry metrics/traces/logs storage.

## Build & Test

```bash
cargo build --release
cargo test --lib
```

## Related Repositories

- [`nano-rs/nano`](https://github.com/nano-rs/nano) — Full open-core nano SIEM platform
- [`nano-rs/etch`](https://github.com/nano-rs/etch) — Autonomous OCSF 1.10.0 → VRL 0.38 parser compiler & 5-gate CEGIS verifier
- [`nano-rs/parsers`](https://github.com/nano-rs/parsers) — Official community OCSF parser catalog

## Mirror Notice

This repository is automatically mirrored from the `nano-spool/` crate inside `nano` on each release.

## License

Licensed under `AGPL-3.0-or-later`. See [`LICENSE`](LICENSE) for details.
