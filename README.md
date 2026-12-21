# Mohammed KM

I build tools for the work I do every day, from researching ideas and shipping software to keeping up with people and health. These are the open-source editions and live demos. You can also browse my [projects and labs](https://www.mohammed-km.in/projects).

## How I use these tools

- **[Memory](https://memory.mohammed-km.in/)** is my main workspace. Its five modes are Memory, Research, Build, Network and Operations. They share tasks, approvals, project context and a voice assistant.
- **[Health](https://health.mohammed-km.in/)** is a separate app for exercise, nutrition and daily check-ins.
- **Discord** is the team-channel surface. It runs project-specific channels where specialist agents collaborate and hand off work, with shared Input Engine chats, links back to Memory, and quiet updates from the apps.

[Telegram Agent](https://github.com/mohd-km/telegram-agent) remains available as a standalone single-owner bot for quick local lookups and inline approvals, optionally linking to Input Engine, Memory Hub, and Agent Engine. [Digital Brain Architecture](https://brain.mohammed-km.in/) shows how the connected tools fit together.

## How the tools connect

Every open-source tool below runs standalone on a single machine, and wires cleanly into sibling tools when you want a connected Digital Brain stack:

- **One shared composer ([Input Engine](https://input.mohammed-km.in/))**: Option A routing (`Auto` default + opt-in `Fast`/`Think` & `Cloud`/`PC` + `Stop`), isolated `scopeKey` threads, custom modals, and one-tap handoff to [Live Voice Assistant](https://talk.mohammed-km.in/) across Memory Hub, Research Desk, Build Pipeline, People Network, Health Companion, Personal Finance Tracker, [Discord Agent Desk](https://discord.mohammed-km.in/) (project-specific specialist rooms), and [Telegram Agent](https://telegram.mohammed-km.in/) (standalone single-owner bot).
- **One live event bus & warm pool ([Memory Hub](https://hub.mohammed-km.in/) + [Agent Engine](https://engine.mohammed-km.in/))**: Real-Time SSE Event Ring, zero-token fast-reads, 3-state dynamic account policy (`Active`/`Reserve`/`Off` with soonest-reset tracking), and standing warm workers across PC and cloud nodes.
- **Two distinct voice surfaces**: Browser voice runs on [Live Voice Assistant](https://talk.mohammed-km.in/) (Gemini Live primary + ElevenLabs fallback, liquid-silver WebGL2 orb), while PSTN telephony runs separately on [Call Agent](https://call.mohammed-km.in/) (3 lanes, 3 stock personas, shared contact memory with People Network).
- **Shared task & idea loop**: Point `LOCAL_HUB_DIR` across Memory Hub, Research Desk, and Build Pipeline to share quick-task routing and the Idea Recommendation Engine, with [Agent Intent Router](https://router.mohammed-km.in/) and [MCP Connector Hub](https://mcp.mohammed-km.in/) supplying deterministic routing and on-demand tools.

## Projects

Each open-source edition can run on its own.

| Project | What it does | Try it | Code |
| --- | --- | --- | --- |
| Digital Brain Architecture | A walkthrough of the 3-surface stack, shared Markdown memory, Real-Time Event Ring, 3-state failover, and tools behind my personal workspace. | [Walkthrough](https://brain.mohammed-km.in/) | |
| Agent Engine | Reuses warm workers and routes around provider limits with 3-state policy. Intent Router supplies scoped work packets, and Memory Hub can use fast local reads. | [Demo](https://engine.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-engine) |
| Agent Intent Router | Sends tasks to six functions and packs only the relevant context for Agent Engine and Memory Hub. | [Demo](https://router.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-intent-router) |
| Agent Browser Bridge | Chooses between PC and cloud browsers, queues offline PC reads, and resumes gated steps with an operator. MCP Connector Hub exposes the read tools. | [Demo](https://browser.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-browser-bridge) |
| Live Voice Assistant | Streams Gemini Live audio in the browser with an ElevenLabs fallback and liquid-silver orb. Input Engine hands off active context, and MCP Connector Hub supplies tools. | [Demo](https://talk.mohammed-km.in/) | [Repository](https://github.com/mohd-km/live-voice-assistant) |
| Call Agent | Routes owner, public and approved outbound PSTN calls with per-lane failover and 3 stock personas. Shares call briefs with People Network and Memory Hub. | [Demo](https://call.mohammed-km.in/) | [Repository](https://github.com/mohd-km/voice-agent-bridge) |
| Memory Hub | Brings tasks, approvals, SSE live events, 3-state provider policy, and scoped conversations together. Shares context with Input Engine, Research Desk and Build Pipeline. | [Demo](https://hub.mohammed-km.in/) | [Repository](https://github.com/mohd-km/memory-hub) |
| Input Engine | Keeps each conversation tied to its app or project across Memory Hub, Discord, and Telegram, with Option A routing (Auto, Fast, Think, PC), Stop hook, live updates and a handoff to Live Voice Assistant. | [Demo](https://input.mohammed-km.in/) | [Repository](https://github.com/mohd-km/input-engine) |
| Research Desk | Keeps cited reports, 9-tag topic canon, 3-column desktop grid, and isolated follow-up threads together. Shares Ideas and quick-task routing with Memory Hub and Build Pipeline. | [Demo](https://desk.mohammed-km.in/) | [Repository](https://github.com/mohd-km/research-desk) |
| Build Pipeline | Turns an idea into an approved spec with Option A composer, scoped chats, custom modals, JSON blackboard/policy, and readback verification. Shares Ideas and task context with Research Desk and Memory Hub. | [Demo](https://builder.mohammed-km.in/) | [Repository](https://github.com/mohd-km/build-pipeline) |
| People Network | Keeps contacts, outreach and warm introductions in Personal or campaign projects. Input Engine keeps chat scoped to each project. | [Demo](https://people.mohammed-km.in/) | [Repository](https://github.com/mohd-km/people-network) |
| Telegram Agent | A standalone single-owner bot for quick local reads and inline approvals, with optional links to Input Engine, Memory Hub, and Agent Engine. | [Demo](https://telegram.mohammed-km.in/) | [Repository](https://github.com/mohd-km/telegram-agent) |
| Discord Agent Desk | Creates project-specific channels where specialist agents collaborate and hand off work, with silent Memory Hub mirrors. Links with Input Engine and receives verified updates from Inbound Email Agent. | [Demo](https://discord.mohammed-km.in/) | [Repository](https://github.com/mohd-km/discord-agent) |
| Agentic Commerce & Booking Engine | Runs geography-adaptive parallel MCP and zero-image browser search, enforces SQLite spend caps and checkout link handoffs, and recovers interrupted bookings without duplicates. Connects with Agent Browser Bridge, MCP Connector Hub, Memory Hub, Agent Engine, and Personal Finance Tracker. | [Demo](https://commerce.mohammed-km.in/) | [Repository](https://github.com/mohd-km/commerce-booking-engine) |
| MCP Connector Hub | Discovers connectors offline, starts them on demand and unloads idle sessions. Exposes tools for Agent Browser Bridge, Intent Router and Live Voice Assistant. | [Demo](https://mcp.mohammed-km.in/) | [Repository](https://github.com/mohd-km/mcp-connector-hub) |
| Inbound Email Agent | Authenticates owner mail and deduplicates messages before routing work. Can share results with Discord Agent and Memory Hub. | [Demo](https://mail.mohammed-km.in/) | [Repository](https://github.com/mohd-km/inbound-email-agent) |
| Health Companion | Pairs workout and nutrition tracking with wearable activity, a daily health banner and Input Engine check-ins. | [Demo](https://fitness.mohammed-km.in/) | [Repository](https://github.com/mohd-km/health-companion) |
| Education Companion | A phone-first bilingual tutor with a compact study view, expiring priorities and preference memory. Connects with Input Engine and Live Voice Assistant. | [Demo](https://study.mohammed-km.in/) | [Repository](https://github.com/mohd-km/education-companion) |
| Personal Finance Tracker | Tracks spending with user-configurable categories, regex email alerts, receipt cross-checking, optional browser-agent order-history enrichment, and 6-month charts. Connects Agent Browser Bridge, Inbound Email Agent, and Memory Hub with Input Engine. | [Demo](https://finance.mohammed-km.in/) | [Repository](https://github.com/mohd-km/finance-tracker) |
