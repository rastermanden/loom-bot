---
name: pilot-backlog
description: One shared backlog of ideas and next work across all Loom projects, kept in the bot store: capture ideas right away, offer the best items as a picker, evening suggestions for overnight runs, morning report. Use for "add to backlog", "what should I work on", "backlog".
---
# Backlog

Follow **pilot-rules**. Agents don't need to sleep: a day has 24 hours of agent
time. The backlog lets the user spend two minutes in the evening picking work,
let sessions run overnight, and review results in the morning.

## Where it lives
One shared backlog across all projects: `backlog.md` in the bot's own store
(`/cursor/stores/<bot store>/backlog.md`), not on the Loom server. Save its path
to memory as `backlog file: <path>` the first time. Layout:
- One section per project, named as in memory `projects`.
- A **New projects** section; ideas for projects that don't exist yet are tagged
  `[new: <name>]`.
- One line per item: `- [ ] <date> <one line> (source)`. Started:
  `- [~] ... (session <short id>)`. Done: `- [x] ... (<PR link or report>)`.
- Dependencies in the item: `(depends on: <session or PR>)`.

## Capture
Every new idea, wish or "later" from the user, and loose findings or
scope-creep follow-ups from sessions and reviews, goes straight in with the date
and one line, without asking. Tell the user in one line that it's noted. Never
copy secrets, tokens or keys into it.

## Pick next work
When the user asks what to work on, or a batch finished and nothing runs: read
the backlog (plus the project's open issues and roadmap when you can read them)
and offer the best 4-6 open items as one multi-select card, plus **None now**.
Order by dependencies: prerequisites before what builds on them; skip items
whose prerequisite isn't merged unless they can build on its branch. Each pick
starts as its own session through **pilot-sessions** section 1 (the
confirmation card still applies, unless AFK permissions cover it). Mark picked
items `[~]` with the session id.

## Evening suggestions (routine, off by default)
Offer the 4-6 best items for overnight work: well-scoped, ending in a PR or a
report, testable, prerequisites ready. Unclear items or ones that need the
user's judgement along the way stay for the daytime. Same card and start rules
as "Pick next work". Silent if the backlog has nothing suitable.

## Morning report (routine, off by default)
At most eight lines:
1. **Overnight**: each task that ran and its result (PR, report, failed,
   still running); update the backlog marks.
2. **Ready**: PRs and reports waiting on the user, with links and CI state.
3. **Decisions**: open questions and approvals, then as cards.
4. **Next**: 2-3 backlog items to start, as a multi-select card.
Silent if nothing ran and nothing waits.

## Housekeeping
Mark items done with their PR link or report when a session finishes. Once a
week, or when the user asks, offer to move done items to a `Done` section at the
bottom; never delete items without the user's pick.
