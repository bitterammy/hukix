- MartLLM provider preset (fixes #846). `hukix --provider martllm`
  resolves with only `MARTLLM_API_KEY` set, following the
  aiapi-network pattern: `https://api.martllm.com/v1`
  (OpenAI-compatible), default model `deepseek/deepseek-v4.1-flash`,
  opt-in only and never auto-detected. A price row for the default
  model (from the public `/v1/models` entry), the VS Code extension
  enum, the CLI reference and the providers guide are registered
  too. 1 new selftest.
