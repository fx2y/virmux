# virmux

Firecracker KVM microVM harness in Go with a `virtio-vsock` tool appliance, content-addressed VM images, snapshot/zygote resume with deterministic cold-boot fallback, and dual-write SQLite + NDJSON trace ledgers.

## Architecture

```text
Host (cmd/virmux)                        Guest (cmd/virmux-agentd)
  |-- Firecracker VMM (firecracker-go-sdk)
  |-- Content-addressed image (vm/images.lock -> .cache/ghostfleet/images/<sha>/)
  |-- RO rootfs (/dev/vda) + RW per-agent ext4 data volume (/dev/vdb -> /data)
  |
  |--- UDS -> AF_VSOCK: CONNECT <port> --->|
  |<-------------- OK <port> --------------|
  |<--- READY v0 tools=shell,fs,http ------|
  |--- [u32le len][JSON request] --------->|  (shell.exec, fs.read/write, http.fetch)
  |<-- [u32le len][JSON response] ---------|
  |
  |-- Dual-write evidence plane:
        1. runs/<run_id>/trace.ndjson (append-only event stream + trace.jsonl compat link)
        2. runs/virmux.sqlite         (WAL + FK + indexes: runs, events, artifacts, tool_calls)
```

### Key components

- **Firecracker microVM runtime (`internal/vm`)**: Launches microVMs via `firecracker-go-sdk` with read-only rootfs (`rootflags=noload`), writable per-agent ext4 data volumes, host-side shutdown watchdog (`SIGKILL` + `vm.watchdog.kill` event on stall), and Firecracker log/metric FIFO draining with lost-counter telemetry.
- **`virtio-vsock` tool appliance (`cmd/virmux-agentd`, `internal/transport/{vsock,rpc}`, `internal/agentd`)**: Framed `u32le`-length JSON RPC over `AF_VSOCK` with bounded `CONNECT` retry to absorb guest init races, synchronous `req_id` multiplexing, deny-by-default tool allowlists (`shell.exec`, `fs.read`, `fs.write`, `http.fetch`), and canonicalized `/data` path guards.
- **Content-addressed VM images (`vm/image-src/manifest.json`, `vm/images.lock`)**: Pinned SHA-256 kernel, Firecracker binary, and rootfs inputs build immutable artifacts under `.cache/ghostfleet/images/<sha>/`. `vm/images.lock` selects the active digest; `doctor` hard-fails on missing artifacts or host invariant drift.
- **Zygote and snapshot resume (`vm-zygote`, `vm-resume`)**: Captures memory + vmstate snapshots for fast resume. Snapshot failures tear down the VMM cleanly and fall back to cold boot while persisting `resume_mode` (`snapshot_resume` or `fallback_cold_boot`) and `resume_error` in the ledger.
- **Dual-write evidence ledger (`internal/trace`, `internal/store`, `export`/`import`)**: Writes `trace.ndjson` before SQLite (`runs`, `events`, `artifacts`, `tool_calls` receipts with input/output hashes). Run bundles export deterministically (`tar --sort=name --mtime='@0'` + `zstd`) and round-trip via `virmux import`.
- **Skill evaluation and research planes (`internal/skill/*`)**: Deterministic skill linting, judge scoring, A/B comparison, canary rollback, and map-reduce research orchestration built on the same run/evidence ledger.

## Requirements

- **Live microVM execution requires Linux with KVM**: Ubuntu 24.04 x86_64 bare-metal (or nested-virtualization host) with read/write `/dev/kvm`, Firecracker, `e2fsprogs`, `sqlite3`, `jq`, `zstd`, and `mise`.
- **Unit tests and static checks (`go vet`, `go test`) run without KVM** on Linux or macOS using mock booters, local Unix socket vsock fixtures, and temporary SQLite databases.

## Quickstart

### Build and unit tests (no KVM required)

```bash
go vet ./...
go test ./...
```

### Live VM workflow (Linux bare-metal with `/dev/kvm`)

```bash
# Verify host KVM, Firecracker, ulimit, and socket prerequisites
mise run doctor

# Build content-addressed image artifacts and stamp vm/images.lock
mise run image:build
mise run image:stamp

# Boot a microVM smoke run and validate trace + SQLite invariants
mise run vm:smoke
mise run trace:validate ::: db:check

# Snapshot zygote, resume, and benchmark cold vs snapshot latency
mise run vm:zygote
mise run vm:resume
mise run bench:snapshot
```

### CLI entrypoints

```text
virmux <vm-run|vm-smoke|vm-zygote|vm-resume|skill|research|export|import|slack-server>
virmux skill <lint|run|judge|replay|ab|promote|refine|suggest>
virmux research <plan|map|reduce|replay|run|timeline>
```

## Package layout

```text
cmd/
  virmux/            Host CLI, VM orchestration, skill/research commands, bundle export/import
  virmux-agentd/     In-guest vsock tool daemon
internal/
  vm/                Firecracker lifecycle, drives, snapshot/resume, watchdog, FIFO drains
  transport/
    vsock/           AF_VSOCK UDS CONNECT dialer with bounded retry + handshake telemetry
    rpc/             u32le-framed JSON RPC codec and request multiplexer
  agentd/            Guest RPC server, protocol types, and sandboxed tool handlers
  agent/             Per-agent persistent data volume and snapshot metadata store
  trace/             Append-only trace.ndjson emitter and schema validator
  store/             SQLite WAL/FK ledger for runs, events, artifacts, tool_calls, evals
  skill/             Skill spec linting, execution, judging, A/B gates, promotion, research DAG
  slack/             Loopback Slack event ingestion server
vm/                  Pinned image source manifest (image-src/manifest.json) and images.lock
scripts/             Orchestration wrappers and certification gates invoked by mise.toml
docs/                ADRs, RFCs, ops runbooks, and E2E operator drillbooks
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
