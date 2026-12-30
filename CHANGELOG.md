# Changelog

Tutte le modifiche rilevanti a `@soli92/llm-cost-telemetry` sono documentate in questo file.
Il formato segue [Keep a Changelog](https://keepachangelog.com/it/1.1.0/) e il versionamento [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-30

### Added

- Prima estrazione da `soli-agent`: stima USD per richiesta, finestra rolling, budget contesto.
- `estimateUsd`, `getPricingForModel`, `RollingUsageWindow` (pricing).
- `estimateInputFootprint`, `estimateMessageChars`, `truncateToolResult` (token-budget).
- `buildChatStreamUsagePayload` (aggregazione per SSE `done`).
- Test Vitest (19) + typecheck.
