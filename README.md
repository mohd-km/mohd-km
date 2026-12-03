# Mohammed KM

I build AI systems, developer tools, software products, and interactive engineering models. This profile hosts my public open-source releases, which are standalone editions adapted from the more complex private systems I run daily.
Live portfolio (25+ interactive projects): [mohammed-km.in/projects](https://www.mohammed-km.in/projects) · Architecture flagship: [brain.mohammed-km.in](https://brain.mohammed-km.in)

---

## Why I Open-Sourced These Editions

If you already work with **multiple AI coding agents across multiple devices** (a laptop, a cloud server, and your phone), you run into the same problem fast: every chat starts from zero, tasks get scattered across terminals, and one rate limit or full machine stalls your work.

Over time I built a unified **[Digital Brain Architecture](https://brain.mohammed-km.in)** and personal tools that I use every day. The private versions I run are tightly wired to my personal accounts, private servers, and custom automations. Because the core patterns made such a difference in my own workflow, I adapted them into **standalone open-source editions** with private hooks removed so anyone can inspect, self-host, and run just the piece they need on their own PC.

---

## How the Digital Brain Architecture Works

Think of the Digital Brain as the **DNA of your information**:

- **Unified context:** One portable Markdown folder holds your rules, memory, project dashboards, and playbooks instead of locking context inside one chat provider.
- **Synced across multiple computing platforms:** The same brain clones across your local PC and optional cloud servers, so any coding agent (`Claude Code`, `Codex`, `Gemini`, `Antigravity`) has full context on any machine.
- **Multi-model, multi-surface inputs:** Start a task from your phone (Telegram, a voice call, or a mobile PWA), let your PC or cloud node execute it with automatic provider failover, and approve sensitive actions from any screen.
- **Compounding execution trail:** Every surface writes outcomes back to the same brain and audit trail, so the system gets sharper and more reliable over time instead of repeating past mistakes.

```mermaid
flowchart TB
  subgraph Surfaces["Multi-Surface Front Doors (Phone, Browser, Terminal)"]
    S1["Memory Hub (PWA)"]
    S2["Research Desk (PWA)"]
    S3["Build Pipeline (PWA)"]
    S4["People Network (PWA)"]
    S5["Telegram Control Desk"]
    S6["AI Voice Desk"]
  end

  subgraph Brain["Digital Brain (Unified Context & Execution Trail)"]
    B["Portable Markdown Memory, Rules, Playbooks & Audit Trail"]
  end

  subgraph Compute["Dual / Multi-Node Execution (Agent Engine)"]
    C1["Local PC (Claude / Codex / Gemini / AGY)"]
    C2["Optional Cloud Node A / B (npm run worker)"]
  end

  Surfaces <--> Brain
  Brain <--> Compute
```

---

## Standalone Open-Source Editions

Every repository below is an **independent open-source edition** adapted from my private daily setup, trimmed of private integrations so you can install one tool in two minutes without building a full hub first.

| Tool | What it does | Interactive Prototype | Repository |
|---|---|---|---|
| **Multi-Node Agent Engine** | Complexity routing (`fast`/`think`), provider failover, depth-1 parallel spawning, and PC + cloud worker dispatch | [engine.mohammed-km.in](https://engine.mohammed-km.in) | [agent-engine](https://github.com/mohd-km/agent-engine) |
| **Personal Agent Memory Hub** | One-page daily hub PWA with 5-type inline approvals, task queue, and `hub-track` terminal agent sync | [hub.mohammed-km.in](https://hub.mohammed-km.in) | [memory-hub](https://github.com/mohd-km/memory-hub) |
| **Deep Research Report Desk** | Report-first workspace with inline SVG charts, ask/modify threads, and Markdown or A4 PDF export | [desk.mohammed-km.in](https://desk.mohammed-km.in) | [research-desk](https://github.com/mohd-km/research-desk) |
| **Software Build Pipeline** | Staged Idea to Spec, Approval, Build, and Verification cockpit for coding agents | [builds.mohammed-km.in](https://builds.mohammed-km.in) | [build-pipeline](https://github.com/mohd-km/build-pipeline) |
| **Personal Network and People Graph** | Calm personal CRM with CSV import, warm-path graph, meeting prep, and opportunities | [people.mohammed-km.in](https://people.mohammed-km.in) | [people-network](https://github.com/mohd-km/people-network) |
| **Telegram Agent Control Desk** | Single-owner Telegram bot with inline Approve/Decline buttons, allowlist auth, and daily briefings | [telegram.mohammed-km.in](https://telegram.mohammed-km.in) | [telegram-agent](https://github.com/mohd-km/telegram-agent) |
| **AI Voice Desk Bridge** | Real-time phone bridge with strict Owner vs. Guest lanes, signed webhooks, and mid-call tool calling | [voice.mohammed-km.in](https://voice.mohammed-km.in) | [voice-agent-bridge](https://github.com/mohd-km/voice-agent-bridge) |
| **Health Companion** | Mobile-first exercise and nutrition PWA with guided strength splits, live meal timing, and a glucose + insulin simulator | [fitness.mohammed-km.in](https://fitness.mohammed-km.in) | [health-companion](https://github.com/mohd-km/health-companion) |

---

## How the Pieces Link Together

Each repository runs standalone on your PC, and in my full private system the AI tools reinforce each other around the [Digital Brain Architecture](https://brain.mohammed-km.in):

- **[Multi-Node Agent Engine](https://github.com/mohd-km/agent-engine) ([engine.mohammed-km.in](https://engine.mohammed-km.in)) -> every app and front door:** Acts as the shared execution backbone behind Memory Hub, Research Desk, Build Pipeline, People Network, Telegram, and Voice, giving every surface the same `fast`/`think` routing, provider failover, and PC + cloud worker pool.
- **[AI Voice Desk Bridge](https://github.com/mohd-km/voice-agent-bridge) ([voice.mohammed-km.in](https://voice.mohammed-km.in)) <-> [Telegram Agent](https://github.com/mohd-km/telegram-agent) ([telegram.mohammed-km.in](https://telegram.mohammed-km.in)) <-> [Memory Hub](https://github.com/mohd-km/memory-hub) ([hub.mohammed-km.in](https://hub.mohammed-km.in)):** A live phone call can pick up a Telegram thread, hand off a heavy job to the background queue, and send the approval card or final answer back to Telegram and Memory Hub.
- **[Deep Research Report Desk](https://github.com/mohd-km/research-desk) ([desk.mohammed-km.in](https://desk.mohammed-km.in)) -> Digital Brain -> [Software Build Pipeline](https://github.com/mohd-km/build-pipeline) ([builds.mohammed-km.in](https://builds.mohammed-km.in)):** Research reports ingest structured findings into the Digital Brain, and validated ideas move directly into written specs and verified builds.
- **[Personal Network and People Graph](https://github.com/mohd-km/people-network) ([people.mohammed-km.in](https://people.mohammed-km.in)) <-> Digital Brain & Memory Hub:** Keeps meeting notes, circles, warm introduction paths, and opportunities aligned with the same shared context and daily task list.
- **[Health Companion](https://github.com/mohd-km/health-companion) ([fitness.mohammed-km.in](https://fitness.mohammed-km.in)):** Standalone offline-first fitness and nutrition companion with zero external backend dependencies; edit the JSON/JS data files to customize splits, exercise media, and meal templates.

## Structured Setup Guide (Start in 3 Minutes)

### 1. Try any interactive prototype in your browser
Click any **Interactive Prototype** link above to test the UI, approvals, routing simulator, Telegram/Voice flow, or Health Companion in your browser with zero setup and zero tokens.

### 2. Run any single tool on your own PC (no cloud required)
```bash
git clone https://github.com/mohd-km/<repo-name>.git
cd <repo-name>
npm install
npm run demo        # instant preview with sample data, zero keys
npm run setup       # detects installed coding CLIs (claude, codex, gemini, agy) and writes .env (for AI tools)
npm start           # runs locally on your PC
```
Every repo works locally out of the box with your existing coding CLIs or standard API keys (OpenAI, Anthropic, Gemini, or local Ollama), and Health Companion runs with zero keys at all. Your `.env` and `data/` stay strictly local and gitignored.

### 3. Optional: add one or more cloud compute nodes
If you have a cloud VPS (connected over Tailscale or HTTPS) and want 24/7 execution or RAM-aware overflow:
1. Clone `agent-engine` (or any of the four web apps) onto the cloud server, set `WORKER_TOKEN` in `.env`, and start `npm run worker`.
2. Copy `nodes.example.json` to `nodes.json` on your PC and add your cloud worker URL and token.
3. The scheduler checks live free RAM (`GET /health`) and active slots before routing work between your PC and cloud nodes automatically.

### 4. Optional: pair with a Digital Brain folder
Open [brain.mohammed-km.in](https://brain.mohammed-km.in) to walk through the five-folder Markdown structure, failover chain, and starter kit, then point your local agents and `hub-track` at the same workspace folder so every surface compounds into one shared execution trail.
