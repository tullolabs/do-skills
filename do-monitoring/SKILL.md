---
name: do-monitoring
description: DigitalOcean Monitoring, Insights, and Signals. Use for droplet, load balancer, and database alert policies, uptime and SSL expiry checks, PromQL metrics, logs, traces, dashboards, and Signals conversation consent, exports, and deletion.
user-invocable: true
argument-hint: "[alert|uptime|insights|signals|create|delete]"
---

# Monitoring, Insights, and Signals

> Destructive ops need operator approval. Reads are always safe.
> Auth: before the first `doctl` call, confirm the account with `doctl account get --context "${DIGITALOCEAN_CONTEXT:?}" --format Email,Team`. Unset means ask the operator which context this project uses, then pass `--context <name>` on every call. Bare `doctl` falls back to the starred context, which may belong to another project. See `/do-ops`.

### Metric alert policies

Target a fixed list with `--entities` or every tagged resource with `--tags`. `--window` takes `5m`, `10m`,
`30m`, or `1h`.

```bash
doctl monitoring alert list
doctl monitoring alert get <alert-policy-uuid>

# (⚠️ requires approval)
doctl monitoring alert create \
  --type v1/insights/droplet/memory_utilization_percent \
  --compare GreaterThan \
  --value 80 \
  --window 5m \
  --entities 386734086,191669331 \
  --emails admin@example.com

# Every droplet carrying a tag, alerting into Slack instead of email
# (⚠️ requires approval)
doctl monitoring alert create --type v1/insights/droplet/cpu --compare GreaterThan --value 90 \
  --window 10m --tags project-name --slack-channels production-alerts \
  --slack-urls https://hooks.slack.com/services/T1234567/AAAAAAAA/ZZZZZZ

# --type values accepted by doctl 2.13 (unchanged since 1.168; --help no longer lists them):
#   v1/insights/droplet/   cpu load_1 load_5 load_15 memory_utilization_percent
#                          disk_utilization_percent disk_read disk_write public_outbound_bandwidth
#   v1/insights/lbaas/     avg_cpu_utilization_percent connection_utilization_percent droplet_health
#                          tls_connections_per_second_utilization_percent
#                          increase_in_http_error_rate_percentage_4xx and _5xx, _count_4xx and _count_5xx
#                          high_http_request_response_time and its _50p _95p _99p variants
#   v1/dbaas/alerts/       cpu_alerts memory_utilization_alerts disk_utilization_alerts load_15_alerts

# (⚠️ requires approval)
doctl monitoring alert update <alert-policy-uuid> --type v1/insights/droplet/cpu \
  --compare GreaterThan --value 90 --window 30m --entities 386734086 --emails admin@example.com

doctl monitoring alert delete <alert-policy-uuid>    # (⚠️ requires approval)
```

`update` replaces the whole policy, so re-send every field, not just the one you changed. Droplet IDs for
`--entities` come from `/do-droplets`; database entities are cluster UUIDs.

### Uptime checks and their alerts

A check monitors one endpoint over `--type` `http`, `https`, or `ping` from the regions you name. Alerts nest
under a check, so the check has to exist first.

```bash
doctl monitoring uptime list
doctl monitoring uptime get <uptime-check-id>
doctl monitoring uptime create my-check --target https://example.com --type https --regions us_east,us_west   # (⚠️ requires approval)
# (⚠️ requires approval)
doctl monitoring uptime update <uptime-check-id> --name my-check --type https \
  --target https://example.com --regions us_east,us_west
doctl monitoring uptime delete <uptime-check-id>     # (⚠️ requires approval)

doctl monitoring uptime alert list <uptime-check-id>
doctl monitoring uptime alert get <uptime-check-id> <uptime-alert-id>

# --threshold is milliseconds for latency, days for ssl_expiry, and unused for down / down_global
# (⚠️ requires approval)
doctl monitoring uptime alert create <uptime-check-id> \
  --name "Example Alert" --type latency --threshold 100 --comparison greater_than \
  --period 2m --emails admin@example.com

# (⚠️ requires approval)
doctl monitoring uptime alert update <uptime-check-id> <uptime-alert-id> \
  --name "Example Alert" --type down --comparison greater_than --period 5m --emails admin@example.com

doctl monitoring uptime alert delete <uptime-check-id> <uptime-alert-id>   # (⚠️ requires approval)
```

`--regions` takes `us_east`, `us_west`, `eu_west`, or `se_asia` and defaults to `us_east` alone. `--period`
takes `2m`, `3m`, `5m`, `10m`, `15m`, `30m`, or `1h`.

### Insights notification channels and alert rules

Insights alert rules watch a dotted OpenTelemetry metric name and deliver through reusable notification
channels, so create the channel first. The help never links these rules to the `monitoring alert` policies
above. Treat them as two separate systems, and never pass an alert-policy UUID as a `<rule-id>`.

```bash
doctl insights notification-channel list
doctl insights notification-channel get <channel-id>      # secret values come back masked

# --type is email, slack, or webhook
# (⚠️ requires approval)
doctl insights notification-channel create --name ops-email --type email --emails admin@example.com
# (⚠️ requires approval)
doctl insights notification-channel create --name ops-slack --type slack --slack-channel production-alerts \
  --slack-webhook-url https://hooks.slack.com/services/T1234567/AAAAAAAA/ZZZZZZ
# Webhook auth: --webhook-bearer-token, --webhook-basic-auth-username/-password, or --webhook-signing-secret (HMAC)
# (⚠️ requires approval)
doctl insights notification-channel create --name ops-hook --type webhook --webhook-url https://hooks.example.com/do \
  --webhook-signing-secret <signing-secret> --webhook-header X-Env=prod

# (⚠️ requires approval)
doctl insights notification-channel update <channel-id> --name ops-email --type email \
  --emails admin@example.com,oncall@example.com
doctl insights notification-channel delete <channel-id>   # (⚠️ requires approval)

doctl insights alert-rule list
doctl insights alert-rule list --resource-urn do:droplet:<droplet-id>
doctl insights alert-rule get <rule-id>

# --operator eq|neq|lt|lte|gt|gte, --window 1m|5m|10m|15m|30m|1h, --re-alert-duration 30m|1h|4h|never
# Scope with --resource-urn or --tag; narrow with --filter field,operator,value (all three repeatable)
# (⚠️ requires approval)
doctl insights alert-rule create --name high-cpu --metric <otel-metric-name> \
  --resource-urn do:droplet:<droplet-id> --operator gt --warning-threshold 70 --critical-threshold 90 \
  --window 5m --notify-on warning --notify-on critical --notification-channel <channel-id> \
  --re-alert-duration 1h --status active
# Or send the whole request body: --request-file rule.yaml (JSON or YAML, - for stdin)

doctl insights alert-rule update <rule-id> --status paused          # (⚠️ requires approval)
doctl insights alert-rule delete <rule-id>                          # (⚠️ requires approval)

# Instances are read-only records of a rule firing; --status is active or resolved
doctl insights alert-instance list --status active
doctl insights alert-instance list --rule-id <rule-id> --resource-urn do:droplet:<droplet-id>
doctl insights alert-instance get <alert-instance-id>
```

### Insights dashboards

A dashboard is one JSON or YAML spec document. Its name and description come from `spec.display.name` and
`spec.display.description`, and the name must be unique within the team.

```bash
doctl insights dashboard list --sort name --sort-direction asc     # --sort name, created_at, or updated_at
doctl insights dashboard get <dashboard-uuid> --output json | jq .dashboard.spec > dashboard.json
doctl insights dashboard schema > dashboard.schema.json            # the JSON Schema a spec must satisfy

doctl insights dashboard create --spec-file dashboard.json                    # (⚠️ requires approval)
doctl insights dashboard update <dashboard-uuid> --spec-file dashboard.json   # (⚠️ requires approval)
doctl insights dashboard delete <dashboard-uuid>                              # (⚠️ requires approval)
```

### Insights metrics, logs, and traces

Every query is regional, and `--region` is required on all of them. Metrics speak the Prometheus HTTP API;
`--output json` keeps the Prometheus response envelope for tools that expect it.

```bash
doctl insights metrics labels --region nyc3 --match 'up'
doctl insights metrics label-values <label-name> --region nyc3
doctl insights metrics series --region nyc3 --match 'up{job="api"}' --match 'up{job="worker"}'
doctl insights metrics query --region nyc3 --query 'up'
# Times are RFC3339 or Unix seconds; --step and --timeout take 30s, 5m, 1h30m, or plain seconds
doctl insights metrics query-range --region nyc3 --query 'rate(http_requests_total[5m])' \
  --start 2026-09-01T00:00:00Z --end 2026-09-01T01:00:00Z --step 1m

# --from/--to take RFC3339, Unix seconds, now, a look-back like 15m or 7d, or now-1h; --from defaults to 1h
doctl insights logs search --region nyc3 --from 15m --text timeout --order-by timestamp:desc
doctl insights logs search --region nyc3 --from 15m --order-by timestamp:desc --limit 1000 --cursor <next-cursor>

doctl insights traces search --region nyc3 --from 1h --order-by started:desc \
  --filter '{"condition":{"field":{"name":"service_name"},"operator":"FILTER_OPERATOR_EQ","value":{"string_value":"api"}}}'
doctl insights traces get <trace-id> --region nyc3
doctl insights spans search --region nyc3 --from 1h --order-by start_time:desc --limit 100
```

`--filter-file` reads the same filter expression from a file or `-`, and `--request-file` takes a complete
snake_case API request body instead of flags.

### Insights resource signal enablement

Turns metrics, logs, and traces collection on or off per resource, addressed by URN.

```bash
doctl insights resource list --product-type droplet --region nyc3
doctl insights resource get do:droplet:<droplet-id>
# (⚠️ requires approval)
doctl insights resource update do:droplet:<droplet-id> --region nyc3 --metrics=true --logs=true --traces=false
```

### Signals: agent and inference conversation data

Signals collects conversation data from Harness Runtime agents and from the team's Serverless Inference
traffic. `agent` scope is one environment, named with `--environment-id`. `inference` scope is the whole team
and takes no `--environment-id`.

```bash
doctl signals consent list
doctl signals consent get --environment-id <environment-id>        # --source defaults to agent
doctl signals consent get --source inference
# (⚠️ requires approval) turns conversation collection on or off
doctl signals consent set --environment-id <environment-id> --enabled=true
doctl signals consent set --source inference --enabled=false       # (⚠️ requires approval)

doctl signals session list --environment-id <environment-id> --limit 50
doctl signals session list --type inference --start-time 1756684800
doctl signals session dialogues --session-id <session-id> --signal-type <signal-type>

doctl signals export options                  # the signal_type catalog for --signal-type
doctl signals export list --environment-id <environment-id>
# --start-time is inclusive and --end-time exclusive, both Unix seconds; omit --session-ids for every session
# (⚠️ requires approval)
doctl signals export create --environment-id <environment-id> \
  --start-time 1756684800 --end-time 1756771200 --signal-type <signal-type>
doctl signals export create --type inference          # (⚠️ requires approval)
doctl signals export get <export-id>                  # poll until complete
doctl signals export download <export-id>             # (⚠️ requires approval) ~15 minute pre-signed URL

# PERMANENT DATA DESTRUCTION. Cannot be undone. Get explicit operator approval first;
# --force skips the prompt, and without a terminal the command fails unless you pass it.
# (⚠️ requires approval)
doctl signals deletion create --type agent --environment-id <environment-config-id> --force
# Team-wide: every Serverless Inference conversation collected up to now, all endpoints and models
doctl signals deletion create --type inference --force                       # (⚠️ requires approval)
doctl signals deletion list
doctl signals deletion get <deletion-id> --format DeletionID,Status,ErrorMessage
```

## Gotchas

**Nothing on `monitoring alert create` is a required flag, so the validation errors arrive one at a time.** Run it bare and you get `'' is not a valid alert policy type`. Add `--type` and you get `comparator must be GreaterThan or LessThan`. Add `--compare` and you get `must provide either emails or slack details to send the alert to`. Supply `--type`, `--compare`, and a destination together.

**`uptime create` takes the check name as a positional, but `uptime update` takes it as `--name`.** The 2.13 usage line shows `<uptime-check-name>`, but the example string built into the binary omits it. 1.x printed that example under `--help`; 2.x hides it. Copying it verbatim fails with `(uptime.create) command is missing required arguments`. The name goes immediately after `create`, before any flag.

**Every uptime alert subcommand except `create` and `list` wants two positionals.** The order is always `<uptime-check-id> <uptime-alert-id>` for `get`, `update`, and `delete`. There is no way to look up an alert without its parent check ID.

**`doctl` cannot disable an uptime check once it exists.** `--enabled` is on `create` and defaults to true, but `update` has no such flag and its help says checks can only be disabled from the control panel or the public API. Delete the check, or delete its alerts and leave it running.

**`doctl`'s `--type` validator is narrower than the monitoring API, so "not a valid alert policy type" does not mean the alert is impossible.** doctl 2.13 carries the same list as 1.168 and rejects `public_inbound_bandwidth`, `private_outbound_bandwidth`, `private_inbound_bandwidth`, `load_1`/`load_5` for dbaas, and the whole `v1/droplet/autoscale_alerts/` family, all of which the API documents as valid. The rejection happens client-side before any request, so the list above is what the binary accepts, not what DigitalOcean supports. For a type doctl refuses, post to `/v2/monitoring/alerts` directly; see `/do-ops` for the raw API recipe.

**doctl 2.x `--help` drops the allowed values from flag descriptions.** It prints only the first sentence, so `alert-instance list --status` reads `Filter by status.` with no hint that it takes `active` or `resolved`. The same cut hides the `--window`, `--regions`, `--period`, and `--compare` values. The value lists in this skill come from the full flag text inside the binary. Do not conclude a flag is free-form because 2.x help shows no values.

**The three update commands here disagree on omitted flags.** `monitoring alert update` replaces the whole policy, so re-send every field. `insights alert-rule update` keeps the current value of any flag you omit. `insights notification-channel update` replaces the channel but keeps write-only secrets such as webhook tokens and signing secrets when you leave their flags out. `dashboard update` replaces the entire spec and recomputes the name and description from it.

**A notification channel that any alert rule references cannot be deleted.** Update or delete those rules first, then delete the channel.

**`insights resource update --region` is set once.** It applies only when signal enablement is first created for that resource and cannot be changed later. Set at least one of `--metrics`, `--logs`, or `--traces`; any signal you omit stays as it was. Write booleans as `--logs=false`, because a bare `--logs false` does not pass the value to the flag.

**Traces and spans search at most seven days and have no cursor.** Their pagination only reports that more results matched, so narrow the time range or filter to see the rest. Logs search does page by cursor, but only when ordering by `timestamp` alone. Text output prints the next cursor to stderr; JSON output returns it in `pagination.next_cursor`. doctl's own examples filter logs on `service.name` and traces and spans on `service_name`.

**Signals picks agent vs inference with `--source` on `consent` but `--type` everywhere else.** `consent get` and `consent set` take `--source agent|inference`, default `agent`. `session list`, `export create`, and `deletion create` take `--type` for the same choice. `--agent-id` still appears on several of them and is deprecated in favor of `--environment-id`. `consent set --enabled` is required and boolean, so write `--enabled=true` or `--enabled=false`.

**`signals deletion create` destroys conversation data permanently, and it starts acting the moment it returns.** Collection for that scope turns off and matching conversations disappear from Signals reads immediately; the actual deletion runs in the background. Poll `deletion get` until status is `complete` (values: `queued`, `running`, `complete`, `failed`). For an agent, do not re-enable consent until the job is `complete`. A `failed` job leaves conversations hidden and collection off; run `create` again and read `ErrorMessage`. An active job for the same target is returned as-is with HTTP 200 and a stderr note, so retrying is safe while it is queued or running. HTTP 429 means too many active deletion jobs for the team.

**Deleting Signals data does not delete exports or chart history.** Earlier export files stay downloadable until they expire, and aggregated Insights or metrics charts may still show historical summary datapoints. Team ID is detected by reading Signals consents; without that permission, pass `--team-id`.

**A Signals export has no download URL until you ask for one.** `export create` is idempotent: an active job with the same filters comes back with 200 instead of 201. Poll `export get` until status is `complete` (other values: `queued`, `running`, `failed`, `expired`), then `export download` mints a pre-signed URL that lasts about 15 minutes. It returns 404 before the job completes and 410 once the artifact has expired. Cohorts over 2000 segments are rejected.
