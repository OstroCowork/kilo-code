# Changelog

## 1.0.0
- Initial baseline release of the official `kilo-code` provider package (`provider.json` + `adapter.cjs`).
- Implemented Kilo Code gateway adapter (`https://api.kilo.ai/api/gateway`) with Bearer auth, `reasoning_effort` forwarding, `tool_choice: 'auto'` tool calls, SSE stream parsing, non-streaming response parsing, and `/models` discovery.
- Configured default gateway models (`kilo-auto/free`, `openrouter/free`, `anthropic/claude-sonnet-4.5`, `openai/gpt-4.1`) and `tierDefaults` (`reasoning`, `coding`, `fast`).
