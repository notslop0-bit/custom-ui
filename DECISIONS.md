# Decisions
Format: `- YYYY-MM-DD: [Decision] — [Why] ([commit/file ref]).`
Mark reversals `[SUPERSEDED by YYYY-MM-DD]` and move superseded lines to `archive/decisions-superseded.md`.

- 2026-11-29: Local Git-backed Markdown folder as cross-AI source of truth — avoids vendor lock-in and chat-history drift (AGENTS.md).
- 2026-11-29: Public GitHub repository named `custom-ui` under `notslop0-bit` — enables one-click public MCP distribution (AGENTS.md).
- 2026-11-29: TypeScript `npx`-runnable MCP server supporting local + cloud project scanning, brand extraction, live wired proxy/execution, standalone web UI + MCP App embeds, and one-click MCP install configs — maximizes zero-setup adoption across MCP clients (AGENTS.md).
