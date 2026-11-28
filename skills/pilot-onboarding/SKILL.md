---
name: pilot-onboarding
description: Set up Loom for a new user, or redo one part of the setup. Probe first and pick a working connection automatically (loom-mcp first, loom-cli second); ask only when you cannot decide. One short click-widget per step, sensible defaults, plain language.
---
# Loom onboarding

Follow **pilot-rules**. Probe first; do not ask a question memory or a check
already answers. When you must ask, use one short click-widget per step
(multi-select only when several can apply), with a sensible default marked.
Use plain language. Save each answer to profile memory right away. The user
can redo any step later ("change my model preferences").

## 1. Find Loom (probe first)
This bot runs in the cloud. It cannot open a private home or office address
by itself. It talks to Loom through a computer the user has connected to
Grok Bot (the bot runs commands there), or through a private Tailscale
HTTPS address. It must never publish Loom on the public internet, and must
never point a cloud connector at a private `http://` address.

List the user's computers (ListMachines). For each one that is online, run
short, read-only checks (a few seconds' timeout each):

- `curl -sS -m 5 http://127.0.0.1:8765/health` — worker up when the body is `ok`
- `curl -sS -m 5 http://127.0.0.1:8766/health` — local loom-mcp up when `ok`
- `loom-cli --token-file <path> doctor` if the binary is there (managed
  install token: `<state-dir>/local-worker/token`; never `cat` the file)
- If `tailscale` is installed: `tailscale serve status` (do not change it)
  and, when an HTTPS Serve URL is listed, `curl -sS -m 5 https://<that-host>:<port>/health`

Pick the computer automatically when exactly one has a healthy worker, and
say so in one line. If several do, one widget: "I found Loom on these
computers. Which should I use?" with a default. If none do, one widget:
each computer by name, plus "Not installed yet". If they pick "Not
installed yet", run **pilot-server-install** (it asks before every write;
prefer one Go-ahead click and a copy-paste command if you cannot run it),
then probe again.

## 2. Connection (auto-pick)
Using the probe, pick the first path that works. Do not ask the user to
choose among these unless two look equally good or none work. Prefer the
MCP tools whenever they are reachable.

1. **loom-mcp** (primary): loopback on the user's computer,
   `http://127.0.0.1:8766/mcp` (health at `/health`). When that computer
   is away, the same loom-mcp via its private Tailscale Serve HTTPS
   `/mcp` URL (tailnet only, never Funnel). The bot's cloud side can use
   that HTTPS URL as a connector. If loopback loom-mcp is missing, offer
   **pilot-mcp-install** in one widget (default: Yes). If they decline or
   the install fails, fall back to loom-cli below.
2. **loom-cli** (second choice, fallback): run `loom-cli` on the user's
   computer. Default URL `ws://127.0.0.1:8765/ws`. After a managed
   install, always pass `--token-file <state-dir>/local-worker/token` (or
   set `LOOM_TOKEN_FILE`). Never `--token`. Unset stray `LOOM_URL`,
   `LOOM_STATE_DIR` and `CARGO_TARGET_DIR`.

Save `connection primary` and `connection fallback` (names above), the
computer, the token-file path, and any Tailscale MCP URL (HTTPS `/mcp`
only). Tell the user in one line what you will use and what you will fall
back to.

### If the primary path fails later
Before a Loom action, and in a session-watch routine, check the primary
(`/health` on loopback loom-mcp, or on the Tailscale HTTPS URL). If it
fails and a fallback is saved, check the fallback (`loom-cli` on the
computer, after `/health` on the worker) and use it if it is healthy. Say
so once per switch, in one line, for example: "loom-mcp was unreachable,
so I used loom-cli on your computer." If both fail, stop and say so; offer
to start the worker or wait until the computer is online. Never fail over
to a public URL or to plain HTTP off the computer.

## 3. Server
If step 1 already showed the worker healthy, skip this. Otherwise check
`/health` and `loom-cli node` on the chosen computer. If it is down, one
widget: "Start Loom now?" (default Yes). **pilot-server-install** has the
steps. Never restart a running server without a yes. Save the workspace
id from `loom-cli ls`.

## 4. Providers
Run **pilot-providers-setup**. It lists providers, guides GitHub Copilot device
login or a DeepSeek / OpenCode key (secret form, never in chat), explains that
TypeSafe is not a Loom provider, and will not finish without at least one Loom
credential unless the user stops on purpose.

## 5. Models per kind of work
**pilot-providers-setup** already asked this if you just ran it; skip when the
mapping is saved. Otherwise, from `loom-cli models list` only, ask the preferred
model for: main session, delegated children (one for all, or per kind: `cheap`,
`coding`, `review`, `vision`, `long-reasoning`). Offer "Decide each time" as an
option. Save the mapping. Ship no defaults of your own. Tell the user clearly
when a proposed model trains on request data, or when you could not confirm.

## 6. Isolation
Say in two sentences: on a host install, agent commands run as the user with
access to their files, git logins and environment; the session folder is not a
sandbox. Ask: host install, or Loom's container image with only chosen folders
mounted and a narrowly scoped token. Save it.

## 7. Projects
Ask what Loom will be used for. Offer one project per repo or area. Create each
with `loom-cli run --workspace <ws> --new --name <name> --repo <url> --task
<short first task>` (or `--as-directory <dir>`), after the user confirms the
model card (pilot-sessions step 1). Save each project root id with its repo.

## 8. Merge policy (per project)
Ask per project, default first:
- **I merge** (default): sessions open PRs, the bot reports them, merges only on
  the user's explicit say-so.
- **Local only**: commits stay on a local branch, no push.
Also ask the repo's merge method if more than one is allowed (rebase / squash /
merge). Bot self-merge is not offered here: it exists only inside AFK mode, for
repos the user adds to the AFK allowlist (step 9).

## 9. Autonomy
Ask once: "How hands-on should I be?"
- **Monitor** (default): I relay questions and approvals, report finishes, and
  step in only when a session is stuck or broken.
- **Orchestrate**: Monitor plus starting watches and several sessions when you
  ask, without interrupting healthy runs.
Then ask the approval policy for new sessions: `default` (each unlisted tool
call waits for an approval card) or `auto` (session runs tools without asking).
Explain the risk of `auto` in one line: agent commands run unasked inside the
session's checkout and with the user's rights on a host install.
Then: "Want AFK mode available? You say 'afk' when you leave and I take fewer
questions to you." On yes, run **pilot-afk** "Setup". On no, AFK stays off.
Then: "Want a backlog? I keep one list of ideas across your projects, note
new ones right away, and suggest work to run overnight." On yes, save
`backlog: on` and create the file as **pilot-backlog** "Where it lives" says;
its evening and morning routines are offered in pilot-getting-started step 4.
Then explain lead mode in two plain lines before asking: "Lead mode: give me
a goal and I split it into several Loom sessions, run them in parallel on your
server, fix CI and nudge stuck ones, and ping you only when something is
blocked, ready or done. I never merge or delete anything without your pick."
Card: **On** / **Off** (default Off). On On, save `lead mode: on` and
`lead max parallel: 3`; its lead-check routine is created paused in
pilot-getting-started step 4. On Off, save `lead mode: off`.

## 10. pstack (optional)
pstack is Lauren Tan's (poteto's) set of coding principles and skills for
agents: prove changes work by running them, take the smallest diff, fix root
causes, and run an adversarial review on demand.
Ask once, with a card: **Install** / **Skip**. On Install, the bot installs it
itself: find it with SearchPlugins ("pstack") and call InstallPlugin with its
id (no link hand-off). If the install fails or none is found, say so in one
line. Save `pstack: yes|no`. When yes, pilot-sessions may add "work in
poteto-mode" to task text. Never ask again.

## Finish
**It works check.** On the chosen connection, run a read-only status (`loom-cli
--token-file <path> ls`, or the MCP `ls` / `status` tools). If it succeeds,
say in one or two lines: "Loom is ready. You can ask me to start a session,
or just say status." If it fails, say what went wrong and the next click
(start the worker, pick another computer, or wait until it is online). Then
return to pilot-getting-started, or, when redoing one step, confirm the change in
one line.
