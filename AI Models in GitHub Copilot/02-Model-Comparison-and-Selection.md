# Model Comparison and Selection

## Overview

Different models excel at different tasks. This guide helps you choose the right model based on what you're trying to accomplish, not just by comparing specs.

---

## Recommended Models by Task

| Task | Recommended Models | Why |
|------|-------------------|-----|
| **Fast code completions** | GPT-5 mini, Gemini 3.5 Flash, Claude Haiku 4.5 | Low latency, minimal cost, great for inline suggestions |
| **General coding chat** | Claude Sonnet 5, Claude Sonnet 4.6, GPT-5.4 | Balanced quality and speed for everyday coding questions |
| **Complex debugging** | GPT-5.6 Sol, Claude Opus 5, Gemini 3.1 Pro | Deep reasoning to trace multi-step issues |
| **Architecture analysis** | GPT-5.5, GPT-5.6 Terra, Claude Opus 5 | Multi-step problem solving, system-level thinking |
| **Agentic tasks** | GPT-5.3-Codex, Claude Fable 5, GPT-5.6 Terra | Autonomous multi-file changes, tool use, test loops |
| **Code review** | Claude Sonnet 5, Grok 4.5, Claude Sonnet 4.6 | Strong at understanding context and suggesting improvements |
| **Explaining code** | GPT-5 mini, Claude Haiku 4.5, Raptor mini | Quick, clear explanations without overspending |
| **Large codebase exploration** | GPT-5.4 mini, GPT-5.6 Sol, Grok 4.5 | Effective with grep-style tools and large context windows |
| **Research/documentation** | Gemini 3.1 Pro, GPT-5.4, Claude Sonnet 5 | Good at synthesizing information and generating docs |
| **Cost-optimized bulk tasks** | GPT-5.6 Luna, GPT-5.4 nano, Raptor mini | Minimal cost per interaction for high-volume work |

---

## Model Selection by Priority

### Priority: Speed (Low Latency)
1. GPT-5.6 Luna
2. GPT-5.4 nano
3. GPT-5 mini
4. Claude Haiku 4.5
5. MAI-Code-1-Flash

### Priority: Quality (Best Results)
1. Claude Opus 5
2. GPT-5.6 Sol
3. Claude Fable 5
4. GPT-5.5
5. Claude Sonnet 5

### Priority: Cost Efficiency
1. GPT-5.6 Luna ($0.20 input / $1.20 output per 1M tokens)
2. GPT-5.4 nano ($0.20 / $1.25)
3. GPT-5 mini ($0.25 / $2.00)
4. Raptor mini ($0.25 / $2.00)
5. MAI-Code-1-Flash ($0.75 / $4.50)

### Priority: Autonomous/Agentic Work
1. GPT-5.3-Codex (purpose-built for agents)
2. Claude Fable 5 (first-attempt correctness, parallel tool batching)
3. GPT-5.6 Terra (balanced agentic coding)
4. GPT-5.4 mini (codebase exploration, tool precision)
5. Grok 4.5

---

## The "Auto" Option

When you select **Auto** in Copilot, the system automatically chooses from a **curated subset** of supported models based on:
- Task complexity
- Available context
- Model availability
- Cost optimization
- Any model policies configured by your organization or enterprise admins

**Benefits of Auto:**
- Discount on model costs (paid plans)
- No decision fatigue
- Adapts per-interaction

**When to override Auto:**
- You need maximum reasoning power (pick Claude Opus 5, GPT-5.6 Sol, or GPT-5.5)
- You're cost-sensitive and want the cheapest model
- You have a known preference for a specific model's style
- You need long context (pick a model with a Long context tier such as GPT-5.4, GPT-5.5, GPT-5.6 Luna/Sol/Terra, Gemini 3.1 Pro, or Grok 4.5)

---

## Provider Comparison

| Aspect | OpenAI (GPT) | Anthropic (Claude) | Google (Gemini) | Microsoft / GitHub / Other |
|--------|-------------|-------------------|----------------|-----------------------------|
| **Strongest area** | Breadth, reasoning, agentic range | Code quality, safety, autonomous coding | Tool precision, strong research synthesis | Cost efficiency (MAI, Raptor) plus long-context versatility (Grok, Kimi) |
| **Model range** | mini → 5.6 Sol/Terra/Luna | Haiku → Sonnet → Opus/Fable | Flash → Pro | MAI-Code-1-Flash, Raptor mini, Grok 4.5, Kimi K2.7 Code |
| **Long context** | GPT-5.4, 5.5, 5.6 Luna/Sol/Terra | Not tiered in Copilot | Gemini 3.1 Pro (200K+) | Grok 4.5 |
| **Agentic focus** | GPT-5.3-Codex, GPT-5.4 mini, GPT-5.6 Terra | Claude Fable 5, Claude Sonnet 5 | Gemini 3.1 Pro | Grok 4.5, Kimi K2.7 Code |
| **Budget option** | GPT-5.6 Luna / GPT-5.4 nano ($0.20) | Claude Haiku 4.5 ($1.00) | Gemini 3.5 Flash ($1.50) | Raptor mini ($0.25), MAI-Code-1-Flash ($0.75) |
| **Cache pricing** | Input/Cached | Input/Cached/Write | Input/Cached | Varies by provider |

---

## Decision Flowchart

```
Is this a quick/simple task?
├── YES → GPT-5.6 Luna, GPT-5 mini, or Claude Haiku 4.5
└── NO → Does it need autonomous/multi-step execution?
    ├── YES → GPT-5.3-Codex, Claude Fable 5, or GPT-5.6 Terra
    └── NO → Does it need deep reasoning or very large context?
        ├── YES → Claude Opus 5, GPT-5.6 Sol, or GPT-5.5
        └── NO → Claude Sonnet 5, GPT-5.4, or Grok 4.5 (general purpose)
```

---

## References

- [AI Model Comparison – GitHub Docs](https://docs.github.com/en/copilot/reference/ai-models/model-comparison)
- [About Copilot Auto Model Selection](https://docs.github.com/en/copilot/concepts/auto-model-selection)
