---
name: do-ai
description: DigitalOcean AI. Use for knowledge bases and indexing jobs, model evaluations, agent simulations, Harbor benchmarks, Weaviate vector databases, dedicated GPU inference, and the serverless chat, embeddings, and image APIs.
user-invocable: true
argument-hint: "[knowledge-base|evaluation|harbor|vdb|inference] [resource]"
---

# AI and Inference

> Destructive ops need operator approval. Reads are always safe.
> Auth: before the first `doctl` call, confirm the account with `doctl account get --context "${DIGITALOCEAN_CONTEXT:?}" --format Email,Team`. Unset means ask the operator which context this project uses, then pass `--context <name>` on every call. Bare `doctl` falls back to the starred context, which may belong to another project. See `/do-ops`.

Aliases: `knowledge-base` is `kb`, `evaluation` is `eval`, `vector-databases` is `vdb` or `vdbs`,
`dedicated-inference` is `di` or `dedicated-inferences`, and `serverless-inference` is `inference` or `si`.
`genai` has no alias; its only child is `harbor`.

### Knowledge bases

Every `add-datasource` call kicks off an indexing job.

```bash
# Create — --data-sources required; also takes --database-id, --tags, and --vpc_uuid (underscore) (⚠️ requires approval)
doctl knowledge-base create --name example-kb --region tor1 --project-id <project-id> \
  --embedding-model-uuid <model-id> \
  --data-sources '[{"web_crawler_data_source":{"base_url":"https://example.com/","crawling_option":"DOMAIN","embed_media":true}}]'

doctl knowledge-base list
doctl knowledge-base get <knowledge-base-id>        # LastIndexingJob is in this output
doctl knowledge-base update <knowledge-base-id> --name updated-kb --tags tag1,tag2  # (⚠️ requires approval)
doctl knowledge-base delete <knowledge-base-id>     # (⚠️ requires approval)

# --- Data sources: one Spaces bucket OR one web crawler per call ---
doctl knowledge-base list-datasources <knowledge-base-id>
doctl knowledge-base add-datasource <knowledge-base-id> --base-url https://example.com --crawling-option DOMAIN --embed-media  # (⚠️ requires approval)
doctl knowledge-base add-datasource <knowledge-base-id> --bucket-name my-bucket --item-path /docs --region tor1  # (⚠️ requires approval)
doctl knowledge-base delete-datasource <knowledge-base-id> <data-source-id>  # (⚠️ requires approval)

# --- Indexing jobs. These take the JOB uuid, not the knowledge base uuid ---
doctl knowledge-base list-indexing-jobs                 # account-wide, no filter flag
doctl knowledge-base get-indexing-job <indexing-job-id> # phase, status, progress, timestamps
doctl knowledge-base list-indexing-job-data-sources <indexing-job-id>
doctl knowledge-base cancel-indexing-job <indexing-job-id>   # (⚠️ requires approval)

# --- Attach to an agent. Agent UUID comes FIRST, knowledge base UUID second ---
doctl knowledge-base attach <agent-id> <knowledge-base-id>   # (⚠️ requires approval)
doctl knowledge-base detach <agent-id> <knowledge-base-id>   # (⚠️ requires approval)
```

### Models, regions, and OpenAI keys

An "OpenAI key" is your own `sk-...` key stored on DigitalOcean so a platform agent can run on an OpenAI model.
A key linked to an agent cannot be deleted until the agent drops it.

```bash
doctl serverless-inference list-models                   # the GenAI catalog; is_foundational marks DigitalOcean's own
doctl serverless-inference list-regions --serves-inference   # or --serves-batch

doctl serverless-inference openai-key list
doctl serverless-inference openai-key get <openai-key-id>
doctl serverless-inference openai-key get-agents <openai-key-id>     # which agents currently use this key
doctl serverless-inference openai-key create --name my-key --api-key <openai-api-key>                  # (⚠️ requires approval)
doctl serverless-inference openai-key update <openai-key-id> --name my-key --api-key <openai-api-key>  # (⚠️ requires approval)
doctl serverless-inference openai-key delete <openai-key-id>         # (⚠️ requires approval)
```

### Model evaluations

A model run scores a candidate model against a dataset with an LLM judge. `--name` is the only flag marked
required on `model-run create`; `--eval-preset-uuid` reuses a saved preset, and `--preset-name` saves this
run's settings as a new one.

```bash
doctl evaluation metric list --turn-type single_turn      # built-in metrics, the UUIDs --metric-uuids takes
doctl evaluation dataset list --has-ground-truth --dataset-paradigm single_turn
doctl evaluation dataset create --name support-qa --file ./support-qa.jsonl   # CSV or JSONL; --dataset-paradigm defaults to single_turn (⚠️ requires approval)
doctl evaluation dataset delete <dataset-id>               # (⚠️ requires approval)

# Custom LLM-as-judge metrics. --turn-type defaults to single_turn and cannot be changed later;
# multi_turn cannot be combined with --requires-ground-truth
doctl evaluation custom-metric create --name tone --scoring-prompt "Score 1-5 for politeness" --description "Tone check"  # (⚠️ requires approval)
doctl evaluation custom-metric update <metric-id> --scoring-prompt "..." --requires-ground-truth   # (⚠️ requires approval)
doctl evaluation custom-metric delete <metric-id>          # (⚠️ requires approval)

# (⚠️ requires approval — billable)
doctl evaluation model-run create --name support-baseline --candidate-model-source serverless \
  --candidate-model-uuid <model-id> --dataset-uuid <dataset-id> --judge-model-uuid <model-id> \
  --metric-uuids <metric-id>,<metric-id> --epochs 3 --preset-name support-baseline   # (⚠️ requires approval)
doctl evaluation model-run create --name nightly --eval-preset-uuid <preset-id>   # (⚠️ requires approval)

doctl evaluation model-run list --statuses queued --sort-by created_at --sort-direction asc
doctl evaluation model-run get <run-id> -o json            # per-prompt results only show up in JSON
doctl evaluation model-run results-download-url <run-id>   # presigned URL for the results file
doctl evaluation model-run update <run-id> --name support-baseline-v2   # (⚠️ requires approval — rename only)
doctl evaluation model-run cancel <run-id>                 # (⚠️ requires approval)
doctl evaluation model-run delete <run-id>                 # (⚠️ requires approval)

doctl evaluation preset list
doctl evaluation preset get <preset-id>                    # candidate, dataset, and judge model names
doctl evaluation preset delete <preset-id>                 # (⚠️ requires approval)
```

### Scenario sets and simulation runs

A scenario set is the test cases; a simulation run plays one against an agent and produces episodes, each with a
judge verdict. `generate` returns in `GENERATING` status, so poll `get` first.

```bash
# --- Scenario sets. create takes --file or --scenarios, never both ---
doctl evaluation scenario-set create --name support-flows --file ./scenarios.jsonl     # (⚠️ requires approval)
doctl evaluation scenario-set generate --name refund-flows --num-scenarios 10 --goal-description "Refund requests"  # (⚠️ requires approval)
doctl evaluation scenario-set list --statuses generating --source-kinds user_upload --sort-by created_at
doctl evaluation scenario-set get <scenario-set-id>
doctl evaluation scenario-set download-url <scenario-set-id>   # presigned URL for the backing file
doctl evaluation scenario-set list-scenarios <scenario-set-id> --search refund --sort-by file_order   # the individual scenarios inside the set
doctl evaluation scenario-set update <scenario-set-id> --name support-flows-v2  # (⚠️ requires approval — --scenarios replaces the whole set)
doctl evaluation scenario-set delete <scenario-set-id>         # (⚠️ requires approval)

# --- DigitalOcean's curated library, copied into a set you own ---
doctl evaluation scenario-library list --category support
doctl evaluation scenario-library list-scenarios <library-entry-id>
doctl evaluation scenario-library create-scenario-set <library-entry-id> --name support-flows  # (⚠️ requires approval)

# --- Simulation runs. --exploration-budget is episodes per scenario ---
# (⚠️ requires approval)
doctl evaluation simulation-run create --scenario-set-uuid <scenario-set-id> --agent-uuid <agent-id> \
  --name nightly-regression --max-turns 12 --exploration-budget 3 --judge-model-uuid <model-id>  # (⚠️ requires approval)
doctl evaluation simulation-run list --scenario-set-uuid <scenario-set-id> --statuses pending
doctl evaluation simulation-run get <run-id> -o json           # verdict counts; per-scenario results only show up in JSON
doctl evaluation simulation-run list-episodes <run-id> --verdicts failure --scenario-uuid <scenario-id>
doctl evaluation simulation-run get-episode <run-id> <episode-id>
doctl evaluation simulation-run get-trajectory <run-id> <episode-id> -o json   # transcript, tool calls, judge reasoning
doctl evaluation simulation-run get-trajectory-url <run-id> <episode-id>        # presigned download URL for the same trajectory file
doctl evaluation simulation-run update <run-id> --name nightly-regression-v2   # (⚠️ requires approval)
doctl evaluation simulation-run cancel <run-id>                # (⚠️ requires approval)
doctl evaluation simulation-run delete <run-id>                # (⚠️ requires approval)
```

### Harbor benchmarks

Harbor runs agents such as `claude-code` against a dataset of tasks, each trial in its own DO Sandbox,
scored by the task's tests. Author and check tasks locally with the separate `harbor` CLI (`harbor task init`,
`harbor run -a oracle`, `harbor lint`); doctl publishes the dataset, runs it, and downloads the job.

```bash
# --- Datasets, addressed by name. publish polls until the server validates the archive (--wait-timeout 30m) ---
doctl genai harbor dataset publish ./my-dataset --name my-dataset   # (⚠️ requires approval)
doctl genai harbor dataset upload get <dataset-name> <upload-id>   # the in-progress upload; dataset get cannot see it yet
doctl genai harbor dataset list --query support
doctl genai harbor dataset get <dataset-name>          # task names; a failed dataset shows its error and findings
doctl genai harbor dataset pull <dataset-name> --out ./datasets   # unpacks into ./datasets/<dataset-name>; -f replaces it
doctl genai harbor dataset delete <dataset-name>       # (⚠️ requires approval — its tasks are not deleted)

# --- Runs. --dry-run validates and prints the trials without starting anything ---
doctl genai harbor run -d <dataset-name> --agent claude-code --model <model-slug> --attempts 3 --dry-run
doctl genai harbor run -d <dataset-name> --agent claude-code --model <model-slug> --attempts 3 \
  --concurrency 8 --max-retries 1 -T <task-name> --name nightly   # (⚠️ requires approval — billable)
doctl genai harbor run --job-config ./job.yaml --idempotency-key <idempotency-key>   # (⚠️ requires approval)

# --- Jobs ---
doctl genai harbor job list --status running           # queued, running, cancelling, cancelled, successful, partially_successful, failed
doctl genai harbor job download <job-id> --out ./jobs  # unpacks job.zip into ./jobs/<job-id>; open with `harbor view ./jobs`
doctl genai harbor job cancel <job-id>                 # (⚠️ requires approval — finished trials keep their results)
doctl genai harbor job delete <job-id>                 # (⚠️ requires approval — a queued or running job must be cancelled first)
```

### Vector databases

Weaviate clusters, sized by tier rather than node count. A Weaviate client needs the admin `UserID` and
`APIToken` from `credentials` plus the endpoints from `get`.

```bash
doctl vector-databases list
doctl vector-databases get <vector-database-id>          # HTTP and gRPC endpoints
doctl vector-databases credentials <vector-database-id>  # admin UserID + APIToken
doctl vector-databases backups <vector-database-id>

# Create — defaults to nyc3 and size small when the flags are omitted; --wait-timeout defaults to 30m (⚠️ requires approval — billable)
doctl vector-databases create <name> --region nyc3 --size small --project-id <project-id> --tag production --wait

doctl vector-databases update <vector-database-id> --enable-auto-schema --weaviate-version <version> --default-quantization <setting>  # (⚠️ requires approval)
doctl vector-databases tags <vector-database-id> --tag production --tag ml   # (⚠️ requires approval — replaces every existing tag)
doctl vector-databases resize <vector-database-id> --size medium --wait      # (⚠️ requires approval)
doctl vector-databases restore <vector-database-id> <backup-id>              # (⚠️ requires approval — async, poll restore-status)
doctl vector-databases restore-status <vector-database-id> <backup-id>       # Status and Error
doctl vector-databases delete <vector-database-id>                           # (⚠️ requires approval)
```

### Dedicated inference

Your own GPU endpoints running a chosen model. Check `get-gpu-model-config` first: it maps model slugs to
compatible GPU slugs and flags gated models, which need `--hugging-face-token`.

```bash
doctl dedicated-inference get-sizes               # GPUSlug, PricePerHour, GPUVramGB, Regions
doctl dedicated-inference get-gpu-model-config    # ModelSlug, IsModelGated, compatible GPUSlugs

doctl dedicated-inference list --region nyc2 --name my-endpoint    # both filters optional
doctl dedicated-inference get <dedicated-inference-id>
doctl dedicated-inference list-accelerators <dedicated-inference-id> --slug gpu-mi300x1-192gb

# Spec-driven, JSON or YAML (⚠️ requires approval — billable GPU)
doctl dedicated-inference create --spec spec.yaml --hugging-face-token <hf-token>
doctl dedicated-inference update <dedicated-inference-id> --spec spec.yaml   # (⚠️ requires approval)

doctl dedicated-inference list-tokens <dedicated-inference-id>     # token values are NOT returned here
doctl dedicated-inference create-token <dedicated-inference-id> --token-name my-token  # (⚠️ requires approval)
doctl dedicated-inference revoke-token <dedicated-inference-id> <token-id>   # (⚠️ requires approval)
doctl dedicated-inference delete <dedicated-inference-id>   # (⚠️ requires approval — destroys all associated resources)
```

### Serverless inference

Pay-per-token calls to hosted models at `https://inference.do-ai.run`. Every subcommand takes `--model` plus a
prompt flag, or `--request <file>` for a full JSON body.

```bash
doctl serverless-inference models list            # only the models your key can reach

doctl serverless-inference chat-completions create --model <model-id> --message "Hello" --system-message "Be brief" --max-tokens 512 --temperature 0.2   # (⚠️ requires approval)
doctl serverless-inference chat-completions create --request ./chat-request.json --stream   # (⚠️ requires approval)
doctl serverless-inference messages create --model <model-id> --message "Hello" --max-tokens 256 --stream   # (⚠️ requires approval) --max-tokens defaults to 1024
doctl serverless-inference responses create --model <model-id> --input "Hello" --instructions "Be brief" --stream   # (⚠️ requires approval)
doctl serverless-inference embeddings create --model <model-id> --input "hello"   # (⚠️ requires approval)
doctl serverless-inference images create --model <model-id> --prompt "a green cube" --output cube.png --n 2   # (⚠️ requires approval) --n is 1–10

# Async fal jobs: submit, get a request ID back, then poll
doctl serverless-inference async-invoke create --model fal-ai/flux/schnell --prompt "A city at sunset" --tag env=prod   # (⚠️ requires approval)
doctl serverless-inference async-invoke create --model fal-ai/stable-audio-25/text-to-audio --prompt "Rain on a tin roof" --seconds-total 20   # (⚠️ requires approval)
doctl serverless-inference async-invoke create --model fal-ai/elevenlabs/tts/multilingual-v2 --text "Hello world"   # (⚠️ requires approval)
doctl serverless-inference async-invoke get <request-id>   # output appears only at COMPLETED or FAILED
```

## Gotchas

**doctl 2.x cannot manage agents.** Every `gradient agent` command is gone, including API keys, routes, and function routes, and nothing replaced them. The deprecation notice on `doctl gradient --help` says only three groups moved: `knowledge-base`, `inference`, and `evaluation`. Agent UUIDs still appear in `knowledge-base attach` and `detach`, `openai-key get-agents`, and `simulation-run create --agent-uuid`, but no doctl command lists them, so ask the operator for the UUID. Do not trust an exit code here: `doctl gradient agent list --help` prints the deprecation notice and exits 0.

**The hidden `gradient` group forwards some old paths and silently drops others.** `doctl gradient knowledge-base`, `scenario-set`, `scenario-library`, and `simulation-run` still resolve to their new homes. `gradient list-models`, `list-regions`, and `openai-key` do not; they print the `gradient` help instead, because they moved under `serverless-inference`. Write the canonical path every time.

**Simulation journeys are now episodes.** `list-journeys` and `get-journey` are gone; use `simulation-run list-episodes` and `get-episode`. The old names survive only as the aliases `ls-j` and `g-j`.

**There is no `evaluation preset create`.** A preset only comes into being through `doctl evaluation model-run create --preset-name <name>`, with `--preset-save-sections` choosing what goes into it. `preset` itself has `list`, `get`, and `delete`.

**`serverless-inference` authenticates against a different API than the rest of `doctl`.** Its help says to pass `--access-token`, with either a model access key or a DigitalOcean personal access token with full access and all scopes granted. `/do-ops` documents that doctl ignores `--access-token` when the context has a stored token. That was measured on core commands in 1.168, not on `serverless-inference`, so treat it as likely rather than proven here: if a model access key passed with `--access-token` seems to have no effect, the context's stored token is probably what got sent. A narrowly scoped context token fails these calls even though every other `doctl` command works.

**On `images create`, `-o` is the image file, not the output format.** The subcommand defines its own `-o, --output` as the path to write generated images, which shadows the global `-o text|json`. `-o json` there writes a file named `json`.

**Harbor's short flags collide with doctl's globals, and the help says so.** `-T` or `--task` picks a task; `-t` is doctl's access token. `-c` is doctl's config file, so a Harbor job file goes in `--job-config`. `--agent` names a harness such as `claude-code`, not a platform agent UUID, and `--model` takes a model slug or `dedicated:<endpoint>:<model>` for a dedicated inference endpoint. `--idempotency-key` defaults to a fresh random key per run, so a CI retry only deduplicates if you pass a fixed one.

**Indexing job commands take the job UUID, and `list-indexing-jobs` is account-wide.** It has no knowledge base filter, so on a busy account you get every job for every knowledge base. Get the one you care about from `doctl knowledge-base get <knowledge-base-id>`, which reports `LastIndexingJob`.

**`vector-databases tags` replaces the tag list, and `restore` returns before the restore is done.** Passing `--tag production` on a database already tagged `staging` leaves only `production`. Poll `doctl vector-databases restore-status <vector-database-id> <backup-id>` with both IDs until `Status` settles, and read the `Error` column when it does not.

**`dedicated-inference create` needs a spec file whose schema `--help` never shows.** The only flags are `--spec` and `--hugging-face-token`, and the help neither lists the fields nor links to them. Do not guess the spec keys — dump a working endpoint with `doctl dedicated-inference get <dedicated-inference-id> -o json` and edit that.
