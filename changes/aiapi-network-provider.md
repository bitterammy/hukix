- AI API (aiapi.network) provider preset (fixes #832). `hukix
  --provider aiapi-network` resolves with only
  `AIAPI_NETWORK_API_KEY` set, following the iteracompute
  pattern: `https://api.aiapi.network/v1` (OpenAI-compatible),
  default model `deepseek-v4.1-flash`, opt-in only and never
  auto-detected. A price row for the default model (the
  gateway's published rates), the VS Code extension enum, the
  CLI reference and the providers guide are registered too.
  1 new selftest.
