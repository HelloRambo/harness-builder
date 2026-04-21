# Mode A: Generate Harness

Full generation workflow. Run all phases automatically. Write files directly.

## Merge policy

If CLAUDE.md or .claude/skills/ already exist:
1. Read every existing file first.
2. For CLAUDE.md: preserve user-written sections, add missing, update stale content.
3. For skills: if same name exists, diff against exploration. Update stale content in place. Skip only if already accurate.
4. For settings.json: if existing hook fails (exit non-zero), **ask the user** whether to replace it with a scoped green baseline or keep the stricter hook. A failing hook may be intentional policy, not a bug. Append new hooks that don't duplicate existing ones.
5. For tools/README.md: read first, update matching entries by name, append only new suggestions.

---

## Phase 1: Codebase Exploration

Use Explore agents (up to 3 in parallel). Read actual files — do not guess.

**Tip**: Prefer Glob, Grep, and Read tools — they run without permission prompts.

- **Stack**: Language/version, framework, build system, package manager
- **Architecture**: Entry points, layer structure, DI pattern, directory layout
- **Integrations**: Databases, message queues, caches, external APIs, schedulers
- **Config**: How loaded, env var prefix, config file locations
- **Code generation**: Exact commands from Makefile or scripts
- **Testing**: Framework, runner command, which packages pass/broken
- **CI/CD**: CI config, Docker, deployment manifests
- **Existing harness**: Check for CLAUDE.md, .claude/, .cursorrules — follow merge policy
- **Cross-project patterns**: Read [../learned-patterns.md](../learned-patterns.md) if it exists. Use matching framework patterns as starting point, validate against actual code.

---

## Phase 2: Pattern Identification

- **Development patterns**: Multi-file changes required for a single feature (DI registration, route wiring, migration flows, config propagation). Count the files touched — this becomes the numbered checklist in CLAUDE.md.
- **Template patterns**: Repeated implementations. Count how many exist.
- **Common workflows**: What developers do repeatedly.
- **Silent failure modes**: Where code fails without clear errors.
- **Gotchas**: Non-obvious traps.

---

## Phase 3: Generate Harness

**CLAUDE.md**: Read [../templates/claude-md.tmpl](../templates/claude-md.tmpl). ~200 lines max. Resolver only.

**Skill files**: Each skill must be a **directory** with a `SKILL.md` inside: `.claude/skills/{name}/SKILL.md`. Flat `.md` files are NOT discoverable as slash commands. Read [../templates/skill.tmpl](../templates/skill.tmpl) for the SKILL.md format. One per high-leverage workflow. Typical: `/add-{pattern}`, `/add-entity`, `/add-endpoint`, `/codegen`, `/deploy`, `/investigate-{system}`. Under 120 lines each.

**`name` in each skill**: The skill's frontmatter must include a `name:` field matching the directory name (e.g. `name: add-endpoint` inside `.claude/skills/add-endpoint/SKILL.md`). Without `name:`, the skill is not registered as a `/...` slash command — the directory alone is not enough.

**`allowed-tools` in each skill**: Fill the skill's `allowed-tools` frontmatter from the same command inventory you write into `.claude/settings.json` `permissions.allow` below — reuse, don't re-derive. Scope to only the commands the skill actually invokes (build/test/codegen/grep), so running the skill doesn't trigger permission prompts for commands it already needs. Never include mutating commands the skill doesn't run.

**.claude/settings.json**:
```json
{
  "permissions": {
    "allow": [
      "Bash(grep:*)",
      "Bash({language-specific-read-commands}:*)"
    ]
  }
}
```

**Permission syntax**: Always use colon between command prefix and wildcard: `Bash(command:*)`. Add language-specific read-only commands (e.g., `Bash(go list:*)`, `Bash(npm list:*)`, `Bash(cargo metadata:*)`).

**Narrow `make` patterns intentionally**: Prefer `Bash(make --dry-run:*)` / `Bash(make -n:*)` over a bare `Bash(make:*)` when you only want to allow non-mutating inspection of a Makefile. `Bash(make:*)` grants *every* target including destructive ones (`clean`, `migrate`, `deploy`). The dry-run patterns are narrow on purpose — do not "simplify" them.

**Note on hooks**: Claude Code hooks use event-based triggers (`PreToolUse`, `PostToolUse`, `Stop`, etc.), NOT `preCommit`. Do NOT generate `hooks.preCommit` — it is silently ignored. If the project would benefit from build verification, add the build command to `permissions.allow` instead (e.g., `Bash(go build:*)`) so it can be invoked without prompting. The skill workflow's own verification pass already runs the build check at generation time.

---

## Phase 4: Tool Suggestions

Read [../REFERENCE.md](../REFERENCE.md) "Deterministic Tools" section for the design framework.

**This phase is NOT optional.** For every pattern found in Phase 2, systematically check each tool archetype:

| Phase 2 pattern | Check these archetypes |
|----------------|----------------------|
| Template patterns (repeated implementations) | **Scaffold** (boilerplate generator), **Validate** (output checker) |
| External API integrations | **Fetch** (sample data retriever), **Analyze** (field/schema inspector) |
| Multi-file development patterns | **Validate** (chain completeness checker) |
| Data persistence/caching | **Diff** (state comparison), **Validate** (schema rules) |
| Silent failure modes | **Validate** (catch the specific failure before it's silent) |

For each tool that passes the "would this be used more than twice?" test, write an entry using the format from REFERENCE.md into:
1. CLAUDE.md's **Dev Tools** table (name, purpose, example invocation)
2. `tools/README.md` (full spec: purpose, archetype, input, output, why, implementation hint)

Do NOT auto-generate tool code — only write the specification.

If genuinely no tool archetype matches any Phase 2 pattern (rare), omit the Dev Tools section and note why.

---

## Phase 5: Generate Check & Learn Skills

Generate two project-tailored evolution skills.

### harness-check

Read [../templates/harness-check.tmpl](../templates/harness-check.tmpl). Fill `{placeholders}` with project-specific data:

- `{file-paths}`: Every file path referenced in skill steps, key files sections, and reference implementations (NOT the layer map — those are directories, listed separately)
- `{directories}`: Every directory from CLAUDE.md's layer map table
- `{commands}`: Every command from code gen table and skill deterministic steps
- `{registration-chain-files}`: The actual files in the registration chain (e.g., `data.go`, `biz.go`, `service.go`, `http.go`)
- `{gotchas}`: The numbered gotchas list from CLAUDE.md
- `{build-commands}`: Every build/test command from `settings.json` `permissions.allow` that exercises compile or test (not read-only inspection)
- `{skill-files}`: List of generated skill file paths

Write to `.claude/skills/harness-check/SKILL.md`.

### harness-learn

Read [../templates/harness-learn.tmpl](../templates/harness-learn.tmpl). Fill `{placeholders}`:

- `{skill-inventory}`: Table of each skill → file patterns it covers → key steps
- `{registration-chain}`: The chain description from CLAUDE.md (to detect changes)

Write to `.claude/skills/harness-learn/SKILL.md`.

---

## Phase 6: Save Cross-Project Patterns (opt-in)

`learned-patterns.md` persists across projects — every future `/build-harness` run on this machine reads it during Phase 1. That makes it a trust boundary: details from a private repo can bleed into unrelated later runs. This phase is **off by default** and must be explicitly confirmed each time.

### Sanitizer checklist (apply before showing the user)

Reject or rewrite any line that contains:

- Project, company, product, domain, or repo names
- File paths rooted in the current project (e.g., `internal/foo/bar.go`)
- Skill names coined in this run (e.g., `/add-adapter`, `/investigate-capture`)
- Tool names coined in this run (e.g., `gen-adapter`, `fetch-sample`)
- Business-domain nouns (instrument IDs, exchange names, customer segments, feature-flag names)
- Commands that only exist in this project's Makefile
- Numeric counts or thresholds that are only meaningful to this project (e.g., "100+ implementations")

Keep only: framework names, generic stage counts ("5-file DI chain"), standard-library or runtime class names (`sync.Map`, `wire`), and failure modes that apply to anyone on the same framework.

### Ask first

Print the sanitized draft in full and ask the user verbatim:

> "Save this framework-level pattern to `learned-patterns.md`? It will be read into every future `/build-harness` run on this machine. [y/n]"

If the user declines, says no, or the answer is ambiguous, **skip this phase entirely**. Do not write the file. Do not partial-write. Cross-project memory stays empty by default.

### Template (after sanitizer)

```markdown
## {framework}/{stack} — {date}
- Registration chain pattern: {generic stage list, no project-specific file names}
- Common gotchas: {generic runtime/framework traps}
- Skill archetypes: {archetype description, no specific skill names}
- Tool patterns: {archetype description, no specific tool names}
```

Tag by framework. Update an existing entry for the same framework rather than appending a duplicate.

---

## Verification Pass

1. Code gen commands in CLAUDE.md — run safe ones (`go build`, `tsc --noEmit`), verify targets for mutating ones.
2. Every file path in skills — confirm exists with Glob.
3. Every reference implementation — confirm exists.
4. Allow-listed build commands — run each safe build/test command from `settings.json` `permissions.allow` and confirm exit 0 against packages expected to be green.
5. Size budget — every generated skill `SKILL.md` stays under 120 lines (REFERENCE.md size rules). Overflow to a bundled reference doc instead.
5b. CLAUDE.md size — generated CLAUDE.md stays under ~200 lines (REFERENCE.md "CLAUDE.md is a Resolver" rule). If over, move step-by-step content into the relevant skill and keep only the pointer in CLAUDE.md.
6. No flat skill paths — fail if any generated text references `.claude/skills/{name}.md` (flat `.md` files are not discoverable as slash commands); every skill path must be `.claude/skills/{name}/SKILL.md`.
7. `harness-check/SKILL.md` — verify its file-path and build-command lists match what's actually in CLAUDE.md, skills, and settings.json.
8. `harness-learn/SKILL.md` — verify its skill inventory matches the generated skills.

Fix broken references before finishing.

---

## Output

```
Harness created:
  CLAUDE.md                                 — resolver (~N lines)
  .claude/skills/{name}/SKILL.md            — {description}
  ...
  .claude/skills/harness-check/SKILL.md     — freshness audit (/harness-check)
  .claude/skills/harness-learn/SKILL.md     — skill evolution (/harness-learn)
  .claude/settings.json                     — {N} allow-listed commands

Tool suggestions:
  1. {name} — {purpose}

Next: review CLAUDE.md, run /harness-check to verify, use /harness-learn after your next task.
```
