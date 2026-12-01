# Kubernetes AI Monitoring

*[Version française](README.fr.md)*

An AI assistant that answers natural-language questions about the health of a Kubernetes cluster:
"How healthy is my cluster?", "What is happening with this pod?", "What is the root cause?".

Built as a proof of concept for the CloudSys course (MSE, HES-SO), project 5, group 19, inspired by a use case
from the Geneva University Hospitals (HUG). It covers the full pipeline, from data collection to the AI's answer.

**Highlights**

- Correct diagnosis in **6 out of 6** test scenarios (crash loop, out-of-memory, missing image, healthy cluster)
- Runs locally on minikube or on **AWS EC2**, installed with a single idempotent script
- LLM: **Amazon Nova Lite on AWS Bedrock** (or a local Qwen model through Ollama)
- Read-only by design: the agent's Kubernetes service account can only read the cluster

## Architecture

Everything runs **inside the Kubernetes cluster**, on a laptop (minikube) or on an **AWS EC2** instance.
Only the language model is an AWS managed service.

```
                         ┌──────────────── Kubernetes cluster (namespace monitoring) ───────────────┐
User ──> Open WebUI ──> FastAPI agent ──> Prometheus   (metrics: CPU, memory, disk, restarts)
                         │         │        ├─> Loki         (logs, collected by Alloy)
                         │         │        │     └─> Garage (S3-compatible object storage)
                         │         │        └─> Kubernetes API (current state: nodes, pods, events)
                         │         │
User ──> Grafana (dashboards)      │
                         └─────────│────────────────────────────────────────────────────────────────┘
                                   └──> AWS Bedrock: Amazon Nova Lite (temperature 0) ──> diagnosis
```

The agent gathers evidence, splits it into **current state** (`now`) and **recent history** (`history`,
with the age of each event), then asks the model to write a diagnosis based only on that evidence.

## Use cases

| Use case | Example question |
|---|---|
| Cluster and node health (CPU, memory, disk, pods per namespace) | `How healthy is my cluster?` |
| Pods in a namespace, with their resources | `Show the pods in namespace ai-testing` |
| Pod investigation | `Investigate pod <name> in namespace <namespace>` |
| Root-cause analysis | `Root-cause analysis of pod <name> in namespace <namespace>` |

## Results

The agent was tested against three deliberately broken applications (`tests/test-pannes.yaml`),
each with a known cause:

| Question | Ground truth | Agent's answer | Result |
|---|---|---|---|
| `How healthy is my cluster?` (no faults) | Healthy cluster | HEALTHY, with CPU, memory, disk and pods per namespace; old alerts recognised as resolved | ✅ |
| `How healthy is my cluster?` (with faults) | 3 failing pods | UNHEALTHY, listing the 3 pods and their failure | ✅ |
| `Show the pods in namespace ai-testing` | 3 failing pods | The 3 pods, their status and restart counts | ✅ |
| Root cause of `crash-app` | Database connection refused | "database connection refused (postgres:5432)", read from the logs before the crash | ✅ |
| Root cause of `memory-app` | 100 MB used with a 32 MiB limit | OOMKilled, 32Mi limit exceeded | ✅ |
| Root cause of `image-app` | Image does not exist | "nginx:9.99-does-not-exist does not exist" | ✅ |

**Lessons learned.** With the earlier local model (Qwen 2.5 3B), answers took 1 to 5 minutes and sometimes
confused past alerts with current problems. Sorting evidence into "now" and "history" is now done in the
agent's code, before calling the model, which fixed this. The agent still sometimes suggests commands that
modify the cluster (`kubectl delete pod`); these are only suggestions, since the agent itself can only read.

## Getting started (Windows, minikube)

Requirements: **8 GB of RAM**, **Docker Desktop** with an up-to-date WSL 2 (`wsl --update`), and:

```powershell
winget install Git.Git
winget install Kubernetes.minikube
winget install Kubernetes.kubectl
winget install Helm.Helm
```

Reopen PowerShell, set **your own** AWS credentials (never commit them), then run the script:

```powershell
git clone https://github.com/indianaBerney/k8s-ai-monitoring.git
cd k8s-ai-monitoring
$env:AWS_ACCESS_KEY_ID = "<your key>"
$env:AWS_SECRET_ACCESS_KEY = "<your secret key>"
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

The first install takes 30 to 60 minutes (image downloads). The script is idempotent: it only does what
is missing, and it is also the command to **restart everything**.

```powershell
# Without an AWS account: local Qwen model through Ollama (slow without a GPU)
powershell -ExecutionPolicy Bypass -File .\setup.ps1 -Provider ollama

# AWS region: us-east-1 by default. For Europe (Frankfurt), for example:
$env:AWS_REGION = "eu-central-1"; $env:BEDROCK_MODEL_ID = "eu.amazon.nova-lite-v1:0"
```

## Deploying on AWS EC2

See **[docs/deploiement-aws.md](docs/deploiement-aws.md)** (in French): IAM role for Bedrock, instance creation,
running `setup.sh`, SSH tunnel access, and cleaning up resources.

Deployed on 1 November 2026 in the course's AWS account: region **us-east-1**, one **t3.xlarge** instance
(Ubuntu 24.04), IAM role `k8s-agent-bedrock-groupe19` restricted to Nova Lite. The demo was recorded,
then the instance was deleted to stop costs.

## Usage

1. Open http://localhost:8081 and create the admin account (first time only).
2. New chat > model **k8s-agent**: the connection to the agent is already configured.

Agent endpoints (http://localhost:8001):

| Endpoint | Purpose |
|---|---|
| `/health` | Agent is up, and which model it uses |
| `/health/sources` | Can the agent reach Prometheus, Loki and the Kubernetes API? |
| `/v1/models` | List models (API key required) |
| `/v1/chat/completions` | Ask a question (API key required, OpenAI-compatible) |

Grafana (optional): `kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80`,
then http://localhost:3000.

To reproduce the tests: `kubectl apply -f tests/test-pannes.yaml`, then ask the agent for a root-cause
analysis of each pod. Clean up with `kubectl delete namespace ai-testing`.

## Design choices

- **Storage.** Prometheus keeps metrics on disk (2 days). Loki stores logs in **Garage**, an open-source
  S3-compatible object store, instead of MinIO (whose community edition is no longer distributed).
  Prometheus is used instead of Mimir: same query language (PromQL), lighter for a proof of concept.
- **Security.** No secrets in Git: Garage keys, the agent's API key and AWS keys are Kubernetes Secrets created
  by the script. On EC2, the agent uses the instance's **IAM role**, so no AWS keys are copied. The agent requires
  an API key and has a read-only ClusterRole. On EC2, only the SSH port is open; Open WebUI and the agent
  are reached through an SSH tunnel.

## Repository layout

| Path | Purpose |
|---|---|
| `setup.ps1` / `setup.sh` | Install and start everything on Windows (minikube) / Linux and AWS EC2 |
| `helm/` | Prometheus + Grafana, Loki (backed by Garage) and Alloy (log collection) configuration |
| `k8s/` | Garage, the agent (Deployment, Service, read-only RBAC) and Open WebUI |
| `agent/sources.py` | Access to Prometheus, Loki and the Kubernetes API |
| `agent/evidence.py` | Gathers evidence for each use case |
| `agent/agent.py` | Picks the use case from the question |
| `agent/llm.py` | Sends the question and evidence to the model (Bedrock or Ollama) |
| `agent/api.py` | OpenAI-compatible API used by Open WebUI |
| `tests/test-pannes.yaml` | Broken applications used for evaluation |

## Known limitations

- AI diagnoses can be wrong: always verify with `kubectl`. Missing data is never proof of good health.
- Cluster data (state, log excerpts) is sent to AWS Bedrock. For real hospital data, this would need approval
  and a European region (`eu-central-1`).
- Single node, and Garage without replication: fine for a proof of concept, not for production.
- Traces are not covered.

## Credits

Developed by group 19 for the CloudSys course, with help from an AI assistant for the code.
