# AGENTS.md — issue-orchestrator

GitHub-only trusted-event router to persistent OpenCode ticket-agent chats.
The router filters trusted authors, persists issue-to-chat identity and event
cursors, and forwards compact metadata; the ticket agent reads GitHub itself
and owns source changes, commits, pushes, PRs, comments and follow-ups.
OpenCode is the first backend, not a core dependency; provider login,
credential refresh and private OpenCode session storage remain the
operator's. V1 is GitHub-only — GitLab/Jira adapters and npm publishing are
not part of this workflow. English.

## Prerequisites and commands

Node >= 24, pnpm 11.23.0 (pinned via `packageManager`); install with
`pnpm install --frozen-lockfile`. No credentials, real customer data, or
generated build artifacts (`dist/`) in commits.

- `pnpm test` — lint + build + hermetic suite (`test/run-parallel.mjs`): no
  network or provider credentials needed; up to four scripts in parallel
  (`TEST_CONCURRENCY` 1–8), fail-fast, one buffered output block per script.
  Partial run: `pnpm build && node test/run-parallel.mjs <named canonical
  scripts>` (the list in that file is authoritative). The `TEST_FILES`
  override exists only for the `test/test-parallel.mjs` self-test and must
  never target the runner itself. Scripts that touch the filesystem work in
  their own `mkdtempSync` directory and must not change the shared cwd.
- `pnpm typecheck`; `pnpm lint` (`eslint src`, including no-explicit-any);
  `pnpm build`; `pnpm check` = lint + typecheck + test.
- Coverage limits: `pnpm test` does not run the separate CI jobs below, nor
  the opt-in real-container check `ISSUE_ORCHESTRATOR_REAL_CONTAINER=1
  pnpm test`, which additionally requires the preloaded
  `issue-orchestrator-builder:node24-pnpm11.23.0` OCI image and a daemon
  that can mount the fixture (see `docs/providers.md`).
- Ratchet fast tier, locally when v0.8.0 is installed:
  `ratchet check --config=ratchet.config.jsonc --tier=fast --no-ratchet`.
  If unavailable or a different version is installed, CI is authoritative.

## Gates (authoritative detail: `docs/quality-gates.md`)

Required contexts on `main`: `test (ubuntu-latest)`, `test (macos-latest)`
(each: full suite, `pnpm audit --prod`, pinned Ratchet v0.8.0 fast tier;
macOS additionally validates the generated launchd plist), `docker-image`,
`service-linux-container`, `gitleaks`. Ratchet is a step inside both `test`
jobs, not a standalone required context.

Ratchet ceilings prohibit TODO/FIXME markers and explicit `any` in tracked
`src/`, and lines mentioning `SKILL_DIR`/`agents/skills` in tracked `src/` or
`test/`; the extracted core must not grow back into its skill. All current
rules use `auto` baselines, which tighten on green checks; do not hand-edit or
recommend raising them. `baseline raise` applies only to `fixed` baselines;
none are configured here (CI pins Ratchet v0.8.0).

## Workflow

Never push directly to `main`: changes go through a PR with green required
checks (the ruleset also requires up-to-date branches); open a GitHub issue
for substantial proposals. Before requesting review, inspect the complete
proposed range against its base (not only the final commit), run applicable
checks, and explain behavior, risks, and any checks that could not be run.
Keep changes focused; update documentation/tests when behavior changes.

One-maintainer exception (`docs/quality-gates.md`): when a second human
maintainer is unavailable, obtain an independent full-range review before
push and record the verdict/evidence in the PR; the ruleset requires zero
native approvals, so this procedural review is not a GitHub approval check.
Merge only after every required context is green.
