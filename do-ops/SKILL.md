---
name: do-ops
description: DigitalOcean index, auth, and billing. Start here to pick the right DO skill, check which team doctl targets, read account balance and invoices, and call the v2 API directly. Use when unsure which do skill applies.
user-invocable: true
argument-hint: "[auth|context|billing|api]"
---

# DigitalOcean Ops

`doctl` is authenticated on this machine with one context per account. Each project picks its context through `DIGITALOCEAN_CONTEXT`, so one developer can work on projects in several accounts at once.

> **Destructive actions (delete, destroy, reset, create) require operator approval. Read-only ops (list, get, logs) are always safe.**
> Auth: before the first `doctl` call, confirm the account with `doctl account get --context "${DIGITALOCEAN_CONTEXT:?}" --format Email,Team`. Unset means ask the operator which context this project uses, then pass `--context <name>` on every call. Bare `doctl` falls back to the starred context, which may belong to another project.

## Which skill

| Task | Skill |
|------|-------|
| Files, buckets, uploads, CDN | `/do-spaces` |
| App Platform deploys, logs, specs, static sites | `/do-apps` |
| Domains, DNS records, nameservers | `/do-dns` |
| Managed Postgres, MySQL, Valkey, Kafka, OpenSearch, pools | `/do-databases` |
| VMs, SSH, power, resize, snapshots, autoscale, MicroVMs | `/do-droplets` |
| Container images, tags, garbage collection | `/do-registry` |
| Kubernetes clusters, node pools, kubeconfig | `/do-k8s` |
| VPCs, firewalls, load balancers, certs, reserved IPs | `/do-network` |
| Block storage volumes, snapshots, images, NFS | `/do-storage` |
| Serverless functions, namespaces, activations | `/do-functions` |
| Metric alerts, uptime checks, Insights dashboards, logs, traces, alert rules, Signals | `/do-monitoring` |
| Projects, resource assignment, tags | `/do-projects` |
| Knowledge bases, evaluations, Harbor benchmarks, vector DBs, inference | `/do-ai` |
| Coding-agent sandboxes, Managed Agents Runtime Services (`harness-runtime`) | `/do-mars` |
| Secrets Manager and CSPM security scans | `/do-secrets` |
| Auditing an existing setup for cost, exposure, or missing backups | `/do-audit` |

Each one is standalone. Read this skill first only when you need auth, contexts, billing, or the raw API.

---

## Auth Setup

Two separate auth systems. `doctl` auth grants no Spaces access, and Spaces needs the key pair, never `DO_TOKEN`.

| Tool | Auth | Used For |
|------|------|----------|
| `doctl` | One stored credential per context, selected by `DIGITALOCEAN_CONTEXT`: an API token from `auth init`, or a short-lived OAuth token plus refresh token from `auth login` | Infrastructure (droplets, apps, DNS, DBs) |
| AWS CLI | Spaces key/secret from the environment or `~/.env` | Spaces file operations |

Per-project settings live in the project's `.claude/settings.json` under `env`, which Claude Code
exports into every shell the session opens. None are secret. A project `.env` does not work for
these: each agent shell starts fresh, so a sourced value is gone by the next command.

```json
{"env": {"DIGITALOCEAN_CONTEXT": "<context>", "DO_PROJECT": "<project>", "DO_APP_REPO": "<owner/repo>"}}
```

`DIGITALOCEAN_CONTEXT` is doctl's own variable, so every bare `doctl` call already targets it.
`DO_PROJECT` is the project new resources get assigned to, `DO_APP_REPO` the source for App Platform.

```bash
# First thing, every session. The :? aborts before doctl runs when the context is unset.
doctl account get --context "${DIGITALOCEAN_CONTEXT:?unset — ask the operator which context this project uses}" --format Email,Team,Status
doctl auth list          # every context on this machine; (current) marks the one bare doctl hits

# Context named by the operator in chat, not yet in settings: pass it on every call
doctl compute droplet list --context <name>

# Create a context. The operator runs these in their own terminal; an agent never does, see gotchas.
doctl auth login --context <name>    # OAuth 2.1 sign-in in the browser; scopes picked on the consent screen
doctl auth init --context <name>     # prompts for a personal access token instead
doctl signup --context <name>        # no account yet: browser signup, then the same authorization as auth login
doctl auth remove --context <name>   # (⚠️ requires approval)

# Are we being rate limited
doctl account ratelimit

# Load Spaces credentials before any aws s3 command, without clobbering an existing export
[ -n "$DO_SPACES_KEY" ] || source ~/.env
# Provides: DO_TOKEN, DO_SPACES_KEY, DO_SPACES_SECRET, DO_SPACES_ENDPOINT,
#           DO_SPACES_BUCKET, DO_SPACES_CDN (hostname), DO_SPACES_CDN_ID (uuid)
# DO_TOKEN is this repo's name for the curl block below. doctl does not read it.
```

Direct API calls when `doctl` doesn't cover something. `DO_TOKEN` is only for this; `doctl` gets its
token from its own config, not from the environment:
```bash
[ -n "$DO_TOKEN" ] || source ~/.env
curl -X GET "https://api.digitalocean.com/v2/<resource>" \
  -H "Authorization: Bearer $DO_TOKEN" \
  -H "Content-Type: application/json"
```

---

## Billing

```bash
doctl balance get                    # current account balance
doctl billing-history list           # charges, payments, refunds
doctl invoice list                   # every invoice UUID
doctl invoice summary <invoice-uuid> # totals for one invoice
doctl invoice get <invoice-uuid>     # line items
doctl invoice pdf <invoice-uuid> invoice.pdf
doctl invoice csv <invoice-uuid> invoice.csv
doctl prepayment config              # spend limit, auto-prepay settings and thresholds, plus the status below
doctl prepayment status              # prepayment balance, gate blocked or eligible, month-to-date balance
```

`invoice pdf` and `invoice csv` take the output filename as a second positional, not a flag.
They write the file rather than printing to stdout.

```bash
# (⚠️ requires approval). Only for a team with no payment method yet. The operator types the card in the browser.
doctl payment-method add --no-browser   # prints the URL to hand the operator
doctl payment-method add                # opens a Chrome, Edge, Brave, or Chromium popup, else a normal browser tab
```

Before opening anything it checks that the context has `account:read`, the account email is verified, and the
team has no payment method. Teams that already have one manage it at https://cloud.digitalocean.com/account/billing.

```bash
doctl 1-click list                   # Marketplace one-click apps, all types
doctl 1-click list --type kubernetes # or droplet
```

---

## Gotchas

These apply everywhere. Product-specific gotchas live in their own skill.

**Only `--context` and `DIGITALOCEAN_CONTEXT` reroute a command. `--access-token` and `DIGITALOCEAN_ACCESS_TOKEN` are silently ignored.** doctl inverts the precedence every other CLI uses: the stored config token beats both the flag and the environment variable, with no warning. Verified on 1.168, `doctl account get --access-token bogus-not-real` returns the real account, while the same bogus value against an empty `--config` correctly 401s. The danger is believing a junk token disarmed a call. An agent here passed `--access-token fake-token-xxxx` to `monitoring uptime create` expecting a 401 it could document, and created a real billable uptime check. To test an auth failure, point `--config` at an empty file. To change account, pass `--context <name>` or set `DIGITALOCEAN_CONTEXT`. The only precedence text in 2.13's `--help` is in `auth init`: when either one is set, `auth init` saves that token without prompting, replacing the saved one, and both apply only to the `default` context. So a stray `DIGITALOCEAN_ACCESS_TOKEN` in the operator's shell turns a bare `doctl auth init` into a silent overwrite of `default`.

**Agents never run `doctl auth login`, `doctl auth init`, or `doctl signup`.** All three need a human: a browser consent screen, a token prompt, or an account signup. `login` and `signup` also move the starred context, the same machine-wide damage as `auth switch`. Their help says later commands use the context they sign in to, and without `--context`, `login` replaces the credentials in `default` and switches to it. When a command fails with `Run doctl auth login to sign in again.` or `run doctl auth login and grant the <permission> permission (or use an API token that includes it)`, stop and give the operator the exact command, `doctl auth login --context "$DIGITALOCEAN_CONTEXT"`, to run in their own terminal. Sessions that pin `DIGITALOCEAN_CONTEXT` are unaffected by the starred-context move; bare `doctl` in any other terminal is not.

**A context from `auth login` holds only the scopes the operator ticked.** An API token from `auth init` carries the scopes it was created with, and `--scopes "read write"` on `login` asks for the same access as a full-permission API token. A login without `--scopes` gets whatever was ticked on the consent screen, so a command can fail on a missing permission that worked under another context. `--save-scope` makes the scopes the default for later logins. Billing has one more layer: a token with `billing:read` still fails with `Your token has billing:read, but your team role or account state does not allow reading billing. Ask a Team Owner or Biller.` That is a team role problem, not a token problem.

**`payment-method add` can open the wrong account.** The control panel in the browser uses the browser's own sign-in, which can be a different account or team than doctl's context. doctl prints the account it checked. Have the operator confirm the control panel shows that same account and team before entering a card.

**Never run `doctl auth switch`.** It rewrites the starred context in the shared config file, so every other terminal and every parallel agent session on the machine silently moves to that account with it. Pick the account per session with `DIGITALOCEAN_CONTEXT` and per command with `--context`. Never read doctl's `config.yaml` either, since it holds every stored token in plain text, and never run `doctl auth token`, which prints the current one.

**An empty `--context` is not an error, and there is no confirmation prompt.** `--context ""` falls through to the starred context and runs, so `--context "$DIGITALOCEAN_CONTEXT"` with the variable unset targets whatever account was last switched to, where a `delete` destroys another team's resources. Run `doctl auth list` to see which context is current, and guard with `"${DIGITALOCEAN_CONTEXT:?}"`. Quote the expansion too: unquoted in bash, a name like `tullo labs` splits into two arguments and fails with `access token is required`, which sends you debugging auth when the bug is quoting.

**Tag resources with project name** for cost tracking:
```bash
doctl compute droplet create <name> --tag-names my-project   # (⚠️ requires approval)
```

**`doctl` self-reports when it is stale.** `doctl version` prints `release <version> is available, check it out!` when a newer one exists. If a documented flag is missing, compare against that and run `brew upgrade doctl`. From 1.x that upgrade lands on 2.x, which deprecated and hid `doctl gradient`: its agent commands are gone, and the rest moved to `doctl knowledge-base`, `doctl evaluation`, and `doctl inference` (see `/do-ai`). 2.x `--help` also changed shape, with `REQUIRED` and `OPTIONS` sections in place of a single `Flags:` list.

**Cost lives on the team, not the project.** `doctl balance get` and `doctl invoice` report only the team the current context points at, and each team bills separately unless it belongs to an organization. Run them once per context for the full picture. To attribute spend, tag resources and use projects. See `/do-projects`.
