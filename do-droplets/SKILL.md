---
name: do-droplets
description: DigitalOcean droplets and MicroVMs. Use for VMs, power cycling, resize, rebuild, snapshots and backups, SSH keys and access, autoscale pools, and MicroVM sandboxes with checkpoints, forks, exec, and ingress URLs.
user-invocable: true
argument-hint: "[list|create|ssh|power|resize|microvm|delete] [droplet|microvm]"
---

# Droplets

> Destructive ops need operator approval. Reads are always safe.
> Auth: before the first `doctl` call, confirm the account with `doctl account get --context "${DIGITALOCEAN_CONTEXT:?}" --format Email,Team`. Unset means ask the operator which context this project uses, then pass `--context <name>` on every call. Bare `doctl` falls back to the starred context, which may belong to another project. See `/do-ops`.

### Lifecycle

```bash
# The optional GLOB filters on name
doctl compute droplet list
doctl compute droplet list "web-*"
doctl compute droplet list --tag-name project-name
doctl compute droplet list --region sgp1
doctl compute droplet list --gpus                    # GPU droplets only

doctl compute droplet get <droplet-id|droplet-name>
doctl compute droplet get <id> --format PublicIPv4 --no-header    # just the IP

# (⚠️ requires approval). ubuntu-26-04-x64 is also live if you want the newer LTS.
doctl compute droplet create <name> \
  --region sgp1 \
  --size s-1vcpu-1gb \
  --image ubuntu-24-04-x64 \
  --ssh-keys <fingerprint-or-id> \
  --tag-names project-name \
  --wait

# Common create extras
#   --user-data-file cloud-init.yaml   run cloud-init on first boot
#   --vpc-uuid <uuid>                  place it in a specific VPC
#   --volumes <volume-id>              attach block storage at boot
#   --project-id <uuid>                file it under a project
#   --enable-backups                   backups on from the start
#   --enable-monitoring                install the metrics agent
#   --wait-timeout 10m                 cap on --wait (default 30m on create, 2h on droplet-action)

# Find valid inputs first
doctl compute region list
doctl compute size list
doctl compute image list-distribution --public | grep -i ubuntu
doctl compute droplet 1-click list                   # Marketplace images

# (⚠️ requires approval). Takes several IDs, or a whole tag.
doctl compute droplet delete <droplet-id|droplet-name>
doctl compute droplet delete --tag-name project-name     # (⚠️ requires approval — deletes every tagged droplet)
```

### Access

```bash
doctl compute ssh <droplet-id|name>
doctl compute ssh <id> --ssh-user deploy --ssh-port 2222
doctl compute ssh <id> --ssh-command "systemctl status nginx"   # run one command and exit
doctl compute ssh <id> --ssh-private-ip                          # connect over the VPC address

# Turn on the legacy private network interface (⚠️ requires approval — reconfigures networking)
doctl compute droplet-action enable-private-networking <id> --wait
```

New droplets are already in a VPC; this is only for older ones that predate that default. VPC work
lives in `/do-network`.

### Power and state

Every `droplet-action` takes the droplet ID as a positional and accepts `--wait` to block until the
action finishes.

```bash
doctl compute droplet-action reboot <id>          # (⚠️ requires approval) graceful
doctl compute droplet-action shutdown <id>        # (⚠️ requires approval) graceful, OS-level
doctl compute droplet-action power-off <id>       # (⚠️ requires approval — hard pull, risks data loss)
doctl compute droplet-action power-on <id>
doctl compute droplet-action power-cycle <id>     # (⚠️ requires approval — hard off then on)
doctl compute droplet-action password-reset <id>  # (⚠️ requires approval) emails a new root password AND power-cycles the droplet

# Reshape (⚠️ requires approval). doctl powers the droplet off for you, so this is an outage.
doctl compute droplet-action resize <id> --size s-2vcpu-4gb --wait
doctl compute droplet-action resize <id> --size s-2vcpu-4gb --resize-disk --wait   # (⚠️ requires approval) permanent, see gotchas

# Replace the OS, keeping the IP (⚠️ requires approval — wipes the disk)
doctl compute droplet-action rebuild <id> --image ubuntu-24-04-x64

# Roll back to a snapshot or backup (⚠️ requires approval — wipes the disk)
doctl compute droplet-action restore <id> --image-id <backup-id>          # backups of THIS droplet only

doctl compute droplet-action rename <id> --droplet-name new-name   # (⚠️ requires approval)
doctl compute droplet-action enable-ipv6 <id>   # (⚠️ requires approval)
doctl compute droplet-action change-kernel <id> --kernel-id <kernel-id>
doctl compute droplet kernels <id>                # list kernel IDs for the above
```

### Backups and snapshots

```bash
doctl compute droplet backups <id>                # automatic backups
doctl compute droplet snapshots <id>              # manual snapshots

# (⚠️ requires approval — droplet should be off for a consistent image)
doctl compute droplet-action snapshot <id> --snapshot-name pre-upgrade --wait

# Automatic backups (⚠️ requires approval — adds to the bill)
doctl compute droplet-action enable-backups <id>
doctl compute droplet-action enable-backups <id> --backup-policy-plan weekly --backup-policy-weekday SUN --backup-policy-hour 4   # (⚠️ requires approval)
doctl compute droplet-action change-backup-policy <id> --backup-policy-plan daily --backup-policy-hour 2
doctl compute droplet-action disable-backups <id>   # (⚠️ requires approval — stops new backups; existing ones survive to their normal expiry)

# `get` takes a droplet ID, `list` is account-wide, `list-supported` is a static menu.
doctl compute droplet backup-policies get <id> --format DropletID,BackupPolicyPlan,NextBackupWindowStart
doctl compute droplet backup-policies list
doctl compute droplet backup-policies list-supported
```

Snapshot and image management lives in `/do-storage`.

### SSH keys

```bash
doctl compute ssh-key list
doctl compute ssh-key get <key-id|key-fingerprint>
doctl compute ssh-key import <key-name> --public-key-file ~/.ssh/id_ed25519.pub   # (⚠️ requires approval)
doctl compute ssh-key create <key-name> --public-key "ssh-ed25519 AAAA..."   # (⚠️ requires approval)
doctl compute ssh-key update <key-id|fingerprint> --key-name new-name   # (⚠️ requires approval)
doctl compute ssh-key delete <key-id|key-fingerprint>      # (⚠️ requires approval)
```

### Autoscale pools

```bash
doctl compute droplet-autoscale list
doctl compute droplet-autoscale get <autoscale-pool-id>
doctl compute droplet-autoscale list-members <autoscale-pool-id>    # droplets currently in the pool
doctl compute droplet-autoscale list-history <autoscale-pool-id>    # why it scaled, and when

# (⚠️ requires approval). Name is a flag here, not a positional.
doctl compute droplet-autoscale create \
  --name web-pool \
  --region sgp1 \
  --size s-1vcpu-1gb \
  --image ubuntu-24-04-x64 \
  --ssh-keys <fingerprint> \
  --min-instances 2 \
  --max-instances 10 \
  --cpu-target 70 \
  --cooldown-minutes 5

# --name is required on every update, even when only changing a number.
doctl compute droplet-autoscale update <autoscale-pool-id> --name web-pool --max-instances 20   # (⚠️ requires approval — changes pool capacity)
doctl compute droplet-autoscale delete <autoscale-pool-id>              # (⚠️ requires approval — pool only, droplets survive)
doctl compute droplet-autoscale delete-dangerous <autoscale-pool-id>   # (⚠️ requires approval — pool AND every droplet in it)
```

### Watching async actions

Most writes return an action ID instead of blocking. `--wait` covers the common case; these commands
poll one by hand.

```bash
doctl compute action list
doctl compute action list --action-type create --status in-progress
doctl compute action get <action-id>
doctl compute action wait <action-id>                 # --poll-timeout is the re-poll INTERVAL in seconds (default 5); --wait-timeout is the deadline (default 2h)
doctl compute droplet actions <droplet-id>            # action history for one droplet
doctl compute droplet-action get <id> --action-id <action-id>
```

### Tags and neighbors

```bash
doctl compute droplet tag <droplet-id|name> --tag-name project-name   # (⚠️ requires approval)
doctl compute droplet untag <droplet-id|name> --tag-name project-name   # (⚠️ requires approval)
doctl compute droplet neighbors <id>                  # other droplets on the same physical host
```

Tag lifecycle and project assignment live in `/do-projects`.

### MicroVMs

Lightweight sandboxes that run one OCI container, pause when idle, and resume on demand. They are not
droplets: no `droplet-action`, no `compute ssh`. Get in with `exec` or `console`.

```bash
# Sizes with their regions, features (exec_pty, file_transfer, port_forward), and account limits. Check first.
doctl compute microvm options

doctl compute microvm list
doctl compute microvm list --region nyc1 --tag-name project-name   # filters AND together; --name is exact match
doctl compute microvm get <microvm-id>

# (⚠️ requires approval). Exactly one of --oci-ref or --checkpoint-id. With --oci-ref,
# --region, --cpu, and --memory (MiB) are required; take a size from `options`.
doctl compute microvm create <name> \
  --oci-ref <oci-ref> \
  --region <region> \
  --cpu <vcpus> \
  --memory <mib> \
  --http-port 8080 \
  --tag project-name

# Common create extras
#   --ingress=false                    no default public URL (default true)
#   --ports 8080                       guest ports open for ingress, repeatable; defaults to --http-port
#   --http-protocol http2              http or http2
#   --env KEY=VALUE                    repeatable
#   --auto-pause=false                 never pause when idle (default on)
#   --auto-pause-idle-timeout 30m      idle time before it pauses
#   --auto-resume=false                incoming HTTP no longer wakes it (default on)
#   --egress-allow api.example.com     outbound allow-list, repeatable; exact domain, *.wildcard, or exact IP
#   --egress-default-action deny       deny or allow for unmatched destinations
#   --networking vpc --vpc-uuid <vpc-id>   public or vpc; egress flags work on public only

doctl compute microvm pause <microvm-id>     # (⚠️ requires approval — stops the workload)
doctl compute microvm resume <microvm-id>

# Only name, tags, and idle timeout can change; every other setting is fixed at create.
doctl compute microvm update <microvm-id> --name new-name                   # (⚠️ requires approval)
doctl compute microvm update <microvm-id> --auto-pause-idle-timeout 30m     # (⚠️ requires approval)
doctl compute microvm update <microvm-id> --tag project-name --tag sandbox  # (⚠️ requires approval — REPLACES every tag)
doctl compute microvm update <microvm-id> --clear-tags                      # (⚠️ requires approval)

doctl compute microvm delete <microvm-id>    # (⚠️ requires approval — irreversible; takes several IDs; revokes its access tokens)
```

```bash
# Each of these needs its feature in `options`, and each auto-resumes a paused MicroVM.
doctl compute microvm exec <microvm-id> --cwd /app -- cat /etc/os-release   # (⚠️ requires approval) one-shot, no PTY; guest exit code becomes doctl's
doctl compute microvm console <microvm-id>   # (⚠️ requires approval) interactive PTY over WebSocket, needs a human at the terminal
doctl compute microvm upload <microvm-id> --local-file ./config.json --path /app/config.json   # (⚠️ requires approval — overwrites)
doctl compute microvm upload <microvm-id> --local-file ./key --path /app/key --mode 0600 --uid 1000 --gid 1000   # (⚠️ requires approval)
doctl compute microvm download <microvm-id> --path /app/out.log --save-to ./out.log   # overwrites the local file

# Foreground until Ctrl-C. A bare port maps the same port both ends; 0:<remote-port> picks a free local one.
doctl compute microvm port-forward <microvm-id> 8080:80
doctl compute microvm port-forward <microvm-id> 0:5432 3000   # several pairs at once; --address sets the bind (default 127.0.0.1)
```

```bash
# Copies of a running or paused MicroVM's memory and disk (⚠️ requires approval — not idempotent, see gotchas)
doctl compute microvm fork <microvm-id> --count 3 --name worker --wait
doctl compute microvm list --forked-from <microvm-id>    # every copy of this source, across all forks
doctl compute microvm list --fork-id <fork-id>           # the copies one fork made

# Checkpoints: persisted memory and disk state
doctl compute microvm checkpoint list
doctl compute microvm checkpoint list --microvm-id <microvm-id>
doctl compute microvm checkpoint get <checkpoint-id>
doctl compute microvm checkpoint create <microvm-id> --name pre-upgrade   # (⚠️ requires approval) async, running MicroVMs only
doctl compute microvm checkpoint delete <checkpoint-id>                   # (⚠️ requires approval — irreversible; takes several IDs)

# Restore = a new MicroVM from the checkpoint (⚠️ requires approval). Region, size, and env inherit if omitted.
doctl compute microvm create <name> --checkpoint-id <checkpoint-id>
```

```bash
# Public ingress URLs, the default one included. At most 10 per MicroVM.
doctl compute microvm url list <microvm-id>
doctl compute microvm url add <microvm-id> --port 8080     # (⚠️ requires approval — new public endpoint); --port defaults to the HTTP port
doctl compute microvm url remove <microvm-id> <url-id>     # (⚠️ requires approval — hostname is never reused)

# Tokens that open one MicroVM's public endpoint. At most 10 live per MicroVM.
doctl compute microvm access-token list <microvm-id>       # values are never shown
doctl compute microvm access-token create <microvm-id> --name ci --expires-in-seconds 86400   # (⚠️ requires approval) value printed once
doctl compute microvm access-token revoke <microvm-id> <token-id>   # (⚠️ requires approval — immediate and permanent)
```

## Gotchas

**Creating a droplet without `--ssh-keys` emails a root password.** Always pass `--ssh-keys`. Run `doctl compute ssh-key list` to find the fingerprint.

**`--resize-disk` is a one-way door, and resize always means downtime.** Without the flag, resize changes CPU and RAM only and is reversible. With it the disk grows too, and DigitalOcean cannot shrink a disk, so the droplet is pinned at that size or larger forever. Either way `doctl` powers the droplet off before resizing, so a resize on a live box is an outage whether you planned one or not.

**`doctl compute droplet delete --tag-name` deletes every droplet carrying that tag.** It prompts once for the whole batch, and `-f` skips even that. The prompt does not say how many droplets it is about to destroy, so run `doctl compute droplet list --tag-name <tag>` first and count what comes back.

**`power-off` is pulling the cord, `shutdown` is the OS shutting down.** Use `shutdown` unless the droplet is unresponsive. `power-off` risks filesystem corruption on a busy disk.

**Droplet names are not unique, IDs are.** `get`, `delete`, and `ssh` accept either, but if two droplets share a name the command acts on whichever the API returns first. Use the ID for anything destructive.

**Autoscale pools have two delete verbs and the safe-looking one is the safe one.** `droplet-autoscale delete` removes the pool and leaves its droplets running and billing. `droplet-autoscale delete-dangerous` removes the pool *and every droplet in it*. Run `list-members` first so you know what it will take down. Kubernetes differs: there the equivalent is a flag, `doctl kubernetes cluster delete <id> --dangerous`, and there is no `kubernetes cluster delete-dangerous`.

**A new MicroVM is public and wakes on any request.** `--ingress` defaults to true, so `create` gives it a public URL unless you pass `--ingress=false`. Auto-resume is on by default, so any HTTP request to that URL resumes a paused MicroVM. Outbound traffic is open until you set an egress flag; once you do, outbound is HTTP and HTTPS only, through the platform proxy, to the allowed destinations. Egress flags work on public networking only, and reject CIDR ranges and paths.

**Paused is not parked.** `exec`, `console`, `upload`, `download`, and `port-forward` all resume a paused MicroVM before they run, so a command that looks like a read wakes the workload. Pause it again afterward if it should stay asleep.

**`fork` is not idempotent, and doctl will not retry it.** Running it twice makes twice the copies. If a fork fails without a clear answer, run `doctl compute microvm list --forked-from <microvm-id>` before trying again. Without `--wait` the copies come back in `creating` and settle independently, so some can fail while others run. Every fork also captures a checkpoint first and keeps it, so checkpoints pile up until you run `checkpoint delete`.

**`update --tag` replaces the whole tag set.** It is not an add. Pass every tag you want to keep, or `--clear-tags` to drop them all. `--name`, tags, and `--auto-pause-idle-timeout` are the only things `update` can change; anything else means a new MicroVM.

**A MicroVM access token is printed once and never again.** `access-token list` never returns values, so a lost token means `revoke` and `create`. Omitting `--expires-in-seconds` makes a token that never expires. Tokens work on the default URL only; extra URLs from `url add` accept team tokens only for now.

**Removing a URL burns the hostname.** `url remove` works on the default URL too, and the hostname stops resolving and is never reused. A MicroVM tops out at 10 URLs and 10 live access tokens.

**File transfer is one file, 64 MiB, no directories.** `upload` replaces any file at `--path`, and the parent directory must already exist. `download` checks the SHA-256 against the server and overwrites whatever is at `--save-to`. Both need the `file_transfer` feature; `exec` and `console` need `exec_pty`; `port-forward` needs `port_forward`. Run `doctl compute microvm options` to see which your account has.

**`port-forward` and `console` block.** `port-forward` holds the terminal until Ctrl-C, so run it in the background. Remote port 50051 is reserved for the MicroVM agent and cannot be forwarded. `console` is an interactive PTY and needs a human at the keyboard; an agent should use `exec`.
