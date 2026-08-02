# GitHub Copilot Overview

## What is GitHub Copilot?

GitHub Copilot is an AI-powered developer tool that helps write code faster, understand codebases, and automate repetitive tasks. It integrates directly into popular IDEs (VS Code, JetBrains, Neovim, Xcode) and the GitHub platform.

---

## Core Capabilities

| Capability | Description |
|-----------|-------------|
| **Code Completions** | Real-time suggestions as you type – single lines to entire functions |
| **Chat** | Natural language conversations about code, debugging, and architecture |
| **Agent Mode** | Autonomous multi-step coding tasks (create files, run tests, fix errors) |
| **Code Review** | AI-assisted pull request reviews with suggested improvements |
| **CLI Assistance** | Terminal command suggestions and explanations |
| **Cloud Agent** | Background tasks that run in GitHub-hosted environments |

---

## Plans Comparison

| Feature | Free | Pro | Business | Enterprise |
|---------|------|-----|----------|------------|
| **Price** | $0 | $10/user/mo | $19/user/mo | $39/user/mo |
| **Code completions** | Limited | Unlimited | Unlimited | Unlimited |
| **Chat/agent usage** | Limited | Included + AI credits | Included + pooled AI credits | Included + pooled AI credits |
| **Model selection** | Auto only | ✅ | ✅ | ✅ |
| **Cloud agent** | ❌ | ✅ | ✅ | ✅ |
| **Code review** | Limited | ✅ | ✅ | ✅ |
| **Centralized billing** | ❌ | ❌ | ✅ | ✅ |
| **Admin/policy controls** | ❌ | ❌ | ✅ | ✅ |
| **Knowledge bases** | ❌ | ❌ | ❌ | ✅ |
| **Bing grounding** | ❌ | ❌ | ❌ | ✅ |
| **Enterprise support** | ❌ | ❌ | ✅ | ✅ |

---

## Individual Plans

### Copilot Free
- No-cost entry point with limited usage
- Automatic model selection only
- Best for: evaluation and light personal use

### Copilot Pro ($10/user/mo)
- Unlimited code completions
- Model selection across supported AI models
- Access to cloud agent
- Monthly AI credits allowance for eligible usage beyond completions
- Best for: individual developers who want full Copilot capability

### Copilot Pro+ and Copilot Max
- **Pro+**: Everything in Pro plus higher AI credits and premium model access
- **Max**: Highest individual AI credits and priority access to new models

### Copilot Student
- For verified students
- Unlimited completions plus an AI credits allowance

---

## For Organizations: Business vs Enterprise

### Copilot Business ($19/user/mo)
- Centralized seat management and billing
- Organization-wide policy controls
- Pooled AI credits at the billing entity level
- Audit log integration
- Best for: teams that want managed AI assistance with admin controls

> Note: Starting April 22, 2026, new self-serve sign-ups for Copilot Business for orgs on GitHub Free/Team are temporarily paused.

### Copilot Enterprise ($39/user/mo)
- Everything in Business, plus:
- **Knowledge bases** – Index internal repositories for context-aware responses
- **Bing integration** – Web-grounded answers for documentation and research questions
- **Enterprise knowledge context** – Richer internal context on GitHub.com experiences
- Best for: large GitHub Enterprise Cloud orgs wanting AI deeply integrated with their internal codebase

---

## AI Models

GitHub Copilot supports a broad set of models from OpenAI, Anthropic, Google, GitHub, Microsoft, xAI, and Moonshot AI. Current examples include GPT-5 mini, GPT-5.3-Codex, GPT-5.4/5.5/5.6 variants, Claude Sonnet 5, Claude Opus 5, Gemini 3.6 Flash, Raptor mini, MAI-Code-1-Flash, Grok 4.5, and Kimi K2.7 Code.

For the current full list, see [Supported AI models in GitHub Copilot](https://docs.github.com/en/copilot/reference/ai-models/supported-models).

---

## Admin Controls (Business & Enterprise)

Administrators can:
- Enable/disable Copilot for specific teams or users
- Set content exclusion policies (prevent Copilot from using specific repos)
- Configure which AI models are available
- View usage analytics and adoption metrics
- Manage seat assignments and spending

---

## Privacy and IP Protection

- **No training on your code** – Business and Enterprise data is not used to train the underlying foundation models
- **Content exclusions** – Specify files/repos that Copilot should not reference
- **IP indemnity** – Eligible paid organizational plans include IP indemnity protections
- **Data handling** – Review plan-specific data handling in the Copilot Trust Center and docs
- **Billing note** – Code completions are **not** billed as AI credits and remain unlimited for paid plans

---

## Getting Started with Copilot

1. **Admin enables Copilot** in the enterprise/org settings
2. **Assign seats** to users or teams
3. **Users install the extension** in their IDE (VS Code, JetBrains, etc.)
4. **Start coding** – suggestions appear automatically

---

## References

- [GitHub Copilot documentation](https://docs.github.com/en/copilot)
- [Plans for GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans)
- [Supported AI models](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
- [Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [Copilot Trust Center](https://copilot.github.trust.page/)
