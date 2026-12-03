# Working on do-skills

Instructions for any agent or human touching this repo. `CLAUDE.md` is a one-line import
of this file, so there is only ever one copy to keep current.

## Writing style

**Em dashes are fine in this repo.** The global unslop rule against them does not apply
here. Do not strip them, do not rewrite them into commas or periods. This was decided
deliberately; leave them alone.

Everything else about house style is set by the existing files. Match them rather than
inventing a new shape. In short: frontmatter is four keys in a fixed order, the body
opens with an H1 and the shared two-line approval and auth blockquote, commands live in
```bash fences with terse `#` labels, destructive commands carry `(⚠️ requires approval)`,
and the file ends with `## Gotchas` written as bolded-lead-in paragraphs.

## This is a live DigitalOcean account

Run `doctl <path> --help` and nothing else. Never run a command that creates, deletes, or
modifies anything, not even to see what error it returns.

An agent on an earlier pass tried exactly that: it passed `--access-token fake-token-xxxx`
to `monitoring uptime create` expecting a 401 it could document. doctl ignored the token
override and created a real, billable uptime check on the account. It was deleted within
the minute, but the lesson is that a bogus credential is not a dry run. `--help` is the
only safe way to learn what a command does.

## Placeholders and environment variables

`<angle-brackets>` mean look this up at runtime: `<droplet-id>`, `<vpc-id>`, `<cluster-id>`. `$VARS` are
reserved for values that genuinely live in the environment, and there are only ten: `DO_TOKEN` and the six
`DO_SPACES_*` from `~/.env`, plus `DIGITALOCEAN_CONTEXT`, `DO_PROJECT`, and `DO_APP_REPO` from the project's
settings. Never invent a new one. A reader has to be able to tell "run a list command to find this" from
"this is already set" without guessing, and the validator does not check placeholders, so nothing but this
rule is keeping them straight.

Two different files, and conflating them causes real damage. `~/.env` is machine-wide and holds secrets, the
six `DO_SPACES_*` values. Read those from the environment first and treat the file as the fallback,
`[ -n "$DO_SPACES_KEY" ] || source ~/.env`. A bare `source` overwrites what direnv, a secrets manager, or CI
already exported. `doctl` needs none of it; it authenticates from its own config and ignores token variables.

The project's `.claude/settings.json` holds per-project settings under `env`, none of them secret.
`DIGITALOCEAN_CONTEXT` is the auth context the project deploys to, `DO_PROJECT` the project new resources get
assigned to, `DO_APP_REPO` the `owner/repo` for App Platform. These cannot live in `~/.env`, because one machine
works on many projects that belong to different accounts. They cannot live in a project `.env` either, because
every agent shell starts fresh and a sourced value is gone by the next command, while Claude Code exports
settings `env` into all of them. `DIGITALOCEAN_CONTEXT` is doctl's own variable, so bare `doctl` commands in
skills target it with no `--context` flag.

Every skill checks the context before its first `doctl` call, with the shared `Auth:` line in its blockquote.
When a value is missing, ask the operator rather than inferring it from the directory name or the git remote,
and never fall through to the starred context. Never write `doctl auth switch` into a skill. It moves the
starred context for every terminal and parallel session on the machine.

## Accuracy rule

Every command in this repo must be verified against `doctl --help` before it is written
or changed. Do not write a command, flag, or positional argument from memory.

This is not paranoia. Earlier passes on this repo shipped a flag that was actually a
positional, an engine slug claim that was half true, and a database firewall documented
backwards. Every one came from writing first and checking afterward.

Validate the whole repo with `validate.py`, which runs two gates:

```bash
./validate.py              # uses whichever doctl is on PATH
./validate.py /tmp/doctl   # or point it at a specific build
```

Gate 1 asserts every `doctl` path and flag written in a skill exists in `--help`.
Gate 2 walks the whole `doctl` tree and asserts every leaf command is documented in some
skill or named in the `EXCLUDED` dict with a reason. Gate 2 is what keeps "covers the
full catalog" honest when DigitalOcean ships a new product. Re-run both before any commit
that touches commands.

One warning about gate 2, learned the hard way. Its tree walker parses `--help` output by
column, and an early version required two or more spaces after a command name. Cobra pads
each group to a fixed column, so the *longest* name in every group gets exactly one space
and was silently dropped, along with everything beneath it. That hid 55 commands and made
the gate report a confident, wrong 456. If you touch the `leaves()` regex, check the total
moves in the direction you expect, and spot-check a group's longest-named command by hand.

It happened again with headings. The walker only reads sections whose heading it knows, and
by 1.177 doctl had added `Managed Agents Runtime Services (M.A.R.S):`, so all 56 `harness-runtime`
commands vanished from the count with no error. doctl 2.x then renamed every heading to
uppercase (`COMMANDS`, `USAGE`, `FLAGS`), which made both gates fail on everything. `HEADS`
now matches either case. When a new doctl adds a top-level heading, add it there, and
compare the leaf count against a walk that takes every heading.

Gate 1 had three holes of its own, all closed in the 2.x pass. It cut each line at the first
`>` to drop redirections, which also cut at the first `<placeholder>`, so 326 flags after a
placeholder were never checked. It matched a flag anywhere in the help, so one named only in
description prose passed. And it let a removed subcommand through when the parent group
printed its own help and exited 0, as `doctl gradient list-models` does in 2.x. A passing
gate is only as good as what it parses, so when you change the parser, plant a known-bad
flag and confirm it fails.

## Scope

One skill per product area, named `do-<product>`, each standalone and invocable as
`/do-<product>`. `do-ops` is the index and owns auth, billing, and cross-cutting gotchas.
`do-audit` is the one deliberate exception, because auditing cuts across every product and
splitting it per product would mean sixteen partial reports nobody can total up.
A skill's frontmatter `description` is always resident in every agent's context, whether or
not any DigitalOcean work happens, so it is the most expensive text in the repo per byte. All
seventeen together are the budget, currently ~3350 chars. Keep each one 140 to 240 chars.

A skill may bundle extra files beside its `SKILL.md`, which is how `do-audit` carries its six
playbooks. Bundled files cost nothing resident: they load only when the skill reads them, and
`install.sh` already copies them because its loop is `cp -r` over the whole directory. Gate 1
checks `do-*/playbooks/*.md` alongside the skills, so commands written there are held to the
same standard. Gate 2 ignores them on purpose.

Descriptions route, so distinctive nouns are the whole payload. `Kafka`, `BYOIP`, `kubeconfig`,
and `CSPM` earn their space because only one skill contains them. Generic verbs do not: every
skill can `list`, `create`, `update`, and `delete`, so those words move no decision and are
pure cost. Name each noun once. `manage backups and SSH keys` after `create a server with an
SSH key` pays twice for one routing signal.

Bodies are different. They load only when a skill fires, and their job is to stop an agent
guessing. A gotcha that prevents one failed command earns back far more than it costs, so
never shorten a body by dropping a fact, a number, an error string, or a `(⚠️ requires
approval)` marker. Cut restatement instead: prose above a fence repeating what the fence's own
comments already say, and comments that only rename the command under them.
