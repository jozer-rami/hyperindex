# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HyperIndex is a fast multichain blockchain indexer (EVM, Fuel, Solana). It has a **Rust CLI** for config parsing and code generation, and a **ReScript runtime** for event processing and database persistence. End users write `config.yaml` + `schema.graphql` + handler code; the CLI generates typed handler stubs and migrations; the runtime syncs events and serves data via GraphQL.

## Monorepo Structure

- `packages/cli` — Rust CLI: config parsing, code generation, project scaffolding, Docker/DB management.
- `packages/envio` — ReScript runtime: chain fetching, event processing, PostgreSQL storage, GraphQL (Hasura), metrics.
- `packages/e2e-tests` — Vitest test suite (template tests, E2E tests, dependency tests).
- `packages/build-envio` — Platform-specific binary packaging for npm distribution.
- `scenarios/test_codegen/` — Gravatar indexer scenario (ReScript unit tests, codegen tests).
- `scenarios/e2e_test/` — E2E test scenario (TypeScript).

## Build & Test Commands

```bash
# Rust CLI
cargo build                                  # debug build
cargo build --release                        # release build

# ReScript runtime (in packages/envio)
pnpm rescript                                # compile ReScript → .res.mjs

# Tests from root
pnpm test                                    # all tests (template + e2e)
pnpm test:templates                          # template validation tests only
pnpm test:e2e                                # full indexer E2E tests

# Tests from packages/e2e-tests
pnpm vitest run                              # all tests
pnpm vitest run src/template-tests/          # template tests
pnpm vitest run src/e2e/                     # e2e tests
pnpm vitest run path/to/test.test.ts         # single test file

# Scenario tests (in scenarios/test_codegen/)
pnpm test                                    # rescript && tsc --noEmit && vitest run
```

## Architecture

### Config Pipeline (CLI)
`human_config.rs` → `system_config.rs` → internal JSON → `hbs_templating/codegen_templates.rs` → generates ReScript/TypeScript handler stubs + migrations.

### CLI Entry Points
- `src/main.rs` → `executor::execute` → `commands.rs` dispatches subcommands (codegen, dev, init, local).
- `src/cli_args/` — Argument parsing and interactive prompts (EVM, Fuel, SVM).
- `src/config_parsing/` — YAML parsing, validation, entity/event schema extraction.
- `src/hbs_templating/` — Handlebars templates for code generation.
- `templates/static/` — Starter project templates (greeter, erc20, factory, fuel, svm, blank).
- `templates/dynamic/` — Handlebars `.hbs` files for generated handler code.

### Runtime Key Modules (packages/envio/src/)
- `Main.res` — Orchestration entry point.
- `ChainFetcher.res` — Fetch events from HyperSync/RPC.
- `EventProcessing.res` — Invoke user handlers.
- `FetchState.res` — Sync state machine.
- `PgStorage.res` — PostgreSQL persistence.
- `InMemoryStore.res` / `InMemoryTable.res` — Entity caching.
- `ReorgDetection.res` — Blockchain reorg handling.
- `src/sources/` — Chain-specific data sources (HyperSync, RPC, HyperFuel, Svm).
- `src/db/` — Database layer (InternalTable, Table, Schema, EntityHistory).

## Key Rules

- Never delete comments describing unobvious logic when refactoring. Move or update them to match the new code, but preserve their intent.
- Use `pnpm` over `npm`/`npx`.
- Always use single assert to check the whole value instead of multiple asserts for every field.
- To edit runtime code, edit templates under `packages/cli/templates/`, not files in `generated/`.
- Prefer reading `.res` modules directly; ignore compiled `.js` artifacts.

## Plan Mode

- Make the plan extremely concise. Sacrifice grammar for the sake of concision.
- At the end of each plan, give me a list of unresolved questions to answer, if any.
- Finish every plan by running tests.

## Testing

Prefer Public module API for testing.

Verify that tests pass by running a compiler `pnpm rescript` and tests `pnpm vitest run`.

## ReScript

- When using `Utils.magic` for type casting, always add explicit type annotations: `value->(Utils.magic: inputType => outputType)`
- Always use ReScript 11 documentation. Never suggest ReasonML syntax.
- Never use `[| item |]` to create an array. Use `[ item ]` instead.
- Must always use `=` for setting value to a field. Use `:=` only for ref values created using `ref` function.
- Never use `%raw` to access object fields if you know the type.
- In tests, never log — use `Assert` module for all verifications.
- Use try/catch as expressions instead of refs for tracking success/failure.
