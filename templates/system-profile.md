# EverOS

## Snapshot

- **Website / docs:** https://evermind.ai/everos · https://docs.evermind.ai
- **Company / maintainer:** EverMind
- **Status:** Shipped (public releases on GitHub)
- **Open source:** Yes. EverOS is Apache-2.0; the MCP server (`everos-mcp`, in `plugins/mcp`) is MIT.
- **Deployment:** EverOS Cloud, or self-hosted EverOS
- **Primary users:** Developers building agents, and people who use coding agents (Claude Code, Codex, Cursor and others)
- **Best second-brain role:** Agent memory layer
- **Last reviewed:** 2026-12-22

## One-line Summary

Open-source memory layer for AI agents that stores memory as editable Markdown with local SQLite and LanceDB indexes, and connects to agents through MCP, API, CLI, and plugins.

## Second-Brain Fit

EverOS is adopted by developers through MCP, API, CLI, or agent plugins, so it fits the agent memory layer rather than an end-to-end second-brain app. It keeps facts and preferences about a user across sessions, builds a user profile, and records how tasks were solved so agents can reuse that experience. It does not provide a note-taking or knowledge-base UI.

## Capabilities

| Area | Evaluation |
|---|---|
| Deployment / ownership | Cloud (EverOS Cloud) or self-hosted. Memory is stored as readable Markdown with local SQLite and LanceDB indexes. The MCP server uses EverOS Cloud by default; `EVEROS_BASE_URL` points it at a self-hosted deployment. |
| Context capture | Conversations, files, and agent trajectories. Through MCP: `add_memory` and `record_trajectory`. Native hook plugins for Claude Code and Codex capture automatically. |
| Knowledge organization | User track: episodes and a distilled user profile. Agent track: cases and skills. |
| Memory evolution | An offline pipeline distills profile updates and trajectories into reusable cases and skills. Trajectories need more than three tool-call rounds to produce a case. Results land seconds to minutes after a write. |
| Retrieval / use | Relevance search over stored memories (optionally with the profile) and recall of distilled cases and skills. Repository docs describe hybrid retrieval; ranking details: Unknown. Recalled memories are marked as stored data, not instructions. Memories saved in the last minute may not be searchable yet. |
| Agent activation / write-back | MCP (stdio and streamable HTTP), HTTP API, `everos` CLI, and plugins (Claude Code, Codex, OpenClaw, Hermes, DeepSeek Harness, Dify). |
| Personal / team scope | Scopes by user ID, app ID, and project ID. Memory is one per API key by default; `EVEROS_USER_ID` separates people under one key. Agent experience can be pooled across a team by sharing one assistant sender ID. No access control inside a single API key. |
| Feedback / correction | Markdown memory files can be read and edited. `list_memories` shows ids; memories can be deleted by id or by session. After deleting memories, the profile is not updated right away. |
| Privacy / control | A credential guard refuses to store detected secrets. Memory is plain Markdown. With the default MCP setup, data goes to EverOS Cloud unless self-hosted. Export tooling: Unknown. |
| Setup / operations | MCP: an API key plus `uv` (`uvx everos-mcp`). Self-hosted: run an EverOS server; full requirements and effort: see the official quickstart (not evaluated here). |

## Strengths

- Memory is stored as inspectable, editable Markdown rather than only in an opaque index.
- Open source under Apache-2.0 (MCP server MIT), with both cloud and self-hosted options.
- Works across several coding agents through MCP and native plugins.
- Records how past tasks were solved and recalls it later (cases and skills).

## Limitations

- Not a note-taking or knowledge-base app; no end-user UI for browsing knowledge.
- With the MCP server defaults, memory goes to EverOS Cloud unless self-hosted.
- New memories can take about a minute to be searchable; profile and skill distillation is asynchronous.
- Short trajectories (three or fewer tool-call rounds) produce no case.
- Memory is shared per API key unless a user ID is set; no per-user access control inside one key.
- Benchmarks are intentionally not included in this profile.

## Best For

Developers who want portable, inspectable memory shared across coding agents, with the option to self-host.

## Not Ideal For

People looking for a ready-made second-brain app with a notes UI, or teams that need fine-grained access control within a single account.

## Tradeoffs

Plain-Markdown memory is easy to inspect and edit, but it is an agent memory layer: you adopt it through MCP, API, or plugins and bring your own interface. Cloud use is the quickest start; self-hosting gives more control at the cost of running a server.

## Official Setup / Evaluation Links

- EverOS repository: https://github.com/EverMind-AI/EverOS
- MCP server: https://github.com/EverMind-AI/EverOS/tree/main/plugins/mcp
- Documentation: https://docs.evermind.ai

## Sources

- https://github.com/EverMind-AI/EverOS (README)
- https://github.com/EverMind-AI/EverOS/tree/main/plugins/mcp (README, verified 2026-12-22)
- https://docs.evermind.ai






