# Changelog

All notable changes to Switchyard Desktop are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Cross-platform Tauri / React / Rust desktop application** in `desktop/`, replacing the retired macOS-only Swift client (`ca92229`, `003b8da`).
- **Provider connections and mixed-provider routing** (`#6`, `#7`, `#8`): connect the ChatGPT plan (via bundled LiteLLM OAuth) alongside OpenAI, Anthropic, and OpenRouter API keys; mix providers across routing roles and task judges in one route, with a unified model picker and live routing canvas.
- **Decision-model judges**: support for Jev (via TypeSafe) and Mercury Decide (via OpenRouter) with a configurable decision cutoff slider.
- **Claude Code routing via Anthropic API key** (`335ec1b`, `81f9e55`): serve a dedicated `switchyard-claude` route beside Codex without blocking Codex startup when no Anthropic key is saved.
- **Redesigned Roles library editor** (`08f9b95`) with role search, grouping, presets, and routing draft storage inside groups.
- **Bundled Switchyard `0.4.0` core snapshot** (fork commit `f28e49c8234061cc42424278a4c2140768180394`, upstream `8fb8e1bda2eccaffca95bc75f952536e9facd2e0`, development snapshot with tracked core worktree changes):
  - Configurable Composite routing profiles (`stage.efficient_first` / `stage.capable_first`) and target requirements.
  - VGR (`type = "vgr"`) routing, `judge_max_images` limits, and `switchyard-server` binding to `127.0.0.1` by default.
  - Preserved upstream HTTP error statuses and retry headers (`Retry-After`, `Retry-After-Ms`, `X-Should-Retry`) and translation/refusal fixes.
  - Retained `forward_codex_session_id = true` for the managed LiteLLM gateway so Codex sessions preserve prompt cache affinity.

### Changed

- **Single Keychain item on macOS** (`#2`): consolidate API keys into one vault entry to avoid repeated macOS Keychain prompts.
- **App icon & documentation** (`05f875a`, `#5`, `#8`): updated graphite app icon and README with provider, routing, activity, and request views.
- **Development dependencies** (`#4`): upgraded Vitest to address security advisories.

### Fixed

- **Activity metrics accuracy** (`978e949`, `#9`): keep per-model context meters, session attribution, pricing, and failure/outcome counts accurate across sessions.
- **Model picker dropdown** (`56b6389`): fixed model dropdown layout and selection behavior in the routing canvas.

## [0.1.0-preview.5] - 2026-11-07

- Forward Codex `session-id` as `x-litellm-session-id` to the bundled LiteLLM gateway to preserve prompt cache hits across turns.

## [0.1.0-preview.4] - 2026-11-07

- Added Jev decision-model routing and TypeSafe API key integration.

## [0.1.0-preview.3] - 2026-11-06

- Redesigned the Activity pane and integrated Stage-based Switchyard core routing.

## [0.1.0-preview.2] - 2026-11-01

- Updated bundled Switchyard core snapshot and Apple Silicon preview build.

## [0.1.0-preview.1] - 2026-10-25

- Initial Apple Silicon development preview of Switchyard Desktop.
