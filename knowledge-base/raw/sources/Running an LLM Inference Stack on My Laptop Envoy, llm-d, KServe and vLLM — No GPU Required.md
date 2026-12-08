---
title: "Running an LLM Inference Stack on My Laptop: Envoy, llm-d, KServe and vLLM — No GPU Required"
source: "https://www.oguzy.me/running-an-llm-inference-stack-on-my-laptop-envoy-llm-d-kserve-and-vllm-no-gpu-required/"
author:
  - "[[Oğuz Yarımtepe]]"
published: 2026-12-07
created: 2026-12-08
description: "A local kind cluster that shows how Kubernetes routes LLM requests: Envoy Gateway asks llm-d which vLLM pod should answer, and KServe wires it all up from a single resource."
tags:
  - "clippings"
---
For a while now, I have been working on AI platforms: building environments for machine learning engineers with MLflow, Kueue and even integrated development environments. Serving a model was a topic I wanted to try, and it still is: how do you serve models in a multi-tenant way? So I decided to build a demo on my laptop, which has no GPU, and run some inference on it.

Serving LLMs on Kubernetes has its own vocabulary now: InferencePool, Endpoint Picker, ext\_proc, LLMInferenceService. Reading the docs only got me so far. I wanted to see one request travel through the whole stack, read the log line each component writes, and understand who does what.

The result is [llm-inference-demo](https://github.com/oguzy/llm-inference-demo?ref=oguzy.me): a Makefile, a handful of manifests and some scripts that build the stack in a single [kind](https://kind.sigs.k8s.io/?ref=oguzy.me) cluster. It is my attempt to understand the building blocks before using them for real.

## The stack

```
client → Envoy Gateway → llm-d Endpoint Picker (EPP) → vLLM
```
- **Envoy Gateway + Envoy AI Gateway**: the entry point. One shared `Gateway` that everything attaches routes to.
- **llm-d router (EPP)**: decides *which* model server should handle each request.
- **vLLM**: generates the tokens.
- **KServe**: optional. It creates all of the above from one `LLMInferenceService` resource.

The demo has two stages that share the same gateway:

1. **llm-d + simulated vLLM.** Two [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim?ref=oguzy.me) pods pretend to be vLLM (100 ms to first token, 20 ms per token). There's no GPU and no model download, so it's ideal for watching routing decisions.
2. **KServe + real vLLM on CPU.** `facebook/opt-125m` runs on the `vllm-openai-cpu` image. It's tiny and slow, but it's a real model answering real requests.

## The key idea: the router doesn't proxy

This was the part I had wrong in my head. I expected the llm-d router to sit in the data path like a load balancer. It doesn't.

For every request, Envoy pauses and sends the request to the EPP over gRPC, using Envoy's **ext\_proc** (external processing) filter. The EPP scores the pods in the `InferencePool` and replies with a single header naming the pod. Envoy then calls that vLLM pod itself.

The contract between them, `InferencePool` plus ext\_proc, comes from the [Gateway API Inference Extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension?ref=oguzy.me). It's a standard, so any compliant gateway can work with any compliant endpoint picker.

The pool is configured as `FailOpen`. If the EPP goes down, Envoy still sends traffic to a pool pod, just without the smart routing.

## How the EPP picks a pod

My router config uses two plugins:

```yaml
schedulingProfiles:
- name: default
  plugins:
  - pluginRef: prefix-cache-affinity-filter
  - pluginRef: token-load-scorer
```
- **Prefix-cache affinity**: requests that share a long prompt prefix (the same system prompt, for example) go to the pod that has probably cached that prefix's KV already. That saves prefill work.
- **Token load**: everything else goes to the least busy pod.

`make sim-routing` shows this. It sends 10 requests that share a long prefix, then 10 unrelated short prompts, and counts how many each simulator pod served (using each pod's `vllm:e2e_request_latency_seconds_count` metric):

```
$ make sim-routing
Round 1: 10 requests sharing a long prefix
  vllm-sim-56c6cfd5b-k4q7g         10
  vllm-sim-56c6cfd5b-s29k8         0
Round 2: 10 unrelated short prompts
  vllm-sim-56c6cfd5b-k4q7g         5
  vllm-sim-56c6cfd5b-s29k8         5
```

All 10 shared-prefix requests landed on the same pod: once the first one went there, prefix-cache affinity kept sending the rest after it. The unrelated prompts have no common prefix to follow, so the token-load scorer split them evenly, 5 and 5.

## One gateway, two tenants

I first let each project install its own gateway, and it got messy fast. In the final version the gateway is installed separately with `make gateway`, and both projects only attach `HTTPRoute`s to it:

- the llm-d router chart through `httpRoute.inferenceGatewayName/Namespace`
- KServe through `router.gateway.refs` in the `LLMInferenceService`
```yaml
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: opt-125m
spec:
  model:
    uri: hf://facebook/opt-125m
    name: facebook/opt-125m
  router:
    scheduler: {}      # bring in the llm-d EPP
    route: {}          # create an HTTPRoute
    gateway:
      refs:
        - name: inference-gateway
          namespace: llm-gateway
```

From that one resource, KServe creates the vLLM deployment, the EPP, the `InferencePool` and an `HTTPRoute` that matches `/kserve-demo/opt-125m/v1/completions` and rewrites it to `/v1/completions`.

## Following one request

The repo includes an HTML page (`docs/kserve-request-path.html`) that walks one real KServe request through the stack with timings. Some things I learned while building it:

- **One ID ties the hops together.** Envoy's `x-request-id` shows up in the EPP log and as vLLM's `cmpl-…` response ID.
- **Log order isn't event order.** `make kserve-logs` interleaves the gateway, EPP and vLLM logs, and the gateway's access log line comes *last*, even though Envoy saw the request first. Envoy writes the line only when it knows the status and duration, then flushes it on a timer. vLLM (Uvicorn) also logs only after the response is sent.
- **The response passes through ext\_proc too.** The EPP logs "sent response body back."
- **On CPU, opt-125m took about 1.4 seconds** for a 30-token completion, from the moment the EPP received the request to when the response went back.
- **AI Gateway is mostly idle here.** Only its controller runs, to support `InferencePool` backends. Token rate limiting and provider translation need an `AIGatewayRoute`, but KServe creates a plain `HTTPRoute`.
- **With one replica there's nothing to choose.** The scorers still run, but only one pod can win. That's why stage 1 uses two simulated pods.

## Gotchas

- **Envoy's default 32 KiB buffer is too small** for LLM request bodies. A `ClientTrafficPolicy` raises it to 50 MiB.
- **Envoy Gateway needs RBAC to read InferencePools**, and that has to be applied *before* the controller starts, or it can't sync its caches.
- **kind has no LoadBalancer**, so the Envoy service is set to `ClusterIP` through an `EnvoyProxy` resource, and the scripts use `kubectl port-forward`.
- **Pin everything.** Gateway API, the Inference Extension, Envoy Gateway, AI Gateway, llm-d, KServe and vLLM all move fast. All versions live in `versions.env`, matched to llm-d v1.0 and KServe v0.21.0.
- **Multi-node kind is cosmetic.** `kind/cluster-multinode.yaml` spreads the simulator pods across workers, but all nodes share your machine's CPU and RAM, so don't use it for vLLM on CPU.

## Try it

You need Linux with Docker, about 8 cores and 16 GB of RAM.

```bash
git clone https://github.com/oguzy/llm-inference-demo
cd llm-inference-demo
make check-tools        # or: make install-tools-arch on Arch

# Stage 1: llm-d routing with simulated vLLM
make sim-up
make sim-test
make sim-routing

# Stage 2: KServe + real vLLM on CPU (same cluster, same gateway)
make kserve-up
make kserve-test
make kserve-logs        # watch gateway, EPP and vLLM side by side

make down
```

## Other projects in this space

While working on this, I also realized there are other projects on GitHub tackling the same stack. One of them is [BerriAI/inference-stack](https://github.com/BerriAI/inference-stack?ref=oguzy.me): a one-command, open source inference stack that combines LiteLLM, llm-d and vLLM, with a launcher UI, Grafana for metrics and Lens for traces. It runs on Docker Compose, Kubernetes or your own AWS account, and it also has a simulate-without-a-GPU mode.

The goals are different. inference-stack is built to *own and operate* your inference with one install. My demo is a learning lab: it keeps every piece visible and separate (Envoy Gateway, the llm-d EPP, KServe) so you can see how they fit together and follow a single request through them. If you want something running quickly, look at inference-stack. If you want to understand what happens under the hood, this repo might help.

The code is on GitHub: [oguzy/llm-inference-demo](https://github.com/oguzy/llm-inference-demo?ref=oguzy.me). Feedback and PRs are welcome.