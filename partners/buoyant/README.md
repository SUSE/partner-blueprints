# Buoyant blueprints for SUSE AI Factory

Buoyant maintains one blueprint in this folder. It puts
[Kinference](https://kinference.ai), Buoyant's open source inference control
plane, in front of vLLM from the SUSE Application Collection.

| Blueprint | What it installs |
|---|---|
| Kinference (vLLM, GPU) (`kinference-vllm`) | The Buoyant Gateway, Kinference, and one vLLM model from the Application Collection `vllm-stack` chart, wired together. Requests to the gateway go to the vLLM worker that Kinference picks from the workers' live KV-cache events and load |

```
client -> Buoyant Gateway (kinference-gw) -> Kinference pick -> vLLM worker
```

## Versions

| Component | Version | Notes |
|---|---|---|
| Kinference: charts `kinference-crds` and `kinference`, image `cr.kinference.ai/kinference-ai/kinference` | 0.1.0-alpha.8 | **Alpha** |
| Buoyant Gateway: charts `gateway-crds` and `gateway`, images `cr.kinference.ai/buoyantio/gateway-cp` and `gatewayd` | 0.1.0-alpha.7 | **Alpha** |
| vLLM Production Stack chart (`vllm-stack`), from the Application Collection | 0.1.13 | not tested yet: the tests used the upstream 0.1.13 |
| vLLM image (`containers/vllm-openai`), from the Application Collection | 0.35.0-nvidia-5.3 (vLLM 0.35.0) | not tested yet: the tests used vLLM's own CPU image of 0.35.0 |
| Model, from Hugging Face | Qwen/Qwen2.5-1.5B-Instruct | not tested yet: the tests served HuggingFaceTB/SmolLM2-135M-Instruct with dummy weights; change it at install time |
| Gateway API CRDs, standard channel (a prerequisite, not installed by the blueprint) | tested with v1.7.0, which RKE2 v1.36.6 installs | |
| SUSE AI Factory | aif-operator 2.5.0 or later | tested with 2.5.0 (RKE2 v1.36.6, Rancher Prime 2.15.3) |

Kinference and the Buoyant Gateway are alpha software: both publish
pre-release versions only, and their custom resources are `v1alpha1`, so
expect changes between releases. This blueprint is for evaluation, not
production.

## Before you install

Two clusters are involved, and they can be the same one: the Rancher `local`
cluster, where AI Factory runs, and the target cluster, where you install the
blueprint. Our tests used the `local` cluster as the target.

In AI Factory, on the Rancher `local` cluster:

- **SUSE AI Factory with aif-operator 2.5.0 or later.** The operator syncs
  this catalog by default.
- **SUSE Application Collection access** with a SUSE AI subscription, set up
  in AI Factory's Settings as
  [SUSE's documentation](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-deployment/ai-factory-post-deployment.html#ai-factory-sappco)
  describes. The
  [vLLM Production Stack](https://apps.rancher.io/applications/vllm-stack)
  chart (`vllm-stack`) and the vLLM image come from the Application
  Collection.
- **The `kinference` and `buoyant` chart repositories.** AI Factory takes
  each chart's URL from them. Create them as ClusterRepos:

  ```shell
  kubectl apply -f - <<'EOF'
  apiVersion: catalog.cattle.io/v1
  kind: ClusterRepo
  metadata:
    name: kinference
  spec:
    url: oci://ghcr.io/kinference-ai/charts
  ---
  apiVersion: catalog.cattle.io/v1
  kind: ClusterRepo
  metadata:
    name: buoyant
  spec:
    url: oci://ghcr.io/buoyantio/charts
  EOF
  ```

On the target cluster:

- **The Gateway API CRDs**, standard channel. Check whether they are already
  installed:

  ```shell
  kubectl get crd gatewayclasses.gateway.networking.k8s.io \
    gateways.gateway.networking.k8s.io httproutes.gateway.networking.k8s.io
  ```

  RKE2 installs them from v1.37 via the ingress controller (Traefik), its
  default for new clusters from v1.36. If they are missing, add them as
  [RKE2's documentation](https://docs.rke2.io/networking/networking_services#gateway-api)
  describes rather than applying a Gateway API release yourself: CRDs
  installed by hand can stop RKE2's Traefik from installing its own later.

- **One NVIDIA GPU for each vLLM replica**, of compute capability 8.0 or
  later for the blueprint's `dtype: bfloat16` (on an older GPU, set `dtype` to
  `float16`), with the
  [GPU Operator](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-deployment/aif-deployment-prepare.html#aif-deployment-install-gpu-operator)
  and a `RuntimeClass` named `nvidia`. RKE2 creates that `RuntimeClass` on
  every cluster, so check the GPUs instead: each GPU node shows its count once
  the GPU Operator runs.

  ```shell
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
| vLLM engine | 4 CPU, 16Gi of memory and 1 GPU for each replica, and one 50Gi model volume that the replicas share |
| Kinference | 200m CPU, 256Mi of memory (limits: 2 CPU, 2Gi) |
| Gateway control plane (two replicas) and data plane | none set by the charts |

## Install

1. Check that the Gateway API CRDs are there, and create the two
   repositories, as above.
2. In AI Factory: **Blueprints > Kinference (vLLM, GPU) > Install**. Choose the
   target cluster and namespace, keep the deploy strategy **Fleet Bundle** (the
   one we tested), and deploy. SUSE's documentation describes the wizard:
   [How do I install blueprints?](https://documentation.suse.com/suse-ai-factory/latest/html/AI-Factory-usage/ai-factory-managing-blueprints.html#ai-factory-managing-blueprints-install)
3. If a component stops at `could not locate a version matching provided
   version string`, press **Retry** on the workload. The components that
   depend on it wait until then. Once is enough. See
   [Known issue](#known-issue-a-component-loses-its-chart-version).

The workload is ready when AI Factory shows it `Running` and the worker set
has a ready endpoint for each vLLM replica. Fleet may keep showing the
`vllm-stack` component as `Modified`; with the upstream chart that is
cosmetic, and the workload still runs:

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
`/v1/chat/completions` only. `/v1/messages` also works through the pool,
routed the same way, if you add its path to the `HTTPRoute`. `/v1/completions`
gets answers too, but Kinference alpha.8 cannot tokenize its requests and
routes them on load alone. `/v1/models` does not work: the pool needs a
request body to pick a worker.

To see the routing, set `replicaCount` to 2 or more and send the same long
prompt several times. Each repeat reports the prompt as cached
(`usage.prompt_tokens_details.cached_tokens`), because Kinference sends it back
to the worker that holds it. A repeat can also land on the warm worker by
chance, so check Kinference's own metrics too (Service `kinference`, port
9001, path `/metrics`): `kinference_score_degraded_total` counts the picks that
fell back to load alone, and should not grow.

## Settings

Set these on the `vllm-stack` component, in the install wizard's YAML:

| Setting | What |
|---|---|
| `servingEngineSpec.modelSpec[0].modelURL` | The Hugging Face model. Change the model name and alias in the `InferenceWorkerSet` under `extraObjects` to match |
| `servingEngineSpec.modelSpec[0].replicaCount` | vLLM replicas, one GPU each. Cache-aware routing needs two or more. The replicas share the chart's one model volume, `ReadWriteOnce` by default, so all replicas have to fit on one node, one GPU each, unless the volume can be mounted on several nodes (the chart's `pvcAccessMode`, not tested) |
| `servingEngineSpec.modelSpec[0].requestCPU`, `requestMemory`, `requestGPU`, `pvcStorage` | Size the engine for the model |
| `servingEngineSpec.modelSpec[0].hf_token` | For a gated model |
| `servingEngineSpec.modelSpec[0].vllmConfig.maxModelLen`, `dtype`, `gpuMemoryUtilization` | vLLM's own settings |

Leave these as they are: `vllmConfig.enablePrefixCaching: true`, the three
`extraArgs`, and `servingEngineSpec.extraPorts`. Kinference routes on vLLM's
prefix cache, reads its KV-cache events from those two ports, and tokenizes
each request through vLLM's `/v1/chat/completions/render`, which vLLM 0.30 and
later serve only with `--enable-scale-out`. Without the flag Kinference routes
on load alone, while every request still succeeds. The flag also turns on
vLLM's other scale-out routes, such as `/inference/v1/generate`; like the rest
of the engine's API, they answer inside the cluster without authentication.

To reach the gateway from outside the cluster, put the cluster's ingress
controller in front of `kinference-gw-gatewayd` and add authentication there.
The Gateway carries the annotation `gateway.buoyant.io/service-type:
ClusterIP`; without it the gateway would create a LoadBalancer Service.

## Deploy order

The blueprint sets `dependsOn`, so it needs aif-operator 2.5.0 or later. AI
Factory installs the two CRD charts first, then the gateway and Kinference,
then vLLM:

| Component | Waits for |
|---|---|
| `gateway` | `gateway-crds` |
| `kinference` | `gateway-crds`, `kinference-crds` |
| `vllm-stack` | `gateway`, `kinference` |

## Known issue: a component loses its chart version

On a new install, one or two components often show:

```
ErrApplied: downloading OCI chart from "oci://ghcr.io/kinference-ai/charts/kinference":
helm chart download: could not locate a version matching provided version string
```

Fleet sometimes drops the chart version that AI Factory gave it and asks for
the latest version instead. The Kinference and gateway charts have pre-release
versions only, so there is no latest stable version, and the download fails.
The `vllm-stack` chart has stable versions, so there the same fault installs
the newest one without an error (we saw 0.1.14 in place of 0.1.13 once, with
the upstream chart, and Retry put 0.1.13 back). In our tests without
`dependsOn` it happened to 24 of 70 components with Fleet v0.15.4 (Rancher
2.14.3; aif-operator 2.4.0, 2.5.0-rc.3 and 2.5.0), and to 7 of 35 with Fleet
v0.16.3 (Rancher 2.15.3; aif-operator 2.5.0). With this blueprint's
`dependsOn` (Rancher Prime 2.15.3, Fleet v0.16.3, aif-operator 2.5.0), each of
five installs lost the version of one or two components, and the components
that depend on them waited until the Retry.

Fleet tracks this as
[rancher/fleet#5943](https://github.com/rancher/fleet/issues/5943), with a fix
proposed in [#5944](https://github.com/rancher/fleet/pull/5944).

Press **Retry** on the workload. Fleet then takes the version from the
HelmOp's status, which is correct, and the component deploys. One Retry was
enough each of the 14 times we used it after a lost version.

## Remove it

Delete the workload in AI Factory. That removes the five Helm releases, the
gateway's data plane and the routing objects. The seven CRDs of the gateway and
Kinference charts stay, and a later install uses them again. With the upstream
chart, the vLLM chart's own CRD, `loraadapters.production-stack.vllm.ai`, stays
too; other vLLM Production Stack installs use it, so leave it while any is
left. To remove the seven:

```shell
kubectl get crd -o name | grep -E '\.(kinference\.buoyant\.io|gateway\.linkerd\.io)$' | xargs kubectl delete
```

## Verification

What has and has not been run, as of 2026-12-17. "The CPU variant" is
generated from the blueprint file by our test rig: the same five components,
wiring and `dependsOn`, with vLLM 0.35.0 on CPU (vLLM's own image) serving
`HuggingFaceTB/SmolLM2-135M-Instruct` with dummy weights, two replicas, no
model volume, and the upstream `vllm-stack` 0.1.13 chart.

| | Status |
|---|---|
| The blueprint file against this repo's four CI checks | passes |
| The blueprint file applied with server-side apply and strict validation to the Blueprint CRD of aif-operator 2.5.0 | applies, and is stored as written. The 2.3.1 and 2.4.0 CRDs reject it for `dependsOn` alone, so 2.5.0 is required |
| The five components rendered with `helm template`, and the wiring between them | passes, with the upstream `vllm-stack` 0.1.13 chart |
| The CPU variant on RKE2 v1.36.6 with its default Traefik and the Gateway API v1.7.0 CRDs RKE2 installs, Rancher Prime 2.15.3 with cert-manager v1.21.0 as SUSE AI Factory 2.5.0's release manifest installs them, Fleet v0.16.3, AI Factory 2.5.0; the two repositories created with the command above; Application Collection credentials stored as SUSE's documentation describes | five installs, each in the `dependsOn` order and each needing one **Retry** (see the known issue); requests through the gateway succeed; 5 of 5 repeated prompts reused the cached prompt on the worker that held it; no request went untokenized and no pick fell back to load-only scoring; no warning or error in the logs of the gateway's two control-plane replicas, its data plane or Kinference while the requests ran |
| `/v1/messages` and `/v1/completions` through the pool, same platform | both answer. Repeated `/v1/messages` prompts went back to the worker that held them (`cache_read_input_tokens`, and that worker's own prefix-cache counter); completions are routed on load alone. `/v1/models` answers 400, an unknown model 503 |
| Deleting the workload, same platform | removes the five Helm releases and the GatewayClass; the seven CRDs and `loraadapters.production-stack.vllm.ai` stay |
| This blueprint on a GPU cluster, with the Application Collection chart and image | **not run** |
| The model volume, and several replicas sharing it | **not run** |
| A downstream cluster as the target | **not run** |
| The install wizard and the **Publish to Fleet Git** strategy | **not run**: the tests created the workload with `kubectl`, Fleet Bundle strategy |
| Real Application Collection credentials | **not run**: placeholder values |

How the tests differ from SUSE AI Factory 2.5.0's own platform: one RKE2 node
in a Docker container (Ubuntu 24.04, not SLES 16), with the `local` cluster as
the target; no GPU, GPU Operator or storage class; the workload created with
`kubectl`; and the CPU variant above in place of the blueprint file's GPU
model and the Application Collection chart and image.

## Documentation

- Kinference: <https://kinference.ai/docs/>
- Kinference source: <https://github.com/Kinference-AI/kinference>
- Buoyant Gateway source: <https://github.com/BuoyantIO/gateway>

## Support

Buoyant maintains this folder. This is a partner blueprint, not a
SUSE-supported product. For questions and issues, please open an issue at
<https://github.com/Kinference-AI/kinference/issues>.
