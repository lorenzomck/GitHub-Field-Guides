# Security Features – GitHub Advanced Security

## Overview

GitHub Advanced Security now spans two purchasable products — **GitHub Code Security** and **GitHub Secret Protection** — plus a legacy bundle that includes both. Together, they help developers find and fix vulnerabilities without leaving their workflow.

---

## Feature Breakdown

### 1. GitHub Secret Protection

**What it does:** Automatically detects credentials, API keys, tokens, and other secrets committed to your repositories.

| Feature | Description |
|---------|-------------|
| **Pattern detection** | Detects secrets from a large and growing set of supported providers |
| **Push protection** | Blocks pushes containing detected secrets before they reach the repo |
| **Delegated bypass** | Lets approved reviewers authorize push protection bypasses when needed |
| **Delegated alert dismissal** | Supports delegated workflows for dismissing secret scanning alerts |
| **Partner program** | GitHub notifies service providers to auto-revoke leaked credentials |
| **Custom patterns** | Define your own patterns for internal secrets |
| **Historical scanning** | Scans existing commit history, not just new pushes |

**Pricing:** Contact GitHub for current pricing and billing details.

---

### 2. GitHub Code Security

**What it does:** Finds vulnerabilities and security risks in your code and dependency changes.

| Feature | Description |
|---------|-------------|
| **Code scanning** | Search for vulnerabilities and coding errors using CodeQL or third-party tools |
| **CodeQL CLI** | Run CodeQL locally and upload results to GitHub |
| **Copilot Autofix** | AI-powered remediation suggestions for eligible code scanning alerts |
| **AI-powered security detections** | Finds vulnerabilities in additional languages/frameworks during pull request review |
| **Custom auto-triage rules for Dependabot** | Automate large-scale Dependabot triage decisions |
| **Dependency review** | Flags vulnerable or risky dependency changes before merge |
| **Security overview** | Centralized posture and trend visibility across repositories |

**Pricing:** Contact GitHub for current pricing and billing details.

---

### 3. Dependabot & Dependency Graph

**What it does:** Identifies vulnerable dependencies and helps you update them.

| Feature | Description |
|---------|-------------|
| **Dependabot alerts** | Notifications when known vulnerabilities affect your dependencies |
| **Dependabot security updates** | Auto-generated PRs to update vulnerable packages |
| **Dependabot version updates** | Keep dependencies current (configurable) |
| **Dependency graph** | Inventory of your dependencies and ecosystem relationships |
| **SBOM generation** | Export Software Bill of Materials for compliance |

**Pricing:** Core Dependabot alerts and security updates are included with GitHub. Some premium Dependabot and dependency review capabilities are part of GitHub Code Security.

---

### 4. Security Overview Dashboard

A centralized view for security teams:
- See risk posture across repositories
- Track alert trends and resolution times
- Filter by severity, tool, team, or repository
- Export reports for compliance

---

## How It Fits Together

```
Developer pushes code
        │
        ▼
┌─────────────────────────┐
│   Push Protection       │  ← Blocks secrets before commit lands
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│   Code Scanning (PR)    │  ← Finds vulnerabilities in changed code
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│   Dependency Review     │  ← Flags vulnerable new dependencies
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│   Merge to main         │  ← Only after all checks pass
└─────────────────────────┘
```

---

## Enabling GitHub Security Products

### For Enterprise Cloud:
1. Enterprise owner enables the relevant product at the enterprise level
2. Organization admins enable for specific repos or all repos
3. Configure code scanning workflows (default setup or custom)
4. Enable secret scanning and push protection
5. Monitor via Security Overview dashboard

### For Enterprise Server:
1. Site admin enables the relevant product in the Management Console
2. Follow the same org-level configuration approach
3. Ensure connectivity for vulnerability database updates (or use offline sync where supported)

---

## Product Summary

| Product | Includes | Plan Requirement |
|---------|----------|------------------|
| GitHub Secret Protection | Secret scanning, push protection, delegated bypass, delegated alert dismissal, security overview | GitHub Team or GitHub Enterprise |
| GitHub Code Security | Code scanning, CodeQL CLI, Copilot Autofix, premium Dependabot features, dependency review, security overview | GitHub Team or GitHub Enterprise |
| GitHub Advanced Security bundle | Both products above | GitHub Team or GitHub Enterprise |

**Active committer** billing still applies to these products and is based on users who commit to protected repositories within the billing window.

---

## References

- [About GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
- [Code scanning documentation](https://docs.github.com/en/code-security/code-scanning)
- [Secret scanning documentation](https://docs.github.com/en/code-security/secret-scanning)
- [Dependabot documentation](https://docs.github.com/en/code-security/dependabot)
- [Security overview](https://docs.github.com/en/code-security/security-overview)
