# Repository working agreement

## Architecture

- `scripts/chien-dev` sources every Bash file into one process; preserve its load order and `set -euo pipefail` behavior.
- Keep command orchestration in `scripts/commands/`, reusable backend operations in `scripts/modules/`, validation and paths in `scripts/core/`, and generated-file rendering in `scripts/generators/`.
- Treat `templates/` as inactive examples until the generators explicitly consume them. Runtime output belongs under ignored `generated/` paths.

## Safety and compatibility

- Preserve both DevContainer and Multipass behavior unless the task explicitly narrows scope.
- Destructive commands must validate the exact environment, refuse uncertain or running state, ask for confirmation, and re-check state after confirmation before deleting anything.
- Keep interactive flows and documented non-interactive flags compatible. Never treat generated development credentials as production-safe.

## Change workflow

- Discover existing behavior before adding it, then make the smallest coherent change.
- Update tests for behavior changes. Keep CLI help plus `README.md` and `README.zh-TW.md` aligned when user-facing commands or options change.
- Run `make verify` before handing off. State any Docker or Multipass behavior that could not be exercised locally.

<!-- ai-workflow:agent-skills:start -->
## Agent skills

### Issue tracker

Specifications and tickets are tracked in `pong1013/dev-environment-setup` GitHub Issues. See `docs/agents/issue-tracker.md`.

### Domain docs

This is a single-context repository with lazy root domain documentation. See `docs/agents/domain.md`.
<!-- ai-workflow:agent-skills:end -->

## Verification

- Verification seam: this repository exposes only complete verification; it has no bootstrap verification seam.
- Complete verification: `make verify`
- Complete verification command: `make verify`
- Success contract: after every deterministic check succeeds, verification emits the exact standalone stdout line `HARNESS_VERIFICATION_STATUS=complete`.
- Failure contract: verification exits non-zero without emitting the completion status when any check fails.
- Project checks: `scripts/verify.sh`, `tests/run.sh`, `scripts/validate-skills.rb`, `scripts/validate-ai-workflow.sh`, `.github/workflows/verify.yml`
- External limitation: Docker and Multipass integration are not exercised by the deterministic suite and must be disclosed when untested.

## Knowledge

- Repository instructions: `AGENTS.md`
- Issue tracker routing: `docs/agents/issue-tracker.md`
- Domain documentation routing: `docs/agents/domain.md`
- Domain language: `CONTEXT.md` (lazy; currently absent)
- Architecture decisions: `docs/adr/` (lazy; currently absent)

## Work artifacts

- Specifications: GitHub parent issues in `pong1013/dev-environment-setup`
- Ticket backend: GitHub Issues with sub-issues and dependency relationships

## Workspace

- Default branch: `main`
- Feature branch naming: `codex/<feature-slug>`
- Preserve unrelated working-tree changes: yes
- Workflow checkpoints: `.agents/runs/` is ignored, disposable local state and is never authoritative evidence of approval.

## Delivery

- Mode: `pull-request`
- Remote and target branch: `origin/main`
- Require Delivery Gate: yes
