# Quali blueprints for SUSE AI Factory

[Quali Torque](https://www.quali.com) is an environment-as-a-service platform:
it turns infrastructure code into governed, self-service environments. This
folder holds Quali's SUSE AI Factory blueprints. Support for them is provided
by Quali, not by SUSE.

| Blueprint | What it installs |
|---|---|
| Quali Torque AI on SUSE AI Factory (Ollama, GPU) (`quali-torque-ai`) | **Ollama** from the SUSE Application Collection, serving a chat model and an embedding model on one NVIDIA GPU, plus the **Quali Torque agent**. With both in place, you point Torque's *in-network AI model* feature at the Ollama endpoint, and Torque's AI assistant answers from the model on this cluster. |

## Quali Torque AI on SUSE AI Factory (Ollama, GPU)

Blueprint CR: [`blueprints/quali-torque-ai-1.0.0.yaml`](blueprints/quali-torque-ai-1.0.0.yaml)

### How it works

```
Torque AI assistant (Torque cloud)
        │  prompts and completions, relayed through the agent tunnel
        ▼
Torque agent  ── its own namespace (from Torque's values) ── this cluster
        │  http://ollama.<workload-namespace>.svc.cluster.local:11434/v1
        ▼
Ollama        ── the AIWorkload's namespace ────────────── this cluster
   qwen2.5:7b (chat), nomic-embed-text (embeddings)
```

Torque accounts can register an **AI model connection**: any OpenAI-compatible
endpoint, optionally reachable only through a named Torque agent. When the
connection names an agent, Torque's AI service sends each request through
Torque's cloud to that agent, which calls the in-cluster endpoint and streams
the reply back. The model and its replies stay on the cluster; only the agent
tunnel to Torque carries them. Accounts with no connection keep using Torque's
built-in models.

| Component | Chart | Namespace | Role |
|---|---|---|---|
| `ollama` | `ollama` 1.95.0, Application Collection | the AIWorkload's target namespace | Serves `qwen2.5:7b` for chat and `nomic-embed-text` for embeddings on the OpenAI-compatible API, port 11434, 30Gi PVC for the model store |
| `torque-agent-chart` | `torque-agent-chart`, Quali on Docker Hub | release in the AIWorkload's namespace; the agent runs in the namespace named in Torque's values file | The Torque Kubernetes agent: registers this cluster with your Torque account and relays model calls |

The agent chart creates its own namespaces (agent, runners, curate runners)
and cluster-scoped RBAC, all named in the values file Torque generates. The
blueprint pins none of them, so it works with any Torque brand: Torque names
the default agent namespace after its brand (`torque-agents` on
portal.qtorque.io, `stackautomation-agents` on Stack Automation).

**One Torque agent per cluster.** Fleet installs with *take ownership*, so an
agent whose namespaces match an existing agent's takes them over, and
uninstalling it deletes them, breaking the other agent. We reproduced this on
a lab cluster. If the cluster already runs a Torque agent, clear the
`torque-agent-chart` component's *Include* box in the install wizard and
register the model connection against the existing agent instead.

### Prerequisites (on the target cluster and in Torque)

1. **SUSE AI Factory** with Application Collection credentials configured, a
   default `StorageClass`, and one free NVIDIA GPU (about 6 GB of memory) with
   the NVIDIA GPU operator installed as SUSE AI Factory's deployment guide
   describes. Outbound access from the cluster to your Torque
   URL, to Docker Hub (agent image) and to `registry.ollama.ai` (Ollama pulls
   the models at first start; an air-gapped cluster needs them pre-loaded).
2. **Quali's chart repository**, added once per cluster. In the AI Factory UI:
   *Settings > Repositories > Add Repository*, name `quali`, type **OCI**, URL
   `oci://registry-1.docker.io/quali/torque-agent-chart`, then *Apply*. Or:
   ```shell
   kubectl -n aif-operator patch settings.ai-factory.suse.com settings \
     --type=json -p '[{"op":"add","path":"/spec/customRepos/-",
     "value":{"name":"quali","type":"oci",
     "url":"oci://registry-1.docker.io/quali/torque-agent-chart"}}]'
   ```
   The URL ends at the chart, not at the organization: Docker Hub does not
   let Rancher list an organization anonymously, and AI Factory resolves a
   chart-level URL correctly.
3. **A Torque account** where you can add agents and manage AI model
   connections (capability `MANAGE_AI_MODEL_CONNECTIONS`).

### 1. Add the agent in Torque and download its values

Skip this step if the cluster already runs a Torque agent; use that agent.

In Torque: *Agents > Add Agent > Kubernetes*, deployment method **Helm**. Name
the agent (for example `suse-aif`), keep or choose its namespaces, and
download the generated `values.yaml`. Keep it private: it holds the agent's
cluster token.

Correct two values in that file before installing:

- `deployment.resources.limits`: raise to at least `cpu: 500m` and
  `memory: 512Mi`. Torque generates `100m` / `200Mi`, and with that CPU limit
  the agent exits at start with *"server did not complete the HTTP/2
  handshake"*. Measured on a lab cluster: with 100m the agent crashed twice
  and stayed *tentative*; with 500m it was *Active* within 30 seconds.
- `deployment.image.tag`: relaying model calls needs agent image
  `2.0.39404467957` (2026-10-20) or newer. If your Torque generated an older
  tag, set it to `2.0.44759463909`. Older agents connect, but Torque's
  connection test answers `AI_CONNECTION_TEST_AGENT_UNAVAILABLE`.

With the API (long token in `TORQUE_TOKEN`):

```shell
TORQUE_URL=https://portal.qtorque.io   # your Torque URL
# 1a. the agent record
curl -s -X POST "$TORQUE_URL/api/settings/agents" \
  -H "Authorization: Bearer $TORQUE_TOKEN" -H "Content-Type: application/json" \
  -d '{"service_type":"k8s","service_name":"suse-aif",
       "details":{"type":"K8S_UNMANAGED","agent_namespace":"torque-agents",
         "runners_infra_details":{"runner_namespace":"torque-runners",
           "runner_service_account":"torque-deployer","create_cluster_admin_sa":false}}}'
# 1b. the values file (token and fileName come back from this call)
curl -s -X POST "$TORQUE_URL/api/settings/executionhosts/deployment/url" \
  -H "Authorization: Bearer $TORQUE_TOKEN" -H "Content-Type: application/json" \
  -d '{"host_type":"k8s","host_name":"suse-aif",
       "details":{"type":"GenericK8S","helm_deployment":true,
         "include_agent_deployment":true,"sandbox_namespaces":["torque-runners"]}}'
curl -s -o values.yaml "$TORQUE_URL/api/settings/executionhosts/deployment/<token>/values.yaml"
```

### 2. Install the blueprint

In the AI Factory UI, open *Blueprints*, pick **Quali Torque AI on SUSE AI
Factory (Ollama, GPU)** and *Install*. On the *Configuration* step open the
`torque-agent-chart` component's YAML and **replace its whole values block
with your corrected `values.yaml`** from step 1, or clear its *Include* box if
you are reusing an existing agent. Leave `ollama` as it is, or change the
models under `ollama.models`. AI Factory keeps component values in plain text
in the AIWorkload and its Fleet objects, so the agent's cluster token is
readable by anyone who can read those; restrict access to them accordingly. Note the target namespace the wizard proposes
(for example `quali-torque-ai-k3x9q2a`): the model endpoint lives there.

The agent starts first (small image), then Ollama pulls its image and the
two models (a few GB) on first start. The AIWorkload shows *Running* when
both are up. The agent appears as **Active** on Torque's *Agents* page.

From the command line instead, apply an `AIWorkload` with the agent values
under `componentValues` (`componentName: torque-agent-chart`).

### 3. Register the model with Torque

Point Torque at the endpoint, through the agent. `credential_name` is
omitted because Ollama needs no key.

```shell
NS=<workload-namespace>   # the namespace from step 2
curl -s -X PUT "$TORQUE_URL/api/settings/ai_model_connections" \
  -H "Authorization: Bearer $TORQUE_TOKEN" -H "Content-Type: application/json" \
  -d "{\"name\":\"suse-aif-ollama\",
       \"upstream_url\":\"http://ollama.$NS.svc.cluster.local:11434/v1\",
       \"agent_name\":\"suse-aif\",
       \"is_default\":true,
       \"model\":\"qwen2.5:7b\",
       \"available_models\":[\"qwen2.5:7b\"],
       \"embedding_model\":\"nomic-embed-text\",
       \"api_style\":\"chat_completions\"}"
```

Torque probes the endpoint (`GET /models`, then a chat completion) before it
saves. `POST .../ai_model_connections/test` with the same body runs the probe
without saving.

### 4. Use it

Your Torque deployment must include in-network AI model support in its AI
service as well as its API (releases from November 2026 on). On a Torque
whose AI service predates it, the connection saves and tests fine but the
assistant keeps answering from Torque's built-in models.

Open the **Torque AI** assistant in Torque. Its model picker lists
`qwen2.5:7b` from the connection, and every answer now comes from the Ollama
on this cluster. Only the Torque AI assistant uses in-network connections;
Torque's older built-in AI features (blueprint generation, auto
descriptions, log insights) keep using the provider configured in the
account's AI settings.

### Customization

- **Models.** Edit `ollama.models.pull` and `run`. Keep `embedding_model` in
  the Torque connection in sync; without one, Torque's search falls back to
  keyword matching.
- **GPU.** The Ollama component requests one NVIDIA GPU (`ollama.gpu`), using
  the same settings as SUSE's documented Ollama GPU example. With no free GPU
  the pod stays *Pending*. qwen2.5:7b needs about 6 GB of GPU memory; on a
  smaller GPU Ollama runs part of it on CPU, more slowly. To run on CPU only,
  set `ollama.gpu.enabled: false` and choose a smaller model such as
  `qwen2.5:3b`; expect slow first answers, because Torque's assistant sends a
  long prompt. A vLLM variant is a natural sibling blueprint; it is not
  included yet. Quali has tested this blueprint end to end on a CPU cluster;
  the GPU settings follow SUSE's example but have not yet been run on GPU
  hardware by Quali.
- **Another Torque deployment.** The values Torque generates already carry
  the right `torque.serverUrl` for your Torque; nothing in the blueprint
  hard-codes it once the values block is replaced.

### Cleanup

1. Delete the AI model connection in Torque:
   `DELETE $TORQUE_URL/api/settings/ai_model_connections/suse-aif-ollama`.
2. Delete the AIWorkload in the AI Factory UI (or `kubectl delete aiworkload`).
   This removes Ollama, its PVC and the agent's Helm release.
   Uninstalling also deletes the namespaces the agent chart created.
3. Delete the agent in Torque (*Agents* page, or
   `DELETE $TORQUE_URL/api/settings/agents?service_name=<agent name>`).

## Support

Quali maintains this folder. This is a partner blueprint, not a
SUSE-supported product. For questions and issues, open an issue in this
repository and mention the maintainer, GitHub user
[nahumtimerman](https://github.com/nahumtimerman), Quali.
