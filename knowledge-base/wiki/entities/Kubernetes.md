---
type: entity
created: 2026-11-20
updated: 2026-12-24
entity_kind: tool
tags:
  - entity
  - kubernetes
  - infrastructure
  - serving
  - gpu
source_ids:
  - src-2026-11-15-bytebytego-ep233-kubernetes
  - src-2026-11-03-william-morgan-kinference-launch
  - src-2026-10-31-william-morgan-kinference-benchmarks
  - src-2026-09-13-ranganathan-gke-inference-gateway
  - src-2026-10-04-ben-tovim-ai21-kueue-gpu-fleet
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-11-04-axjns-post-kubernetes-genai
  - src-2026-07-03-bytebytego-openai-voice
  - src-2026-11-25-vinod-kv-cache-aware-routing-reproduction
  - src-2026-12-07-oguz-yarimtepe-llm-inference-stack-laptop
  - src-2026-12-11-williams-wang-agent-topology
  - src-2026-12-23-miroshnikov-decomposition
  - src-2026-12-23-eaternity-aws-hetzner
status: active
---

# Kubernetes

## What it is

An open-source orchestration platform that "manages the deployment and maintenance of containerized
applications, particularly on multiple machines", in the definition of
[[ByteByteGo - EP233 Kubernetes Explained for Busy Engineers]]. Users declare a desired state, for
example in a `deployment.yaml`. The **API server** validates it and stores it in **etcd**.
**Controllers** keep actual state matching desired state ("when a Deployment requests four replicas,
the controllers ensure that four Pods are created and maintained"). The **scheduler** places pods on
nodes "based on the available CPU and memory resources, placement rules, or any other constraints". On
each node a **container runtime** runs the containers and the **kubelet** keeps assigned pods running.
A **Service** gives a set of pods one stable endpoint, and **Ingress or Gateway** exposes it externally.

## Why it matters here

Most AI serving and training sources in the vault run on Kubernetes, and most of them are about what
it does not provide out of the box. Its scheduling and load balancing were designed for interchangeable
replicas of stateless services, judged by CPU and memory. AI workloads break that assumption in three
places: replicas hold different KV-cache contents, GPUs fail and fragment in ways a node count hides,
and some sessions are stateful at the network layer. The sources below each add a layer above or beside
the core platform to handle one of these.

## Notes

### Inference routing is built above the Service

A plain Service spreads traffic without looking at replica state. In
[[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]], kube-proxy in iptables
mode "picks a random pod for each new connection", and the load generator opened a new connection for
almost every request. Against that baseline a cache- and queue-aware router cut median TTFT from
**6.88 s to 0.31 s** on a shared-prefix workload and served about **7.4×** the peak goodput. This is a
vendor benchmark of its own product on three L40S replicas, compared only with random routing.

An independent rerun, [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]], shows what that baseline
takes to reproduce. Unable to install CRDs on the real cluster, the author ran a nested k3s cluster
inside one pod in an unprivileged namespace (the pod itself was root and privileged) on a shared
8-GPU node. Each request used a new TCP connection so kube-proxy re-rolled its random choice,
because keep-alive would pin a client to one pod. The pod's Istio sidecar had to be bypassed, since
its Envoy proxy would otherwise have load-balanced the "random" arm itself. With those controls the
router cut shared-prefix median TTFT by **93.6%** (blog 95%) and raised peak goodput **2.9×** on
shared-prefix and **4.1×** on multiturn, against the blog's 7.4× and 3.5×. The Service arm again met
neither SLO at any tested concurrency, but at concurrency 32 it kept 6-21% SLO attainment while the
cache-aware router's fell to zero.

Two routing layers are recorded. The GKE Inference Gateway in
[[Rahul Ranganathan - Inference Gateway on GKE]] extends the Gateway API with `InferencePool` and
`InferenceModel` resources, cache- and queue-aware endpoint picking and Critical, Standard or Sheddable
priority; it was Preview/Pre-GA at capture time, the extension was described as experimental/alpha,
and its claimed improvements were unquantified. Kinference, in
[[William Morgan - Kinference Inference Control Plane for Kubernetes]], adds declarative policies for
tenants, model classes, idle-only batch work, overflow to external providers and PII. Its claim that
such policies "did not seem to exist anywhere in the Kubernetes inference ecosystem" sits awkwardly
next to the GKE priorities. See [[Inference Serving Engines]] and [[KV Cache]].

[[Oğuz Yarımtepe - Running an LLM Inference Stack on My Laptop]] builds the whole path in one kind
cluster without a GPU: Envoy Gateway, the llm-d Endpoint Picker (EPP), vLLM, and optionally KServe,
which creates the vLLM deployment, EPP, `InferencePool` and `HTTPRoute` from one
`LLMInferenceService`. The author's key correction is that "the router doesn't proxy". Envoy sends
each request to the EPP over gRPC with its ext_proc filter, the EPP replies "with a single header
naming the pod", and Envoy calls that pod itself. The contract comes from the Gateway API Inference
Extension, so "any compliant gateway can work with any compliant endpoint picker". Practical traps:
Envoy's **32 KiB** default buffer had to be raised to **50 MiB**, RBAC for InferencePools must exist
before the controller starts, and kind has no LoadBalancer. It is a learning lab (simulated pods and
`facebook/opt-125m` on CPU), not a benchmark.

### GPU capacity is a placement problem, not a count

[[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]] reports a shared GKE cluster of roughly
**10,000 GPUs**, where a job needing eight GPUs on one node cannot use eight idle GPUs scattered
**1 + 1 + 4 + 2** across four nodes. Kueue adds topology-aware scheduling, packing and admission
fairness for that cluster.
[[Netflix - Reliable GPU Compute for Training and Inference]] runs a Kubernetes-native GPU fleet where a
node agent built on node-problem-detector turns health checks into node conditions that controllers act
on. Isolating one faulty device, capability-based requests and topology-aware placement are framed as
possible once Kubernetes Dynamic Resource Allocation (DRA) is supported in Karpenter, not as shipped.
See [[GPU Fleet Reliability]] and [[Distributed Training Parallelism]].

### Disposable addresses versus stateful sessions

[[ByteByteGo - How OpenAI Delivers Low-Latency Voice AI]] names the mismatch for WebRTC: the protocol
assumes stable servers with fixed IPs and ports, "while Kubernetes treats addresses as disposable",
producing port exhaustion and session-affinity failures. See [[Real-Time Voice AI]].

### Whether agents need something else

[[axjns.dev - Post-Kubernetes Infrastructure for GenAI Workloads]] reads Modal's vendor-reported
million-sandbox launch as a design direction, not proof that Kubernetes is obsolete. Its argument is
that fast disposable execution and durable coordination need different consistency, and that sandbox
isolation is not authorisation. See [[Celln]] and [[Agent Security and Governance]].

### Evidence quality

The vault has no neutral comparison of Kubernetes-based serving against alternatives. The measured
routing results above are one first-party benchmark and one independent, self-reported reproduction
on a single shared node. Both use Kubernetes' default random spreading as the baseline, so they show
what workload awareness adds, not how it compares with session affinity or another cache-aware
router. The explainer is
definition-level and does not mention accelerators.

## Which boundaries belong in the deployment

[[Drake Williams and Maya Wang - Choose the Right Topology for AI Agents]]

The distinction between disposable execution and durable coordination need not imply abandoning
Kubernetes. In this design a prepared workspace and a suspended session have different lifecycles: the
former seeds many runs, while the latter preserves the progress of one.

[[Yuri Miroshnikov - Decomposition Is Not Microservices]]

A module boundary need not be a pod boundary. Co-locating a gateway and its cache saves a round trip in
Esquire, but scaling the gateway now duplicates the cache and restarting a replica incurs warm-up. This
was a back-office test, not a model-serving benchmark.

[[Eaternity - From AWS to Hetzner in Three Weeks]]

Eaternity retained Kubernetes but took responsibility for provisioning and recovering dedicated
machines. The scheduler can replace a pod; it cannot supply a spare site or recreate the managed storage
guarantees the team gave up.

## Related pages

- [[Inference Serving Engines]]
- [[KV Cache]]
- [[Model Routing]]
- [[Serving Benchmarks and Goodput]]
- [[ML Systems at Scale]]
- [[GPU Fleet Reliability]]
- [[Distributed Training Parallelism]]
- [[Real-Time Voice AI]]
- [[Agent Security and Governance]]
- [[Celln]]
- [[Google Cloud]]
- [[ByteByteGo]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[William Morgan - Distributed Inference Benchmarks Kinference vs Kubernetes]]
