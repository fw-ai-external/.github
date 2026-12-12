<img alt="Fireworks for developers. Build with Fireworks." src="https://raw.githubusercontent.com/fw-ai-external/.github/main/profile/assets/banner.svg" width="100%">

Build apps with open models, connect your coding tools, or train and serve a model for your own task.

[Console](https://app.fireworks.ai/) · [Documentation](https://docs.fireworks.ai/) · [Model library](https://fireworks.ai/models) · [Hugging Face](https://huggingface.co/fireworks-ai) · [Community forum](https://forum.fireworks.ai/) · [Get help](#get-help)

## What do you want to build?

| Your goal | Start here |
| :--- | :--- |
| **Build an application** | [Python SDK](https://github.com/fw-ai-external/python-sdk#usage) — make your first API call and stream a response. |
| **Connect your coding tools** | [Nexus CLI](https://github.com/fw-ai-external/nexus-cli) — use Fireworks in Claude Code, Codex, Cursor, and other coding tools. |
| **Train a model** | [Training cookbook](https://github.com/fw-ai-external/cookbook) — run recipes for fine-tuning, reinforcement learning, and distillation. |
| **Serve multiple LoRAs** | [Serverless serving guide](https://docs.fireworks.ai/serverless/specialized-model-inference/overview) — load adapters on a shared base model and choose one per request. |
| **Measure inference performance** | [Benchmark suite](https://github.com/fw-ai-external/benchmark) — measure latency, throughput, and streaming performance. |

Use [firectl](https://docs.fireworks.ai/tools-sdks/firectl/firectl) to manage models, deployments, datasets, and training jobs from your terminal. For coding agents, start with [Nexus setup](https://docs.fireworks.ai/nexus) and add [training skills](https://github.com/fw-ai-external/cookbook#for-ai-agents) to plan and debug runs with the [Training API](https://docs.fireworks.ai/fine-tuning/training-api/introduction).

## Learn by building

**[Read the Model Builder guide](https://forum.fireworks.ai/t/155)** — see how LoRA adapters change the way GLM-5.3-Flash answers questions, writes stories, and designs web pages. Pick a recipe, then serve your own adapter.

- **[Turn a skill into model weights](https://github.com/fw-ai-external/forge-workshops/tree/main/skill-to-weights)** — use supervised fine-tuning and a Python scoring function.
- **[Train a research agent](https://github.com/fw-ai-external/forge-workshops/tree/main/research-agent-rl)** — use reinforcement learning for multi-hop research, then run the model as an agent.
- **[Train a model router](https://github.com/fw-ai-external/forge-workshops/tree/main/decision-router)** — route requests to different models based on the task.

[Browse all workshops](https://github.com/fw-ai-external/forge-workshops) · [Compare results in Training Hub](https://forum.fireworks.ai/c/training-hub/14)

## Explore the engineering

Explore the [open-source MiniMax kernels](https://github.com/fw-ai-external/minimax-kernels) and read how we [implemented and benchmarked MiniMax M3 sparse attention on NVIDIA Blackwell](https://fireworks.ai/research/minimax-m3-sparse-attention-kernel-blackwell).

## Get help

- **Questions and experiments** — [ask the forum](https://forum.fireworks.ai/) or [chat on Discord](https://discord.gg/fireworks).
- **Repository bugs and feature requests** — open an issue in the relevant repository. Include steps to reproduce a bug. For contributions, follow that repository’s guidelines.
- **Account, billing, or private troubleshooting** — contact [Fireworks support](mailto:support@fireworks.ai).
