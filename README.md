# Telegram AI Chatbot — n8n Workflow

An AI-powered Telegram chatbot built as an [n8n](https://n8n.io) workflow. It receives Telegram messages, generates intelligent replies with **Google Gemini**, keeps short-term conversation memory, and sends the answer straight back to the user — no custom backend required.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Architecture](#technical-architecture)
- [Workflow Diagram](#workflow-diagram)
- [Node-by-Node Explanation](#node-by-node-explanation)
- [Prerequisites](#prerequisites)
- [Setup Guide](#setup-guide)
- [Importing the Workflow](#importing-the-workflow)
- [Configuration](#configuration)
- [How a Message Flows Through the System](#how-a-message-flows-through-the-system)
- [Customization Ideas](#customization-ideas)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Project Structure](#project-structure)
- [License](#license)

---

## Overview

This project is a complete **conversational AI assistant on Telegram**, implemented entirely as a visual n8n automation. It connects three systems:

1. **Telegram** — the chat channel where users talk to the bot.
2. **n8n** — the orchestration layer that receives the message, runs the agent, and routes the reply.
3. **Google Gemini** — the language model that generates the answer.

The result is a bot that can answer questions and hold multi-turn conversations, with no server code to write or maintain.

---

## Features

- **Automatic replies** to every incoming Telegram message.
- **Context-aware conversations** using a buffer memory of the last 50 turns.
- **Powered by Google Gemini** (`lmChatGoogleGemini` chat model).
- **Editable bot persona** through a detailed system-style prompt in the AI Agent.
- **Clean reply mapping** using an `Edit Fields` step before sending.
- **Single-file portability** — the whole flow lives in one importable `Telegram Chatbot.json`.

---

## Technical Architecture

The system is an **event-driven pipeline**:

```
Telegram User
     │  sends a message
     ▼
Telegram Bot API ──webhook──► Telegram Trigger (n8n)
                                    │
                                    ▼
                              AI Agent (LangChain)
                              ├── Google Gemini Chat Model  (reasoning)
                              └── Simple Memory             (last 50 turns)
                                    │
                                    ▼
                               Edit Fields  (shape `id` + `output`)
                                    │
                                    ▼
                        Send a text message ──► Telegram Bot API ──► Telegram User
```

### Components

| Layer | Technology | Responsibility |
|-------|------------|----------------|
| Channel | Telegram Bot API | Delivers user messages, sends bot replies |
| Orchestration | n8n | Webhook handling, agent execution, routing |
| Reasoning | Google Gemini via n8n LangChain nodes | Generates natural-language answers |
| Memory | n8n Simple Memory (buffer window) | Keeps short-term conversation context |
| Mapping | n8n Edit Fields (Set) | Prepares `id` and `output` for the reply node |

### Design notes

- **Webhook-based, not polling** — the Telegram Trigger registers a webhook, so replies are near real-time.
- **Agent + model + memory** — the AI Agent is the brain; the Gemini node supplies the model and Simple Memory supplies context through LangChain connectors.
- **Edit Fields as a bridge** — normalizes the agent output and the recipient id before the Telegram send step.

---

## Workflow Diagram

```mermaid
flowchart LR
    A[Telegram Trigger] --> B[AI Agent]
    C[Google Gemini Chat Model] -. ai_languageModel .-> B
    D[Simple Memory] -. ai_memory .-> B
    B --> E[Edit Fields]
    E --> F[Send a text message]
```

---

## Node-by-Node Explanation

The workflow contains **6 nodes**.

### 1. Telegram Trigger

- **Type:** `n8n-nodes-base.telegramTrigger` (v1.5)
- **Purpose:** Entry point. Registers a webhook with the Telegram Bot API and fires on every new update.
- **Key parameters:**
  - `updates: ["message"]` — listens only for new messages.
  - `additionalFields: {}` — no extra filters.
- **Credentials:** Telegram Bot API token (from [@BotFather](https://t.me/BotFather)).
- **Output:** The full Telegram `message` object (`message.text`, `message.from`, `message.chat`, etc.).

### 2. AI Agent

- **Type:** `@n8n/n8n-nodes-langchain.agent` (v3.1)
- **Purpose:** The brain. Takes the user's message, applies the persona instructions, combines conversation memory, calls the language model, and returns a final answer.
- **Key parameters:**
  - `promptType: "define"` with a detailed `text` prompt that:
    - Defines the assistant as friendly, accurate, and concise.
    - Instructs it to reply in the user's language, use emojis appropriately, avoid fabrication, and ask for clarification when unclear.
    - Injects the Telegram username (`message.chat.username`) and the user's message (`message.text`) into the prompt.
  - `options: {}` — default agent options.
- **Inputs:** one `main` input (the message) + `ai_languageModel` + `ai_memory`.
- **Output:** `$json.output` — the generated reply text.

### 3. Google Gemini Chat Model

- **Type:** `@n8n/n8n-nodes-langchain.lmChatGoogleGemini` (v1.2)
- **Purpose:** Supplies the language model to the AI Agent via the `ai_languageModel` connector.
- **Key parameters:**
  - `modelName: "models/gemini-3.5-flash-lite"` — the configured Gemini model.
  - `options: {}` — default generation settings.
- **Credentials:** Google Gemini (PaLM) API key.
- **Connection:** `ai_languageModel` → AI Agent.

### 4. Simple Memory

- **Type:** `@n8n/n8n-nodes-langchain.memoryBufferWindow` (v1.4)
- **Purpose:** Gives the bot short-term memory so it can handle follow-up questions.
- **Key parameters:**
  - `sessionIdType: "customKey"`.
  - `sessionKey: "{{ $json.message.message_id }}"`.
  - `contextWindowLength: 50` — keeps the last 50 turns.
- **Connection:** `ai_memory` → AI Agent.
- **Note:** The session key uses the Telegram `message_id`. Since each new message has a new id, memory is not shared across messages. For true per-user continuity, change the key to the chat id (see [Customization Ideas](#customization-ideas)).

### 5. Edit Fields

- **Type:** `n8n-nodes-base.set` (v3.5)
- **Purpose:** Normalizes data between the agent and the Telegram reply node.
- **Assignments:**
  - `id` (number) = `{{ $('Telegram Trigger').item.json.message.from.id }}` — the sender's Telegram user id.
  - `output` (string) = `{{ $json.output }}` — the agent's reply.
- **Why it matters:** The downstream Telegram node reads a single, predictable `id` and `output` instead of the raw agent payload.

### 6. Send a text message

- **Type:** `n8n-nodes-base.telegram` (v1.2)
- **Purpose:** Delivers the reply back to the user.
- **Key parameters:**
  - `chatId: "{{ $json.id }}"` — the recipient id set by Edit Fields (the sender's user id; equals the chat id for private chats).
  - `text: "{{ $json.output }}"` — the AI-generated answer.
- **Credentials:** The same Telegram Bot API account as the trigger.

---

## Prerequisites

- A running n8n instance (self-hosted or n8n Cloud).
- A **Telegram bot token** from [@BotFather](https://t.me/BotFather).
- A **Google Gemini (PaLM) API key** from [Google AI Studio](https://aistudio.google.com/).
- A public HTTPS URL for your n8n instance (required for the Telegram webhook).

---

## Setup Guide

### 1. Create the Telegram bot

1. Open Telegram and start a chat with [@BotFather](https://t.me/BotFather).
2. Send `/newbot` and follow the prompts.
3. Copy the **HTTP API token** — this is your bot credential.

### 2. Get a Google Gemini API key

1. Sign in at <https://aistudio.google.com/>.
2. Create an API key and store it safely.

### 3. Configure n8n

1. Import `Telegram Chatbot.json` (see below).
2. Open **Telegram Trigger** → create/select a **Telegram** credential → paste the bot token.
3. Open **Send a text message** → select the same Telegram credential.
4. Open **Google Gemini Chat Model** → create a **Google Gemini (PaLM) API** credential → paste the Gemini key.
5. **Save** and **Activate** the workflow.

### 4. Test

Message your bot in Telegram. You should receive an AI-generated reply within a few seconds.

---

## Importing the Workflow

### Option A — n8n UI

1. In n8n: **Workflows → Add Workflow → Import from File**.
2. Select `Telegram Chatbot.json`.
3. Save and activate.

### Option B — Copy/Paste

1. Open `Telegram Chatbot.json`, copy its contents.
2. On an empty n8n canvas, press **Ctrl/Cmd + V**.
3. Save and activate.

---

## Configuration

| Setting | Location | Default | Notes |
|---------|----------|---------|-------|
| Telegram token | Telegram Trigger / Send a text message credentials | — | Secret; never commit it |
| Gemini API key | Google Gemini Chat Model credentials | — | Secret |
| Model | Google Gemini Chat Model → `modelName` | `models/gemini-3.5-flash-lite` | Any available Gemini model |
| Memory depth | Simple Memory → `contextWindowLength` | `50` | Higher = more context, higher cost |
| Memory key | Simple Memory → `sessionKey` | `message.message_id` | Change to `chat.id` for per-user continuity |
| Bot persona | AI Agent → `text` prompt | Built-in | Customize tone, rules, language |

Optional environment variables if you run n8n via Docker (see `.env.example`):

```env
N8N_HOST=your-n8n-host.example.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://your-n8n-host.example.com/
GENERIC_TIMEZONE=UTC
```

---

## How a Message Flows Through the System

1. A user sends **"Hi, who are you?"** to the bot.
2. Telegram delivers the update to the **Telegram Trigger** webhook.
3. The **AI Agent** builds the prompt (persona + username + message), loads conversation context from **Simple Memory**, and calls **Google Gemini Chat Model**.
4. Gemini returns an answer; the agent exposes it as `output`.
5. **Edit Fields** maps the sender id to `id` and the answer to `output`.
6. **Send a text message** posts `output` to chat `id` via Telegram.
7. The exchange is stored in memory for future turns.

---

## Customization Ideas

- **Fix memory continuity** — set `sessionKey` to `{{ $('Telegram Trigger').item.json.message.chat.id }}` so each user gets a persistent memory session. (Using `message_id` gives a new session per message.)
- **Support group chats** — use `message.chat.id` for `chatId` instead of `from.id`.
- **Add tools** (HTTP Request, Calculator, Google Sheets) to the AI Agent for real actions, not just chat.
- **Support commands** like `/start` and `/help` with a Switch node.
- **Rich formatting** — set `parse_mode` to `MarkdownV2` or `HTML` in the reply node.
- **Restrict access** — add a filter on `message.from.id` to allow-list users.
- **Swap models** — point the Gemini node at a different model for quality or cost.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Bot never replies | Workflow not activated | Toggle **Active** on |
| Webhook not reachable | n8n has no public HTTPS URL | Set `WEBHOOK_URL` / use a tunnel |
| `401` from Telegram | Bad/invalid bot token | Recreate credential with BotFather token |
| Gemini `403`/`429` | Invalid key, missing access, or quota | Check key and Gemini quota |
| Replies lack context | Memory key uses `message_id` | Switch `sessionKey` to `chat.id` |
| Reply fails in groups | `chatId` is `from.id` (user id) | Use `message.chat.id` |

---

## Security Notes

- **Never commit credentials.** Bot tokens and API keys belong in n8n's credential store, not in the JSON or repo. The export in this repo contains credential *references* only.
- **Use HTTPS** for your n8n webhook endpoint.
- **Restrict access** (allow-list user IDs) if the bot should be private.
- **Review the prompt** to avoid leaking internal instructions.
- Treat this repository as **automation only** — it contains no secrets by design.

---

## Project Structure

```
Telegram-Chatbot-Workflow/
├── Telegram Chatbot.json   # The n8n workflow export
├── README.md               # This file
├── .env.example            # Sample environment variables
├── .gitignore              # Keeps secrets and junk out of git
├── docker-compose.yml      # Optional self-hosted n8n stack
└── LICENSE                 # MIT License
```

---

## License

Released under the [MIT License](LICENSE).
