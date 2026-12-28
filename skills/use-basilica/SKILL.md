---
name: use-basilica
description: Operate Templar (formerly Basilica) with the tplr CLI or Python SDK. Use for authentication, funding, GPU or CPU rentals, serverless deployments, Tau, distributed PyTorch or NCCL training, inference, usage checks and cleanup in terminals, notebooks or CI.
---

# Templar operations

Use the [Templar CLI or Python SDK](https://docs.tplr.ai/introduction/installation)
for work the user has authorized. Check access before provisioning, and make
cost-bearing actions explicit. Keep credentials in the user's secret store
and out of prompts, command history and logs.

## Important Rules

### Rental Startup

Follow this rule before starting rentals. First list offerings with JSON
discovery, select an explicit offering ID, then start the rental with
`--offering-id`.

Choose `gpu_offerings[].id` or `cpu_offerings[].id`; spot vs on-demand is a
property of the selected offering. Do not combine `--offering-id` with
positional GPU filters, `--compute`, `--gpu-count`, `--spot`, `--region`,
`--interconnect`, or Bourse-only options.

## Control Plane Routing

- Use the CLI for interactive operator workflows: login, funding, discovery,
  rentals, SSH, copy/exec, serverless deploys, inference templates, share
  tokens, and cleanup.
- Use the Python SDK for repeatable automation, notebooks, CI, generated code,
  concurrent orchestration, programmatic deploys, usage history, and
  distributed PyTorch/NCCL training.
  Install it with `pip install tplr-sdk` and import it as `tplr`. Version
  0.38.0 renamed `basilica-sdk` to `tplr-sdk`, `BasilicaClient` to
  `TemplarClient` and `BasilicaError` to `TemplarError`. The previous
  import and class names remain available as deprecated aliases.
- Prefer direct rentals when the workload needs SSH, custom system setup,
  persistent rented hosts, manual model warmup, or very large models.
- Prefer serverless deploys when the user wants a public HTTP service,
  inference endpoint, hosted app URL, or short-lived demo.
- Fund with a card from the CLI (`tplr fund --usd <amount>`) or the SDK
  (`client.create_card_purchase(<amount>)`, tplr-sdk 0.38.0 or newer). Crypto
  deposits are no longer accepted.
- Untrusted or agent-generated code that must run isolated (agent tools, RL
  rollouts, test runs) goes to sandboxes (beta): `tplr sandbox` /
  `client.sandboxes`. They need `TPLR_EXPERIMENTAL_SANDBOX=1` at login and
  `TPLR_SANDBOX_DOMAIN`.

## Safety Rules

Treat these as cost-bearing actions and confirm intent unless the user already
asked to create resources:

```bash
tplr up ...
tplr deploy ...
tplr deploy vllm ...
tplr deploy sglang ...
tplr deploy tau ...
tplr train up ...
```

SDK equivalents are also cost-bearing: `deploy()`, `deploy_vllm()`,
`deploy_sglang()`, `start_rental()`, `start_secure_cloud_rental()`,
`start_cpu_rental()`, `@tplr.deployment`, and `@tplr.distributed`.

Before creating resources, prefer read-mostly checks:

```bash
tplr balance
tplr ls
tplr ps
tplr deploy ls
tplr train ps
```

Use cleanup-friendly defaults:

- Add `--ttl` for CLI deploys and `ttl_seconds=` for SDK deploys unless the
  user explicitly wants persistence.
- State whether a resource will persist after the task.
- Tear down rentals with `tplr down <rental-id>` and deployments with
  `tplr deploy delete <name>` when finished unless the user asked to keep
  them.
- Use `tplr deploy delete`, not stale `basilica deployments delete`.
- `tplr sandbox create` / `client.sandboxes.create` is chargeable until
  deleted or its TTL ends: always set a TTL and delete in a `trap`/`finally`.
  Never guess the sandbox domain, and never pass a sandbox token on argv or in
  a URL.

Deployments are public by default. Use `--private` in the CLI or `public=False`
in SDK deploys when access should be gated.

## Install And Auth

Install the CLI:

```bash
curl -sSL https://tplr.ai/install.sh | bash
```

Interactive login:

```bash
tplr login
```

The user signs in themselves. If they sign up with an email address, it must be
one they can open; never invent a placeholder address for them.

Headless shells, SSH boxes, containers, or remote terminals:

```bash
tplr login --device-code
```

For SDK, CI or notebook access, follow the [authentication guide](https://docs.tplr.ai/introduction/authentication). Have the user configure `TPLR_API_TOKEN` through their secret manager if needed.

The command used to be `basilica` (short alias `bs`). Both still work as
aliases of `tplr` when installed by the official installer, so older scripts keep
running; use `tplr` in anything new.

## Output And Parsing

Use JSON for automation where the command supports it:

```bash
tplr --json balance
tplr --json ls
tplr --json ps
tplr --json deploy status my-app
tplr --json train ps
```

Use plain output for human-facing summaries. If a command lacks JSON or returns
a staged/unavailable feature, fall back to the SDK or a read command that
exposes the needed state.

## Account And Funding

Crypto deposits are no longer accepted. Never tell a user to send funds to an old deposit
address, including one issued earlier: it will not be credited automatically.

Buy credits with a card using `tplr fund --usd <amount>` (whole US dollars,
$10 to $5,000). It opens a Stripe checkout page and waits for the payment. For
automation, `tplr --json fund --usd <amount>` or SDK
`create_card_purchase(<amount>)` returns a `checkout_url`; give it to the user
to pay, and never enter card details for them. This is a cost-bearing action:
confirm the amount first.

Use `tplr fund list` for payment history. Use SDK `get_card_purchase(id)`
to see whether a purchase is `completed`, and `get_balance()` and
`list_usage_history()` for programmatic balance and spend/usage checks. If a
create call fails or times out, check `list_card_purchases()` for a `pending`
purchase for the same amount and use its `checkout_url` before creating another.

The SDK card purchase methods need tplr-sdk 0.38.0 or newer. If the
installed SDK has no `create_card_purchase`, use
`tplr --json fund --usd <amount>`.

For exact flags, run:

```bash
tplr balance --help
tplr fund --help
tplr fund list --help
tplr tokens --help
```

## Rentals

### Discover Capacity

Use `tplr ls` for capacity discovery. Use JSON when selecting an offering
for automation, and prefer explicit `--compute citadel` or `--compute bourse`
when the source matters.

```bash
tplr --json ls --compute citadel
```

For filters and output options, run:

```bash
tplr ls --help
```

### Start A Rental

```bash
tplr --json ls --compute citadel
tplr up --offering-id <offering-id> --name <name> --detach
```

Interactive or Bourse-style filtered rentals can use target filters:

```bash
tplr ssh-keys list
tplr ssh-keys add
tplr up h100 --gpu-count 1 --compute bourse
```

For exact startup flags, run:

```bash
tplr up --help
tplr ssh-keys --help
```

### Operate A Rental

Use `tplr ps` to find active rentals before operating on one. For exact
flags, run the command-specific help:

```bash
tplr ps --help
tplr status --help
tplr logs --help
tplr ssh --help
tplr exec --help
tplr cp --help
tplr restart --help
```

### Clean Up And Volumes

Use `tplr down <rental-id>` for rental cleanup. Volumes must match provider
and region, and should be deleted when no longer needed.

```bash
tplr down --help
tplr volumes --help
```

### SDK Rental Automation

```python
from tplr import TemplarClient

client = TemplarClient()
key = client.get_ssh_key() or client.register_ssh_key("agent-key")
offerings = client.list_secure_cloud_gpus()
offering = sorted(offerings, key=lambda o: float(o.hourly_rate))[0]
rental = client.start_secure_cloud_rental(
    offering_id=offering.id,
    ssh_public_key_id=key.id,
)
print(rental.ssh_command)
```

## Serverless Deployments

Use CLI deploys for quick services, hosted URLs, container images, and
inference-style endpoints. Add `--ttl` unless the user explicitly wants the
deployment to persist.

```bash
tplr deploy my_api.py --name my-api --port 8000 --pip fastapi uvicorn --ttl 600
```

For exact deployment, management, private access, storage, GPU, and health-check
flags, run:

```bash
tplr deploy --help
tplr deploy ls --help
tplr deploy status --help
tplr deploy logs --help
tplr deploy scale --help
tplr deploy restart --help
tplr deploy delete --help
tplr deploy share-token --help
```

Private deployments require `--private`; share tokens are managed under
`tplr deploy share-token`.

```bash
tplr deploy my_api.py --name private-app --port 8000 --private --ttl 600
```

SDK high-level deploy:

```python
from tplr import TemplarClient

client = TemplarClient()
deployment = client.deploy(
    name="hello-api",
    source="app.py",
    port=8000,
    pip_packages=["fastapi", "uvicorn"],
    ttl_seconds=600,
)
print(deployment.url)
print(deployment.logs(tail=100))
deployment.delete()
```

SDK deployment notes:

- `deploy()` blocks until readiness and returns a `Deployment` with `url`,
  `status()`, `logs()`, `refresh()`, and `delete()`.
- Use `deploy_async()` and async methods for concurrent orchestration.
- Use `@tplr.deployment(...)` when a decorator interface fits the calling
  code better than `client.deploy(...)`.
- Use `create_deployment()` only when the high-level `deploy()` surface lacks
  needed control.
- For failure details, `client.get_deployment(name).message` may be more direct
  than the high-level wrapper.

Compact decorator shape:

```python
import tplr

@tplr.deployment(
    name="hello-fastapi",
    port=8000,
    pip_packages=["fastapi", "uvicorn"],
    ttl_seconds=600,
)
def serve():
    from fastapi import FastAPI
    import uvicorn

    app = FastAPI()
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Inference Templates

CLI:

```bash
tplr deploy vllm Qwen/Qwen2.5-0.5B-Instruct --name my-vllm --ttl 3600
tplr deploy sglang Qwen/Qwen2.5-0.5B-Instruct --name my-sglang --ttl 3600
```

For exact model server flags, run:

```bash
tplr deploy vllm --help
tplr deploy sglang --help
```

SDK:

```python
from tplr import TemplarClient

client = TemplarClient()
deployment = client.deploy_vllm(
    model="Qwen/Qwen2.5-0.5B-Instruct",
    name="my-vllm",
    ttl_seconds=3600,
)
print(f"{deployment.url}/v1/chat/completions")
```

For very large models, rentals may be a better first choice when the workload
needs manual control, custom setup, or warmup longer than deployment health
checks tolerate.

## Tau

```bash
tplr deploy tau --ttl 3600
```

For exact agent flags, run:

```bash
tplr deploy tau --help
```

## Distributed Training

For Python DDP, DiLoCo, FSDP, or NCCL collective workloads, prefer the
`@tplr.distributed` SDK surface. The same entry point also supports BYO
launchers with `command=[...]`.

Compact decorator shape:

```python
import tplr
from tplr import ProviderFilter, WorldSize

@tplr.distributed(
    name="dlc-demo",
    image="ghcr.io/templar-labs/basilica/basilica-distributed-trainer:latest",
    world_size=WorldSize(min=2, target=4, max=4),
    gpu_count=1,
    gpu_models=["A100"],
    provider_filter=ProviderFilter(include=["<availability-zone-root>"]),
    topology_spread="pack",
    bench=True,
)
def train():
    import torch.distributed as dist

    dist.init_process_group(backend="nccl")
    dist.destroy_process_group()

with train() as training:
    training.wait_until_complete(timeout=1800)
    print(training.bench)
```

Distributed rules:

- Use `with training:` for mid-run orchestration and auto-cleanup.
- `bench=True` opts in to the per-job NCCL bandwidth probe. Read the result via
  `training.bench`; `None` means no measurement.
- Do not use removed legacy SDK symbols:
  `client.deploy_distributed_managed(...)`, `bench="on-start"`,
  `training.bench_status`, or `training.wait_until_bench_complete()`.
- Use CLI `tplr train` for command-launched distributed jobs.
- CLI-side launches are BYO-launcher only; local Python source shipping is an
  SDK decorator feature.

```bash
tplr train up \
  dlc-demo \
  --image ghcr.io/templar-labs/basilica/basilica-distributed-trainer:latest \
  --command 'torchrun --rdzv-backend=etcd --rdzv-endpoint=$TPLR_RDZV_ENDPOINT --rdzv-id=$TPLR_RDZV_ID --nnodes=$TPLR_WORLD_TARGET --nproc-per-node=$TPLR_GPUS_PER_POD /workspace/train.py' \
  --world-size 2:4:4 \
  --gpu-count 1 \
  --gpu-model A100 \
  --provider <availability-zone-root> \
  --topology-spread pack \
  --bench on-start \
  --ttl-seconds 3600

tplr train ps
tplr train ls
tplr train logs <name> --tail 100
tplr train events <name>
tplr train bench <name>
tplr train scale <name> --target 3
tplr train down <name>
```

For exact training flags and lifecycle commands, run:

```bash
tplr train --help
tplr train up --help
tplr train logs --help
tplr train bench --help
tplr train down --help
```

## Sandboxes (beta)

### Preconditions

Check all three before creating anything:

```bash
export TPLR_EXPERIMENTAL_SANDBOX=1          # CLI beta gate
tplr logout && tplr login              # login now carries sandboxes:read/write
export TPLR_SANDBOX_DOMAIN=<sandbox domain of the deployment>
tplr balance                                # sandboxes are billed while they exist
```

- Never guess the sandbox domain. If the user has not given it, ask. Clients
  refuse to send a token to any host other than `<sandbox id>.<domain>`.
- A `403` / `AuthorizationError` means the login or API token lacks the
  sandbox scopes: log out and in again with the flag set.
- `402` / `InsufficientBalanceError`: fund first (`tplr fund --usd <amount>`).
- `sandboxes_disabled`: the feature is off for this account or deployment.

### CLI

```bash
ID=$(tplr --json sandbox create --ttl 900 --wait | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')
tplr sandbox exec "$ID" -- python3 -c 'print(1)'      # argv, no shell
tplr sandbox exec "$ID" --shell 'cd /workspace && make test'
printf 'input' | tplr sandbox exec "$ID" --stdin -- cat
tplr sandbox cp ./file.py "$ID:/workspace/"
tplr sandbox cp "$ID:/workspace/out.json" ./out.json
tplr sandbox delete "$ID" --yes
```

- `exec` returns the remote exit status (124 on timeout, 128+N on signal N).
- `shell` is line-based with no TTY; do not run full-screen programs.
- Never pass a token on the command line. `tplr sandbox token` prints
  one only for a client the user is building; treat it as a password.

### Python SDK

```python
client = TemplarClient()
sb = await client.sandboxes.create(ttl_seconds=900, job_id=run_id, wait=True)
async with await client.sandboxes.connect(sb.id) as session:
    result = await session.run(["python3", "-c", code], timeout=60, merge_output=True)
    # result.ok, result.exit_code, result.output_text, result.exited.truncated
await client.sandboxes.delete(sb.id)
```

- Blocking code: `client.sandboxes.sync` (same methods).
- Many episodes: one sandbox each, a shared `job_id`, and
  `delete_by_job(job_id)` in a `finally`. Pass `idempotency_key` so a
  retried create does not create a second sandbox.
- A session runs at most 16 long-running ops at once.
- Catch `SandboxOperationError` (`.code`), `SandboxDisconnected`,
  `SandboxNotFound`; all derive from `TemplarError`.

### Cost and cleanup rules

- `create` is chargeable. Always set `--ttl` / `ttl_seconds` to the
  shortest useful value, and always delete when done (`trap` in shell,
  `finally` in Python).
- Default network is `none` (no egress, not even DNS). Ask before using
  `--network internet`.
- Copy results out before the TTL ends; everything inside is deleted.

## SDK Utilities

```python
from tplr import TemplarClient

client = TemplarClient()
print(client.health_check().status)
print(client.get_balance())
print(client.list_usage_history(limit=20, offset=0))

for deployment in client.list():
    print(deployment.name, deployment.state)
```

## Agent Skills Maintenance

Install or update Templar agent skills:

```bash
tplr skills install
```

`tplr skills install` installs public user-facing skills from the Templar
skills repository. It does not install internal developer-only repo skills.
For exact install targets and confirmation flags, run:

```bash
tplr skills --help
tplr skills install --help
tplr skills uninstall --help
```
