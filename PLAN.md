# Milestone Plan — Cleanly

Work one milestone at a time. Each milestone is complete only when every acceptance check passes on a clean run.

This is a starter checklist. Reconcile it with the README and existing project history before choosing the next milestone.

## M1 — Skeleton and vertical slice

**Deliverables:**
- Repository layout, dependency configuration, and build/test tooling
- Minimal runnable end-to-end vertical slice proving the core flow
- Baseline automated tests

**Acceptance checks:**
- [ ] Clean install/build command succeeds
- [ ] Test suite passes with zero failures
- [ ] Vertical slice verified end-to-end

## M2 — Core features

**Deliverables:**
- Primary domain logic, persistence, and error handling
- Unit and integration tests covering main paths and edge cases

**Acceptance checks:**
- [ ] Core feature test suite passes
- [ ] Edge cases and failure paths covered

## M3 — Interface and usability

**Deliverables:**
- User-facing interface (CLI, API, or web UI) wired to core features
- Input validation, clear error messages, and concise usage documentation

**Acceptance checks:**
- [ ] Interface/API tests pass
- [ ] End-to-end smoke check documented and passing

## M4 — Hardening and handoff

**Deliverables:**
- Security and boundary review (inputs, secrets, permissions)
- Performance/resource check and operational README
- Clean PR ready for owner merge

**Acceptance checks:**
- [ ] Full test suite passes
- [ ] No secrets, temp files, or debug artifacts in diff
- [ ] `DECISIONS.md` up to date
