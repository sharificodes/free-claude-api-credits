# ⚡ Free CodeCraft API Credits — Start Coding with 33 AI Models (OpenAI-Compatible)

> 🇮🇷 نسخه فارسی: [README.fa.md](README.fa.md)

[![Get Free Credits](https://img.shields.io/badge/🎁_GET_FREE_CREDITS-Register_Now-00C853?style=for-the-badge&logo=codecraftapi&logoColor=white)](https://codecraftapi.com/?ref=CCP6VTKH)
[![OpenAI Compatible](https://img.shields.io/badge/API-OpenAI_Compatible-blue?style=for-the-badge&logo=openai&logoColor=white)](https://codecraftapi.com/?ref=CCP6VTKH)
[![Models](https://img.shields.io/badge/Models-33_available-8A2BE2?style=for-the-badge)](https://codecraftapi.com/?ref=CCP6VTKH)
[![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)](LICENSE)

> **One OpenAI-compatible endpoint for Claude, GPT, Gemini, DeepSeek and 29 more models — with a free tier of 0.5M tokens/month, no card required.** Perfect for Kilo Code, Cursor, Cline, opencode, Claude Code, Continue and Aider.

---

## Table of Contents

- [Quick Start](#-quick-start)
- [What is CodeCraft API?](#-what-is-codecraft-api)
- [Free Tier & Referral](#-free-tier--referral)
- [Supported Models](#-supported-models)
- [Quick Start Guide](#-60-second-quick-start)
- [Code Examples](#-code-examples)
- [Coding Agent Setup](#-coding-agent-setup)
- [FAQ](#-faq)
- [Troubleshooting](#-troubleshooting)
- [Disclaimer](#-disclaimer)

---

## 🚀 Quick Start

👉 **[Register on CodeCraft API & claim your free tier](https://codecraftapi.com/?ref=CCP6VTKH)**  
*(This is a referral link — using it supports this project. Referral terms are subject to CodeCraft API's official policy.)*

- **Base URL:** `https://www.codecraftapi.com/v1`
- **API Key:** `cc_your_key_here` (starts with `cc_`)
- **Free tier:** 0.5M tokens/month, no card required

---

## 🔍 What is this about?

This repo covers two OpenAI-compatible LLM gateways for AI coding:

1. **CodeCraft API** — 33 models, free tier 0.5M tokens/mo. Register: https://codecraftapi.com/?ref=CCP6VTKH
2. **Agent Router** — Claude 3.5 Sonnet, GPT-4o, DeepSeek, Gemini with free starting credits. Register: https://agentrouter.org/register?aff=mNp4

Both expose a unified `/v1` endpoint and work with Kilo Code, Cursor, Cline, Claude Code, Continue, Aider.

[CodeCraft API](https://codecraftapi.com/?ref=CCP6VTKH) is an OpenAI-compatible LLM gateway exposing 33 models through a single endpoint. It supports streaming (SSE), tool/function calling, vision input, reasoning models, and embeddings. Verified coding agents: Kilo Code, Cline, Cursor, opencode, Claude Code, Continue, Aider.

## 🎁 Free Tier & Referral

- Free plan: **0.5M tokens/month**, 100 RPM, 100K TPM — no credit card.
- Paid plans from $3.50/mo (100M tokens).
- Referral link: https://codecraftapi.com/?ref=CCP6VTKH — referral bonuses (if any) are governed by CodeCraft API's official referral policy, which may change. This repo makes no guaranteed claim about bonus amounts.

## 🧠 Supported Models

Known model IDs include: `claude-opus-4.8`, `claude-fable-5`, `deepseek-v4-flash-0731`, `deepseek-v4-pro-0813`, `gpt-5.6-luna`, `qwen3.8-27b`, `seed-2.1-turbo`, `gemma-2-2b`. The full catalog of 33 models is available via `GET /v1/models` or https://www.codecraftapi.com/models. Capabilities: reasoning, vision, tools, streaming, JSON mode, web search.

> 🇮🇷 نسخه فارسی این راهنما: [README.fa.md](README.fa.md)

## ⚡ 60-Second Quick Start

1. Register: https://codecraftapi.com/?ref=CCP6VTKH
2. Dashboard → API Keys → Create Key (shown once, starts with `cc_`)
3. Use base URL `https://www.codecraftapi.com/v1`

```bash
curl https://www.codecraftapi.com/v1/chat/completions \
  -H "Authorization: Bearer cc_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-opus-4.8","messages":[{"role":"user","content":"Hello!"}]}'
```

## 💻 Code Examples

See [`docs/`](docs/) for Python, JavaScript/TypeScript, and C#/.NET examples plus coding-agent setup.

## 🤖 Coding Agent Setup

Set provider to "OpenAI Compatible", base URL `https://www.codecraftapi.com/v1`, API key `cc_...`, model ID from `/v1/models`. Verified: Kilo Code, Cline, Cursor, opencode, Claude Code, Continue, Aider.

## ❓ FAQ

See [FAQ.md](FAQ.md).

## 🛠️ Troubleshooting

- 401: missing/malformed/revoked key.
- 402: out of balance and allowance.
- 403 insufficient_scope: key lacks scope (keep models:read).
- 404 model_not_found: wrong model ID.
- 429: rate limit; check `Retry-After`.

## 🔀 Alternative: Agent Router

Agent Router provides OpenAI-compatible access to Claude 3.5 Sonnet, Claude 3 Opus, GPT-4o, DeepSeek and more with free starting credits.

- Register: https://agentrouter.org/register?aff=mNp4
- Base URL: `https://agentrouter.org/v1`
- API Key: `sk-your_token_here`
- Models: `claude-3-5-sonnet-20241022`, `gpt-4o`, `deepseek-chat`, `gemini-1.5-pro`, etc.

```bash
curl https://agentrouter.org/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your_token_here" \
  -d '{"model":"claude-3-5-sonnet-20241022","messages":[{"role":"user","content":"Hello"}]}'
```

> Referral link — terms subject to Agent Router policy.

This is an unofficial community resource. Not affiliated with CodeCraft API. All claims about features, pricing, models and limits are based on official documentation at codecraftapi.com and may change. Referral link provided by the maintainer; referral terms subject to CodeCraft API's policy. No secrets or API keys are stored in this repository.

---

### ⭐ Support

If this helped, please star the repo.

**Referral link:** https://codecraftapi.com/?ref=CCP6VTKH
