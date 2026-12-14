# Repository Standards

Per-repo governance layer for `aptu-dev/aptu`. The org-level baseline is
defined in [ORG-STANDARDS.md](https://github.com/aptu-dev/.github/blob/main/ORG-STANDARDS.md)
and enforced by the org rulesets managed from `aptu-dev/.github`; this
document maps the artifacts that implement the baseline here and records
the (few) overrides.

## Org ruleset compliance

- **Main Branch Protection** (org ruleset, `evaluate` during rollout):
  applies to `main`; requires pull-request-only merging, signed commits,
  and the `DCO` status check. No per-repo divergence.
- **Release Tag Protection** and **Tag Immutability** (org rulesets,
  `active`): cover all `v*` tags. No per-repo divergence.
- **Required checks**: the org ruleset requires `DCO` only. This repo
  additionally treats `CI Result` as its aggregate check once the org
  ruleset is promoted to `active`; per-repo rulesets will be added at
  that point if repo-specific checks are needed.

## Artifact map

| Path | Purpose |
|------|---------|
| `AGENTS.md` | AI agent project context |
| `LICENSE`, `LICENSES/` | Dual license (MIT OR Apache-2.0) texts |
| `REUSE.toml` | SPDX copyright and license annotations for all repo files |
| `.commitlintrc.yml` | Conventional Commits ruleset for commitlint |
| `.markdownlint.jsonc` | markdownlint-cli2 configuration |
| `.github/workflows/ci.yml` | Commitlint (skipped for Renovate branches), cosign-verified secret scan, cargo build + test; aggregates into `CI Result` |
| `.github/workflows/security-lint.yml` | Reusable security and lint checks (secret scan, zizmor, REUSE, markdownlint) on a weekly schedule and on pushes/PRs to `main` |

## Overrides

None. No repo-level rulesets, divergent merge settings, or extra
required checks beyond the org baseline at this time.

## Current state

The Rust crate is at version 0.0.1 with a minimal `src/`; artifact and
check requirements above are in place and will be revisited as the
crate grows.
