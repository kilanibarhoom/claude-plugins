---
name: create-handoff-file
description: Creates a handoff file that lets work continue cleanly in a fresh context window when the current session is running low on context, about to be compacted, or ending for the day. Use this whenever the user says things like "context is almost full," "we're running out of context," "let's wrap up for now," "save my progress," "I need to continue this later," "make a handoff file," "/compact," or "start a new session" — and also trigger proactively, without being asked, the moment you notice the conversation has gotten very long or a long_conversation_reminder appears, since by the time the user thinks to ask it may already be too late to capture good detail. Especially important in Claude Code sessions doing multi-step engineering work (debugging, refactors, feature builds) where losing the thread of what's been tried means repeating failed work.
---
 
# Session Handoff
 
A handoff file is a note from this session to the next one. The next session
will have none of this conversation's context — only the file. Its only job
is to make that next session productive in the first two minutes instead of
the first twenty: no re-discovering the goal, no re-running experiments that
already failed, no guessing which files matter.
 
Write for a capable reader who knows nothing about this conversation. Every
sentence should answer "what would I need to be told if I woke up with
amnesia and had to pick this up right now?"
 
## When to act
 
Don't wait for a perfect prompt. Create or update the handoff file when:
 
- The user explicitly asks (any phrasing — "handoff," "save progress," "wrap up," "continue later," "/compact," "new session").
- You see a `long_conversation_reminder` or similar signal that context is constrained.
- You notice on your own that the conversation/session has grown very long and substantive work is in flight. In this case, say so and offer to write the file rather than silently letting context run out.
- The user is about to hit a natural stopping point (end of a work session, before a risky operation, before a context-clearing command).
If you're not sure whether enough has happened to be worth writing down, ask yourself: "if this session vanished right now, would the next one have to redo real work to get back to this point?" If yes, write the file.
 
## Before writing: gather, don't recall
 
The biggest failure mode is summarizing from memory when the real state is sitting in the filesystem. Actively check, rather than guess:
 
- **Repo/file state** — run `git status` and `git diff --stat` (or equivalent) to get the real list of changed files; don't reconstruct it from memory of what you edited.
- **Task tracker** — if you've been using a todo list or task tool, pull its current state directly instead of re-describing it.
- **Recent commands/output** — scroll back for the actual error messages or test output that drove key decisions, rather than paraphrasing them imprecisely.
- **File paths and line numbers** — get exact ones. "the auth file" is useless; `src/auth/session.ts:142` is not.
Only after confirming the real state should you write the file. A handoff file that's slightly out of date is worse than no handoff file, because the next session will trust it.
 
## File location and naming
 
Default: write to `HANDOFF.md` in the project root, overwriting the previous one. A handoff file's job ends once the next session reads it — there's no need to keep a history by default.
 
Exceptions (use judgment, don't ask unless genuinely unclear):
 
- If the user is clearly managing multiple parallel efforts or wants a history, use `.claude/handoffs/YYYY-MM-DD-<short-slug>.md` instead and say where you put it.
- If a `HANDOFF.md` already exists and is for a _different_ goal than the current one, don't silently clobber it — ask, or write to a distinct filename.
Always tell the user the exact path you wrote to.
 
## The structure
 
Use this template. It keeps the user's three core questions — **what's the goal**, **what did I decide/try/fail at and why**, **what's the current state of my files** — but adds the connective tissue that makes them fast to use: a one-glance summary up top, and a single unambiguous next action at the bottom. Skip a subsection entirely if it's genuinely empty (e.g. "Failed approaches" with nothing to report) — don't pad with "N/A."
 
```markdown
# Handoff: <short task name>
 
> Resume by reading this whole file before taking any action. Do not repeat
> approaches listed under "Tried and failed" below.
 
## TL;DR
 
<1-3 sentences: what this work is, and the single next thing to do. Someone
should be able to read only this paragraph and the "Next step" line below
and know how to start.>
 
## 1. Goal
 
- **Objective:** <what we're actually trying to accomplish, in concrete terms>
- **Why it matters / success looks like:** <the acceptance bar — how will the
  next session know it's done?>
- **Constraints:** <hard requirements, things that must NOT change, deadlines —
  omit if none>
 
## 2. Decisions, attempts, and learnings
 
- **Decided:** <each real decision, paired with the reason for it. "Used X
  because Y" not just "Used X.">
- **Tried and failed:** <each approach attempted that didn't work, and _why_
  it failed — this is the highest-value section because it prevents the next
  session from burning time re-discovering the same dead end>
- **Key learnings / gotchas:** <non-obvious facts discovered along the way —
  quirks of the codebase, surprising constraints, things that looked right
  but weren't>
- **Open questions:** <unresolved tradeoffs or decisions punted to later —
  omit if none>
 
## 3. Current state
 
- **Stage:** <where this sits on the path to the goal, e.g. "schema designed
  and migrated; API endpoints 2 of 4 written; no tests yet">
- **Files:**
  | File | Status |
  |---|---|
  | `path/to/file.ts` | done — implements X |
  | `path/to/other.ts` | in progress — Y still needed |
  | `path/to/thing.ts` | not started |
- **How to verify:** <the exact command to run to check current state, e.g.
  `npm test -- auth.test.ts`, and what passing/failing currently looks like>
- **Blockers:** <anything actively stuck — omit if none>
 
## Next step
 
<The single, concrete, unambiguous next action. Not "continue working on the
feature" — "Implement the DELETE /sessions/:id endpoint in
src/routes/sessions.ts following the pattern in the existing POST handler,
then run the verify command above.">
```
 
## Calibration: what makes each section actually useful
 
**Goal** — vague version: "Building a login system." Useful version: "Replacing the cookie-based session auth with JWT so the API can be stateless across the two new regional servers; done when both regions pass the auth integration suite without shared session storage."
 
**Tried and failed** — vague version: "Tried a few approaches to the caching bug." Useful version: "Tried caching the JWT verification result in-memory per request — failed because the load balancer round-robins requests across processes, so the cache never gets hit twice for the same token. Don't revisit in-memory caching without a shared store."
 
**Current state** — vague version: "Mostly done, just need to finish up." Useful version: "3 of 4 endpoints migrated to JWT; `src/routes/sessions.ts` still uses the old cookie check on line 88 and will break under load-balanced traffic until it's updated to match `src/routes/users.ts`."
 
The pattern across all three: a vague version states a topic, a useful version states a fact specific enough that someone could act on it without asking a follow-up question.
 
## Keep it short
 
The whole point of this file is that it's cheap to re-read in a fresh context. Target well under what you'd spend explaining this conversation turn-by-turn — a few hundred lines is a reasonable ceiling for even a large multi-day effort. Don't paste in large code blocks the next session can just open the file and read; reference `path:line` instead. Don't narrate the conversation ("the user then asked me to…") — only the decisions and state that survive the conversation are worth keeping.
 
## After writing
 
Tell the user where the file is, briefly. If you're about to lose context (compaction, end of session), say so directly: "I've saved progress to HANDOFF.md — when you start the next session, point Claude at this file first." Don't end the conversation assuming the user will find it themselves.
