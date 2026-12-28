# AGENTS.md — graceful

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Graceful shutdown guards (ShutdownGuard); publishes shutdown-kit.

| Registry | |
|---|---|
| area | obsv |
| status | core |
| crates.io | `shutdown-kit` |
| site | https://graceful.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Contract, hard rules, known traps | `AGENTS.md` |
| Requirements | `REQUIREMENTS.md` |
| Crate entry point | `src/lib.rs` |
| Shutdown config, signals, guards | `src/config.rs`, `src/signal.rs`, `src/guard.rs` |
| Integration suite | `tests/integration.rs` |
| Property-based invariants | `tests/proptest.rs` |
| Threat model | `THREAT-MODEL.md` |
