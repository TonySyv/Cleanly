# Project Constitution (AGENTS.md)

Project: `Cleanly`
Created: `2026-12-03`
Owner: Tony

This file is the working contract for every agent (Polly, Claude Code, Codex, Cursor, Hermes) operating in this repository. Follow it without asking for confirmation on routine choices.

## Shared rules
- Branch from `develop`; open PRs into `develop`. Never push to `main` or `develop` directly. Tony merges `develop` -> `main` to release. Squash merge.
- `data/` is a symlink to HDD storage: use freely, but never remove/replace it, never `rm -rf data` or `git clean -fdx` in the project root, never commit it. If missing/empty/dangling, stop and report.
- No AI attribution anywhere: no `Co-authored-by: ...` trailers, no `Made with ...` lines in commits or PR text.
- Before dispatching workers or long work, run `usage-check` if it is on PATH; treat missing/stale usage as unknown.

## Goal

Build an Android app for booking cleaning, maintenance, and other services, supported by a backend for users, services, and bookings.

## Non-goals

- Do not expand scope beyond the active milestone in `PLAN.md`.
- Do not modify NAS host configuration, systemd units, Tailscale, or anything outside this repository.
- Do not add paid third-party services, pay-per-token LLM API keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `CURSOR_API_KEY`, etc.), or paid infrastructure without explicit owner approval. All agent execution uses existing fixed subscriptions only.

## Locked stack

- Language / runtime: TBD (lock before M1)
- Testing: TBD
- Packaging / deploy: TBD

## Repository layout

- `AGENTS.md` — project constitution and autonomy rules
- `PLAN.md` — milestones (M1..Mn) with runnable acceptance checks
- `DECISIONS.md` — append-only log of non-blocking choices made by agents

Update this section once the initial code directories exist.

## Autonomy and decision policy

Choose sensible defaults aligned with this document and keep moving. Do not pause to ask about lint rules, naming, folder sub-structure, minor library picks within the locked stack, or formatting.

Record every non-trivial default choice in `DECISIONS.md` (context, choice, rationale, reversibility) and continue execution.

Stop and ask the owner **only** when a decision involves:

1. Security, authentication, secrets, or exposing a network port
2. Spending money or adding paid APIs/services
3. Breaking an existing external contract, schema, or API
4. Destructive data deletion or irreversible migrations
5. Ambiguity with >2 hours of wrong-path implementation risk

## Milestone execution rules

- One run targets **one milestone** from `PLAN.md` unless the owner explicitly specifies a range.
- Work on a dedicated feature branch (or git worktree per parallel lane). Never commit directly to `main`.
- Never merge to `main`. Open a pull request (or leave a clean branch if offline) for the owner to review and merge.
- Run the milestone's verification commands before declaring completion. If tests fail, fix them or report the exact blocker; never mark an untested milestone done.
- Do not add AI attribution, promotional text, or co-author trailers to commits, PRs, code, or docs.

## Parallel lanes (when using Polly)

When delegating work in parallel:

- Assign disjoint directory ownership or separate git worktrees per sub-agent (for example: backend, frontend, tests/infra).
- Route implementation and code review to **different** harnesses/vendors when available (for example: Claude implements, Codex or Cursor reviews).
- Keep shared interfaces/contracts frozen in `PLAN.md` or a schema file before fanning out parallel edits.

## Milestone summary format

When a milestone completes (or blocks on a policy trigger), report a single concise summary:

1. **Milestone & branch/PR:** ID, branch name, PR URL (if pushed)
2. **Done:** concrete deliverables completed
3. **Stubbed / deferred:** anything intentionally left for a later milestone
4. **Verification:** exact commands run and pass/fail results
5. **Decisions logged:** bullet list of new entries in `DECISIONS.md`
6. **Needs owner input (if any):** only items matching the 5 stop criteria above
