# Harness Design Principles

## Thin Harness, Fat Skills

The harness architecture has three layers:

1. **Fat skills** (top): Markdown procedures encoding judgment and process. This is where 90% of the value lives.
2. **Thin harness** (middle): CLAUDE.md resolver (~200 lines) + settings.json hooks. Routes the model to the right skill.
3. **Deterministic tools** (bottom): Scripts for validation, scaffolding, analysis. Fast, narrow, purpose-built.

Push intelligence up into skills. Push execution down into deterministic tooling. Keep the harness thin.

## CLAUDE.md is a Resolver, Not Documentation

CLAUDE.md should be ~200 lines of pointers. It answers "where do I look?" not "how do I do it?"

What belongs in CLAUDE.md:
- Project identity (1-2 sentences)
- Architecture flow (ASCII diagram)
- Layer map (directory -> purpose table)
- Development patterns (numbered checklist of files to touch for new features)
- Code generation commands (trigger -> command table)
- Key gotchas (numbered list)
- Skills index (name -> when to use -> file path)
- Change history (date, change, target, reason)

What does NOT belong in CLAUDE.md:
- Step-by-step processes (put in skills)
- Full API documentation (link to it)
- Detailed code examples (put in skills or reference files)
- Historical context or design decisions (put in plan/ docs)

## Why-First Writing

Explain WHY before HOW in every skill step. LLMs generalize better from reasons than from rules.

**Bad**: "ALWAYS use pdfplumber for table extraction. NEVER use PyPDF2."
**Good**: "Use pdfplumber for tables because PyPDF2 can't preserve row/column structure — it only extracts flat text."

Every JUDGMENT step in a skill should include a `Why:` line explaining the reasoning.

## Latent vs Deterministic

Every step in a skill is one or the other:

- **Deterministic**: Same input, same output. Exact commands, code generation, build verification. Put these in code blocks.
- **Latent (Judgment)**: Requires reading, interpreting, deciding. Field mapping, status code semantics, architecture decisions. Explain what to look for, cite reference implementations, and include a `Why:` line.

The worst mistake is putting deterministic work in latent space (asking AI to compute what a script should compute) or latent work in deterministic space (hardcoding what requires judgment).

## Development Patterns are the #1 Leverage Point

Most codebases have "development patterns" — sequences of files that must all be updated when adding a new feature. These are the #1 source of "forgot to update X" bugs.

**Web backends:**
- Go/Gin: handler -> routes.go -> service -> repo -> model -> wire
- Go/Kratos: data.go ProviderSet -> biz.go -> service.go -> http.go params + Register -> wire generate
- Java/Spring Boot: entity -> repository -> service -> controller -> DTO -> OpenAPI spec
- Python/FastAPI: model -> schema (Pydantic) -> CRUD -> router -> main app include
- Python/Django: model -> migration -> serializer -> view -> urlconf -> admin
- Node/NestJS: entity -> DTO -> service -> controller -> module -> app.module imports
- Node/Express: route file -> controller -> service -> model -> migration
- Ruby/Rails: model -> migration -> controller -> routes -> serializer -> view
- Rust/Axum: handler -> router -> service -> repo -> schema -> mod.rs re-exports
- C#/.NET: entity -> DbContext -> repository -> service -> controller -> DI registration in Program.cs

**Mobile:**
- iOS/Swift: model -> view -> viewmodel -> coordinator -> DI container
- Android/Kotlin: entity -> DAO -> repository -> viewmodel -> fragment/activity -> navigation graph -> Hilt module
- Flutter/Dart: model -> repository -> bloc/cubit -> screen -> route -> DI (get_it)
- React Native: screen -> navigation stack -> redux slice -> API service -> types

**Data / ML / Infra:**
- Spark/Scala: schema -> transformer -> pipeline stage -> job config -> DAG
- Airflow: DAG file -> operators -> connections -> variables -> sensor config
- Terraform: resource -> variables.tf -> outputs.tf -> module call -> tfvars
- dbt: model SQL -> schema.yml -> sources.yml -> ref() dependencies
- Kubernetes: deployment -> service -> ingress -> configmap -> kustomization.yaml

**Frontend:**
- React/Next.js: component -> page -> API route -> state (Redux slice or context) -> types
- Vue/Nuxt: component -> page -> composable -> store (Pinia) -> API layer -> types
- Angular: component -> module -> service -> routing -> shared module exports

Encoding these patterns as a numbered checklist in CLAUDE.md is the single highest-value section.

## Progressive Disclosure Size Rules

- SKILL.md body: under 500 lines. Overflow to references/ files.
- Generated skills: under 120 lines each. Overflow to bundled reference docs.
- Reference files over 300 lines: include a table of contents at top.

## Deterministic Tools — The Bottom Layer

Tools are the deterministic foundation of the harness. They replace manual, error-prone steps with fast, reliable scripts. A well-designed tool turns a 10-minute eyeball check into a 2-second command.

### When to suggest a tool

- A manual step is repeated across different tasks (more than twice = automate it)
- A validation check is currently done by eyeballing ("check that field X > 0")
- A scaffolding pattern exists where 80%+ of a new file is boilerplate
- An external data source needs parsing or analysis before a judgment step
- A comparison between two states is needed (old vs new, expected vs actual)

### When NOT to suggest a tool

- The step requires judgment (use a skill instead)
- The tool would be used once and never again
- The tool reimplements what an existing CLI already does (`jq`, `protoc`, `ent`)
- The tool would need constant updates to track external API changes

### Design principles

1. **Single purpose** — one tool, one job. `validate-adapter` validates. `fetch-sample` fetches. Never combine.
2. **JSON in, human out** — accept structured input (file, URL, flags), produce human-readable output (tables, checklists, diffs). Tools are for developers, not pipelines.
3. **Fail loud** — exit non-zero on any problem. Never succeed silently when input is wrong. A validator that accepts bad input is worse than no validator.
4. **Share correctness-critical logic with the project** — validators and diff tools should import or reuse the project's own parsing, schema, and key-generation logic. Reimplementing these creates drift between what the tool checks and what production code does. Only isolate tools from the project when they don't depend on project-specific logic (e.g., fetch, scaffold).
5. **Portable** — no platform-specific syntax (`sed -i ''` breaks on Linux). No hardcoded paths. Accept all input via flags or positional args.

### Five tool archetypes

| Archetype | Purpose | Input | Output |
|-----------|---------|-------|--------|
| **Fetch** | GET external data, display structure | URL | Field types, enum values, sample data |
| **Analyze** | Parse data structure, surface facts for human/AI judgment | JSON file | Field inventory, type detection, enum values, name-similarity matches. The tool presents facts — the developer or AI decides the mapping. |
| **Scaffold** | Generate boilerplate from template | Name, type, URL | New file with TODO markers + registration snippet |
| **Validate** | Check output against schema rules | Data file | Pass/fail per record, summary stats. Exit 1 on failures. |
| **Diff** | Compare two states | Two files | Added, removed, changed. Exit 1 on collisions. |

### Naming convention

`tools/{verb}-{noun}/` — use the project's primary language for the entry point.

Examples: `tools/fetch-sample/`, `tools/validate-adapter/`, `tools/analyze-response/`, `tools/diff-exchange/`, `tools/gen-adapter/`, `tools/check-keys/`

### How tools connect to skills

Tools eliminate deterministic steps from skills. A skill step that says:

> "Manually check that every record has PriceTick > 0"

becomes:

> ```bash
> go run tools/validate-adapter/main.go --file output.json
> ```

The skill still orchestrates the workflow. The tool handles the mechanical check. This is the latent/deterministic split in action: judgment stays in the skill, execution moves to the tool.

### tools/README.md output format

When Phase 4 writes tool suggestions, use this consistent format per tool:

```markdown
## {verb}-{noun}

**Purpose**: {one sentence}
**Archetype**: Fetch | Analyze | Scaffold | Validate | Diff
**Input**: {flags/args}
**Output**: {what it prints}
**Why**: {what manual step it replaces}
**Implementation hint**: {language, key logic, ~3 lines of pseudocode}
```

This format ensures tool suggestions are actionable across sessions and across developers.

## Scope Build Commands to Green Baseline

The harness does not generate pre-commit hooks (see Phase 3). Instead, allow-list build and test commands in `.claude/settings.json` `permissions.allow` so they run without prompts.

Never allow-list `go build ./...` or `npm run build` as the canonical build if the repo-wide build is already broken. Scope to packages that currently pass (e.g., `Bash(go build ./internal/healthy/...:*)`). An allow-listed command that fails against current code gives every later `/harness-check` a permanent false red.

Test each allow-listed build command before writing settings.json.

## Skills are Permanent Upgrades

Every skill you write is a permanent upgrade to the system. It never degrades, never forgets. When the next model drops, every skill instantly gets better — the judgment in the latent steps improves while the deterministic steps stay perfectly reliable.

The test: if you have to explain something twice, it should be a skill.
