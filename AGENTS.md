
## Shared rules
- Branch from `develop`; open PRs into `develop`. Never push to `main` or `develop` directly. Tony merges `develop` -> `main` to release. Squash merge.
- `data/` is a symlink to HDD storage: use freely, but never remove/replace it, never `rm -rf data` or `git clean -fdx` in the project root, never commit it. If missing/empty/dangling, stop and report.
- No AI attribution anywhere: no `Co-authored-by: ...` trailers, no `Made with ...` lines in commits or PR text.
- Before dispatching workers or long work, run `usage-check` if it is on PATH; treat missing/stale usage as unknown.