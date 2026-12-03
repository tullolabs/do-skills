---
name: do-mars
description: DigitalOcean M.A.R.S, doctl harness-runtime (public preview). Use for Claude Code, Codex, or OpenCode in a sandbox: agents.yaml manifests, HITL approvals, checkpoints and forks, persistent workspaces, webhook and cron triggers.
user-invocable: true
argument-hint: "[create|prompt|exec|triggers]"
---

# Managed Agents Runtime Services (M.A.R.S)

> Destructive ops need operator approval. Reads are always safe.
> Auth: before the first `doctl` call, confirm the account with `doctl account get --context "${DIGITALOCEAN_CONTEXT:?}" --format Email,Team`. Unset means ask the operator which context this project uses, then pass `--context <name>` on every call. Bare `doctl` falls back to the starred context, which may belong to another project. See `/do-ops`.

M.A.R.S runs a coding agent in a DigitalOcean sandbox and is in **public preview**. A session is one agent in one
sandbox; every session command takes a session ID or an exact unique name. Older betas called the group
`open-harness-runtime`; aliases are `hr`, `agent`, `agents`, and `ohr`. Old verbs still work: `start`/`run` for
`create`, `attach` for `launch`, `destroy`/`rm` for `remove`.

### Before the first session

Sessions are paid from the team's credit plus its prepayment balance. When those run out, running sessions pause
and `create`, `launch`, `resume`, `fork`, `exec`, and `prompt` fail until funds are added.

```bash
doctl harness-runtime balance                   # needs a token with billing:read
doctl harness-runtime balance -o json           # credit is status.available_credit
doctl harness-runtime regions list              # default region marked *; pass another with the global --region
doctl harness-runtime sizes list                # slug, vCPUs, memory, smallest first
doctl harness-runtime validate                  # client-side check of ./agents.yaml, no API call
doctl harness-runtime validate agents.yaml
```

### Creating and opening sessions

`create` provisions, waits up to `--wait-timeout` (default 300 s), optionally sends `--prompt`, and exits.
`launch` does the same and then opens a terminal chat, so it needs a TTY and has no `-o json`. Give exactly one
source: a manifest (positional, `-f`/`--spec`, `-` for stdin, or `./agents.yaml` when nothing is named),
`--harness`, or `--from-config`. Harnesses are `opencode`, `claude-code`, `codex`, `codex-agentapi`, `openhands`,
`hermes`, and `minimax-code`.

```bash
# Resolved manifest with secrets redacted, then exit. No API call, nothing billed.
doctl harness-runtime create --harness claude-code --gh-repo owner/repo --dry-run

doctl harness-runtime create --harness claude-code --gh-repo owner/repo --name my-session --secret ANTHROPIC_API_KEY=@./anthropic.key --prompt "Review the README"   # (⚠️ requires approval — billable sandbox)
doctl harness-runtime create agents.yaml --name my-session   # (⚠️ requires approval — billable sandbox)
doctl harness-runtime create --from-config reviewer --name review-2   # (⚠️ requires approval — billable sandbox)

# DigitalOcean Inference instead of your own vendor key (⚠️ requires approval — model usage billed to the team)
doctl harness-runtime create --harness claude-code --model anthropic-claude-4.5-sonnet --name my-session

# Unattended: headless, answers every approval, Ctrl-C detaches and leaves it running
doctl harness-runtime create --spec agents.yaml --name my-session --on-hitl approve --resume-on-topoff --interactive=false --prompt "Fix the failing test"   # (⚠️ requires approval — billable, auto-approves every tool call)

doctl harness-runtime launch my-session         # (⚠️ requires approval) attach; a paused session is resumed and billed
doctl harness-runtime launch --harness opencode --gh-repo owner/repo --name my-session   # (⚠️ requires approval — billable sandbox)
```

`--permission` sets the tool default for a `--harness` session: `ask` (default), `allow`, or `deny`. `--template`
picks the sandbox template. Every create from a manifest or `--harness` also saves an Agent Config named after
the session.

### Working in a session

```bash
doctl harness-runtime list
doctl harness-runtime list --paused-by zero-balance        # also idle or manual
doctl harness-runtime list --status SESSION_STATUS_READY --page-size 10
doctl harness-runtime list --parent-session-id my-session  # its forks
doctl harness-runtime show my-session -o json
doctl harness-runtime logs my-session -o json              # NDJSON, includes full prompts and tool args
doctl harness-runtime logs my-session --pretty

# Answer on stdout; progress, tool calls, and the cost summary on stderr. Exit 0 done, 1 failed, 130 Ctrl-C, 124 timeout.
doctl harness-runtime prompt my-session --timeout 600 "Summarize the README"   # (⚠️ requires approval — billable)
doctl harness-runtime prompt my-session --on-hitl approve --quiet "Fix the failing test"   # (⚠️ requires approval — billable, auto-approves)
doctl harness-runtime prompt my-session --include-reasoning -o json "What changed?"   # (⚠️ requires approval — billable)

# Resolve one pending approval; a form elicitation also needs --content with a JSON object
doctl harness-runtime approve my-session <request-id> approve   # (⚠️ requires approval) or reject, defer
doctl harness-runtime cancel my-session                     # (⚠️ requires approval) stop the running turn, session stays up
doctl harness-runtime cancel my-session --run-id <run-id>   # (⚠️ requires approval) only that turn

# Straight into the sandbox, bypassing the agent; put guest args after --
doctl harness-runtime exec my-session --workdir /workspace/src -- go test ./...   # (⚠️ requires approval — billable)
doctl harness-runtime exec my-session --timeout 30 -- sh -c 'cd src && make'      # (⚠️ requires approval — billable)
```

### Files

Paths are relative to `/workspace`.

```bash
doctl harness-runtime files ls my-session                  # workspace root, hidden entries included
doctl harness-runtime files ls my-session src --recursive
doctl harness-runtime files cat my-session src/main.go     # capped at 1 MiB
doctl harness-runtime download my-session --workspace-path src/main.go --save-to ./main.go
doctl harness-runtime download my-session --workspace-path src --save-to ./src.tar --archive   # directory as tar
doctl harness-runtime upload my-session --local-file ./main.go --workspace-path src/main.go   # (⚠️ requires approval)
doctl harness-runtime upload my-session --local-file ./src.tar --workspace-path src --archive   # (⚠️ requires approval) uncompressed tar only
```

Upload and download both cap at 50 GiB.

### Pause, checkpoints, fork, rollback

A checkpoint can only be taken between agent turns. Fork and rollback are unavailable on a session holding a
persistent workspace, and checkpoint, fork, and rollback do not cover `codex-agentapi` sessions.

```bash
doctl harness-runtime pause my-session          # (⚠️ requires approval) workspace kept
doctl harness-runtime resume my-session         # (⚠️ requires approval — billable again)

doctl harness-runtime checkpoint list my-session           # newest first
doctl harness-runtime checkpoint get my-session <checkpoint-id>
doctl harness-runtime checkpoint create my-session --label before-refactor   # (⚠️ requires approval)
doctl harness-runtime checkpoint delete my-session <checkpoint-id>   # (⚠️ requires approval)

doctl harness-runtime fork my-session --count 2 --from-checkpoint <checkpoint-id>   # (⚠️ requires approval — 1 to 4 billable child sessions)
doctl harness-runtime fork my-session           # (⚠️ requires approval — checkpoints now, then one child)
doctl harness-runtime rollback my-session <checkpoint-id>   # (⚠️ requires approval — rewinds in place, same session ID)

doctl harness-runtime remove my-session         # (⚠️ requires approval — tears down the sandbox; a persistent workspace is saved)
```

### Changing a live session

`--spec` sends a partial manifest of `tools`, `env`, `secrets`, `egress`, `permissions`, and `skills`. Sections
you leave out are untouched, but inside a section you send, anything you leave out is removed. `--spec` and
`--resume-on-topoff` cannot be combined in one call. The session must be `SESSION_STATUS_READY`,
`SESSION_STATUS_DETACHED`, or `SESSION_STATUS_PAUSED`, with no turn running and no approval pending.

```bash
doctl harness-runtime update my-session --spec tools.yaml   # (⚠️ requires approval) waits up to --wait-timeout, default 300
doctl harness-runtime update my-session --spec permissions.yaml --no-wait   # (⚠️ requires approval)
doctl harness-runtime update my-session --resume-on-topoff         # (⚠️ requires approval — spending consent)
doctl harness-runtime update my-session --resume-on-topoff=false   # (⚠️ requires approval)
```

An env, plain secret, custom MCP server, or OAuth connection change restarts the agent and can take about two
minutes. Tools, URL-bound secrets, egress, permissions, and skills usually apply in seconds without a restart.

### Agent configs

A config is an immutable saved manifest, with any `--secret` values held server-side and never returned.

```bash
doctl harness-runtime config list
doctl harness-runtime config get reviewer       # manifest, secrets redacted
doctl harness-runtime config list-sessions reviewer --status SESSION_STATUS_READY
doctl harness-runtime config create --spec agents.yaml --name reviewer --secret ANTHROPIC_API_KEY=@./anthropic.key   # (⚠️ requires approval)
doctl harness-runtime config start-session reviewer --name review-3   # (⚠️ requires approval — billable sandbox)
doctl harness-runtime config delete reviewer    # (⚠️ requires approval — blocked while its sessions are active)
```

Save a working `--harness` invocation as a config without writing a file:

```bash
doctl harness-runtime create --harness claude-code --gh-repo owner/repo --dry-run | doctl harness-runtime config create --spec - --name reviewer --secret ANTHROPIC_API_KEY=@./anthropic.key   # (⚠️ requires approval)
```

### Persistent workspaces

A workspace is a saved `/workspace` folder that outlives sessions. It attaches only at create time, only to a
session made with `--from-config`, and to one session at a time.

```bash
doctl harness-runtime workspace list --state AVAILABLE   # also ATTACHING, ATTACHED, RELEASING, FAILED, DELETING
doctl harness-runtime workspace get <workspace-id>       # size, usage, holder, last save
doctl harness-runtime workspace create --size-limit-gib 10 --name notes --idempotency-key nightly-notes-1   # (⚠️ requires approval) 1 to 100 GiB, fixed forever
doctl harness-runtime create --from-config reviewer --name review-2 --workspace <workspace-id>   # (⚠️ requires approval — billable sandbox)
doctl harness-runtime workspace delete --force <workspace-id>   # (⚠️ requires approval — permanent, every saved file)
```

### GitHub access for agents

Two flows. `auth` connects one provider for the whole team. `connections` binds an actor ID, which a manifest's
secret slot references, to a provider; the OAuth grant stays server-side and agents never see the token.
`--provider` defaults to `github`.

```bash
doctl harness-runtime auth github --no-browser   # (⚠️ requires approval — team-wide push access to private repos)

doctl harness-runtime connections list --status active   # or pending, expired; revoked never listed
doctl harness-runtime connections list --actor alice --per-page 100   # default 20, max 100
doctl harness-runtime connections get <connection-id>
doctl harness-runtime connections create --actor alice --scopes repo,read:org   # (⚠️ requires approval) omit --scopes for the full set
doctl harness-runtime connections create --actor alice --no-wait   # (⚠️ requires approval) print the URL and exit
doctl harness-runtime connections reconnect <connection-id>   # (⚠️ requires approval) keeps id, actor, scopes
doctl harness-runtime connections revoke --actor alice   # (⚠️ requires approval — fails if alice has more than one)
doctl harness-runtime connections revoke <connection-id>   # (⚠️ requires approval)
```

### Custom sandbox templates

A team template rebases your OCI image onto a platform base. `create` and `update` both start a build.

```bash
doctl harness-runtime template list
doctl harness-runtime template get my-image     # ID or team-unique name
doctl harness-runtime template list-builds my-image   # newest first
doctl harness-runtime template get-build my-image <build-id>
doctl harness-runtime template create --name my-image --base-template claude-code-base --source-oci-ref registry.digitalocean.com/<registry>/agent:v1   # (⚠️ requires approval)
doctl harness-runtime template update my-image --source-oci-ref registry.digitalocean.com/<registry>/agent:v2   # (⚠️ requires approval — new build)
doctl harness-runtime template delete my-image   # (⚠️ requires approval)
```

### Webhook and cron triggers

A trigger fires a prompt on a webhook or a schedule. `--session-mode fresh` creates a session per run from
`--spec` or `--from-config`; `--session-mode reuse` prompts one paused session given by `--bound-session-id`.
`--output-mode` is `none` (default), `email`, or `slack`.

```bash
doctl harness-runtime triggers list --kind cron --status active
doctl harness-runtime triggers list-providers     # github, gitlab, custom and their signature schemes
doctl harness-runtime triggers list-reusable-sessions   # paused sessions a reuse trigger can bind
doctl harness-runtime triggers get <trigger-id>
doctl harness-runtime triggers get-by-session <session-id>
doctl harness-runtime triggers list-executions <trigger-id> --status failed   # pending, running, succeeded, failed
doctl harness-runtime triggers get-execution <trigger-id> <execution-id>   # payload and output

# Webhook, fresh session per delivery (⚠️ requires approval — each delivery is a billable session)
doctl harness-runtime triggers create --kind webhook --provider github --name gh-review --session-mode fresh --from-config reviewer --secret ANTHROPIC_API_KEY=@./anthropic.key --prompt 'Review this PR: {{payload}}'

# Cron, reusing one paused session (⚠️ requires approval — billable on every tick)
doctl harness-runtime triggers create --kind cron --name nightly --cron-expr "0 3 * * *" --timezone Europe/London --session-mode reuse --bound-session-id <session-id> --prompt 'Run the nightly checks'

doctl harness-runtime triggers update <trigger-id> --prompt 'New prompt'   # (⚠️ requires approval) kind and provider are fixed
doctl harness-runtime triggers run <trigger-id>        # (⚠️ requires approval — fires once now, billable)
doctl harness-runtime triggers pause <trigger-id>      # (⚠️ requires approval) events and ticks ignored
doctl harness-runtime triggers resume <trigger-id>     # (⚠️ requires approval)
doctl harness-runtime triggers rotate-secret <trigger-id>   # (⚠️ requires approval) new secret shown once, old one valid 5 min
doctl harness-runtime triggers rotate-secret <trigger-id> --grace-period 0   # (⚠️ requires approval — old secret dies now)
doctl harness-runtime triggers cancel-execution <trigger-id> <execution-id>   # (⚠️ requires approval — fresh mode destroys the session)
doctl harness-runtime triggers delete <trigger-id> --force   # (⚠️ requires approval) a bound reuse session is left alone
```

### Local bridges

All three run in the foreground until Ctrl-C.

```bash
# Native Codex or opencode UI against the hosted session; one of launch or start-proxy per session per machine
doctl harness-runtime start-proxy --type codex --session my-session --port 1144   # (⚠️ requires approval) then: codex --remote ws://127.0.0.1:1144
doctl harness-runtime start-proxy --type opencode --session my-session --replay   # (⚠️ requires approval) prints a one-time password

# kubectl-style tunnel; remote ports 1024 to 65535, 0:<port> picks a free local port
doctl harness-runtime port-forward my-session 8000:8000   # (⚠️ requires approval — resumes a paused session)

# openhands Agent Canvas at http://127.0.0.1:<port>/canvas, token added by doctl
doctl harness-runtime canvas my-session --open   # (⚠️ requires approval — resumes a paused session)
```

## Gotchas

**Credentials you reference go into the sandbox.** `${VAR}` in a manifest is expanded from your local environment, and doctl prompts for any that are missing, so whatever a manifest names is uploaded to the session. Pass keys as `--secret NAME=@path` or `NAME=-`, never `NAME=VALUE`, which lands in shell history; `NAME=-` cannot be combined with `--spec -`. For tighter scoping use a URL-bound secret in `secrets` (`{value, url}`): the egress proxy attaches it only to requests matching that `https://` URL and the agent never receives the value. A URL-bound secret can never go back to a plain one.

**Omitting `egress` means unrestricted outbound traffic.** Write `egress: none` to deny everything; a null or fully commented-out `egress` key is rejected rather than treated as none. `allow_ips` takes exact IPv4/IPv6 addresses, not CIDRs, and VPC attachment (`vpc_uuid`, `subnet_uuid`) is fixed at create. A session created with unrestricted egress and no URL-bound secrets can never gain an allowlist later; create a new one. `--permission allow` on top of that gives the agent every tool and the open internet with your keys.

**`--model` moves billing to your DigitalOcean team and ignores your exported key.** With `--harness claude-code` or `--harness codex`, `--model` selects DigitalOcean Inference and drops the vendor key slot; an `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` in your shell is ignored, so a session that used to bill your vendor account now bills the team. Pass `--secret ANTHROPIC_API_KEY=@path` to stay on your own account. Any manifest that sets `HARNESS_INFERENCE_MODEL` without `HARNESS_INFERENCE_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY` gets a platform-minted Inference key, also billed to the team.

**Stopping `prompt` locally does not stop the agent.** `--timeout` (default 0, wait forever), a second Ctrl-C, or SIGTERM only stop doctl waiting; the run keeps going and keeps spending, and `doctl harness-runtime logs` still shows its output. Use `doctl harness-runtime cancel` to end the turn. Cancel undoes nothing already done, a half-written file stays half-written, and it never pauses the session.

**The default `--permission ask` stalls every headless run.** The run waits at the first tool call needing approval. `prompt` stops on an approval request unless `--on-hitl` is set, and `launch` cannot auto-approve at all, so unattended work means `create --on-hitl approve`, `prompt --on-hitl approve`, or `--permission allow`. From another shell, `doctl harness-runtime approve` resolves one request, and an MCP form elicitation also needs `--content` with a JSON object; a bare `approve` is only right for yes/no or an OAuth link.

**A positional on `launch` becomes a manifest if a file by that name exists.** `doctl harness-runtime launch my-session` creates a new billable session when `./my-session` is a readable file, and attaches only when it is not. `create` and `launch` with no argument both use `./agents.yaml` when it exists. Naming a flag such as `--from-config` settles it without consulting the filesystem.

**Running out of funds pauses sessions, and `balance` is not the number that decides it.** The gate counts cash prepayment and credit together, so `doctl harness-runtime balance` can show Status OK while a spending command fails with a 402, or Blocked while Available Credit is positive. `doctl balance get` reports the classic account ledger, a different figure again. `--resume-on-topoff` opts a session in to auto-resume after a top-off; it is per-session, never inherited by a fork or from a config, and granting it does not wake an already paused session.

**`--resume-on-topoff false` with a space sets it to true.** Boolean flags take a value only when attached with `=`, so the space form sets the flag and leaves `false` as a stray argument. Write `--resume-on-topoff=false`.

**`update --spec` replaces whole sections.** `env` and `secrets` are full sets: a key you leave out is removed. Keep a secret's current value with `{}`. `tools`, `permissions`, and `skills` are full lists too, and `permissions: null` and `skills: null` are rejected. If any part of the update cannot apply, nothing applies and the error names what to drop. The team must be enrolled in config updates, with separate enrollment for `permissions` and `skills` sections.

**`upload` and `download` hide two required flags behind `[flags]`.** The usage line reads `upload <session> [flags]`, but `--local-file` and `--workspace-path` are both required, as are `--save-to` and `--workspace-path` on `download`. `--archive` on upload takes an uncompressed tar only, not `.tgz` or `.tar.gz`. `files cat` stops at 1 MiB; use `download` for anything bigger or binary.

**`exec` has no shell state and two default timeouts.** Each call is independent, so `cd` does not carry over: use `--workdir` or `-- sh -c '...'`. Without `--` before the guest command, flags meant for it like `-la` are parsed as doctl flags. `--timeout 0` uses the server default, currently 4 minutes buffered (`-o json`) and 15 minutes streaming, and the API returns HTTP 504 when it fires. `-o json` caps each stream at 1 MiB.

**Persistent workspaces lock you into configs and out of checkpoints.** `--workspace` works only with `--from-config`, only at create, and only once the previous holder has been removed and its files saved. Fork and rollback are unavailable on a session holding one. `--size-limit-gib` is required, 1 to 100, and can never change. A script that re-runs `workspace create` without its own `--idempotency-key` makes a new workspace every run; the same key within 24 hours returns the first one. `workspace delete` with no terminal deletes nothing unless `--force` is given.

**Trigger `--from-config` copies the manifest and drops the secrets.** The config is read once when the trigger is created, so later config changes never reach it, `${VAR}` is not expanded, and stored secret values are not carried over; pass them again with `--secret`. `triggers cancel-execution` destroys a fresh-mode session outright and only pauses a reuse-mode one. An execution that has not started a run needs `--force`, or the platform reclaims it within 15 minutes. A trigger whose runs are backed up answers `triggers run` with 429.

**`rotate-secret` keeps the old webhook secret alive for 5 minutes.** That window lets in-flight deliveries finish. If the old secret leaked, pass `--grace-period 0`; deliveries signed with it fail at once. The maximum is 3600 seconds, and the new secret is shown once.

**`auth` and `connections` are separate and both grant repo access.** `doctl harness-runtime auth github` connects one provider for the whole team, so every team session can clone and push to private repos. `connections` scopes a grant to one actor, at most one per provider; a second `create` for the same actor is refused, use `reconnect`. Revoking stops agents acting through it. After `update` switches a session to another connection, a token the agent already read stays valid with the provider until the old connection is revoked.

**`codex-agentapi` is outside DigitalOcean's checkpoints.** The agent loop and session state live at OpenAI and DigitalOcean supplies only the sandbox, so checkpoint, fork, and rollback do not cover it. `--harness codex` is the Codex CLI with the loop run by DigitalOcean. For both, doctl prompts for `OPENAI_API_KEY` when it is unset, except `--harness codex --model`, which runs on DigitalOcean Inference.

**`start-proxy` and `canvas` put credentials on localhost.** The opencode bridge prints a one-time password; set it as `OPENCODE_SERVER_PASSWORD` rather than passing `--password`, because other local users can often read argv. `canvas` adds your DigitalOcean token to every proxied request, so `--address` is loopback only. On `port-forward` to an openhands session's port 8000, the Canvas Automate tab creates real triggers; `--automate confirm` (default) asks in the terminal, `--automate allow` does not.
