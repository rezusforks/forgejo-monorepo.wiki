# Reference — runners

CI capacity for the instances. Runners are a **separate component** from the platform: the server polls
nothing, ships nothing, and knows runners only by their registrations. A runner anywhere with HTTPS to the
instance can serve it.

## Label taxonomy

Jobs select runners by label sets. The working taxonomy:

| Label kind | Examples | Meaning |
|---|---|---|
| platform base | `ubuntu-latest`, `ubuntu` | job container base image |
| arch | `amd64`, `arm64` | host architecture |
| accelerator | `cuda`, `gpu`, `rocm` | GPU available (via device passthrough) |
| role/size | `tiny`, `small`, `medium` | shared-runner class tiers |

A job declares `runs-on: [self-hosted, cuda]`; a runner advertises labels in its config; the scheduler matches.

## Current inventory

| Runner | Where | Labels | Notes |
|---|---|---|---|
| `tib-arch` (host, docker) | workstation | `cuda`, `gpu`, `x64` | GPU CI (rhex decode jobs); `DS4_MODEL_PATH` GGUF pre-placed on host |
| codeberg global runners | shared (codeberg.org) | `codeberg-tiny`, `codeberg-small`, `codeberg-medium`, `ubuntu` | legacy from pre-migration era; re-register against `git.rezus.cloud` as needed |
| K8s fleet (module) | cluster, DinD pods | per `var.runners` entry | `k8s-iac/modules/codeberg-runner`; runner + dind sidecar per pod, GPU via `nvidia.com/gpu`/`amd.com/gpu` requests |

(Inventory drifts; the provisioning sources of truth are the module entries and host configs, not this page.)

## The two provisioning paths

| | Host (docker) | Kubernetes (module) |
|---|---|---|
| runner process | `code.forgejo.org/forgejo/runner` container, host docker socket | `forgejo-runner` chart pod + privileged DinD sidecar |
| job containers | on the host engine | nested inside the pod |
| declared as | host `config.yaml` labels | `var.runners` entries (Terraform) |
| register/verify | [[how-to/register-a-runner]] | same, plus module apply |
| best for | GPUs, big pre-placed models/data, workstation-class | reproducible elastic capacity, platform diversity |

## Multi-platform extension (the design point)

Adding a platform — new OS base, new accelerator, new arch — is **a label + a runner entry**, never code:

1. pick/extend a label (`windows`, `rocm`, `arm64`…)
2. provision a runner advertising it (host recipe or module entry — [[how-to/register-a-runner]])
3. jobs opt in with `runs-on`

Nothing in the platform, the CLI, or the maintenance machinery changes. That is the test for "runners are
separate": a fleet change is invisible everywhere except the fleet's own declarations.

## Runner↔instance wiring facts

- Runners **poll** the instance over HTTPS: no inbound ports, no public IP needed
- Registration tokens are per scope: instance / org / repo (`/actions/runners/registration-token`)
- Actions must be enabled per repo (`has_actions: true`) for its workflows to schedule
- Big artifacts (models, datasets) live **on the runner host** and are referenced via repo *variables*
  (e.g. `DS4_MODEL_PATH`) — never downloaded per-run
