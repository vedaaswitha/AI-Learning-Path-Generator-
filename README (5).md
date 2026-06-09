# 🧠 AI Learning Path Generator

An agentic **n8n workflow** that takes a single natural language prompt and automatically generates a complete, structured learning plan — including a **Google Doc** with curated resources and **Google Calendar events** for every study session.

---

## 🚀 What It Does

Send a prompt like:
> *"Create a 5-day Python learning path starting tomorrow"*

And the agent will:
1. Plan a day-wise curriculum (beginner → advanced)
2. Research and extract real URLs (tutorials, docs, YouTube videos) via web search
3. Create a formatted **Google Doc** with all topics and resources
4. Schedule **Google Calendar events** (11 AM–1 PM IST) for each day
5. Reply with the document link and calendar summary

---

## 🏗️ Architecture

```
User Prompt (Chat)
        ↓
 AI Agent — Mistral Medium (LangChain)
        ↓
 MCP Client Node (Composio SSE)
        ↓            ↓             ↓
 Google Docs    Google Calendar   SerpAPI
  (create &       (create events   (web search
  update doc)      per day)        for URLs)
```

**Nodes:**
| Node | Type | Purpose |
|------|------|---------|
| Chat Trigger | `chatTrigger` | Receives user prompt |
| AI Agent | `agent` (LangChain) | Orchestrates all steps |
| Mistral Medium | `lmChatMistralCloud` | LLM reasoning |
| MCP Client | `mcpClientTool` | Tool access via Composio |

---

## 🛠️ Stack

- **n8n** — workflow orchestration
- **Mistral Medium** — LLM (via Mistral Cloud API)
- **LangChain nodes** — `@n8n/n8n-nodes-langchain`
- **Model Context Protocol (MCP)** — standardized tool access
- **Composio** — MCP server (Google Docs, Calendar, SerpAPI)

---

## ⚙️ Setup Instructions

### Prerequisites
- n8n instance (local or cloud)
- Mistral Cloud API key → [console.mistral.ai](https://console.mistral.ai)
- Composio account + MCP bearer token → [composio.dev](https://composio.dev)
- Google account connected in Composio (Docs + Calendar permissions)

### Steps

1. **Import the workflow**
   - Open n8n → top-right menu → **Import from file**
   - Select `workflow/learning_path_generator.json`

2. **Add Mistral credential**
   - Go to **Credentials** → New → Mistral Cloud
   - Paste your API key

3. **Add Composio credential**
   - Go to **Credentials** → New → Header Auth
   - Header name: `Authorization`
   - Value: `Bearer YOUR_COMPOSIO_TOKEN`

4. **Activate and test**
   - Open the workflow → click **Chat** (bottom of screen)
   - Try: *"Create a 3-day JavaScript learning path starting today"*

---

## 💬 Example Prompts

```
"Create a 7-day Machine Learning path starting next Monday"
"Make a 5-day Docker learning plan starting from June 15"
"Build a 3-day SQL curriculum starting tomorrow"
```

---

## 📁 Repo Structure

```
learning-path-generator/
├── README.md
├── workflow/
│   └── learning_path_generator.json   ← import this into n8n
└── prompts/
    └── system_prompt.md               ← full 7-step agent prompt
```

---

## 📄 License

MIT — free to use and modify.
