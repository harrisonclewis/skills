---
name: ci
description: The CI pipeline - the same commands as a laptop, service containers mirroring compose, repo-pinned toolchains, caching, failing on everything and artifacts on failure. Use when writing or changing a workflow or debugging a CI-only failure.
---

# CI

CI is the one place where the suite runs on a clean checkout with only committed files. If it runs anything a laptop doesn't, it stops being evidence that the code works and starts being a second, drifting definition of how to build.

## When to use

- Writing a project's CI workflow, or changing it.
- Adding a service, a job, caching or artifacts.
- Debugging "passes locally, fails in CI" (or the reverse).

The targets it calls are `dev-loop`'s; the settings it reads are `env-files`' (`compose.yaml`, `.env.testing`); the e2e runs it starts are `test-databases`'.

## References

| File | Read when |
| --- | --- |
| [references/ci.md](references/ci.md) | Writing or changing the workflow: the skeleton, the rules, job layout, debugging CI-only failures |

## 1. CI

- **CI runs the laptop's commands:** `make install`, `make test check build`, install the browser, `make test-e2e`. No test settings in the CI YAML: they come from `.env.testing`, exactly as on a laptop. If CI needs a step a laptop doesn't, that is a missing target.
- **Service containers mirror `compose.yaml` and `.env.testing`:** same images and tags, same credentials, the test database name, and a healthcheck on each.
- **Toolchains come from the repo** (`go-version-file`, `.nvmrc`/`engines`, `.tool-versions`) and dependency caches are keyed on the lockfiles.
- **Fail on everything:** lint, types, format, docs links, convention checks, guard self-tests, unit, integration, build and e2e. No `continue-on-error`, no retries to hide flakiness, no skipped suites.
- **Upload artifacts on failure:** e2e traces, screenshots and videos (`test-results/`), the report, and the e2e server's log, so a red run can be diagnosed without re-running it.
- Start with **one job** that mirrors the laptop; split into parallel jobs (check, test, e2e) only when the wall-clock time matters, each still calling make targets.

Details and a workflow skeleton: [references/ci.md](references/ci.md).

## Pre-merge checklist

- [ ] CI runs the same targets, fails on every check, and uploads traces and screenshots on failure.
