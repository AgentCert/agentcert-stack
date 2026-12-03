<div align="center">

# agentcert-stack

**Bootstrap kit for the LLM gateway every AgentCert workload talks to.**

This module provides a LiteLLM model registry and Docker Compose setup for local
development. Its deployment script applies the standalone Kubernetes manifests under
[`agent-charts/litellm`](../agent-charts/litellm) and synchronises the ChaosCenter
server's endpoint. The ACE platform Helm chart also has its own LiteLLM service.

![LiteLLM](https://img.shields.io/badge/LiteLLM-v1.82.0--stable-1C3D5A?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=flat-square&logo=kubernetes)
![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey?style=flat-square)

</div>

---

## Table of Contents

- [What this delivers](#what-this-delivers)
- [Repository layout](#repository-layout)
- [Models registered out of the box](#models-registered-out-of-the-box)
- [Quick start — Docker Compose (local dev)](#quick-start--docker-compose-local-dev)
- [Quick start — Kubernetes (production)](#quick-start--kubernetes-production)
- [Configuration & credentials](#configuration--credentials)
- [`build-litellm.sh` in detail](#build-litellmsh-in-detail)
- [How this relates to `agent-charts/litellm`](#how-this-relates-to-agent-chartslitellm)
- [Observability](#observability)
- [License](#license)

---

## What this delivers

A single endpoint — `http://litellm-proxy.litellm.svc.cluster.local:4000` (or
`http://localhost:14000` in Compose) — that:

- Speaks the **OpenAI Chat Completions API** so every agent and pipeline in the platform
  can use the same SDK regardless of the underlying provider.
- **Hides provider credentials** from agents. Agents authenticate with one
  `LITELLM_MASTER_KEY`; the proxy holds the real provider keys.
- **Routes by model alias** — agents request `gpt-4o`, `gemini-3-flash`, etc.; the proxy
  picks the right backend.
- Exposes the `auto-free` OpenRouter alias when its API key is configured.
- **Reports every call to Langfuse** (request, response, tokens, latency) so the
  certifier can build a trace-driven scorecard.

Agents configured to use this standalone gateway need its endpoint to be reachable.
The ACE platform chart provides another LiteLLM deployment route; configure agents
with the endpoint for the route you actually installed.

---

## Repository layout

```
agentcert-stack/
├── litellm-setup/
│   ├── docker-compose-litellm.yml    # Local dev: LiteLLM container, port 14000, health checks
│   ├── litellm_config.yaml           # Model registry + Langfuse callbacks + retry policy
│   ├── litellm-deployment.yaml       # Production K8s: Namespace + Secret + ConfigMap +
│   │                                 #                 Deployment + Service + ServiceAccount
│   ├── build-litellm.sh              # Caches the LiteLLM image; --deploy: validate + apply + sync
│   └── QUICK_START.md                # Step-by-step setup guide
├── LICENSE
└── README.md
```

The deployment script reads and updates the **monorepo root** `.env` file, not a
file under `litellm-setup/`.

---

## Models registered out of the box

From [`litellm-setup/litellm_config.yaml`](litellm-setup/litellm_config.yaml):

| Alias | Provider | Context window | Notes |
|---|---|---|---|
| `gemini-3-flash` | Google Generative Language | 1M | |
| `gemini-2.5-flash` | Google Generative Language | 1M | |
| `gemini-2.5-flash-lite` | Google Generative Language | 1M | |
| Value of `AZURE_OPENAI_DEPLOYMENT` (for example `gpt-4o`) | Azure OpenAI | 128K | Default model is `gpt-4o` in the Compose config |
| `auto-free` | OpenRouter free tier | varies | Requires an OpenRouter key |

Retry policy: **5 retries with 2 s backoff** in the Compose config. Langfuse success and failure callbacks are
enabled for every model.

---

## Quick start — Docker Compose (local dev)

```bash
cd litellm-setup

# 1. Configure ../../.env from ../../.env.example if it does not exist.
# Set LITELLM_MASTER_KEY and the keys for each provider you intend to use.

# 2. Start with the monorepo root environment file.
docker compose --env-file ../../.env -f docker-compose-litellm.yml up -d

# 3. Verify (the example model requires Azure credentials and deployment settings).
curl -fsS http://localhost:14000/health/readiness
set -a; source ../../.env; set +a
curl -s -X POST http://localhost:14000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"hello"}]}'
```

Endpoint inside the Compose network: `http://litellm-proxy:4000`. On the host:
`http://localhost:14000`. Replace `gpt-4o` in the smoke test if your
`AZURE_OPENAI_DEPLOYMENT` uses another alias.

---

## Quick start — Kubernetes (production)

Two paths:

### A — Direct `kubectl apply` (single-shot)

```bash
cd litellm-setup
# Edit litellm-deployment.yaml's Secret block with real values, then apply
# with images resolved from IMAGE_REGISTRY in the monorepo .env
# (same rule as setup.sh apply_manifest_resolved):
python3 ../../scripts/lib/resolve_image_env.py --rewrite-manifests ../../.env \
    < litellm-deployment.yaml | kubectl apply -f -
```

This creates the `litellm` namespace, the `Secret`, the `ConfigMap` (model registry +
callbacks), the `Deployment` (`litellm/litellm:v1.82.0-stable`, 512Mi/1Gi memory,
100m/500m CPU, HTTP `/health/liveliness` probes), the `ClusterIP` `Service` on `:4000`,
and the `ServiceAccount`.

This direct-apply manifest is a sample with placeholder secrets and a separate
Gemini/OpenRouter model list. It does not use the Compose config's Azure alias.
Use the script below for the current AgentCert Kubernetes integration.

### B — Driven by `build-litellm.sh` (recommended)

```bash
cd litellm-setup
./build-litellm.sh --deploy
```

Without `--deploy` the script only pulls and caches the LiteLLM image locally and
changes nothing in the cluster. With `--deploy` it reads the monorepo-root `.env`, prompts for a deployment **profile** (`azure` / `openai` /
`all`), validates that the keys for that profile are present, applies the manifests,
and — if a `litmusportal-server` deployment exists in the cluster — syncs
`http://litellm-proxy.litellm.svc.cluster.local:4000/v1` into its env so AgentCert
ChaosCenter picks it up automatically.

In-cluster endpoint after either path:

```
http://litellm-proxy.litellm.svc.cluster.local:4000
```

---

## Configuration & credentials

Required for at least one provider:

| Variable | Required for | Description |
|---|---|---|
| `LITELLM_MASTER_KEY` | Always | Admin/Auth key that agents present in `Authorization: Bearer ...` |
| `LANGFUSE_HOST` | Recommended | e.g. `https://cloud.langfuse.com` |
| `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` | Recommended | Trace ingestion |
| `AZURE_OPENAI_KEY` / `AZURE_OPENAI_ENDPOINT` | `gpt-4o` | Azure OpenAI access |
| `GEMINI_API_KEY` | Gemini aliases | Google Generative Language API key |
| `OPENROUTER_API_KEY` | `auto-free` | OpenRouter fallback |

`build-litellm.sh` validates the right subset of these depending on the profile you pick.

---

## `build-litellm.sh` in detail

A 230-line bash driver in [`litellm-setup/build-litellm.sh`](litellm-setup/build-litellm.sh).
At a glance (with `--deploy`; without it the script only resolves the image from
`.env` and caches it locally):

1. Reads the monorepo-root `.env` (and verifies the keys for the chosen profile).
2. Prompts the operator for the profile — `azure`, `openai`, or `all`.
3. Searches for a downstream `agent-charts/litellm/` directory in two locations relative
   to itself:
   ```bash
   LITELLM_DIR_DEFAULT_A="${SCRIPT_DIR}/../agent-charts/litellm"
   LITELLM_DIR_DEFAULT_B="${SCRIPT_DIR}/../../agent-charts/litellm"
   ```
4. Applies the manifests there, substituting the Azure deployment name for the
   `LITELLM_MODEL_NAME` placeholder in its ConfigMap. It creates the Secret from
   `.env` and sets the resolved image on the Deployment.
5. If `litmusportal-server` is running, patches its env to point at the freshly-deployed
   proxy DNS.
6. Writes the final image tag + profile back into the monorepo-root `.env`.

The profile controls which credentials the script validates. All profiles use the same
LiteLLM image; the script does not generate a different model list per profile.
Re-running it picks up credential changes and restarts the Deployment.

---

## How this relates to `agent-charts/litellm`

| Repo | Role |
|---|---|
| **`agentcert-stack`** *(this repo)* | Compose model registry (`litellm_config.yaml`), sample direct-apply manifest, and deployment script |
| [`agent-charts/litellm`](../agent-charts/litellm) | Kubernetes manifests consumed by the deployment script, including its own ConfigMap and `custom_callbacks.py` |

`build-litellm.sh` applies the Kubernetes manifests and replaces the Azure model-name
placeholder. It does **not** copy `litellm_config.yaml` into the Kubernetes ConfigMap;
update both model lists when changing aliases used in both deployment routes.

---

## Observability

Every LLM call routed through this proxy is logged to Langfuse with:

- Request body and response body.
- Token counts (prompt / completion / total).
- Latency.
- Per-callback metadata stamped by the [`agent-sidecar`](../agent-sidecar) — `agent_id`,
  `experiment_id`, `experiment_run_id`, `workflow_name`, `scan_id`.

That trace stream is the input the [`certifier`](../certifier) Phase-0+1 pipeline
consumes when generating a certification report.

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
