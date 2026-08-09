# Model Catalog

## Overview

GitHub Copilot provides access to AI models from multiple providers — OpenAI, Anthropic, Google, Microsoft, xAI, Moonshot AI, and GitHub's own fine-tuned models. This document catalogs every model currently available.

---

## OpenAI Models

| Model | Category | Release Status | Context | Best For |
|-------|----------|----------------|---------|----------|
| **GPT-5 mini** | Lightweight | GA | Standard | Fast, accurate code completions and explanations |
| **GPT-5.3-Codex** | Powerful | GA | Standard | Agentic software development tasks |
| **GPT-5.4** | Versatile | GA | Standard + Long context | Multi-step problem solving, architecture-level analysis |
| **GPT-5.4 mini** | Lightweight | GA | Standard | Codebase exploration, grep-style tool use |
| **GPT-5.4 nano** | Lightweight | GA | Standard | Ultra-low-cost lightweight tasks |
| **GPT-5.5** | Powerful | GA | Standard + Long context | Deep reasoning, complex debugging, advanced architecture |
| **GPT-5.6 Luna** | Lightweight | GA | Standard + Long context | Ultra-low-cost tasks with extended context support |
| **GPT-5.6 Terra** | Versatile | GA | Standard + Long context | General-purpose coding with cache write optimization |
| **GPT-5.6 Sol** | Powerful | GA | Standard + Long context | Deep reasoning and agentic work with cache write optimization |

### Long Context Support
- **GPT-5.4** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.5** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.6 Luna** – Default tier up to 200K tokens; Long context tier above 200K
- **GPT-5.6 Terra** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.6 Sol** – Default tier up to 272K tokens; Long context tier above 272K

> **Note:** GPT-5.6 models include a cache write cost in addition to cached input pricing.

---

## Anthropic Models (Claude)

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **Claude Haiku 4.5** | Versatile | GA | Fast, reliable answers to lightweight coding questions |
| **Claude Sonnet 4** | Versatile | GA | General-purpose coding, complex problem-solving |
| **Claude Sonnet 4.5** | Versatile | GA | General-purpose coding and agent tasks |
| **Claude Sonnet 4.6** | Versatile | GA | General-purpose coding and agent tasks |
| **Claude Sonnet 5** | Versatile | GA | General-purpose coding and agent tasks (promotional pricing through Aug 31, 2026) |
| **Claude Opus 4.5** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.6** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.7** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.8** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 5** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.8 (fast mode)** | Powerful | GA | Fast complex reasoning with higher throughput |
| **Claude Fable 5** | Powerful | GA | Long-horizon autonomous coding, first-attempt correctness |

> **Note:** Claude Fable 5 is not covered by GitHub's data retention agreement. Check [supported models docs](https://docs.github.com/en/copilot/reference/ai-models/supported-models) for current availability.

---

## Google Models (Gemini)

| Model | Category | Release Status | Context | Best For |
|-------|----------|----------------|---------|----------|
| **Gemini 3.1 Pro** | Powerful | Public Preview | Standard + Long context | Edit-then-test loops with high tool precision |
| **Gemini 3.5 Flash** | Lightweight | GA | Standard | Fast, reliable lightweight coding |
| **Gemini 3.6 Flash** | Versatile | GA | Standard | Balanced speed and capability for general coding |

### Long Context Support
- **Gemini 3.1 Pro** – Default tier up to 200K tokens; Long context tier above 200K

---

## xAI Models (Grok)

| Model | Category | Release Status | Context | Best For |
|-------|----------|----------------|---------|----------|
| **Grok 4.5** | Versatile | GA | Standard + Long context | General-purpose coding with strong reasoning |

### Long Context Support
- **Grok 4.5** – Default tier up to 200K tokens; Long context tier above 200K

---

## Moonshot AI Models (Kimi)

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **Kimi K2.7 Code** | Versatile | GA | Cost-efficient general coding |
| **Kimi K3** | Powerful | GA | Complex problem-solving and reasoning |

---

## Microsoft Models

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **MAI-Code-1-Flash** | Lightweight | GA | Fast, cost-efficient code tasks |

---

## GitHub Fine-Tuned Models

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **Raptor mini** | Versatile | GA | Optimized for GitHub-specific coding patterns |

---

## Model Categories Explained

| Category | Description | Typical Use |
|----------|-------------|-------------|
| **Lightweight** | Fast, low-cost models for quick tasks | Code completions, simple questions, fast iterations |
| **Versatile** | Balanced capability and cost | General coding, chat, moderate complexity tasks |
| **Powerful** | Highest capability, deeper reasoning | Architecture decisions, complex debugging, autonomous agents |

---

## References

- [Supported AI Models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [AI Model Comparison](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
