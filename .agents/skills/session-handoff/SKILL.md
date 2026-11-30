---
name: session-handoff
description: Produce a patch-only STATUS.md close-out or an ephemeral HANDOFF.md for mid-task switches across Claude Code, Codex CLI, and chat apps.
---

# Session Handoff & Close-Out

## Mode 1: Normal Session Close-Out (Patch-Only)
1. Never rewrite `STATUS.md` from scratch. Output exact `ADD / UPDATE / REMOVE` lines against the current `STATUS.md`.
2. Preserve every `[PIN]` line unless the user explicitly confirmed closing it.
3. Split updates strictly into **Verified / Now** (observed files, tests, or explicit user confirmations) vs. **Open / Unverified** (hypotheses or proposals).
4. Never mark local file edits done unless directly observed.
5. Output dated one-liners for `DECISIONS.md` only for choices explicitly confirmed in this session (or "None").

## Mode 2: Mid-Task Switch / Rate-Limit Handoff (`HANDOFF.md`)
When switching CLIs mid-task or hitting a usage limit:
1. Create a WIP Git commit if working in a CLI.
2. Write `.gitignored` `HANDOFF.md` with four sections:
   - **Verbatim User Corrections:** Exact constraints or corrections given during this session.
   - **Tried & Ruled Out:** Dead ends so the incoming agent does not repeat them.
   - **Checked vs. Not Checked:** What was verified vs. still uninspected.
   - **Next Concrete Step:** One fenced command or exact file edit to resume immediately.
