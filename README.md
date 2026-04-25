# teleproto3-bench

Go benchmark harness for [Teleproto3](https://github.com/ankuper/teleproto3) — performance, regression, and load testing for servers and reference implementations.

---

## Which of these are you?

### 📊 "I want to reproduce the published numbers"
→ Start at [`docs/reproducing.md`](docs/reproducing.md). The release tarball contains pinned versions of the bench binary, scenario files, and a results schema. Run:
```sh
./bench run --scenario scenarios/ws-throughput.yaml --target https://example.com:443
```
Output is JSON; compare with the published numbers in each scenario's `baseline.json`.

### 🧪 "I'm adding a scenario"
→ Start at [`docs/scenarios.md`](docs/scenarios.md). Scenarios are declarative YAML describing traffic patterns, duration, concurrency, and metrics to collect. The bench runner executes them deterministically against a live or synthetic Teleproto3 server.

### 🔗 "I want this in my CI release gate"
→ Start at [`docs/ci-integration.md`](docs/ci-integration.md). The harness emits machine-readable regression diffs; a CI job can fail on configurable thresholds (e.g. "throughput regresses > 5%"). GitHub Action in [`.github/actions/bench/`](.github/actions/bench/) when populated.

---

## Scope

- **In scope:** throughput / latency / connection-churn benchmarks, scenario-driven load generation, timing-fingerprint regression detection, memory / CPU profiling.
- **Out of scope:** protocol conformance (see [`ankuper/teleproto3/conformance/`](https://github.com/ankuper/teleproto3/tree/main/conformance)), security testing, end-user UX testing.

## Licence

Apache License 2.0 — see [`LICENSE`](LICENSE).

## Security

Bench findings that indicate a server vulnerability → [`SECURITY.md`](SECURITY.md).

## Governance

Maintainer and response SLA → [`OWNERSHIP.md`](OWNERSHIP.md). Contributing → [`CONTRIBUTING.md`](CONTRIBUTING.md).
