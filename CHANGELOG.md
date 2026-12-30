# 1.0.0 (2026-12-30)


### Bug Fixes

* **release:** rimuove registry-url da setup-node (conflitto auth NPM_TOKEN) ([bffb17f](https://github.com/soli92/llm-cost-telemetry/commit/bffb17f38a8efb20a15d75ec35c92b0f8f56017e))


### Features

* @soli92/llm-cost-telemetry — zero-dep token & cost telemetry ([fb49eb5](https://github.com/soli92/llm-cost-telemetry/commit/fb49eb58ee506c7f395d48631553f0fa8440c3ac))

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
