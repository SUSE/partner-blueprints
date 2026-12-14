# Buoyant blueprints for SUSE AI Factory

Buoyant maintains one blueprint in this folder. It puts
[Kinference](https://kinference.ai), Buoyant's open source inference control
plane, in front of vLLM from the SUSE Application Collection.

| Blueprint | What it installs |
|---|---|
| Kinference (vLLM, GPU) (`kinference-vllm`) | The Buoyant Gateway, Kinference, and one vLLM model from the Application Collection `vllm-stack` chart, wired together. Requests to the gateway go to the vLLM worker that Kinference picks from the workers' live KV-cache events and load |

Kinference and the Buoyant Gateway are alpha software. This blueprint is for
evaluation, not production.

```
client -> Buoyant Gateway (kinference-gw) -> Kinference pick -> vLLM worker
```

## Before you install

Two clusters are involved, and they can be the same one: the Rancher `local`
cluster, where AI Factory runs, and the target cluster, where you install the
blueprint. Our tests used the `local` cluster as the target.

In AI Factory, on the Rancher `local` cluster:

- **SUSE AI Factory with aif-operator 2.4.0 or later.** The operator syncs
  this catalog by default.
- **SUSE Application Collection access** with a SUSE AI subscription, set up
  in AI Factory's Settings as
  [SUSE's documentation](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-deployment/ai-factory-post-deployment.html#ai-factory-sappco)
  describes. The
  [vLLM Production Stack](https://apps.rancher.io/applications/vllm-stack)
  chart (`vllm-stack`) and the vLLM image come from the Application
  Collection.
- **Two chart repositories**: see [Chart repositories](#chart-repositories).

On the target cluster:

- **The Gateway API CRDs**, v1.5.1, standard channel. The second command
  checks that they are there:

  ```shell
  kubectl apply --server-side -f \
    https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/standard-install.yaml
  kubectl get crd gateways.gateway.networking.k8s.io httproutes.gateway.networking.k8s.io
  ```

- **One NVIDIA GPU for each vLLM replica**, with the
  [GPU Operator](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-deployment/aif-deployment-prepare.html#aif-deployment-install-gpu-operator)
  and a `RuntimeClass` named `nvidia`. To check both:

  ```shell
  kubectl get runtimeclass nvidia
  kubectl get nodes -o custom-columns='NODE:.metadata.name,GPUS:.status.allocatable.nvidia\.com/gpu'
  ```

- **A default `StorageClass`**, for the 50Gi model volume.
  `kubectl get storageclass` marks it `(default)`.
- **No other install of this blueprint.** The gateway and Kinference charts
  create cluster-wide objects with fixed names: seven CRDs, three ClusterRoles
  and the `buoyant-gateway` GatewayClass.

What each component asks the cluster for:

| Component | Requests |
|---|---|
| vLLM engine, for each replica | 4 CPU, 16Gi of memory, 1 GPU, and the 50Gi volume |
| Kinference | 200m CPU, 256Mi of memory (limits: 2 CPU, 2Gi) |
| Gateway control plane and data plane | none set by the charts |

## Chart repositories

The gateway and Kinference charts are on GitHub Container Registry, and need no
credentials. A blueprint cannot add a repository to AI Factory, so add both
once, on the Rancher `local` cluster. SUSE's documentation has the full steps:
[How do I add custom chart repositories?](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-deployment/ai-factory-post-deployment.html#ai-factory-custom-repos)

In the AI Factory UI: **Settings > Repositories > Add Repository**, Repository
Type `OCI`, no credentials, then **Apply**:

| Repository Name | Repository URL |
|---|---|
| `kinference` | `oci://ghcr.io/kinference-ai/charts` |
| `buoyant` | `oci://ghcr.io/buoyantio/charts` |

Or with `kubectl`, which adds both to the list:

```shell
kubectl -n aif-operator patch settings.ai-factory.suse.com settings --type=json -p '[
  {"op":"add","path":"/spec/customRepos/-","value":{"name":"kinference","type":"oci","url":"oci://ghcr.io/kinference-ai/charts"}},
  {"op":"add","path":"/spec/customRepos/-","value":{"name":"buoyant","type":"oci","url":"oci://ghcr.io/buoyantio/charts"}}]'
```

If the Settings have no `spec.customRepos` yet, that command fails with "The
request is invalid". Create the list instead, with `"op":"add"`,
`"path":"/spec/customRepos"` and both entries in one `"value":[...]`.

To check that AI Factory created both repositories:

```shell
kubectl get clusterrepos.catalog.cattle.io kinference buoyant
```

Two things look wrong and are not:

- **Test** reports an authentication failure. SUSE's documentation lists this
  as a known limitation for GitHub Container Registry: the charts still pull
  anonymously.
- In Rancher, both repositories stay at `OCIDownloaded: False` with "error
  403: Forbidden". Rancher cannot list a registry namespace on GitHub
  Container Registry. AI Factory does not need the list: it asks for each
  chart by name.

## Install

1. Apply the Gateway API CRDs and add the two repositories, as above.
2. In AI Factory: **Blueprints > Kinference (vLLM, GPU) > Install**. Choose the
   target cluster and namespace, and deploy. SUSE's documentation describes
   the wizard:
   [How do I install blueprints?](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-usage/ai-factory-managing-blueprints.html#ai-factory-managing-blueprints-install)
3. If a component stops at `could not locate a version matching provided
   version string`, press **Retry** on the workload. Once is enough. See
   [Known issue](#known-issue-a-component-loses-its-chart-version).

The workload is ready when its five components are running and the worker set
has a ready endpoint for each vLLM replica:

```shell
kubectl -n <namespace> get inferenceworkersets,inferencepools,gateway,httproute
```

## Use it

The gateway's Service is `kinference-gw-gatewayd`, port 8080, a ClusterIP. It
serves `/v1/chat/completions` without authentication, so keep it inside the
cluster. The model answers to its full name and to the alias `qwen`:

```shell
kubectl -n <namespace> port-forward svc/kinference-gw-gatewayd 8080
curl localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen","messages":[{"role":"user","content":"Hello"}]}'
```

An unknown model name gets a 503, "no workers serve model". The route covers
`/v1/chat/completions` only. `/v1/completions` and `/v1/messages` also work
through the pool if you add their paths to the `HTTPRoute`. `/v1/models` does
not: the pool needs a request body to pick a worker.

To see the routing, set `replicaCount` to 2 or more and send the same long
prompt several times. Each repeat reports the prompt as cached
(`usage.prompt_tokens_details.cached_tokens`), because Kinference sends it back
to the worker that holds it. Kinference's own metrics are on Service
`kinference`, port 9001, path `/metrics`.

## Settings

Set these on the `vllm-stack` component, in the install wizard's YAML:

| Setting | What |
|---|---|
| `servingEngineSpec.modelSpec[0].modelURL` | The Hugging Face model. Change the model name and alias in the `InferenceWorkerSet` under `extraObjects` to match |
| `servingEngineSpec.modelSpec[0].replicaCount` | vLLM replicas, one GPU each. Cache-aware routing needs two or more |
| `servingEngineSpec.modelSpec[0].requestCPU`, `requestMemory`, `requestGPU`, `pvcStorage` | Size the engine for the model |
| `servingEngineSpec.modelSpec[0].hf_token` | For a gated model |
| `servingEngineSpec.modelSpec[0].vllmConfig.maxModelLen`, `dtype`, `gpuMemoryUtilization` | vLLM's own settings |

Leave these as they are: `vllmConfig.enablePrefixCaching: true`, the two
`extraArgs`, and `servingEngineSpec.extraPorts`. Kinference routes on vLLM's
prefix cache and reads its KV-cache events from those two ports.

To reach the gateway from outside the cluster, put the cluster's ingress
controller in front of `kinference-gw-gatewayd` and add authentication there.
The Gateway carries the annotation `gateway.buoyant.io/service-type:
ClusterIP`; without it the gateway would create a LoadBalancer Service.

## Deploy order

The blueprint declares no deploy order. AI Factory installs the five
components at the same time, although three of them need another's CRDs. In
our tests all five came up without an order, three times out of three from a
cluster without those CRDs.

The `dependsOn` field of aif-operator 2.5.0 would order them. This blueprint
does not use it, because a Blueprint that sets it cannot be applied on
aif-operator 2.4.0 or 2.3.1: their Blueprint CRD has no such field. The
partner catalog is one Fleet bundle, so one such Blueprint would stop the
catalog from syncing for every partner on those clusters.

## Known issue: a component loses its chart version

On a new install, one or two components often show:

```
ErrApplied: downloading OCI chart from "oci://ghcr.io/kinference-ai/charts/kinference":
helm chart download: could not locate a version matching provided version string
```

Fleet sometimes drops the chart version that AI Factory gave it and asks for
the latest version instead. The Kinference and gateway charts have pre-release
versions only, so there is no latest stable version, and the download fails.
In our tests it happened to about one component in three, on aif-operator
2.4.0 and 2.5.0 with Fleet v0.15.4.

Press **Retry** on the workload. Fleet then takes the version from the
HelmOp's status, which is correct, and the component deploys. One Retry fixed
every case we saw.

## Remove it

Delete the workload in AI Factory. That removes the five Helm releases, the
gateway's data plane and the routing objects. The seven CRDs stay, and a later
install uses them again. To remove them as well:

```shell
kubectl get crd -o name | grep -E '\.(kinference\.buoyant\.io|gateway\.linkerd\.io)$' | xargs kubectl delete
```

## Verification

What has and has not been run, as of 2026-12-11:

| | Status |
|---|---|
| The blueprint file against this repo's four CI checks | passes |
| The blueprint file applied with server-side apply and strict validation to the Blueprint CRD of aif-operator 2.3.1, 2.4.0 and 2.5.0 | applies, and is stored as written |
| Its five components rendered with `helm template`, and the wiring between them | passes, with the upstream `vllm-stack` 0.1.13 chart |
| A CPU variant of this blueprint on AI Factory 2.4.0 and 2.5.0 (Rancher 2.14.3, Fleet v0.15.4, the `local` cluster as the target): the same components and wiring, vLLM 0.29.0 on CPU with dummy weights, the upstream `vllm-stack` chart | installs; requests through the gateway succeed; 25 of 25 repeated prompts reached the worker that held them |
| This blueprint on a GPU cluster | **not run** |
| A downstream cluster as the target | **not run** |
| The Application Collection copy of `vllm-stack` 0.1.13 with these values (`extraObjects`, `extraPorts`) | **not checked**: it needs a subscription |
| The Application Collection vLLM 0.34.0 image with Kinference | **not run** |

## Documentation

- Kinference: <https://kinference.ai/docs/>
- Kinference source: <https://github.com/Kinference-AI/kinference>
- Buoyant Gateway source: <https://github.com/BuoyantIO/gateway>

## Support

Buoyant maintains this folder. This is a partner blueprint, not a
SUSE-supported product. For questions and issues, please open an issue at
<https://github.com/Kinference-AI/kinference/issues>.
