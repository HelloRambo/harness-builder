# Changelog

## [1.0.0] - 2026-04-15

### Added
- Initial release
- `/build-harness` skill with 6-phase generation workflow
- Development pattern detection (multi-file change chains across 25+ frameworks)
- Gotcha and silent failure detection
- Deterministic tool suggestions
- Cross-project learned patterns (`learned-patterns.md`)
- Generated `/harness-check` for freshness audits
- Generated `/harness-learn` for skill evolution from git history
- `allowed-tools` frontmatter for permission-free exploration
- Merge policy for existing harnesses (non-destructive updates)
- Verification pass (run commands, check paths, confirm hooks)
- Templates: CLAUDE.md, skill files, harness-check, harness-learn
- Claude Code plugin packaging (`.claude-plugin/`)
