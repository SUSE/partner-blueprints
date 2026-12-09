# Quali blueprints for SUSE AI Factory

This folder holds Quali's blueprints for SUSE AI Factory. They are partner
blueprints: support for them is provided by Quali, not by SUSE (see
[Support](#support)).

## Overview

[Quali Torque](https://www.quali.com) is an environment-as-a-service platform:
it turns infrastructure code into governed, self-service environments that
teams can launch, manage and tear down on demand.

**Torque Copilot** is Torque's built-in AI assistant. It lets users work with
Torque in natural language, and by default it runs on AI models that Torque
provides. Many organizations, however, need to control which model handles
their data, whether for privacy, compliance, cost, or simply to use a model
they already run. For them, Torque supports **bringing your own AI model**: a
Torque account can register its own OpenAI-compatible model endpoint as an
*AI model connection*, and Torque Copilot then answers from that model instead
of Torque's built-in ones.

That is the motivation for this integration. The blueprint gives you a
ready-to-use model of your own in a single install: it deploys a model server
on your SUSE AI Factory cluster and connects it to your Torque account, so
Torque Copilot runs on a model that you host and control. Prompts and
completions travel only between Torque and your cluster and never reach a
third-party model provider.

### About the Torque Agent

The **Torque Agent** is not an AI agent and has no AI capabilities of its own.
It is Torque's standard way to execute automation on the customer's premises:
a lightweight service that runs inside your Kubernetes cluster, opens an
outbound connection to your Torque account, and carries out the work Torque
orchestrates there, such as launching the runners that deploy and manage
environments. Because the connection is outbound, Torque can reach resources
inside your network without exposing them.

In this blueprint, the Torque Agent provides the secure path between Torque
and the model: Torque relays each Torque Copilot request through the Torque
Agent to the model endpoint inside the cluster. If you already use Torque to
deploy to this cluster, you probably already have a Torque Agent there, and
you can reuse it (see [One Torque Agent per cluster](#one-torque-agent-per-cluster)).

## Blueprints in this folder

| Blueprint | What it installs |
|---|---|
| Quali Torque AI on SUSE AI Factory (Ollama, GPU) (`quali-torque-ai`) | **Ollama** from the SUSE Application Collection, serving a chat model and an embedding model on one NVIDIA GPU, plus a **Torque Agent** that connects the cluster to your Torque account. Once you register the Ollama endpoint in Torque, Torque Copilot answers from the model on this cluster. |

## Quali Torque AI on SUSE AI Factory (Ollama, GPU)

Blueprint CR: [`blueprints/quali-torque-ai-1.0.0.yaml`](blueprints/quali-torque-ai-1.0.0.yaml)

### How it works

```
Torque Copilot (Torque cloud)
        │  prompts and completions, relayed over the Torque Agent's connection
        ▼
Torque Agent ── its own namespace (from Torque's values file) ── this cluster
        │  http://ollama.<workload-namespace>.svc.cluster.local:11434/v1
        ▼
Ollama       ── the AIWorkload's namespace ──────────────────── this cluster
   qwen2.5:7b (chat), nomic-embed-text (embeddings)
```

In Torque, you register the Ollama endpoint as an **AI model connection**. A
connection can point at any OpenAI-compatible endpoint and can name a Torque
Agent through which the endpoint is reached. When it does, Torque sends each
Torque Copilot request through Torque's cloud to that Torque Agent, which
calls the in-cluster endpoint and streams the reply back. The model endpoint
is never exposed outside the cluster; its only path to Torque is the Torque
Agent's connection. Torque accounts with no AI model connection keep using
Torque's built-in models.

| Component | Chart | Namespace | Role |
|---|---|---|---|
| `ollama` | `ollama` 1.95.0, SUSE Application Collection | The AIWorkload's target namespace | Serves `qwen2.5:7b` for chat and `nomic-embed-text` for embeddings on the OpenAI-compatible API, port 11434, with a 30Gi PVC for the model store |
| `torque-agent-chart` | `torque-agent-chart`, Quali on Docker Hub | Helm release in the AIWorkload's namespace; the Torque Agent itself runs in the namespace named in Torque's values file | The Torque Agent: registers this cluster with your Torque account and relays Torque Copilot's model calls to Ollama |

The Torque Agent chart creates its own namespaces (Torque Agent, runners,
curate runners) and cluster-scoped RBAC, all named in the values file that
Torque generates. The blueprint pins none of them, so it works with any Torque
brand: Torque names the default Torque Agent namespace after its brand
(`torque-agents` on portal.qtorque.io, `stackautomation-agents` on Stack
Automation).

#### One Torque Agent per cluster

> [!IMPORTANT]
> Fleet installs with *take ownership*. A new Torque Agent whose namespaces
> match an existing Torque Agent's takes them over, and uninstalling it deletes
> them, which breaks the other Torque Agent (verified on a lab cluster). If the
> cluster already runs a Torque Agent, clear the `torque-agent-chart`
> component's *Include* box in the install wizard and register the AI model
> connection against the existing Torque Agent instead.

### Prerequisites

1. **SUSE AI Factory** on the target cluster, with:
   - Application Collection credentials configured;
   - a default `StorageClass`;
   - one free NVIDIA GPU (about 6 GB of memory), with the NVIDIA GPU operator
     installed as SUSE AI Factory's deployment guide describes;
   - outbound access from the cluster to your Torque URL, to Docker Hub
     (Torque Agent image) and to `registry.ollama.ai` (Ollama pulls the models
     at first start; an air-gapped cluster needs them pre-loaded).
2. **Quali's chart repository**, added once per cluster. In the AI Factory UI,
   go to *Settings > Repositories > Add Repository*, enter name `quali`, type
   **OCI**, URL `oci://registry-1.docker.io/quali/torque-agent-chart`, then
   click *Apply*. Or, from the command line:
   ```shell
   kubectl -n aif-operator patch settings.ai-factory.suse.com settings \
     --type=json -p '[{"op":"add","path":"/spec/customRepos/-",
     "value":{"name":"quali","type":"oci",
     "url":"oci://registry-1.docker.io/quali/torque-agent-chart"}}]'
   ```
   The URL ends at the chart, not at the organization: Docker Hub does not let
   Rancher list an organization anonymously, while AI Factory resolves a
   chart-level URL correctly.
3. **A Torque account** where you can add Torque Agents and manage AI model
   connections (capability `MANAGE_AI_MODEL_CONNECTIONS`).
4. **A Torque release with in-network AI model support** in both its AI
   service and its API (releases from November 2026 on). On an older release,
   the AI model connection saves and tests successfully, but Torque Copilot
   keeps answering from Torque's built-in models.

### 1. Add a Torque Agent in Torque and download its values

Skip this step if the cluster already runs a Torque Agent; use that one.

In Torque, go to *Agents > Add Agent > Kubernetes* and choose deployment method
**Helm**. Name the Torque Agent (for example `suse-aif`), keep or choose its
namespaces, and download the generated `values.yaml`. Keep this file private:
it holds the Torque Agent's cluster token.

Correct two values in the file before installing:

- `deployment.resources.limits`: raise to at least `cpu: 500m` and
  `memory: 512Mi`. Torque generates `100m` / `200Mi`, and with that CPU limit
  the Torque Agent exits at start with *"server did not complete the HTTP/2
  handshake"*. Measured on a lab cluster: with 100m the Torque Agent crashed
  twice and stayed *tentative*; with 500m it was *Active* within 30 seconds.
- `deployment.image.tag`: relaying model calls requires Torque Agent image
  `2.0.39404467957` (2026-10-20) or newer. If Torque generated an older tag,
  set it to `2.0.44759463909`. Older Torque Agents connect, but Torque's
  connection test fails with `AI_CONNECTION_TEST_AGENT_UNAVAILABLE`.

Or, with the Torque API (long token in `TORQUE_TOKEN`):

```shell
TORQUE_URL=https://portal.qtorque.io   # your Torque URL
# 1a. create the Torque Agent record
curl -s -X POST "$TORQUE_URL/api/settings/agents" \
  -H "Authorization: Bearer $TORQUE_TOKEN" -H "Content-Type: application/json" \
  -d '{"service_type":"k8s","service_name":"suse-aif",
       "details":{"type":"K8S_UNMANAGED","agent_namespace":"torque-agents",
         "runners_infra_details":{"runner_namespace":"torque-runners",
           "runner_service_account":"torque-deployer","create_cluster_admin_sa":false}}}'
# 1b. generate the values file (token and fileName come back from this call)
curl -s -X POST "$TORQUE_URL/api/settings/executionhosts/deployment/url" \
  -H "Authorization: Bearer $TORQUE_TOKEN" -H "Content-Type: application/json" \
  -d '{"host_type":"k8s","host_name":"suse-aif",
       "details":{"type":"GenericK8S","helm_deployment":true,
         "include_agent_deployment":true,"sandbox_namespaces":["torque-runners"]}}'
curl -s -o values.yaml "$TORQUE_URL/api/settings/executionhosts/deployment/<token>/values.yaml"
```

The same two corrections apply to a values file downloaded through the API.

### 2. Install the blueprint

1. In the AI Factory UI, open *Blueprints*, pick **Quali Torque AI on SUSE AI
   Factory (Ollama, GPU)** and click *Install*.
2. On the *Configuration* step, open the `torque-agent-chart` component's YAML
   and **replace its whole values block with your corrected `values.yaml`**
   from step 1. If you are reusing an existing Torque Agent, clear the
   component's *Include* box instead.
3. Leave the `ollama` component as it is, or change the models under
   `ollama.models` (see [Customization](#customization)).
4. Note the target namespace the wizard proposes (for example
   `quali-torque-ai-k3x9q2a`): the model endpoint lives there, and you need it
   in step 3.

> [!WARNING]
> AI Factory keeps component values in plain text in the AIWorkload and its
> Fleet objects, so the Torque Agent's cluster token is readable by anyone who
> can read those objects. Restrict access to them accordingly.

The Torque Agent starts first (small image); Ollama then pulls its image and
the two models (a few GB) on first start. The AIWorkload shows *Running* when
both are up, and the Torque Agent appears as **Active** on Torque's *Agents*
page.

To install from the command line instead, apply an `AIWorkload` with the
Torque Agent values under `componentValues` (`componentName:
torque-agent-chart`).

### 3. Register the model as an AI model connection in Torque

Point Torque at the Ollama endpoint and route it through the Torque Agent
(`agent_name`). `credential_name` is omitted because Ollama needs no key, and
`is_default` makes this connection the account's default model.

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

Before saving, Torque probes the endpoint through the Torque Agent
(`GET /models`, then a chat completion). To run the probe without saving, send
the same body to `POST $TORQUE_URL/api/settings/ai_model_connections/test`.

### 4. Use your model in Torque Copilot

Open **Torque Copilot** in Torque. Its model picker lists `qwen2.5:7b` from the
AI model connection, and every answer now comes from the Ollama instance on
this cluster. If Torque Copilot still answers from Torque's built-in models,
check prerequisite 4.

Only Torque Copilot uses AI model connections. Torque's older built-in AI
features (blueprint generation, auto descriptions, log insights) keep using
the provider configured in the account's AI settings.

### Customization

- **Models.** Edit `ollama.models.pull` and `run`, and keep `model`,
  `available_models` and `embedding_model` in the AI model connection in sync.
  Without an embedding model, Torque's search falls back to keyword matching.
- **GPU.** The Ollama component requests one NVIDIA GPU (`ollama.gpu`), using
  the same settings as SUSE's documented Ollama GPU example. With no free GPU,
  the pod stays *Pending*. `qwen2.5:7b` needs about 6 GB of GPU memory; on a
  smaller GPU, Ollama runs part of the model on CPU, more slowly.
- **CPU only.** Set `ollama.gpu.enabled: false` and choose a smaller model such
  as `qwen2.5:3b`. Expect slow first answers, because Torque Copilot sends a
  long prompt.
- **Another Torque deployment.** The values file Torque generates already
  carries the right `torque.serverUrl` for your Torque; once you replace the
  values block, nothing in the blueprint hard-codes it.
- **Other model servers.** A vLLM variant is a natural sibling blueprint; it is
  not included yet.

**Validation status:** Quali has tested this blueprint end to end on a CPU
cluster. The GPU settings follow SUSE's example but have not yet been run on
GPU hardware by Quali.

### Cleanup

1. Delete the AI model connection in Torque:
   `DELETE $TORQUE_URL/api/settings/ai_model_connections/suse-aif-ollama`.
2. Delete the AIWorkload in the AI Factory UI (or `kubectl delete aiworkload`).
   This removes Ollama, its PVC and, if the blueprint installed it, the Torque
   Agent's Helm release together with the namespaces the Torque Agent chart
   created.
3. If the blueprint installed the Torque Agent, delete it in Torque as well
   (*Agents* page, or
   `DELETE $TORQUE_URL/api/settings/agents?service_name=<Torque Agent name>`).
   Skip this step if you reused an existing Torque Agent.

## Support

Quali maintains this folder. This is a partner blueprint, not a
SUSE-supported product. For questions and issues, open an issue in this
repository and mention the maintainer, GitHub user
[nahumtimerman](https://github.com/nahumtimerman), Quali.
