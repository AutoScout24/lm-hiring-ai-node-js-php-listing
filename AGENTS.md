# Agent instructions

Keep changes scoped to the task and preserve useful repository instructions.
Claim verification only for checks actually run or inspected CI evidence; report
skipped checks and remaining uncertainty.

When using Harness Composer, use `.harness-composer/bin/harness-composer`.
Its lifecycle events are activated by the invoking skill or workflow. The shim's
presence alone does not activate them.

## Repository context

This repository is a hiring assessment. Keep application changes within the
assessment task. The [root README](README.md) documents the Docker Compose and
Make setup, frontend/backend boundary, and API entry points.

- `fe/` owns the Next.js frontend and Jest tests. See [frontend guidance](fe/README.md).
- `be/` owns the Laravel API and PHPUnit tests. Use the root README for this
  repository's backend setup.

## Agent contracts

Before starting an activity below, read and follow its linked contract:

- Modifying `AGENTS.md`, agent contracts, or documentation:
  [Documentation contract](docs/contracts/documentation.md).

- Reviewing code when requested: [Code review contract](docs/contracts/code-review.md).

## Review guidelines

Do not review or comment on files in `.harness-composer/`.
