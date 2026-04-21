---
name: build-harness
description: "Analyze any codebase and generate a complete AI coding harness: CLAUDE.md resolver, workflow skills, settings.json hooks, and self-evolving check/learn skills. Detects development patterns (multi-file change chains, migration flows, config propagation), gotchas, silent failures, and suggests deterministic tools. Use when the user says 'build harness', 'init harness', 'set up CLAUDE.md', 'configure project for AI', 'create project skills', 'onboard this codebase', or asks how to set up Claude Code for a project."
allowed-tools: Read, Write, Edit, Glob, Grep, Agent, Bash(grep:*), Bash(find:*), Bash(ls:*), Bash(wc:*), Bash(head:*), Bash(tail:*), Bash(go list:*), Bash(go build:*), Bash(go vet:*), Bash(make --dry-run:*), Bash(make -n:*), Bash(npm list:*), Bash(npm run build:*), Bash(cargo check:*), Bash(cargo metadata:*), Bash(git status:*), Bash(git log:*), Bash(git diff:*)
---

# /build-harness

Analyze any codebase and generate a tailored AI coding harness that evolves with the project.

Read [REFERENCE.md](REFERENCE.md) for design principles, then follow [modes/generate.md](modes/generate.md).

## What gets generated

| Artifact | Purpose |
|----------|---------|
| `CLAUDE.md` | Thin resolver (~200 lines) — architecture, development patterns, gotchas, skill index |
| `.claude/skills/{name}/SKILL.md` | Fat skills — one directory per high-leverage workflow |
| `.claude/settings.json` | Bash permission allow-list |
| `.claude/skills/harness-check/SKILL.md` | Project-tailored freshness audit (`/harness-check`) |
| `.claude/skills/harness-learn/SKILL.md` | Project-tailored skill evolution (`/harness-learn`) |
| `tools/README.md` | Deterministic tool suggestions (if any) |

Note: `tools/` lives at the repo root (it's real project code, not harness config). Everything else lives under `.claude/`.

## Reference files

| File | When to read |
|------|-------------|
| [REFERENCE.md](REFERENCE.md) | Before generating — design principles |
| [modes/generate.md](modes/generate.md) | The full generation workflow |
| [learned-patterns.md](learned-patterns.md) | During exploration — cross-project memory |
| [templates/claude-md.tmpl](templates/claude-md.tmpl) | When generating CLAUDE.md |
| [templates/skill.tmpl](templates/skill.tmpl) | When generating skill files |
| [templates/harness-check.tmpl](templates/harness-check.tmpl) | When generating /harness-check |
| [templates/harness-learn.tmpl](templates/harness-learn.tmpl) | When generating /harness-learn |
