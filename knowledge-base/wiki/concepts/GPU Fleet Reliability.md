---
type: concept
created: 2026-10-19
updated: 2026-12-24
tags: [concept, gpu, reliability, distributed-training, infrastructure, systems]
source_ids:
  - src-2026-10-15-netflix-reliable-gpu-compute
  - src-2026-10-04-ben-tovim-ai21-kueue-gpu-fleet
  - src-2026-10-02-epoch-agent-population
  - src-2026-07-17-netflix-in-house-llm-serving
  - src-2026-11-02-anil-compute-islands
  - src-2026-11-05-huggingface-moe-training-handbook
  - src-2026-11-14-intelligentlearn-inference-systems-part-2
  - src-2026-11-24-intelligentlearn-inference-systems-part-4
  - src-2026-12-22-prime-intellect-intellect-5-mini
status: active
---

# GPU Fleet Reliability

## Definition

**GPU fleet reliability** is the work of keeping accelerator capacity fit for distributed training
and serving: detecting hardware that is degraded rather than merely dead, remediating it in proportion
to the fault, making the loss of a machine cheap for running jobs, attributing failures before
retrying them, and measuring the useful work the fleet completes rather than its uptime.

## Why it matters

GPU capacity is expensive, and synchronous distributed jobs make one bad device everyone's problem.
In the collectives described on [[Distributed Training Parallelism]], ranks exchange data every step,
so a gang-scheduled job moves at its slowest member's pace and stops when any member dies. Basic
infrastructure checks answer "is the machine up?"; the costly question is "will this machine run a
collective at full speed for the next three weeks?"

## Current synthesis

### Health is a different control from admission

[[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]] and
[[Netflix - Reliable GPU Compute for Training and Inference]] address adjacent layers that are easy to
merge. AI21's Kueue setup decides **which complete jobs may start and where they can be placed**: eight
free GPUs split 1+1+4+2 across four nodes cannot host an eight-GPU single-node job. Netflix decides
**whether the capacity being scheduled can be trusted**: a machine can pass cloud instance checks and
answer driver queries while a GPU faults under load. Netflix states that its loop works the same way
whether jobs arrive through its batch scheduler, Kueue, or Ray, which is consistent with treating
health as a layer below admission rather than a scheduler feature. Both accounts are first-party
operational reports.

The failure classes differ as well. AI21 notes that a queue guarantee against scheduler preemption does
not stop a cloud provider reclaiming spot capacity; Netflix handles devices and fabric that are present
but unfit. A fleet needs a policy for each, and neither substitutes for the other.

### Degraded is the expensive state

The failures that cost the most time do not crash anything. Netflix's examples are an Elastic Fabric
Adapter with fewer links than expected, so collectives run at a fraction of bandwidth, and a GPU that
answers status queries but faults once a job allocates memory or runs sustained compute. Its planned
policy of treating a GPU running ten to fifteen degrees hotter than its peers as a fault follows the
same logic: within healthy limits, the hot device still sets the pace for the gang. This is the
compute-versus-communication law of [[AI Accelerator Architecture]] seen as a failure mode, where a
weakened link or slow rank becomes the job's bottleneck.

Hence Netflix validates allocations with a short collective run and pairwise network tests before
admission, then looks for a single slow rank during the job instead of only for whole-machine failure.

### The observer can fail too

Netflix's most transferable rules concern the checks themselves: fail closed when a driver or tool
hangs, fall back to the kernel log when the error reader breaks, maintain a per-GPU-family fatal-error
map because vendor catalogs lag, and fail the check when a dependency is missing. The last rule exists
because an upgrade dropped a binary and machines with the wrong adapter count shipped for days.

The vault has the same failure shape at other layers. [[Netflix - In-House LLM Serving]] lost most
engine metrics at an integration boundary (Triton's bridge surfaced **9 of more than 40** vLLM metrics),
and [[LLM Application Resilience]] argues that the dangerous LLM failures return a success status. In
all three, the hazard is a monitor that reports health because it has stopped observing.

### Remediation is graded and blast-radius capped

Netflix separates a *problem* condition, which blocks new work while running jobs continue, from a
*failure* condition reached when the problem persists past a per-condition tolerance window. Actions
escalate from killing a wedged job to resetting one GPU, rebooting, and only then terminating and
replacing hardware that fails a trusted test. A cap on simultaneous disruption keeps a bad rollout of
the checks from tearing down a cluster, and immutable GPU identifiers keep repeatedly failing devices
from rejoining the pool under new instances.

### Retry needs attribution

Checkpoints and elastic workers make machine loss cheap, but automatic retry is only safe after a
failure is classified as platform or application. Netflix's example is a class of NCCL timeouts that
looked like network faults and turned out to be data-loading stalls at high worker counts: retrying them
as hardware failures would have cycled healthy machines and left the cause in place. A collective
library's timeout is a symptom surface shared by fabric faults, slow ranks, and input pipelines.

### Measure useful work, not uptime

Netflix optimizes **goodput**, "the useful work the fleet completes", and splits each of its three
objectives (availability, job-start success, job success) into hardware, driver, platform, and user
causes. That is not the request-level goodput on [[Serving Benchmarks and Goodput]], which counts
completions under per-request latency targets, and the two should not be compared numerically. Both
reject the flattering denominator: uptime for a fleet, raw throughput for a server.

The same layering appears in [[ML Systems at Scale]], where the AI21 account and
[[Jason Li - How Many AI Agents Could We Run]] together keep raw supply, allocatable capacity, delivered
goodput, and useful work distinct. Health adds a step between allocatable and delivered: capacity can
be allocatable and still unfit. AI21's headline makes
the parallel point for scheduling: an **83% time-to-start reduction** for hero jobs is not an 83%
training-throughput gain.

Netflix's reported results are **>99.95%** GPU-node availability and job success rising from **~98% to
above 99.5%**, with no measurement window, fleet size, or denominators, and no targets in the captured
text despite a sentence promising illustrative ones.

### Partitioning changes the unit of capacity, and possibly of failure

For small inference jobs, Netflix uses MIG partitions for memory-level isolation and reconfigures them
without restarting machines. With device-level allocation through Kubernetes Dynamic Resource
Allocation, once Karpenter supports it, one faulty GPU could be isolated while the rest of the machine
keeps serving. That capability is conditional in the source. Placement also has an internal topology:
a GPU paired with a network adapter or CPU on the wrong PCIe root pays a bandwidth penalty.

## Tolerating late participants instead of waiting for them

The controls above detect and repair inside one fleet: find the degraded device, drain it, retry the
job. [[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]] describes the
complementary design for training across separate clusters, where slow links and late participants
are expected rather than exceptional. Updates are exchanged on a staggered schedule, and a
late-arriving update can still be committed. Transfers are chunked so any healthy connection can
claim a chunk; connections are kept warm with heartbeats and reconnect with jitter; only missing
pieces are resent, with a bounded number of duplicates; and redundant transfers launched at a
deadline "cut tail latency". The author expects such methods to let runs absorb preemptible capacity
and mixed accelerator generations.

This changes what "degraded" costs. In the gang-scheduled jobs above, one slow rank paces every
member; in a staggered cross-site scheme a slow site delays only its own contribution. The trade is
a different failure class. The author concedes that "one faulty or compromised site can quietly
degrade or tamper with the model", and the health checks above verify a device, not the updates a
remote site sends. The post proposes training goodput plus final model quality as its measures, but
reports neither goodput nor failure statistics for its own runs, so the robustness is argued rather
than shown.

## Pre-flight checks for one team's allocation

Netflix describes health checking for a whole fleet.
[[Nouamane Tazi et al - The Ultimate MoE Training Handbook]] describes the same discipline for a research
team renting nodes, run before any MoE training starts. Its checks follow the "degraded is the
expensive state" pattern above.

**Run diagnostics on every node.** NVIDIA's DCGM diagnostics have several levels. Level 1 is meant
for readiness checks, while levels 3 and 4 are administrator post-mortem tests. In the authors'
cluster, a level 2 run found thermal violations alongside failed PCIe and memory tests on three GPUs
in one node.

**Test the collective the job will use, against a baseline for the same node count.** An MoE
exchanges tokens with all-to-all, not all-reduce, and the two behaved very differently on the same
machines. One two-node allocation reached **398.52 GB/s** for all-reduce but only **39.84 GB/s** for
all-to-all, against a two-node all-to-all baseline of **77.14 GB/s**. The baseline also depends on node
count: the sweep reached **77.14**, **39.25** and **30.91 GB/s** on two, four and eight nodes. The
suggested starting policy is to accept an allocation at **90%** of its own baseline, about 69 GB/s for
two nodes, plus a passing correctness check. A fixed threshold fails both ways: 33 GB/s would accept
the slow two-node result and reject the normal eight-node one. The slow allocation also had NCCL
tuning variables set and ran on different nodes, so the authors could not separate the two effects.
This sharpens Netflix's "short collective run" before admission: the test should use the job's
collective and a baseline per node count.

**Check the transport, not only the request.** Two runs that requested EFA still logged "Using
network Socket" and ran about **25x** slower than an EFA run. This is Netflix's missing-dependency
case again: the configuration asked for the fast fabric, and nothing failed when it was not used.

**Attribute numerical failures before retrying.** By default Megatron reruns a step whose loss or
gradients contain a NaN on the same GPU. If the NaN repeats, it exits with code 16 so the job
restarts from a checkpoint on another GPU, where a second rerun separates a faulty GPU from a NaN the
data or model really produced. This is the platform-versus-application attribution described above,
built into the training loop. Megatron can also repeat hardware checks during training at a set
interval.

These are one team's procedures on one cloud, not fleet statistics.

## Serving fleets lose in-flight state, not checkpoints

The open question below notes that always-on inference does not checkpoint.
[[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]] gives a
layer-by-layer account of what a serving fleet loses instead, drawn from papers the author read end
to end:

- **Capacity (L0).** SpotServe shows that preemption endangers **in-flight request state**, and
  recovery needs migration or recomputation. This is the serving counterpart to AI21's point above
  that a queue guarantee does not stop a provider reclaiming spot capacity. The claim that a
  long-context request has more state to rebuild is the author's own derivation from linear KV
  growth. SpotServe never writes recovery cost as a function of request length, so whether spot
  capacity pays less under long-document traffic stays "pending measurement".
- **Replica composition (L3).** Disaggregation adds a failure dependency: the prefill-to-decode
  handover "manufactures fault propagation". DistServe implements neither preemption nor fault
  tolerance, and in the paper's words one failed decode instance "could potentially cripple the
  entire service and cluster". In the vault's reading, this resembles the gang dependency in
  synchronous training, where one member can stop the group.
- **Substrate (L1).** A burst that requires scaling out exposes the time needed to materialize
  another replica. HydraServe measured a production cold start of **>40 s**, of which host-to-GPU
  weight transfer was only about **2 s**. By the paper's own account, pulling the model from remote
  storage was the main bottleneck. If burst duration ÷ cold-start time is below 1, scaling out
  "cannot arrive in time", and the lever is admission or degradation, not the replica count.
  Prewarming trades that delay for idle GPUs.
- **Contract (L5).** A study of production inference incidents finds HTTP 500s in **74%** of
  incidents, which the paper attributes to a monitoring gap. Requests kept being routed to engines
  that could not serve them. The most common response was "No action/monitor only", at **48%**. The
  load balancer already had health probes and capacity-aware routing. The recommendation was to
  expand their coverage, while admission and degradation policies had to be retrofitted. This
  repeats this page's "health is a different control from admission" at serving scale. Health
  signals only help if they reach the router, and someone must still decide who is sacrificed when
  capacity is short.

[[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]] turns this into
measurements. L0's cost is "availability and state rebuilding". L1's signal is that scaling cannot
keep up with bursts or that GPU utilization stays low. Operators should measure the full
distribution from scale-out decision to a ready replica rather than one mean. HydraServe's >40 s is
scoped to that paper's environment. The evidence base is thin by the author's own account. The
corpus holds only **3** L5 papers, which the author calls "first of all an artefact of how I
searched", because L5 had the smallest query budget. L0 holds only **5** papers despite a cap of
150, which the author reads as query terms that miss the layer's vocabulary. Neither count is a
finding about the field.

## Operating a pretraining run with agents

[[Prime Intellect - INTELLECT-5-mini and Automated Pretraining Research]]

A 5.5-day run on 1,024 H100s reportedly maintained 91.6% goodput while an agent coordinated monitoring,
evaluation and failure recovery. The number describes useful work for the whole job; without an operator
comparison it cannot quantify how much downtime automation prevented.

## Open questions

- How much immediately schedulable capacity does a fleet give up by holding new machines until checks
  run twice, and when does that trade stop paying for itself?
- How accurate is platform-versus-application attribution in practice, and what does a
  misclassification cost in each direction: masked job bugs or recycled healthy machines?
- Training survives loss through checkpoints; always-on inference does not checkpoint. Which of these
  controls carry over to serving fleets, and which belong to routing and replica management instead?
- Can fleet-level goodput and request-level serving goodput be connected for a fleet that both trains
  and serves on shared hardware?
- Should operators share immutable-device failure records across tenants or with providers by default?
- When training spans providers, what plays the role of a health check for a remote site's updates?
  The compute-islands post names silent degradation or tampering by one site as a risk but proposes
  no verification mechanism.
- How much variation is normal within one node count? The handbook's 90%-of-baseline rule needs
  repeated runs on known-good nodes to set, and it reports one baseline per count.
- How does the cost of recovering a preempted or failed serving instance grow with in-flight context length? intelligentLearn derives that long-context requests have more state to rebuild, but SpotServe runs no sequence-length sweep, so the crossover against spot savings is unmeasured.

## Related pages

- [[Netflix - Reliable GPU Compute for Training and Inference]]
- [[Asaf Ben-Tovim - How AI21 Manages Its GPU Fleet with Kueue]]
- [[Netflix]]
- [[Distributed Training Parallelism]]
- [[Serving Benchmarks and Goodput]]
- [[ML Systems at Scale]]
- [[Model Factory]]
- [[AI Accelerator Architecture]]
- [[Jason Li - How Many AI Agents Could We Run]]
- [[Netflix - In-House LLM Serving]]
- [[LLM Application Resilience]]
- [[Inference Serving Engines]]
- [[Google Cloud]]
- [[NVIDIA]]
- [[Rohan Anil - The Hitchhiker's Guide to Training on Compute Islands]]
- [[Nouamane Tazi et al - The Ultimate MoE Training Handbook]]
- [[Mixture of Experts]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 2 - Six Layers to Investigate]]
- [[intelligentLearn - Designing LLM Inference Systems, Part 4 - Putting It to Work]]
- [[intelligentLearn]]
