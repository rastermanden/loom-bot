---
name: pilot-cli-reference
description: loom-cli verbs and flags used by Loom Pilot as the fallback when loom-mcp is not reachable, with exit codes. Read before composing a loom-cli command. Checked against a specific loom-cli version; verify with `loom-cli --help` when in doubt.
---
# loom-cli reference

loom-cli is the second-choice path: prefer the matching MCP tools when
loom-mcp is reachable (loopback or the saved Tailscale HTTPS `/mcp` URL).
Use this file when composing a loom-cli command, always with
`--token-file` (never `--token`).

Checked against: loom-cli built from Loom workspace version 0.1.0, protocol
11.21 (`loom-cli doctor`), help text of late November 2026. loom-cli has no
`--version` flag; use `doctor` for the protocol. If a flag below is rejected
(exit 2), read `loom-cli <verb> --help` and trust it over this file.

## Global flags
`--connect <url>` (fallback `LOOM_URL`, then `ws://127.0.0.1:8765/ws`),
`--token-file <path>` (fallback `LOOM_TOKEN_FILE`, then
`<state dir>/<host>_<port>/token`). After a Loom-managed install the token is
`<state-dir>/local-worker/token`; pass `--token-file` with that path. Then
`--ca-file <pem>`,
`--allow-insecure-remote`, `--json` (one JSON envelope on stdout). There is no
`--token` and no `--key` flag, by design.

## Read
- `doctor`, `node`, `whoami` (`whoami` shows the token's role: `operator` has write rights; `doctor`'s `capabilities` line is node features, not rights)
- `ls [--workspace <id>] [--archived]`
- `get <session> [--metadata]`
- `status --session <id> [--format text|verb] [--tree]`
- `peek --session <id> [--lines <n>]`
- `events --session <id> [--after <seq>] [--follow] [--timeout <s>] [--format text|jsonl]`
- `wait --session <id> [--until blocked|terminal] [--timeout <s>]` (always bounded; exit 4 on timeout)
- `liveness --session <id>`
- `result --session <id> [--task <id>]` (branch, head, diffstat, changed paths, evidence)
- `project get|tree|tasks|children|messages|worktrees <session>`
- `project models get <root>`
- `providers list`, `models list [--provider <id>]`

Session ids may be a unique prefix (e.g. the first eight characters). An
ambiguous prefix is exit 2 and lists the matches.

## Start a run
```
run --workspace <id> (--task <text> | --task-file <path>) [--name <name>] [--new]
    [--project <root session id>] [--model <id>]
    [--repo <source> [--revision <rev>] [--path <path>]] | [--as-directory <path>]
    [--approval-policy default|auto]
    [--child-model <id>] [--child-model-for <kind>=<id>]...
    [--request-id <uuid>]
```
- Without `--new` it reuses the workspace session with that name. With `--new`
  it always creates one; names are labels, so use unique ones.
- `--project` creates the session as a sub-project of that root and inherits
  its inputs unless `--repo`/`--as-directory` is given.
- Without `--model` the first credentialed provider's default model starts.
- `--approval-policy` is pinned on a new session; on a reused session it changes
  only when given. A live run can't change policy.
- `--repo` and `--as-directory` are mutually exclusive.
- Prints `session <id> <name>`, `run <id> <state>` and, with `--project`,
  `parent <id>`. It returns as soon as the run is accepted.
- Project child models later: `project models set <root> [--child-model <id> |
  --no-child-model] [--child-model-for <kind>=<id>]... [--unset-kind <kind>]... [--clear]`.

## Steer
- `send --run <id> --text <text>`
- `answer --run <id> --text <text>`
- `approve --run <id> --tool-call <id>`
- `deny --run <id> --tool-call <id> [--reason <text>]`
- `stop --run <id> [--session <id> --archive] [--retry-on-conflict]`
- `project send <session> (--text <t> | --text-file <p>)`
- `project child pause|resume|interrupt|cancel <task-id> --session <id>`

## Lifecycle (always the user's pick)
- `session archive <id> [--yes]` (`--yes` needed for a project root with descendants)
- `project archive <root>`
- `project worktree cleanup <session> --task <id> (--keep | --remove | --discard) [--yes]`
- `session delete` / `delete` / `project delete`: irreversible. The bot does not use them in v0.1.

## Providers (onboarding only)
- `providers add --id <id> --kind openai-compatible --endpoint <url> [--model <id>]... [--default-model <id>]`
  (for a gateway the worker did not seed, such as OpenCode Go or OpenCode Zen;
  at least one `--model` is required; built-in ids are refused)
- `providers set-key --provider <id> (--from-env <NAME> | --key-file <path>)`
  (openai, deepseek, or an openai-compatible provider; never `--key`; never
  `github-copilot`)
- `providers discover --provider <id>`, `providers remove --id <id>`
- `providers login --provider github-copilot [--no-wait] [--timeout <seconds>]`
  Start the worker's GitHub Copilot device flow; print only the public
  verification URL and user code. `--no-wait` returns immediately (exit 0)
  with `login_id` so you can show the code and poll separately. `--timeout`
  does not apply with `--no-wait`. Needs `wss://` or loopback `ws://`
  (`--allow-insecure-remote` does not override; exit 2). Needs
  `configure_providers` (exit 3).
- `providers login-status --login-id <id>`
  One poll: text is the status word `pending`, `configured`, or `failed`.
  `--json` is `{login_id, status, message?}` (`message` only when failed;
  never a token). Exit 0 configured, 4 pending, 1 failed.

## Idempotency
`--request-id <uuid>` on `run`, `send`, `answer`, `approve`, `deny`, `stop`,
archive, delete and worktree verbs makes a retry answer from the server's cache
instead of acting twice (`replayed: true` in `--json`). Reuse the id only for
the same mutation.

## Exit codes
0 ok (including a successful `providers login --no-wait` start, or login
status `configured`), 1 internal or Copilot login `failed`, 2 usage, 3 blocked
(including a missing `configure_providers` capability), 4 timeout (`wait`,
`events --follow`, `providers login` still pending, or `providers
login-status` observing `pending`), 5 not found or gone, 6 protocol or auth
mismatch, 7 transport unreachable. Plain-words meanings: pilot-rules
"Status words".
