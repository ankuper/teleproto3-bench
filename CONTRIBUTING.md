# Contributing to teleproto3-bench

Thanks for your interest.

## What lives where

- `cmd/bench/` — Go entrypoint. Single binary.
- `internal/` — runner, scenario parser, metric collectors, timing instrumentation.
- `scenarios/` — declarative YAML scenario files. Each has a `baseline.json` sibling recording reference results.
- `docs/` — reproducing guide, scenario authoring, CI integration, results schema.
- `testdata/` — fixture payloads, timing vectors, mock server state.

## Ground rules

- **Go modules.** Target the latest stable Go. Dependencies minimised; `go mod tidy` passes.
- **Deterministic scenarios.** Scenario runs with a pinned seed + pinned duration + pinned concurrency MUST produce identical-shape JSON output modulo timing (which is what we're measuring).
- **Timing-fingerprint discipline.** The bench is itself a timing-sensitive process. Internal scheduling uses monotonic clocks; timestamps are nanoseconds. No `time.Now()` arithmetic in hot paths.
- **Zero telemetry.** The bench runner does not phone home. Results stay local unless the operator uploads them explicitly.
- **Results schema versioned.** `results.json` carries a `schema_version` field; breaking changes bump MAJOR.

## PR scope

Keep PRs focused on one of: runner internals, scenario, collector, docs, tests. New scenarios are additive and welcome; they MUST include a `baseline.json` captured on a documented reference server.

## Releases

SemVer. Tags `vX.Y.Z`. Releases ship: (a) the `bench` binary for macOS/Linux amd64+arm64, (b) the scenario set, (c) SHA-256 sums, (d) detached GPG signature.

## Relationship to other repos

- Consumes [`ankuper/teleproto3`](https://github.com/ankuper/teleproto3) protocol and reference library for in-process synthetic workloads.
- Exercises servers provisioned by [`ankuper/teleproto3-installer`](https://github.com/ankuper/teleproto3-installer).
- Distinct from [`ankuper/teleproto3/conformance/`](https://github.com/ankuper/teleproto3/tree/main/conformance): conformance validates behaviour; bench measures performance.
