# Security Policy

## Reporting a vulnerability

**Do not open a public issue for suspected vulnerabilities.**

Use GitHub's private vulnerability reporting flow on this repository, or coordinate with the `ankuper/teleproto3` security contact (see [that repo's `SECURITY.md`](https://github.com/ankuper/teleproto3/blob/main/SECURITY.md)).

Include:
- A description of the issue and its expected impact.
- Reproduction steps or scenario file that triggers it.
- Bench tag and target-server tag where applicable.

We aim to acknowledge within **72 hours**.

## Scope

In scope:
- Bench-harness defects that produce misleading performance results in a way that masks a real regression.
- Timing-fingerprint detection defects (the bench's own timing affecting measurement).
- Supply-chain issues in the release pipeline.

Out of scope:
- Server vulnerabilities found via the bench — report to [`ankuper/teleproto3`](https://github.com/ankuper/teleproto3) or the relevant client fork.
- CDN / provider issues — report upstream.
- Performance issues in the protocol itself — open a normal issue on [`ankuper/teleproto3`](https://github.com/ankuper/teleproto3).

## Disclosure

Coordinated disclosure preferred. Security advisories published on the GitHub Security tab once a fix is in a tagged release.
