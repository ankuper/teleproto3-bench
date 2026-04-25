# Ownership & Governance

## Maintainer

- **@ankuper** — primary maintainer.

Per-area CODEOWNERS pointers live in `.github/CODEOWNERS` when populated.

## Response SLA

Security reports → 72-hour acknowledgement (see [`SECURITY.md`](SECURITY.md)).

Other issues → best-effort response.

## Decision-making

- **Runner changes** (`cmd/`, `internal/`): backwards-compatible within a MINOR; breaking CLI / schema changes require MAJOR bump.
- **Scenario additions**: additive; new scenarios accepted with their `baseline.json` captured on a documented reference server.
- **Scenario removals / breaking renames**: MAJOR bump; deprecation period of one MINOR release.
- **Results schema**: versioned via `schema_version` field; MAJOR bump on breaking change.

## Relationship to other repos

- [`ankuper/teleproto3`](https://github.com/ankuper/teleproto3) — protocol + reference library; consumed by this repo.
- [`ankuper/teleproto3-installer`](https://github.com/ankuper/teleproto3-installer) — provisions servers this repo benchmarks.

## Succession

If @ankuper is unreachable for 90 days, the community may nominate a successor via a GitHub issue; consensus process per the teleproto3 ecosystem governance.
