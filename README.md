# Bogdan Shishkin — AI Engineer

**Building production multi-agent systems that replace 3–5 person analyst teams.**

4 years shipping LLM workloads end-to-end: prompt architecture → orchestration → deployment → observability.
Rare combo: HSE Financial Engineering Master's + hands-on agentic infrastructure.

---

## What I Build

- **Multi-agent pipelines** on Claude Agent SDK — 21-agent commercial real estate analyst in production (NDA client, 12-month recurring engagement)
- - **LLM cost & reliability engineering** — rebuilt Along/Smrzr pipeline: reliability 93%→99%, API cost −63%, NPS +17
  - - **Voice AI** — OpenAI Realtime API + WebRTC, hardened with anti-injection guards, CSP, fail2ban, Let's Encrypt
    - - **Self-hosted inference** — Qwen 3 30B via Ollama with custom QueueService for single-threaded LLMs
      - - **Automation workflows** — n8n, Make, Zapier in production; content pipeline filtering ~2000 sources → 25–50 curated articles/day
       
        - ---

        ## Featured Projects

        | Project | What it is |
        |---|---|
        | [voice-ai-assistant](https://github.com/bn-skn/voice-ai-assistant) | Next.js 15 + React 19 voice agent on OpenAI Realtime API & WebRTC. Multi-stage Docker, production-hardened. MIT |
        | [claude-subteams](https://github.com/bn-skn/claude-subteams) | Claude Code plugin — 53 skills, 14 subagents incl. cross-model review (GPT + Claude). Distributed via private marketplace |
        | [local-chat](https://github.com/bn-skn/local-chat) | Self-hosted chat over Qwen 3 30B + Ollama. Custom QueueService, React/Vite frontend, Docker Compose |

        ---

        ## Core Stack

        ```
        Agentic AI   Claude Agent SDK · OpenAI APIs · MCP servers · multi-agent orchestration · RAG · eval pipelines
        Backend      TypeScript · Node.js 22 · Python · Express · Docker · systemd · CI/CD
        Data         PostgreSQL · SQLite (WAL + FTS5) · Drizzle ORM · Supabase
        Frontend     React 19 · Next.js 15 · Astro 5/6
        Models       Anthropic Claude · OpenAI GPT + Realtime API · Gemini · Qwen · OpenRouter
        Automation   n8n · Make · Zapier
        ```

        ---

        ## Experience

        **[Articortex](https://articortex.ru)** — Founder & AI Engineer *(Jun 2024 – present)*
        Own AI engineering practice. 14+ paid projects across fintech, real estate, e-commerce, education.

        **Along (SaaS Smrzr)** — Lead AI Engineer *(Jan 2024 – Jun 2024)*
        Rebuilt LLM pipeline: reliability 93%→99%, cost −63%, NPS +17pts.

        **Independent AI Integrator** *(Dec 2022 – Mar 2024)*
        SMB AI integrations: Zapier/Make automations, Telegram bots, voice assistant prototypes.

        ---

        ## Education

        🎓 HSE University — Master's, Financial Engineering (2023–2025)
        🎓 HSE University — Bachelor's, Business Informatics (2019–2023)

        ---

        ## Contact

        📧 bogdanshishkinn@gmail.com
        💼 [LinkedIn](https://linkedin.com/in/bogdan-shishkin-70218a304)
        🌐 [articortex.ru](https://articortex.ru)
        ✈️ Remote · Open to Dubai relocation 2026
