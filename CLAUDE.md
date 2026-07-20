# CLAUDE.md — yue-discord-bot

## What this repo is

**Yue** is a Spanish-speaking Discord bot that maintains a single,
shared conversation across all users in a server, with shared
long-term memory. Built on discord.js, using the OpenAI SDK pointed
at the DeepSeek API for text generation. Domain: **agents** (per
`sdd-context-personal`'s domain rotation). Current state: working,
in active iteration (recent history shows ongoing tuning of
response-triggering and memory behavior).

## Shared context (load before reasoning about any task)

Read from the shared context repo (`sdd-context-personal`, cloned at
`../sdd-context-personal`):

- `context/tech-stack.md`
- `context/architecture-principles.md`
- `context/engineering-practices.md`
- `context/ai-usage-policy.md`

@../sdd-context-personal/context/tech-stack.md
@../sdd-context-personal/context/architecture-principles.md
@../sdd-context-personal/context/engineering-practices.md
@../sdd-context-personal/context/ai-usage-policy.md

## Repo-specific context

- **Stack:** Node.js, ES modules (`"type": "module"` in
  `package.json`). `discord.js` for the Discord gateway/API, `openai`
  SDK configured against the DeepSeek endpoint (not OpenAI itself —
  same DeepSeek-first default as `tech-stack.md`), `dotenv` for
  config.
- **Interfaces:** Discord gateway events in, DeepSeek chat-completions
  API out. No REST/MQTT/ROS2 surface — this is a single-process bot,
  not a multi-service project.
- **Local dev:**
  ```bash
  npm install
  node app.js
  ```
  Requires a `.env` with `APP_ID`, `PUBLIC_KEY`, `DISCORD_TOKEN`,
  `DEEPSEEK_API_KEY` — never read or print these values in a session,
  never commit `.env` (already gitignored).
- **Tests:** none currently (`npm test` is a stub that exits 1). Any
  test setup added here is new work, not a regression to fix.
- **State/persistence:** `long_term_memory.json` (shared knowledge
  the bot accumulates), `chat_history.json` (recent conversation),
  `log.txt` (runtime log, gitignored). Treat these as runtime data,
  not source — don't hand-edit them as part of a code change unless
  the change is specifically about migrating their shape.
- **Non-obvious behavior:** conversation is **global and shared**
  across all users in a server, not per-user or per-channel — that's
  a deliberate character of the bot, not a bug to "fix" toward
  per-user isolation. 8-second cooldown between responses to prevent
  spam.

## Closed decisions (do not re-decide)

- **DeepSeek via the OpenAI-compatible SDK**, not a different
  provider or a bespoke HTTP client — matches the personal AI-stack
  default and keeps the client code provider-agnostic if that ever
  changes.
- **Single shared conversation + shared long-term memory**, not
  per-user/per-channel state — this is what makes Yue feel like one
  character with one memory, not a multi-tenant assistant.

## Change workflow

Non-trivial changes go through OpenSpec:

1. `/opsx:propose <change>` — proposal, design, tasks under
   `openspec/changes/<change>/`.
2. Implement against the spec (`/opsx:apply`); keep artifacts updated.
3. `/opsx:sync` if the change touches living specs.
4. Self-review (no collaborator on this repo currently), then merge
   per the GitFlow in `engineering-practices.md`: `feat-*`/`fix-*` →
   `dev` → `stage` → `prod`.
5. After merge: `/opsx:archive`.
6. Update this README if the change affects setup/usage, and run the
   **learnings check** — state learnings or "Learnings: none" in the
   commit/PR.

### Learnings check — procedure

The shared context repo is cloned at `../sdd-context-personal`. When
finishing a change:

1. Review the session for evidence: repeated failures, wrong or
   missing context, things discovered by hand.
2. Per `../sdd-context-personal/context/learnings/README.md`: wrong
   context → fix that file directly; new lesson → draft
   `context/learnings/YYYY-MM-DD-slug.md` from
   `../sdd-context-personal/templates/learning.md`; nothing →
   "Learnings: none".
3. Commit it to the context repo (push if warranted).

Project-level conventions for OpenSpec live in `openspec/config.yaml`
(`context:` block) — see `../sdd-context-personal/openspec/ADOPTION-GUIDE.md`
for how that file replaced the older `project.md` pattern.
