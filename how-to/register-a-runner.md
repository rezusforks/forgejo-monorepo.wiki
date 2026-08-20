# How-to — register a runner

**Task:** attach a Forgejo Actions runner to an instance (production `git.rezus.cloud` or a test instance),
on a host or on Kubernetes, with the right labels so jobs land where they should. The component model and the
label taxonomy live in [[reference/runners]] — read that first if you're designing a fleet; this page is the
procedure.

## 1. Enable Actions on the repo (if needed)

```console
curl -X PATCH "https://<host>/api/v1/repos/<owner>/<repo>" \
  -H "Authorization: token $TOKEN" -H "Content-Type: application/json" \
  -d '{"has_actions": true}'
```

## 2. Get a registration token

```console
curl -s "https://<host>/api/v1/repos/<owner>/<repo>/actions/runners/registration-token" \
  -H "Authorization: token $TOKEN"
```

(Instance- and org-scoped registration endpoints exist the same way — register at the scope you want the
runner to serve.)

## 3a. On a host — plain Docker

The runner polls over HTTPS — no inbound ports, no public IP. Job containers are spun on the host Docker
socket (the default `catthehacker/ubuntu:act-24.04` image):

```console
docker run -d --name <runner-name> --restart unless-stopped \
  --user "$(id -u):$(getent group docker | cut -d: -f3)" \
  -v /path/to/runner-data:/data \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e CONFIG_FILE=/data/config.yaml \
  code.forgejo.org/forgejo/runner:6.3.1 forgejo-runner daemon
```

`config.yaml` (`forgejo-runner generate-config` to create) is where you set **labels**:

```yaml
runner:
  labels:
    - "ubuntu-latest:docker://catthehacker/ubuntu:act-24.04"
    - "cuda:docker://<cuda-image>"        # GPU host
```

- **GPU hosts**: the job container needs device access — pass it via `container.options`
  (`--gpus all` / `--device=...`) in the workflow's `runs-on` mapping, or bake it into the label image.
- **Model/data paths**: big shared artifacts (e.g. `DS4_MODEL_PATH` GGUFs) are pre-placed on the runner host
  and exposed via repo *variables*, not downloaded per-run.

## 3b. On Kubernetes — the `codeberg-runner` module

The k8s-iac `modules/codeberg-runner` provisions each runner as a pod (`forgejo-runner` chart): a runner
container + a privileged **Docker-in-Docker** sidecar, so job containers run inside the pod, never on the host
engine. Runners are **entries in `var.runners`** — adding one is data, not code:

```hcl
runners = [
  { name = "rhex-gpu", labels = "cuda,gpu,amd64", gpu = "nvidia", ... },
  { name = "build-x64", labels = "ubuntu,amd64", ... },
]
```

GPU access is expressed as `nvidia.com/gpu` / `amd.com/gpu` resource requests; the registration secret and
config live in the pod spec, not in this wiki.

## 4. Verify

```console
curl -s -H "Authorization: token $TOKEN" \
  "https://<host>/api/v1/repos/<owner>/<repo>/actions/runners" | jq '.[] | {name,labels}'
```

Then run a job that targets your label:

```yaml
jobs:
  smoke:
    runs-on: [self-hosted, <your-label>]
```

Idle runners scale nowhere — register only what jobs actually target (labels nobody requests are cost without
function). See [[reference/runners]] for the current inventory.
