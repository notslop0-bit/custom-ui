# Project: custom-ui
Authority: Treat project files as ground truth over prior chat memory—except when the user contradicts STATUS.md or STATUS.md `last_updated` is >7 days old (flag the conflict and ask).

## Goal & Architecture
- Goal: Give any local or cloud project an instant, usable, fully wired user interface and user experience unique to the project's scope and brand image—one-click usable as an MCP server for anybody.
- Stack / Commands: TypeScript MCP server (`npx`-runnable) scanning local projects and cloud/remote APIs, extracting brand identity & API/CLI surface, wiring a live proxy/execution layer, and serving a bespoke live web UI + MCP App embeds. (Build/lint/test commands TBD once implementation begins.)

## Standing Rules (include brief "why" so obsolete rules can be pruned)
- Never put credentials, API keys, or sensitive PII in project Markdown files — [Why: files are pasted into cloud chat apps.]
- Move zero-exception safety or scope bans into CLI `permissions.deny`, hooks, or linters — [Why: prose rules are soft guidance.]
- Keep generated UIs tailored to each project's real scope and brand identity rather than generic boilerplate — [Why: core premise of custom-ui.]

## Trigger-Explicit Context Routing
- Main session start: read `STATUS.md` (and `HANDOFF.md` if present).
- Before changing architecture, schemas, or external APIs: read `DECISIONS.md`.
- Before editing a major subsystem: check `docs/` for its canonical spec.
- Any file in `docs/snapshots/` older than 14 days is STALE — flag and ask before relying on it.
- Do not inspect `assets/` (images/media) or `outputs/` (HTML exports/deliverables) unless the task explicitly involves them.
- Never read `archive/` unless explicitly asked.

## Subagent Contract
- Subagents do NOT read `STATUS.md`, `DECISIONS.md`, or `docs/` unless their prompt explicitly names a file.
- Main agent must pass task-relevant `[PIN]` blockers + explicit file scope; subagents return Findings + Citations/File Paths + Remaining Uncertainty.
