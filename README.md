# Kilo Code (`kilo-code`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./provider.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-providers-purple.svg)](https://marketplace.ostrojs.com/providers/kilo-code)
[![Category](https://img.shields.io/badge/category-coding--gateway-orange.svg)](https://marketplace.ostrojs.com/providers/kilo-code)
[![Marketplace](https://img.shields.io/badge/Marketplace-providers%2Fkilo--code-0ea5e9.svg)](https://marketplace.ostrojs.com/providers/kilo-code)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Fproviders-181717.svg)](https://github.com/OstroCowork)

> Official Kilo Code agentic coding gateway delivering optimized multi-model tool calling, diff synthesis, and prompt cache acceleration.

- **Marketplace**: [https://marketplace.ostrojs.com/providers/kilo-code](https://marketplace.ostrojs.com/providers/kilo-code)
- **Maintainer Team**: `@OstroCowork/providers`

## Endpoint & Protocol

| Field | Value |
| :--- | :--- |
| **Default Base URL** | `https://api.kilo.ai/api/gateway` |
| **Provider Type / Protocol** | `kilo-code` (OpenAI-compatible REST / SSE) |
| **Auth Type** | `bearer` |
| **Entry Point** | `adapter.cjs` |
| **Publisher Tier** | `official_default` |
| **Audience** | `system_only` |
| **Removable** | `true` |

## Adapter Implementation (`adapter.cjs`)

Exports `id: 'kilo-code'` along with `buildRequest`, `parseStreamLine`, `parseResponse`, `buildModelsRequest`, and `parseModelsResponse`:

- **Request Formatting (`buildRequest`)**:
  - Normalizes `baseUrl` (default `https://api.kilo.ai/api/gateway`) and detects version/gateway suffixes (`/v\d+(?:beta\d*)?|openai|gateway/`) via `hasVersionSuffix`, targeting `${root}/chat/completions` (or `${root}/v1/chat/completions` if unversioned, or `root` if already ending in `/chat/completions`).
  - Sets `Content-Type: application/json` and `Authorization: Bearer <apiKey>` when `apiKey` is provided.
  - Sends `{ model, stream: input.stream !== false, messages }`, forwards `reasoning_effort` (lowercased with spaces replaced by `_`) when `input.effort` is set, and includes `tools` with `tool_choice: 'auto'` when tools are present.
- **Streaming & SSE Parsing (`parseStreamLine`)**:
  - Parses `data:` SSE lines (`[DONE]` or empty payload returns `{ done: true }`).
  - Extracts `choices[0].delta.content` as `delta`, `reasoning_content || reasoning || thinking` as `reasoningDelta`, incremental `tool_calls` (`index`, `id`, `function.name`, `function.arguments`), and `parsed.usage` when present.
- **Non-Streaming Parsing (`parseResponse`)**:
  - Reads `choices[0].message` (`content`, `reasoning_content`, `tool_calls`) and returns `rawJson.usage`.
- **Model Discovery (`buildModelsRequest` / `parseModelsResponse`)**:
  - Queries `GET` `${root}/models` (or `${root}/v1/models` when unversioned) with optional `Authorization: Bearer <apiKey>`.
  - Maps `rawJson.data` entries to `{ id, name: m.name || m.id }`.

## Efforts & Capabilities

- **Supported Efforts**: `low`, `medium`, `high`
- **Tier Defaults**:
  - `reasoning`: `kilo-auto/free` (`effort: "high"`)
  - `coding`: `kilo-auto/free` (`effort: "medium"`)
  - `fast`: `kilo-auto/free` (`effort: "low"`)

## Supported Models

| Model ID | Display Name | Default |
| :--- | :--- | :---: |
| `kilo-auto/free` | Kilo Auto (Free Tier) | Yes |
| `openrouter/free` | OpenRouter Free Router | No |
| `anthropic/claude-sonnet-4.5` | Claude Sonnet 4.5 (Kilo) | No |
| `openai/gpt-4.1` | GPT-4.1 (Kilo) | No |

## Package Files

| File | Purpose |
| :--- | :--- |
| `provider.json` | Extension manifest, default models, tier defaults, and repository metadata |
| `adapter.cjs` | Kilo Code gateway request builder, SSE/response parser, and model discovery adapter |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=providers&slug=kilo-code&repo=https://github.com/OstroCowork/kilo-code
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
