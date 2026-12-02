# Guides

Operational guides and how-tos for people exploring DIY AI: running models locally, on their own machines, often within tight hardware limits (no dedicated GPU, shared memory, laptops). Each guide is self-contained.

> **Disclaimer:** These guides come from hands-on experimentation and may contain errors or become outdated as tools evolve. Verify each step on your own setup before relying on it.

## Available guides

| Guide | Language | Purpose |
| :--- | :--- | :--- |
| [Local LLMs for R with Unsloth, RStudio and VS Code](Guida_R_Unsloth_RStudio_VSCode.md) | Italian (code and prompts in English) | Set up Unsloth Desktop as a local, offline, OpenAI-compatible LLM server on laptops without an NVIDIA GPU (Intel Core Ultra, integrated graphics, 32 GB RAM) and connect it to RStudio (`ellmer` + `gander`) and VS Code (Continue). Covers model choice (Qwen3.5 4B for fast interactive work, 9B for complex analysis), hardware tuning, quick model switching, consistent output across both editors, and troubleshooting. |
