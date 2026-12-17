<div align="center">
  <img src="./get-things-done.gif" width="708" alt="Claude Code, Codex, Grok, Antigravity, Gemini and Ollama in pixel art. Different tools. One goal. Get things done." />
</div>

# Hi, I'm Agustín 👋

I'm an **Applied AI Engineer** based in **Buenos Aires, Argentina**. I build AI agents, LLM infrastructure, and API integrations in Python.

I like digging into the technical details of a problem before jumping to a solution. I'm especially interested in forward deployed engineering, where I can follow a project from the first API integration through to production.

---

## 🔭 Independent projects

### 🔀 [NVIDIA NIM proxy for Claude Code](https://github.com/agus-osilio/nvidia-nim-proxy-for-claude-code)

I built an open-source **LLM API proxy** that lets you use NVIDIA NIM models without modifying Claude Code. It translates between the Anthropic and OpenAI API formats using FastAPI and httpx.

I tested streaming and tool calls end to end in Claude Code. The proxy also handles image inputs, retries rate-limited requests, and tracks token usage and costs.

### 🧾 Electronic invoicing for a Tiendanube store

An online store runs my **n8n** workflow every week in production. It connects Tiendanube and Google Sheets to ARCA, Argentina's tax authority, and has issued **more than 300 invoices**.

What happens if the store runs it twice? The workflow skips orders that already have an invoice. For new paid orders, it checks the buyer's identity and tax status before issuing the invoice and emailing it as a PDF.

### 🗄️ A Slack agent for PostgreSQL

I built a Slack agent that answers plain-language questions about operational data. I connected Claude Code to PostgreSQL through DBHub using the **Model Context Protocol (MCP)**.

The agent routes requests to Ollama or NVIDIA NIM. An n8n workflow running in Docker sends the answer back to Slack as a message or a file.

### 🤖 Multi-agent workflows with Paperclip AI

I deployed Paperclip on Linux to coordinate Claude Code and Codex agents across research, technical planning, and design reviews. For research tasks, I set up agents to check claims against source documents and flag uncertainties for human review.

---

## 🚀 What I'm working on right now

These days, I'm splitting my time between **AI tooling** and **workflow automation**.

- 🤖 Designing **multi-agent workflows** around how agents share tasks and when to bring a human in.
- 🔀 Experimenting with **model routing** and adjusting reasoning effort to fit the task and usage limits.
- 🔌 Working on **LLM API integrations**, especially how different providers handle streaming and tool calls.
- ⚙️ Automating **day-to-day operations** with n8n, from checking incoming data to alerting people when something goes wrong.

---

## 🧰 Stack & Tools

```yaml
AI & Agents:
  - Claude Code · Codex · Cowork · Paperclip AI
  - Ollama · NVIDIA NIM · MCP · DBHub
  - Model routing · Tool calling · Prompt engineering
  - Multi-agent orchestration · Agent Client Protocol (ACP)

Languages & Development:
  - Python · SQL · JavaScript · HTML/CSS · Bash · PowerShell
  - Git · VS Code · Cursor · Node.js

APIs & Automation:
  - FastAPI · httpx · Anthropic API · OpenAI API
  - REST APIs · WebSockets · Webhooks · SSE · RSS
  - n8n · Gotenberg · Slack · Google Sheets

Infrastructure:
  - Linux · Docker · Docker Compose · AWS EC2 · Google VMs
  - Cloudflare Workers · Cloudflare Tunnel · SSH · Tailscale

Data & Operations:
  - PostgreSQL · Metabase · Power BI · Retool
  - ServiceNow · Intercom · Jira
  - ITIL · SLA management · QA & testing

Creative Tools:
  - ComfyUI · Flux · Wan 2.2 · Qwen · LoRA training
  - MediaPipe · Win32 API
```

---

## 🧭 Background

| Role | Company | Period |
|---|---|---|
| AI Engineer | Independent projects | Nov 2025 – Present |
| Back Office Lead, Chargebacks & KYC | DolarApp | Apr – Nov 2025 |
| Advanced App Engineering Associate | Accenture | Oct 2023 – May 2024 |
| Network Operations Technician | Accenture | Dec 2021 – Oct 2023 |

My background is in fintech and IT operations. At **DolarApp**, I used SQL and Metabase to investigate payment disputes and handled about 240 chargebacks a month with an 80%+ win rate.

At **Accenture**, I operated IBM i (AS/400) systems for two global clients, coordinated incident handoffs across teams, and built Power BI reports.

🎓 I have a bachelor's degree in **Multimedia and Interaction Design** from UADE.

---

## 💬 A bit more

- 🖐️ I've been using Python and MediaPipe to control Windows with hand gestures in real time.
- 🎨 I also build image and video generation workflows in ComfyUI and experiment with LoRA training.
- 🔧 If there's an AI tool for something, I'm going to try it.
- ⚡ I believe the most interesting time to build with AI is **right now**.
- 🌐 Native Spanish · Advanced English
- 📍 Buenos Aires, Argentina · Remote (US/LATAM)

---

<div align="center">

*"I'm not just interested in using AI. I'm interested in understanding how it works and building with it."*

</div>
