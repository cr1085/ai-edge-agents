# ⬡ Autonomous Task Agent (ATA)

> A lightweight, open-source autonomous agent framework built on Supabase, vanilla JavaScript, and any OpenAI-compatible LLM. Deploy to GitHub Pages in minutes.

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-yellow)
![Licencia](https://img.shields.io/badge/licencia-Apache%202.0-green)
![Versión](https://img.shields.io/badge/versión-0.1.0-blue)
![Discord](https://img.shields.io/discord/1234567890?logo=discord)
![Sponsors](https://img.shields.io/github/sponsors/cr1085?logo=github)

---

## 🧠 What is ATA?

ATA is a **simplified AutoGPT-style agent** you can run entirely in your browser and deploy for free. It allows you to:

- Create tasks with natural language goals
- Have an AI agent plan and execute those tasks autonomously
- Track every step via structured logs
- Persist context with an agent memory system
- Observe everything from a real-time web dashboard

**No paid infra required.** Supabase free tier + GitHub Pages + any free LLM API (Groq, Together.ai, or Ollama locally) is all you need.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   BROWSER / CLIENT                       │
│                                                         │
│   ┌──────────────┐    ┌───────────────┐                 │
│   │  Dashboard   │    │ Agent Worker  │                 │
│   │  (index.html)│    │  (worker.js)  │                 │
│   └──────┬───────┘    └──────┬────────┘                 │
│          │                  │                           │
│          └──────────┬────────┘                          │
│                     │ Supabase JS SDK                   │
└─────────────────────┼───────────────────────────────────┘
                      │
          ┌───────────▼──────────────┐
          │        SUPABASE          │
          │                          │
          │  ┌──────────────────┐    │
          │  │  PostgreSQL DB   │    │
          │  │  • tasks         │    │
          │  │  • task_runs     │    │
          │  │  • task_logs     │    │
          │  │  • agent_memory  │    │
          │  └──────────────────┘    │
          │                          │
          │  ┌──────────────────┐    │
          │  │  Realtime WS     │    │  ← live updates to UI
          │  └──────────────────┘    │
          │                          │
          │  ┌──────────────────┐    │
          │  │  Row Level       │    │  ← per-user isolation
          │  │  Security (RLS)  │    │
          │  └──────────────────┘    │
          └──────────────────────────┘
                      │
          ┌───────────▼──────────────┐
          │   LLM API (optional)     │
          │   OpenAI / Groq / Ollama │
          └──────────────────────────┘
```

### Data Flow

```
User creates task → Supabase (status: pending)
        ↓
Worker polls DB every 5s → claims task (status: running)
        ↓
Agent Core:
  1. Recall memories from agent_memory
  2. Call LLM with goal + context + memories
  3. LLM returns { action, args, done }
  4. Execute tool (web_search, http_request, code_runner…)
  5. Store result in agent_memory
  6. Log step to task_logs
  7. Repeat until done=true or max_iterations reached
        ↓
Update task status → completed / failed
        ↓
Dashboard updates in real-time via Supabase Realtime
```

---

## 📁 Repository Structure

```
/autonomous-task-agent
├── frontend/
│   ├── index.html          # Main dashboard SPA
│   ├── css/
│   │   └── dashboard.css   # All styles
│   └── js/
│       ├── config.js        # Configuration (copy & fill)
│       └── supabase-client.js  # DB helpers
│
├── agent/
│   ├── core/
│   │   └── agent-core.js   # Main agent loop + LLM caller
│   ├── tools/
│   │   └── example-tasks.js # Plugin system + sample tasks
│   └── prompts/
│       └── prompts.js       # LLM system prompts
│
├── workers/
│   └── worker.js            # Task queue poller
│
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql  # Full DB schema
│
├── docs/
│   ├── ARCHITECTURE.md      # Deep-dive architecture
│   ├── CONTRIBUTING.md      # Contributor guide
│   └── INTERN_GUIDE.md      # Onboarding for interns
│
├── scripts/
│   └── seed.js              # Seed example tasks
│
├── .env.example             # Environment variables template
├── .gitignore
└── README.md                # This file
```

---


---

## 🤖 Running the Agent

1. Sign in to the dashboard
2. Click **+ New Task** → fill in goal and settings
3. Go to **Worker** tab → press **▶ Start Worker**
4. Watch the agent execute in real-time in the Logs panel

---




---

## License

This project is licensed under the **Apache License 2.0**.

Apache 2.0 allows commercial use, modification, distribution, and private use of the software.  
Unlike **AGPL v3**, it does not require releasing the full source code when the software is used as a SaaS service.

See the [LICENSE](LICENSE) file for details.
