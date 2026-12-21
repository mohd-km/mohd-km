# Mohammed KM

I build tools for the work I do every day, from researching ideas and shipping software to keeping up with people and health. These are the open-source editions and live demos. You can also browse my [projects and labs](https://www.mohammed-km.in/projects).

## How I use these tools

- **[Memory](https://memory.mohammed-km.in/)** is my main workspace. Its five modes are Memory, Research, Build, Network and Operations. They share tasks, approvals, project context and a voice assistant.
- **[Health](https://health.mohammed-km.in/)** is a separate app for exercise, nutrition and daily check-ins.
- **Discord** is the team-channel surface. It gives each function a room, with project conversations, links back to Memory and quiet updates from the apps.

[Telegram Agent](https://github.com/mohd-km/telegram-agent) remains available as a standalone open-source bot for single-owner use. [Digital Brain Architecture](https://brain.mohammed-km.in/) shows how the connected tools fit together.

## Projects

Each open-source edition can run on its own.

| Project | What it does | Try it | Code |
| --- | --- | --- | --- |
| Digital Brain Architecture | A walkthrough of the shared memory, task routing and tools behind my personal workspace. | [Walkthrough](https://brain.mohammed-km.in/) | |
| Agent Engine | Reuses warm workers and routes around provider limits. Intent Router supplies scoped work packets, and Memory Hub can use fast local reads. | [Demo](https://engine.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-engine) |
| Agent Intent Router | Sends tasks to six functions and packs only the relevant context for Agent Engine and Memory Hub. | [Demo](https://router.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-intent-router) |
| Agent Browser Bridge | Chooses between PC and cloud browsers, queues offline PC reads, and resumes gated steps with an operator. MCP Connector Hub exposes the read tools. | [Demo](https://browser.mohammed-km.in/) | [Repository](https://github.com/mohd-km/agent-browser-bridge) |
| Call Agent | Routes owner, public and approved outbound calls with a per-lane provider fallback. Shares call briefs with People Network and Memory Hub. | [Demo](https://call.mohammed-km.in/) | [Repository](https://github.com/mohd-km/voice-agent-bridge) |
| Live Voice Assistant | Streams Gemini Live audio in the browser with an ElevenLabs fallback. Input Engine hands off the current context, and MCP Connector Hub supplies tools. | [Demo](https://talk.mohammed-km.in/) | [Repository](https://github.com/mohd-km/live-voice-assistant) |
| Memory Hub | Brings tasks, approvals, job progress and scoped conversations together. Shares context with Input Engine, Research Desk and Build Pipeline. | [Demo](https://hub.mohammed-km.in/) | [Repository](https://github.com/mohd-km/memory-hub) |
| Input Engine | Keeps each conversation tied to its app or project, with Auto, Fast, Think and PC routing, live updates and a handoff to Live Voice Assistant. | [Demo](https://input.mohammed-km.in/) | [Repository](https://github.com/mohd-km/input-engine) |
| Research Desk | Keeps cited reports and follow-up questions together. Shares Ideas and quick-task routing with Memory Hub and Build Pipeline. | [Demo](https://desk.mohammed-km.in/) | [Repository](https://github.com/mohd-km/research-desk) |
| Build Pipeline | Turns an idea into an approved spec and verifies the result before delivery. Shares Ideas and task context with Research Desk and Memory Hub. | [Demo](https://builder.mohammed-km.in/) | [Repository](https://github.com/mohd-km/build-pipeline) |
| People Network | Keeps contacts, outreach and warm introductions in Personal or campaign projects. Input Engine keeps chat scoped to each project. | [Demo](https://people.mohammed-km.in/) | [Repository](https://github.com/mohd-km/people-network) |
| Telegram Agent | A standalone single-owner bot for quick local reads and inline approvals, with optional links to Memory Hub and Agent Engine. | [Demo](https://telegram.mohammed-km.in/) | [Repository](https://github.com/mohd-km/telegram-agent) |
| Discord Agent Desk | Creates opt-in project rooms with specialist handoffs and silent Memory Hub mirrors. Can receive verified updates from Inbound Email Agent. | [Demo](https://discord.mohammed-km.in/) | [Repository](https://github.com/mohd-km/discord-agent) |
| MCP Connector Hub | Discovers connectors offline, starts them on demand and unloads idle sessions. Exposes tools for Agent Browser Bridge, Intent Router and Live Voice Assistant. | [Demo](https://mcp.mohammed-km.in/) | [Repository](https://github.com/mohd-km/mcp-connector-hub) |
| Inbound Email Agent | Authenticates owner mail and deduplicates messages before routing work. Can share results with Discord Agent and Memory Hub. | [Demo](https://mail.mohammed-km.in/) | [Repository](https://github.com/mohd-km/inbound-email-agent) |
| Health Companion | Pairs workout and nutrition tracking with wearable activity, a daily health banner and Input Engine check-ins. | [Demo](https://fitness.mohammed-km.in/) | [Repository](https://github.com/mohd-km/health-companion) |
| Education Companion | A phone-first bilingual tutor with a compact study view, expiring priorities and preference memory. Connects with Input Engine and Live Voice Assistant. | [Demo](https://study.mohammed-km.in/) | [Repository](https://github.com/mohd-km/education-companion) |
| Personal Finance Tracker | Sorts expenses into nine categories and enriches receipts locally. Connects email intake and Memory Hub with Input Engine. | [Demo](https://finance.mohammed-km.in/) | [Repository](https://github.com/mohd-km/finance-tracker) |
