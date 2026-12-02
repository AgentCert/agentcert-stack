# LiteLLM Proxy Setup Guide

Run these commands from `agentcert-stack/litellm-setup` inside an `ace-monorepo`
checkout. The Compose file reads the monorepo-root `.env`; the Kubernetes deployment
script also reads and updates that file.

### Step 1: Get Your API Keys

1. Azure OpenAI key, endpoint, and deployment name for the default `gpt-4o` route
2. OpenAI, Gemini, or OpenRouter key for each additional provider you use
3. Langfuse keys if you want LLM traces exported

### Step 2: Configure the root environment file


```bash
test -f ../../.env || cp ../../.env.example ../../.env
# Edit ../../.env with the keys and deployment names you use.
```


### Step 3: Start LiteLLM Proxy 

#### a. Docker version

```bash
# Start LiteLLM proxy with Docker Compose
docker compose --env-file ../../.env -f docker-compose-litellm.yml up -d

# Wait for it to be ready

# Check if running
curl -fsS http://localhost:14000/health/readiness
```


#### b. Kubernetes version

For the current AgentCert standalone integration, use `./build-litellm.sh --deploy`.
It reads the monorepo-root `.env` and applies the manifests under
`agent-charts/litellm/`. The direct manifest below is a sample with placeholder
Secret values and a separate Gemini/OpenRouter model list; replace its placeholders
before applying it directly.

```bash
# Apply configuration — images are resolved from IMAGE_REGISTRY in ../../.env
# (same rule as setup.sh apply_manifest_resolved / scripts/lib/resolve_image_env.py):
#   IMAGE_REGISTRY set   -> <IMAGE_REGISTRY>/<IMAGE_MIRROR_NAMESPACE>/<public name>
#   IMAGE_REGISTRY empty -> upstream public name
python3 ../../scripts/lib/resolve_image_env.py --rewrite-manifests ../../.env \
    < litellm-deployment.yaml | kubectl apply -f -

# Check deployment
kubectl get pods -n litellm -l app=litellm-proxy

# Check logs
kubectl logs -n litellm -l app=litellm-proxy -f
```
