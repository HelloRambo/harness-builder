# Learned Patterns

Cross-project memory. Grows as /build-harness runs across different codebases.
Entries are tagged by framework/stack. Used during Phase 1 exploration to bootstrap pattern discovery.

<!-- Append new entries below. Update existing entries for the same framework. -->

## Go/Kratos + Ent + Wire — 2026-04-15
- Registration chain pattern: 5-file DI chain through ProviderSets (data layer -> business layer -> service layer -> server params + Register -> wire generate). Trap: adding to a ProviderSet without registering as a server parameter produces an "unconsumed provider" compile error.
- Common gotchas: ORM auto-migration on startup deploys schema changes immediately. Globals initialized in an explicit init function (not package init) can nil-pointer if accessed before init runs. `sync.Map` Load requires a type assertion. Proto code generation may need a post-processing step to fix output paths.
- Skill archetypes: repeated-implementation patterns (adapter, plugin, handler) benefit from a scaffold skill. Full-stack entity creation that touches every stage of the registration chain benefits from a dedicated skill. Event-pipeline or CQRS debugging benefits from an investigation skill.
- Tool patterns: scaffold + validate for repeated implementations. Fetch + analyze for external API responses. Collision detection for shared key/cache namespaces. State-diff for comparing expected vs actual output.
