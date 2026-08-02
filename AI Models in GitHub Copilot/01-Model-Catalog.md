# Model Catalog

## Overview

GitHub Copilot provides access to AI models from multiple providers — OpenAI, Anthropic, Google, Microsoft, and GitHub's own fine-tuned models. This document catalogs every model currently available.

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
| **GPT-5.6 Luna** | Lightweight | GA | Standard + Long context | Fast, cost-efficient help for simple or repetitive tasks |
| **GPT-5.6 Sol** | Powerful | GA | Standard + Long context | Complex reasoning over large codebases and long-running agentic work |
| **GPT-5.6 Terra** | Versatile | GA | Standard + Long context | Balanced everyday interactive and agentic coding |

### Long Context Support
- **GPT-5.4** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.5** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.6 Luna** – Default tier up to 200K tokens; Long context tier above 200K
- **GPT-5.6 Sol** – Default tier up to 272K tokens; Long context tier above 272K
- **GPT-5.6 Terra** – Default tier up to 272K tokens; Long context tier above 272K

---

## Anthropic Models (Claude)

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **Claude Fable 5** | Powerful | GA | Long-horizon autonomous coding, first-attempt correctness |
| **Claude Haiku 4.5** | Versatile | GA | Fast, reliable answers to lightweight coding questions |
| **Claude Opus 4.5** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.6** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.7** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.8** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Opus 4.8 fast mode preview** | Powerful | GA | Fast complex reasoning with higher throughput |
| **Claude Opus 5** | Powerful | GA | Complex problem-solving, sophisticated reasoning |
| **Claude Sonnet 4.5** | Versatile | GA | General-purpose coding and agent tasks |
| **Claude Sonnet 4.6** | Versatile | GA | General-purpose coding and agent tasks |
| **Claude Sonnet 5** | Versatile | GA | General-purpose coding and agent tasks (promotional pricing through August 31, 2026) |

> **Note:** Claude Fable 5 is available in Copilot, but it has distinct Anthropic data handling terms and typically requires explicit enablement for business and enterprise organizations.

---

## Google Models (Gemini)

| Model | Category | Release Status | Context | Best For |
|-------|----------|----------------|---------|----------|
| **Gemini 3.1 Pro** | Powerful | Public Preview | Standard + Long context | Edit-then-test loops with high tool precision |
| **Gemini 3.5 Flash** | Lightweight | GA | Standard | Fast, reliable lightweight coding |
| **Gemini 3.6 Flash** | Versatile | GA | Standard | Balanced fast coding help with better reasoning depth than lightweight models |

### Long Context Support
- **Gemini 3.1 Pro** – Default tier up to 200K tokens; Long context tier above 200K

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

## xAI Models

| Model | Category | Release Status | Context | Best For |
|-------|----------|----------------|---------|----------|
| **Grok 4.5** | Versatile | GA | Standard + Long context | General-purpose coding and agent tasks with long context support |

---

## Moonshot AI Models

| Model | Category | Release Status | Best For |
|-------|----------|----------------|----------|
| **Kimi K2.7 Code** | Versatile | GA | General-purpose coding and agent tasks |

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
