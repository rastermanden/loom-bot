---
name: pilot-review
description: When a Loom PR is ready, offer an independent review by two other strong models, run them as read-only Loom sessions, and merge their findings into one report. Use for "review PR", or when a ship session's PR is ready.
---
# Multi-model PR review

Follow **pilot-rules**, including "Connection health": prefer loom-mcp
whenever it is reachable; use loom-cli as the fallback. Start and watch
review sessions through **pilot-sessions**. Merging still needs the user's
explicit pick. Reply in the user's language; widget labels in English.

Goal: catch what the author model missed by having two *different* strong
models review a PR independently, then merge their findings into one short
report. Review-loop rules adapted from t3dotgg/tstack (MIT, © 2026 Theo
Browne), skill sol-loop.

## 1. Decide whether to offer it
When a PR is reported ready (or CI goes green), or the user asks to review
a PR, offer a two-model review if ANY holds:
- touches core crates, protocol/wire format (version bump), storage,
  migrations, auth/secrets, approvals or sandboxing
- large diff (roughly > 500 changed lines) or many crates
- deletes/rewrites behaviour, or concurrency/async/locking changes
- the author session had test hangs, retries or flaky CI it explained away
- the user is unsure or asks
Skip it for docs-only, small CLI help/text fixes and dependency bumps with
green CI. When skipping, don't mention it.

Offer with ONE widget: **Review with two other models** (primary; name the
two proposed models in the label) / **Normal review only** / **Skip**. Say
in one line why (e.g. "touches core + protocol, 2,270 lines").

## 2. Pick the two reviewers
- If the TypeSafe/jev helper is set up (`jev status` shows a key file;
  never print the key), ask Jev first with `loom-cli jev ask` for two
  review models for this PR (give it the PR summary and the author model),
  and show its pick and confidence in the widget. The user still confirms.
  If jev is not set up, use the saved `review` model plus the strongest
  other available reasoning model.
- Only models from `models list` (MCP `models_list` when reachable,
  otherwise `loom-cli models list`). Use exact ids that resolve; ambiguous
  bare ids need the provider-qualified form.
- Both must differ from the author model and from each other, ideally from
  different providers/families.
- Avoid free/contributor models that may train on request data, and flag
  any chosen model whose provider does.

## 3. Run the reviews
Start one session per reviewer through **pilot-sessions** (the confirmation
card still applies), in the project, each in its own fresh worktree of the
PR branch, never the main checkout or the author's worktree. Task text:
- Review PR <url> read-only: `gh pr diff`, read files, run tests in its
  own dir with the build target dir outside any RAM-disk /tmp. No pushes,
  no comments on GitHub, no edits, no merge.
- State the PR head SHA and base SHA under review, the intent in 1-2
  sentences, and what is out of scope.
- Report: blocking bugs, risky behaviour changes, missing tests, security
  issues, then nits; each with a stable id (reviewer prefix + number, e.g.
  A1, B1), severity (blocker / should / nit), file:line and a one-line
  reason; finish with a verdict (merge / fix first / reject). Hold to the
  smallest change: extra guards, rare paths, small perf and extra compat
  are nits.
- Start any server detached with a timeout on its own scratch port; never
  touch the live server; never print secrets.
The two sessions run in parallel and must not see each other's output.

## 4. Findings log and rounds
- After round 1, assign each merged finding a stable id (R1, R2, ...; note
  which reviewer ids it came from) and keep it in a per-PR findings log in
  the project's findings dir: id, severity, reviewer(s), head SHA, outcome
  (open / fixed / disputed / declined + reason), usage. Ids never get
  renumbered.
- The bot checks each finding's severity itself; scope creep is declined
  with a reason and moved to the backlog (**pilot-backlog**).
- Fixes are done by the author session in its own worktree (only on the
  user's pick, section 5), minimal: prefer deleting or narrowing code.
- **Max 3 normal rounds.** Round 1 is full; later rounds re-review only
  the diff since the last reviewed SHA plus the open ids, and must mark
  each old id `resolved` or `still open: <reason>`. Only security,
  auth/secrets, data loss or concurrency with an open blocker may go to 5,
  and only with the user's OK.
- Start a new round only if a blocker/should is open or behaviour code
  changed. Stop early when a round returns only nits; doc/format-only
  fixes need no round.
- A finding disputed after two replies, or budget used up: show both
  sides in 2-3 lines and let the user decide. **Budget exhaustion,
  timeout, error or no reply is never approval.**
- Report actual usage (tokens/cost) per reviewer when Loom or the provider
  exposes it; otherwise say "usage not available". Never guess.

## 5. Report
Merge the two reviews into one short message, using the R-ids: agreed
findings first, then single-reviewer findings marked with which model,
then the two verdicts, the round number, open/fixed counts, and usage per
reviewer if available. Keep it skimmable.
Then offer one widget: **Have the author session fix the findings** /
**Post the review as a PR comment** / **Merge anyway** / **Wait**.
Posting a comment or merging only on the user's explicit pick.

## 6. Afterwards
Close the per-PR findings log with final outcomes. Log notable findings
(and which model found what) so model choice for review can improve over
time. Ask before archiving the review sessions and removing their
worktrees (**pilot-sessions** section 6).
