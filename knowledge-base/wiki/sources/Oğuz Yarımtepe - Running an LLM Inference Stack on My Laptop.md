---
type: source-summary
created: 2026-12-11
updated: 2026-12-11
source_id: src-2026-12-07-oguz-yarimtepe-llm-inference-stack-laptop
source_title: "Running an LLM Inference Stack on My Laptop: Envoy, llm-d, KServe and vLLM — No GPU Required"
source_author: "Oğuz Yarımtepe"
source_url: "https://www.oguzy.me/running-an-llm-inference-stack-on-my-laptop-envoy-llm-d-kserve-and-vllm-no-gpu-required/"
tags:
  - source/summary
  - kubernetes
  - inference-serving
  - llm-routing
  - platform-engineering
source_ids:
  - src-2026-12-07-oguz-yarimtepe-llm-inference-stack-laptop
status: active
---

# Running an LLM Inference Stack on My Laptop: Envoy, llm-d, KServe and vLLM — No GPU Required

## Summary

Oğuz Yarımtepe, who builds AI platforms for machine-learning engineers, wanted to "see one request
travel through the whole stack" of Kubernetes LLM serving rather than read about it. His repository,
`oguzy/llm-inference-demo`, builds the stack in a single kind cluster on a laptop with no GPU: Envoy
Gateway (with Envoy AI Gateway) as the entry point, the llm-d Endpoint Picker (EPP) choosing a model
server, vLLM generating tokens, and KServe optionally creating everything from one
`LLMInferenceService` resource. Stage 1 uses two llm-d-inference-sim pods that "pretend to be vLLM";
stage 2 serves the real but tiny `facebook/opt-125m` on vLLM's CPU image. The post explains who does
what, shows prefix-cache routing working, and lists the configuration traps he hit. It is explicitly
"a learning lab", not a performance study.

## Key claims

### The request path

`client → Envoy Gateway → llm-d Endpoint Picker (EPP) → vLLM`. The simulator pods take **100 ms** to
first token and **20 ms** per token, so routing can be watched without a GPU or model download. Both
stages share one gateway installed separately (`make gateway`); each project only attaches
`HTTPRoute`s to it, after letting each install its own gateway "got messy fast".

### The router doesn't proxy

"This was the part I had wrong in my head." For every request, Envoy pauses and sends the request
to the EPP over gRPC using its **ext_proc** (external processing) filter; the EPP scores the pods in
the `InferencePool` and replies "with a single header naming the pod. Envoy then calls that vLLM pod
itself." The contract, `InferencePool` plus ext_proc, comes from the Gateway API Inference Extension:
"It's a standard, so any compliant gateway can work with any compliant endpoint picker." The response
also passes through ext_proc. The pool is configured `FailOpen`: "If the EPP goes down, Envoy still
sends traffic to a pool pod, just without the smart routing."

### Two scoring plugins, and a visible effect

The scheduling profile uses `prefix-cache-affinity-filter` (requests sharing a long prefix go to the
pod that "has probably cached that prefix's KV already") and `token-load-scorer` (everything else to
the least busy pod). `make sim-routing` sent **10** requests sharing a long prefix, which split
**10 / 0** across the two pods, then **10** unrelated short prompts, which split **5 / 5**.

### KServe from one resource

A single `LLMInferenceService` with `router.scheduler`, `router.route` and `router.gateway.refs`
makes KServe create the vLLM deployment, the EPP, the `InferencePool` and an `HTTPRoute` matching
`/kserve-demo/opt-125m/v1/completions` and rewriting it to `/v1/completions`.

### Following one request

- Envoy's `x-request-id` appears in the EPP log and as vLLM's `cmpl-…` response ID, tying the hops
  together.
- "Log order isn't event order": the gateway's access-log line comes last because Envoy writes it
  only once status and duration are known, and vLLM (Uvicorn) logs after the response is sent.
- On CPU, opt-125m took "about **1.4 seconds** for a 30-token completion".
- AI Gateway is "mostly idle here": token rate limiting and provider translation need an
  `AIGatewayRoute`, but KServe creates a plain `HTTPRoute`.
- "With one replica there's nothing to choose", which is why stage 1 uses two simulated pods.

### Gotchas

- Envoy's default **32 KiB** buffer is too small for LLM request bodies; a `ClientTrafficPolicy`
  raises it to **50 MiB**.
- Envoy Gateway needs RBAC to read InferencePools, applied *before* the controller starts, "or it
  can't sync its caches".
- kind has no LoadBalancer, so the Envoy service is set to `ClusterIP` and scripts use
  `kubectl port-forward`.
- "Pin everything": versions live in `versions.env`, matched to llm-d **v1.0** and KServe
  **v0.21.0**.
- "Multi-node kind is cosmetic": nodes share the laptop's CPU and RAM.
- Requirements: Linux with Docker, about **8** cores and **16 GB** of RAM.

He points to BerriAI/inference-stack (LiteLLM, llm-d and vLLM in one install, with a launcher UI,
Grafana and Lens) as the "own and operate" alternative; his demo keeps every piece separate to learn
from.

## Why it matters

The vault already describes inference-aware routing on [[Kubernetes]] from vendor and design angles
([[Rahul Ranganathan - Inference Gateway on GKE]], [[William Morgan - Kinference Inference Control Plane for Kubernetes]],
[[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]). This source adds a reproducible, GPU-free lab
that makes the division of labour concrete: the gateway stays in the data path, the picker only
returns a decision header, and the standard between them makes the two swappable. Its observability
notes (one request ID across hops, logs written after the fact) and its gotchas are practical detail
for [[Inference Serving Engines]] pages that so far emphasise scoring policy.

## Tensions / open questions

- **Fail-open versus fail-closed.** This demo's pool is `FailOpen`, keeping traffic flowing without
  smart routing if the EPP dies; [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]] configures
  `failureMode: Closed`. The post does not discuss when each is right; fail-open trades cache
  locality and load awareness for availability.
- **Not a benchmark.** opt-125m on CPU and simulated pods with fixed latencies show mechanics, not
  routing gains; the 10 / 0 split shows affinity works, not that it saves prefill time at scale.
- **Multi-tenancy is the stated motivation but only lightly exercised**: two "tenants" share one
  gateway, without quotas, rate limits or isolation (AI Gateway's features stay unused).
- **Version churn.** Pinning to llm-d v1.0 and KServe v0.21.0 implies the instructions may age
  quickly.

## Affected pages

- [[Kubernetes]]
- [[Inference Serving Engines]]

## Raw capture

- [[knowledge-base/raw/sources/Running an LLM Inference Stack on My Laptop Envoy, llm-d, KServe and vLLM — No GPU Required]]

## Citations

- Canonical URL: <https://www.oguzy.me/running-an-llm-inference-stack-on-my-laptop-envoy-llm-d-kserve-and-vllm-no-gpu-required/>
- By Oğuz Yarımtepe on oguzy.me, published December 7, 2026; captured December 8, 2026. In-body
  links carried a `?ref=oguzy.me` parameter. The page name shortens the title, whose colon cannot
  appear in a filename.

## Related pages

- [[Kubernetes]]
- [[Inference Serving Engines]]
- [[Model Routing]]
- [[KV Cache]]
- [[LLM Inference]]
- [[Vinod - KV-Cache-Aware LLM Routing on Kubernetes]]
- [[Rahul Ranganathan - Inference Gateway on GKE]]
- [[William Morgan - Kinference Inference Control Plane for Kubernetes]]
