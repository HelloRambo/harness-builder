# Harness Builder

**Developer Workflow Harness** — A Claude Code Plugin

Analyze any codebase. Generate a tailored AI coding harness that evolves with the project.

## What It Does

Say `/build-harness` in any project and it:

1. **Explores** your codebase — stack, architecture, integrations, config, codegen pipeline
2. **Identifies** development patterns — multi-file change chains, repeated implementations, silent failures, gotchas
3. **Generates** a complete harness tailored to your project
4. **Verifies** every command and path actually works
5. **Evolves** — generates `/harness-check` and `/harness-learn` skills so the harness stays fresh

## What Gets Generated

| Artifact | Purpose |
|----------|---------|
| `CLAUDE.md` | Thin resolver (~200 lines) — architecture, development patterns, gotchas, skill index |
| `.claude/skills/{name}/SKILL.md` | Fat skills — one directory per high-leverage workflow (add-endpoint, codegen, deploy, etc.) |
| `.claude/settings.json` | Bash permission allow-list |
| `.claude/skills/harness-check/SKILL.md` | `/harness-check` — project-tailored freshness audit |
| `.claude/skills/harness-learn/SKILL.md` | `/harness-learn` — improve skills from recent git history |
| `tools/README.md` | Deterministic tool suggestions |

## Key Features

- **Development pattern detection** — Finds the multi-file change chains in your codebase (DI registration, route wiring, migration flows, config propagation) and encodes them as numbered checklists
- **Gotchas and silent failures** — Discovers non-obvious traps: zero-value skips, nil swallows, stale generated code, platform-specific commands
- **Deterministic tool suggestions** — Recommends project-specific tools across five archetypes: fetch, analyze, scaffold, validate, and diff
- **Cross-project memory** — Patterns discovered in one project bootstrap the next (tagged by framework, no project-identifying data)
- **Self-evolving harness** — Generated `/harness-check` detects staleness; `/harness-learn` improves skills from your git history
- **Thin harness, fat skills** — CLAUDE.md is a resolver (~200 lines of pointers), skills carry the process detail

## Installation

### Via Plugin Marketplace

```shell
/plugin marketplace add HelloRambo/harness-builder
/plugin install harness-builder@harness-builder-marketplace
```

### Manual Installation

```shell
mkdir -p ~/.claude/skills
rm -rf ~/.claude/skills/build-harness
cp -r skills/build-harness ~/.claude/skills/build-harness
```

## Usage

```shell
# In any project directory:
/build-harness
```

The skill runs fully automatically: explore -> identify -> generate -> verify -> done.

### After Generation

```shell
# Audit harness for staleness (paths renamed? commands changed? gotchas fixed?)
/harness-check

# After completing a task, teach the harness what you learned
/harness-learn
```

## How It Works

```
Phase 1: Codebase Exploration (3 parallel agents)
    |
Phase 2: Pattern Identification (development chains, templates, gotchas)
    |
Phase 3: Generate Harness (CLAUDE.md + skills + settings.json)
    |
Phase 4: Tool Suggestions (fetch, analyze, scaffold, validate, diff)
    |
Phase 5: Generate Check & Learn Skills (project-tailored)
    |
Phase 6: Save Cross-Project Patterns (framework-level memory)
    |
Verification Pass (run commands, check paths, confirm hooks pass)
```

## Philosophy

Based on the "thin harness, fat skills" architecture:

- **CLAUDE.md is a resolver** — ~200 lines of pointers, not documentation
- **Skills encode judgment** — every step is labeled DETERMINISTIC or JUDGMENT
- **Why-first writing** — explain reasoning, not just rules
- **Latent vs deterministic** — put AI judgment where it belongs, exact commands where they belong
- **Skills are permanent upgrades** — they never degrade, and they get better with each model

## Contributing

Contributions welcome. Key areas:

- New framework patterns in `REFERENCE.md` (development pattern examples)
- Template improvements for generated skills
- Bug reports from running `/build-harness` on different project types

## License

[Apache 2.0](LICENSE)
