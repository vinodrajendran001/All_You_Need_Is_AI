---
title: "Inside KernelOPT: How We Optimize PyTorch Models with Triton"
source: "https://xaheli.github.io/blog/2026/kernelopt/"
author:
  - "[[Aheli Poddar]]"
published: 2026-12-31
created: 2027-01-01
description: "Follow a PyTorch linear layer from the Inductor trace through five rounds of GPU profiling and Triton search, then see where the gains held up across 250 KernelBench problems."
tags:
  - "clippings"
---
Once `torch.compile` has chosen which operations to fuse and how to run them on the GPU, where do you look for the next speedup?

During my internship with the PyTorch Engineering team at Red Hat, we built [KernelOPT](https://github.com/TorchedHat/KernelOPT) to explore that question.<sup><a href="#ko-team-note" aria-label="Read the KernelOPT team note">*</a></sup> It reads the GPU code PyTorch generates, uses profiles to guide a language model through a series of Triton edits, and puts the selected code back into the model for a final benchmark.

Our paper, [KernelOPT: Dispatch-Aware Agentic Search for GPU Kernel Optimization](https://arxiv.org/html/2609.30059v3), describes how we use the compiler’s choice of kernels to guide the search. Let’s follow one run on [KernelBench](https://github.com/ScalingIntelligence/KernelBench), the benchmark we used to evaluate KernelOPT. In this example, the output of a linear layer feeds both a sigmoid and a residual connection.

```python
# x: [1024, 8192]    weight: [8192, 8192]    bias: [8192]
z = x @ weight.T + bias
y = z + 2.0 * torch.sigmoid(z)
```

If we write `z` to GPU memory between those lines, we’ve just materialized a **32 MiB** tensor. Every output element needs its corresponding value of `z` twice. Could the program that computes a tile of the matrix product also apply the sigmoid and add the residual while it still has the tile?

![A separate epilogue reads a 32 MiB intermediate. A fused program uses one tile of z for both the sigmoid and the residual before storing the output.](https://xaheli.github.io/assets/img/kernelopt/fusion.svg)

Figure 1. Two ways to schedule the same expression. The orange tile feeds both branches of the fused epilogue. The intermediate occupies 32 MiB. Actual traffic depends on the schedule and cache behavior.

Our first working Triton implementation already did this. Its standalone call took **6.022 ms** on an H200. The compiled PyTorch model took **2.705 ms**. We had fused the operations and still had more than a factor of two to make up.

Five rounds of search later, the assembled model ran in **1.894 ms**. I’ll follow the changes that got us there, then look at what happens when a kernel is one of several in a larger model. Across 250 problems, 70 had a reported model speedup above 1.03× over `torch.compile`.

Jump to a section

## How KernelOPT chooses what to rewrite

KernelBench groups problems into single operators (L1), sequences of operators (L2) and model architectures (L3). Our linear layer is **L2-070**.

In [the first 34 lines of the run](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/run.log#L1-L34), Inductor produces two kernels. KernelOPT puts the linear layer, sigmoid, multiplication and addition in one group. The first attempt fails during execution. The generator gets the error back, tries again and passes comparison with eager PyTorch. That second attempt becomes the starting point for search.

![A passing synthesis enters standalone search. If no group passes, KernelOPT extracts eligible Triton bodies from Inductor and tests their replacements in the model.](https://xaheli.github.io/assets/img/kernelopt/routes.svg)

Figure 2. The two paths through the PyTorch workflow. The case numbers show which route each example took.

Why bother tracing if we’re going to generate code? A PyTorch expression doesn’t tell us where the compiler will put the boundaries between launches. An Inductor wrapper does. It shows generated Triton bodies, the buffers that connect them and calls out to libraries. In the [tracing step](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/synthesis/graph_tracer.py#L145-L153) we enable max-autotune and request Triton backends for matrix multiplication and convolution. Those settings can themselves change dispatch.

On the [synthesis path](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/synthesis/fuse_groups.py), we use what we learn from this trace to describe work to the generator. Even a group marked external can be merged into a larger unit. On the [other path](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/cli.py#L665-L712), when no generated implementation passes, we extract the compiler’s program and work inside it. A local replacement can change a Triton body while the surrounding library calls stay in place. That cuts down the code the agent has to reconstruct. It also rules out some interesting fusions across those calls. If there are no Triton kernels to extract, the CLI writes a compiler fallback and exits before timing.

This is the scope of *dispatch-aware* in KernelOPT. To see which calls survive for a particular model, look at the [assembled program](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/final_model.py#L208-L221). We’ll come back to that external convolution.

## From 255 registers to 140

The unit of search is a runnable file. It contains the Triton kernel, a Python function that launches it and a generator for example inputs. A standalone Triton or Helion input can enter here directly.

For L2-070, the profiler runs NVIDIA Nsight Compute (NCU) on the standalone file. KernelOPT passes the source and the profile to a planner. An executor turns each proposal into code. After checking the outputs, we profile the surviving programs and feed the measurements into the next round.

Here’s the [recorded path](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/search_tree.json) to the implementation KernelOPT selected. The number identifies the round and the letter identifies the plan. For instance, 5B means plan B in the fifth round.

![The profiled duration along the recorded path falls from 8.00 ms to 7.94, 4.05, 3.93, 3.90 and finally 2.78 ms.](https://xaheli.github.io/assets/img/kernelopt/path.svg)

Figure 3. One path through the search tree. The labels summarize the proposals. These times measure profiled launches. The opening numbers measure calls to the standalone file and the models.

The planner proposed using single-pass TF32 in round four to reduce register spills. In the [code for 4C](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/tree_kernels/8824c8bd.py), the dot product still specifies `tf32x3`. So does [5B](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/tree_kernels/230db585.py). The [initial synthesis](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/synthesis/kernel_0_fused_fused_addmm.py) disables TF32, and [2A](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/tree_kernels/d1ecc427.py#L76) already requests `tf32x3`. That arithmetic choice changed earlier in the search.

Here’s the part of 5B that makes the last plan plausible, with pointer updates and masks omitted. Each program owns a rectangle in the output. The two loads advance through the shared dimension K. The accumulator lives across the entire loop.

```python
acc = tl.zeros((BLOCK_M, BLOCK_N), dtype=tl.float32)
for k in range(0, tl.cdiv(K, BLOCK_K)):
    # Load X[M tile, K tile] and W[N tile, K tile] in dot order.
    acc = tl.dot(x_tile, w_tile, acc, input_precision="tf32x3")

z = acc + bias[None, :]
result = tl.sigmoid(z) * scaling_factor + z
```

What happens if we halve both tile dimensions? A 128 × 128 tile contains 16,384 FP32 accumulator values. Divided evenly over 128 threads, that’s 128 values per thread before counting input fragments, pointers or temporaries. Try selecting **64 × 64** below. Watch how the work moves from each thread to the launch grid.

**512** programs for the full output

**128** accumulator values per thread

**64** programs per row strip of X

**8** programs per row strip of W

The grid shows a 512 × 512 corner of the output. Each cell is one program. Counts assume 128 threads per program and an even split of the accumulator.

There is a price. Halving the N tile doubles the number of programs that need a given strip of X. Halving the M tile does the same for W. How often those loads hit cache depends in part on the order in which we visit tiles. [The launch code](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/final_model.py#L52-L99) groups M tiles in eights. It walks down a group of rows before advancing to the next column tile, giving nearby programs a chance to reuse weights.

| What changed | 4C | 5B |
| --- | --- | --- |
| Autotune configurations | 13 | 23 |
| Distinct output tile shapes | 7 | 3 |
| K tile sizes | 16, 32 | 32, 64, 128 |
| Programs profiled | 512 | 2,048 |
| Threads per block | 128 | 128 |
| Registers per thread | 255 | 140 |
| Achieved occupancy | 12.28% | 17.88% |
| Profiled duration | 3.900 ms | 2.780 ms |
| Standalone call | 1.919 ms | 1.884 ms |

The child actually offers **more** configurations while narrowing the output tiles to 64 × 64, 64 × 128 and 128 × 64. It also changes pipeline options and drops an early guard. The [parent profile](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/fused_fused_addmm_iter4_planC_reduce_local_memory_spills_via_tf32_sing_profiling_context.json) and [child profile](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/fused_fused_addmm_iter5_planB_reduce_accumulator_tile_size_to_break_25_profiling_context.json) show the drop in registers and a rise in achieved occupancy, the fraction of the maximum possible active warps that were active on average.

The tempting explanation is that the smaller accumulator fixed a register bottleneck. Look at the last two rows first. The profiler sees a 1.120 ms difference. The standalone call changes by just 35 µs. We asked NCU to profile **the first matching launch**. A file with an autotuner can issue many launches before settling on a configuration. The 128 × 128 and 64 × 64 grids fit the two profiles. We can’t identify the warmed configuration from those profiles, or assign the difference to one edit.

## How KernelOPT selects a candidate

There are two searches going on here. Triton’s autotuner tries different launch configurations for a single implementation. KernelOPT changes the implementation itself, including the configurations the autotuner gets to try.

In our [LangGraph workflow](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/langgraph_pipeline.py), a strategy analyst interprets compute and memory utilization alongside NCU’s performance rules. The planner uses that context and a short history of previous attempts. The executor can repair an edit using the errors from execution or validation. Candidates that still fail the isolated check drop out before profiling. A summarizer records what changed and how the attempt fared.

All four profiles in [round four](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/optimization_log.md#L121-L145) still show 255 registers per thread. The summary for 4A points out that pruning large configurations left a 128 × 128 accumulator in the search space. By round five the planner had eight entries in memory. Three of its next four proposals targeted the accumulator tile. You can see the idea recur even though we can’t tell how much the summary influenced it.

We used up to five rounds per target and kept up to four lines of search alive. The [planner](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/langgraph_pipeline.py#L960-L1054) splits a nominal budget of four plans across them. In the final round it added a fifth, a backup autotuning plan. Two candidates, B and D, traded places depending on the timer. B was 10 µs faster in the profiler. D was 104 µs faster when we benchmarked the callable directly.

![Plan C has no timing. B wins the profiler comparison at 2.780 ms and D wins the callable comparison at 1.780 ms.](https://xaheli.github.io/assets/img/kernelopt/timers.svg)

Figure 4. Round five of L2-070. Each column starts at zero. Shorter bars mean lower latency.

We kept **B**. To understand why, follow [the profiler invocation for C](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/run.log#L614-L648). For B and D the runner passes `--profile-only`. For C the argument list is empty. After running its kernel, [C’s own test](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/fused_fused_addmm_iter5_planC_force_small_accumulator_tile_to_break_re.py#L136-L163) therefore computes a PyTorch reference and calls `torch.allclose` with `rtol=1e-3` and `atol=1e-5`. The assertion fails. C had passed the search loop’s earlier comparison, which can use a different reference and a more generous absolute tolerance.

The profiler process exits with an error. Because [the separate benchmark](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/langgraph_pipeline.py#L1790-L1845) comes **after** profiling in the same try block, C has no standalone time. It still carries its earlier correctness flag.

That one missing value changes the comparison for the whole round. Here’s the [best-candidate update](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/langgraph_pipeline.py#L2100-L2138) in abbreviated form.

```python
all_timed = all(c.wall_ms < float("inf") for c in candidates
                if c.correctness_passed)
if all_timed:
    winner = min(candidates, key=lambda c: c.wall_ms)
else:
    winner = min(candidates, key=lambda c: c.latency_ns)
```

Despite its name, `wall_ms` comes from [Triton’s CUDA-event benchmark](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/functions/benchmark.py#L87-L123) of the callable. Here `latency_ns` comes from NCU. With C missing, the second branch ran and 5B beat 5D. The switch also displaced [3A](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/run.log#L349-L400), which had taken **1.574 ms** in the standalone benchmark, faster than either finalist. Of the three, only 5B reached the final model benchmark. We don’t know which would have been fastest end to end.

Why the best candidate and the next beam can differ

The [beam update](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/langgraph_pipeline.py#L2223-L2258) answers a different question. Which candidates get another round of edits? It filters for a passing isolated check and finite profiler latency. When a search tree is available, its [upper confidence bound score](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/search_tree.py#L155-L180) adds an exploration bonus to the nonnegative speedup. Without a tree, shorter latency ranks first. The selector takes representatives of distinct chains before filling open slots from the remaining candidates.

In L2-070, all 17 nodes in the [saved tree](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/search_tree.json) have an expansion count of zero. With those counts the bonus contains `sqrt(log(1) / 1)`, which is zero for everyone. The snapshot gives us no evidence that the bonus changed the ranking in this run.

A branch can therefore survive long enough for another idea to be tried on it, even when it loses the current timing comparison.

I checked which implementation reached the assembled model by comparing files. The [5B source](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/tree_kernels/230db585.py) and [saved winner](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/opt_fused_fused_addmm/best_kernel.py) are byte-for-byte identical. Parse the [final program](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/final_model.py) and remove its module docstring, and the Python syntax trees match too, including the autotune decorator. That pins down the source. A separate process can still select a different launch configuration.

| Comparison | Starting point | B | Speedup |
| --- | --- | --- | --- |
| NCU launch | 8.000 ms | 2.780 ms | 2.88× |
| Standalone call | 6.022 ms | 1.884 ms | 3.20× |
| Model vs. compile | 2.705 ms | 1.894 ms | **1.43×** |

The first two rows start from our synthesized file. The third starts from a much faster competitor, `torch.compile`. In the [final report](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_070/run.log#L701-L709), eager PyTorch took 2.746 ms. The ten-microsecond difference between B’s standalone and model times is tiny compared with the change in baseline. Here we can account for most of the apparent drop from 3.20× to 1.43× just by reading the left column.

## What the numerical checks actually compare

C is a good reason to ask what “passed” means. In this system the answer depends on the caller. For a typical model run, these are the references we use. Seeds reset the random number generator for test data. They don’t repeat the search.

| Decision | Reference | Test |
| --- | --- | --- |
| [Start from synthesized code](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/synthesis/validate_eager.py) | Original eager model | Seeds 0 and 42, both tolerances 1e−4 |
| [Admit an edit](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/functions/correctness.py#L45-L162) | Standalone file, when supplied | Dry run, then seeds 0, 42 and 1337, both tolerances 1e−3 |
| [Keep a swap](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/multi_kernel.py#L55-L130) | Eager for values, current assembly for time | May trigger another search for that target |
| [Check the final model](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/functions/benchmark.py#L263-L436) | Eager on corresponding inputs | Seeds 0, 42 and 123, starting at 1e−4 |

The standalone file may itself have been synthesized. An edit can closely match it and still accumulate enough error to miss the original eager output. Without a standalone reference, a correctness agent can generate a CPU implementation and its own test specification.

The two per-swap checks have a subtler failure mode. If either helper catches an internal exception, it logs the error and allows the swap to proceed. The CLI checks the assembled model separately.

Even “corresponding inputs” takes work. Inductor can lift a model’s weights into the argument list next to the data tensors. Calling two independent input generators with the same seed won’t help if one draws a random weight where the other uses a trained parameter. The verifier tries to capture the flattened arguments with a custom compiler backend, retain model state and substitute the data inputs. If reconstruction or execution on those arguments fails, it can fall back to checking structure, finite values and non-degeneracy on the candidate’s own inputs. That path leaves numerical agreement unresolved.

How an error ratio of 200 can pass the double-precision check

Suppose eager FP32 and the candidate disagree. We try a double-precision reference and measure the largest absolute error of each output against it. Call those errors **e** and **c**, and let **a** be the largest absolute eager value.

For **e ≥ 1e−8**, the code accepts either **c / e ≤ 10** or **c ≤ max(0.005, 0.001a)**. Take a hypothetical output with a = 1, e = 0.00001 and c = 0.002. The ratio is 200, yet 0.002 clears the absolute bound. For **e < 1e−8**, the check instead requires **c / max(a, 1e−12) ≤ 1e−4**.

The distinction matters for matrix products. A tolerance says how much output error we’ll accept. To find out how the products were computed, we still have to inspect the operands, the dot instruction’s precision setting and the accumulator.

## What happens when we swap one kernel

In **L2-034**, [synthesis failed](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/run.log#L55-L85) and we took the second route in Figure 2. Inductor left a transposed 3D convolution in an external call. Its output is a tensor of shape `[32, 64, 32, 64, 64]`. The next kernel processes the last dimension in rows of 64, combining bias, layer normalization and GELU. There are 4,194,304 rows.

[The search summary](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/run.log#L637-L676) gives 717.41 µs before optimization and 23.33 µs after. The model goes from 2.073 to 2.085 ms. The isolated ratio is **30.75×**. The archived standalone launch could reach at most **3.125% of the rows**, so that ratio tells us little about the cost of doing the whole operation. The assembled model uses Inductor’s own launcher. We measured that model separately.

How to check the work behind the 23.33 µs measurement

Look at [the archived standalone wrapper](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/kernel_0_triton_per_fused_convolution_g/best_kernel.py#L119-L137). I’ve shortened the kernel name.

```python
grid = (triton.cdiv(4194304, 128),)
epilogue[grid](arg_0, arg_1, arg_2, arg_3, 4194304, 64)
return arg_3
```

Two lines here change how I read the result.

**The return value.** The [store](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/kernel_0_triton_per_fused_convolution_g/best_kernel.py#L86-L120) writes into the first pointer, `arg_0`. The wrapper returns `arg_3`, a 64-element vector read by the kernel. Comparing only the returned tensor could miss a wrong result in every row. In [the model](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/final_model.py#L209-L221), the convolution output takes three names as its storage is reused. `buf0` becomes `buf4`, then `buf5`. The epilogue mutates `buf5` and the model returns that very buffer.

**The grid.** The wrapper always starts 32,768 Triton programs. Program number *p* handles rows from `p * XBLOCK` through `(p + 1) * XBLOCK - 1`. The autotuner can change `XBLOCK`. The wrapper has already decided how many programs will run.

The [profile](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/kernel_0_triton_per_fused_convolution_g/best_kernel_profiling_context.json#L8-L17) records 64 threads per block. That’s [two warps](https://triton-lang.org/main/python-api/generated/triton.Config.html) on this GPU. Of the [48 configurations](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_034/kernel_0_triton_per_fused_convolution_g/best_kernel.py#L9-L68) in the saved program, only six use two warps. They all set `XBLOCK` to 1, 2 or 4. Even the largest of those tiles reaches just **32,768 × 4 = 131,072 rows, or 3.125% of the tensor**.

So we can rule out full coverage for the profiled launch without knowing the exact tile. Reading and writing all 4,194,304 × 64 FP32 values in 23.33 µs would also imply **92 TB/s** of effective bandwidth. For scale, the [H200 SXM](https://www.nvidia.com/en-us/data-center/h200/) has 4.8 TB/s of peak HBM bandwidth. Caches can make effective and physical traffic differ. The grid calculation gives us the decisive evidence here.

Why did the slower model survive? The local gate allowed up to 1.03 × 2.073 = 2.135 ms for the current assembly. The 2.085 ms result cleared it. The [CLI’s separate cutoff](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/cli.py#L869-L902) for keeping a final candidate is a speed ratio of 0.97. The printed 0.9940× also cleared that. We counted it as **matched**. An optimized result in the paper had to exceed 1.03×.

Amdahl’s law is useful once we can establish equal work. If a fraction *f* of a serial model speeds up by a factor *s*, the new fraction of original runtime is `(1 - f) + f/s`. Even a perfect 30× improvement on 2% of a model would yield only about 1.02× overall. Here 2% is illustrative. We’d need matched in-model timings to estimate *f*, and a verified launch to put the isolated ratio in for *s*.

## One tensor, six launches

For a closer look at what an extracted kernel loses, take **L3-047**. The model starts with a batch of 2,048 examples, each containing 100 descriptors of length 512. It produces a vector of length 16,384 per example. The interesting intermediate has just 32 numbers per example.

Start at [the bottom of the generated file](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level3/kernel_047/final_model.py#L813-L861). The `.run(...)` calls give us the execution order, the arguments tell us which values cross launches, and the assignments reveal which names share storage. I’ve numbered the calls in order.

![K0 and K1 share storage. K2 and K3 produce buf5 and buf6. K4 reads both and a weight to make buf7. K5 reads all four tensors.](https://xaheli.github.io/assets/img/kernelopt/buffers.svg)

Figure 5. Data dependencies in L3-047. All six launches use the same CUDA stream. A fork shows two consumers of a value.

K0 projects the descriptors onto 32 columns. K1 applies batch normalization and prepares the softmax in place. K2 uses the assignments to form weighted sums of descriptors in `buf5`. K3 sums the assignments themselves into `buf6`. Now look at K4, whose generated name includes `linalg_vector_norm`.

For batch *b* and column *c*, [K4](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level3/kernel_047/final_model.py#L592-L621) computes the equivalent of this PyTorch expression.

```python
residual = buf5[b, c, :] - buf6[b, 0, c] * arg6[0, :, c]
buf7[b, 0, c] = (residual * residual).sum()
```

You can recover that expression from the pointer offsets. Flatten the output coordinates into `i = 32*b + c`. At reduction index `r`, the first load uses `512*i + r`. Consecutive values of `r` sit next to each other in `buf5`. The weight load uses `i % 32 + 32*r`. The same walk through the descriptor now takes steps of 32 floats. The assignment sum at offset `i` stays constant for all 512 terms.

There’s no square root in K4. It stores **the squared norm**. [K5](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level3/kernel_047/final_model.py#L708-L770) takes the square root, clamps the denominator and computes the normalized residual. It also normalizes across the flattened descriptor. That explains why K5 still needs the original inputs to K4. Passing forward only the 32 scalars saves materializing a second tensor of 2,048 × 32 × 512 residuals, at the cost of computing residuals again.

The [standalone reduction body](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level3/kernel_047/kernel_4_triton_red_fused_linalg_vector/best_kernel.py#L32-L61) appears in the assembled file. The [whole model](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level3/kernel_047/run.log#L4023-L4048) took 0.848 ms against 0.918 ms compiled, a 1.08× result across six launches. The timing covers the whole computation. To measure K4’s contribution alone, we’d need to hold the other five launches fixed and time the model with and without that one replacement.

## What happened across 250 problems?

We ran KernelBench on NVIDIA H200 with Claude Sonnet 4.6 through Vertex AI. The study used about 1,100 GPU-hours and 115 million tokens. To see where the gains came from, I reconstructed the following charts from the [per-problem results](https://github.com/TorchedHat/KernelOPT/tree/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench). Each of the 100 L1, 100 L2 and 50 L3 problems gets one outcome.

![L1 has 36 optimized, 48 matched, 16 fallback. L2 has 23, 43, 34. L3 has 11, 4, 35. Most retained speedups cluster near one.](https://xaheli.github.io/assets/img/kernelopt/suite.svg)

Figure 6. The bars count all problems. Each dot below represents one retained candidate. Speedup uses a logarithmic axis so the largest improvements fit on the same scale.

A kept factor above 1.03× counts as optimized. The other kept results fall in the matched band, which includes small slowdowns. Of 85 fallbacks, 73 were performance rejections, five stopped at verification and seven produced no extracted Triton kernel. For the compiler comparison, we assign each fallback 1×. We then average the logarithms of the factors and exponentiate to get the geometric mean.

| Level | All vs. compile | Median | Optimized only | All timed vs. eager |
| --- | --- | --- | --- | --- |
| L1 | **1.40×** | 1.01× | 2.54× | 1.72× (99) |
| L2 | **1.15×** | 1.00× | 1.84× | 1.79× (100) |
| L3 | **1.07×** | 1.00× | 1.37× | 1.56× (39) |

On L1, the median operator gained just 1% even though the geometric mean was 1.40×. The optimized-only column answers a narrower question about the 36, 23 and 11 successes. The eager comparison covers 238 problems because the five verification stops and seven early fallbacks happened before timing. For timed fallbacks it compares eager with the compiler.

Download the data and check the accounting

[Download the 250 rows](https://xaheli.github.io/assets/data/kernelopt/outcomes.csv). The last column gives each log’s path in [this revision](https://github.com/TorchedHat/KernelOPT/tree/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d). Use `aggregate_factor` for the compiler comparison. `candidate_vs_compile` keeps the reported ratio before fallback substitution when available. The printed factors have limited precision. Recomputing them by dividing rounded millisecond values can change the result.

Two logs (L3-018 and L3-044) have multiple terminal reports. I used the last one in each, so associations with earlier attempts are uncertain. Three fallbacks (L1-041, L1-047 and L1-049) still have generated code in their saved files. The table describes outcomes under the reporting rule. Rerunning every saved file would be a different experiment.

The [study setup](https://arxiv.org/html/2609.30059v3#S5) reports max-autotune. The [final timing helper](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/functions/benchmark.py#L510-L555) calls `torch.compile(model)` without an explicit mode, warms it up and times each implementation in a separate process. The trace’s forced backends don’t establish the final benchmark settings. Repeating calls inside `do_bench` gives us no estimate of variability across independent agent runs.

### How often did the two measurements disagree?

The paper reports **37 out of 126**. The denominator counts problems with a readable search summary from the path that edits the compiler artifact. Sixteen of those list just one optimization target. A summary counts targets, including failed and skipped ones. It doesn’t enumerate all the GPU launches.

![Of 126 summaries, 56 report an isolated gain. Of those, 18 improved end to end, 21 matched, 16 regressed and one failed verification.](https://xaheli.github.io/assets/img/kernelopt/counts.svg)

Figure 7. The 37 cases in the paper combine the 21 matched models and the 16 performance fallbacks.

Dividing 37 by 126 gives **29.4%**. That’s the share of all eligible summaries with both an isolated gain above 1.03× and a measured model result that didn’t clear the same threshold. Ask instead what happened *given that the summary showed a gain*, and the denominator shrinks to 56. Of those, 37 matched or regressed, 18 improved, and one failed verification.

Those fractions describe what the summaries tell us. The [swap loop](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/multi_kernel.py#L330-L407) can reset an isolated factor to one after rejection, and retries can replace an earlier result. For L2-034, the summary still includes the partial launch. That’s why I read these counts as a measure of how often the search report and the model benchmark disagree.

### What drives the long tail?

Three source changes explain why I wouldn’t use the aggregate as a prediction for an arbitrary matrix multiply.

**L1-012 · 88.63×.** Multiplying a dense diagonal matrix by B is an expensive way to scale rows. In row *i*, the only surviving term is `d[i] * B[i, j]`. The [generated implementation](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level1/kernel_012/final_model.py#L68-L80) does a load and multiply per element instead of a dot product. A square problem goes from cubic to quadratic work.

**L2-018 · 33.11×.** A linear layer produces N features per row, only to sum them immediately. Exchange the order of the two sums and the whole expression becomes a matrix-vector product.

```python
# Before, with x[M, K] and weight[N, K]
y = (x @ weight.T + bias).sum(dim=1, keepdim=True)

# Equivalent in real arithmetic
y = (x @ weight.sum(dim=0) + bias.sum()).view(-1, 1)
```

The following max, mean and two log-sum-exp operations each reduce a dimension that now has length one. They return the same scalar. The [actual wrapper](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level2/kernel_018/final_model.py#L92-L119) computes the weight and bias sums **on every call**. Even including those reductions, the leading work falls from M × N × K to N × K + M × K.

**L1-007 · 2.89×.** The [dot product](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/benchmark_results/kernelbench/level1/kernel_007/final_model.py#L78-L92) uses FP16 operands and an FP32 accumulator. The accumulator can’t recover bits rounded away before multiplication. This is why we separated numerical agreement from arithmetic precision earlier.

[Appendix H](https://arxiv.org/html/2609.30059v3#A8) identifies 17 optimized matrix-product cases with FP16 or BF16 operands, TF32 permission, or an unspecified dot precision. Together they contribute **57.4% of the summed log speedup**. In the CSV, set `aggregate_factor` to one for rows marked `sensitivity=True` and leave all 250 rows in place. The level means become **1.14×, 1.07× and 1.04×**. That exercise tells us how much the headline depends on these particular problems. It doesn’t predict how fast they’d run under a common precision policy. Even the explicit `tf32x3` in our opening example sits outside this set.

What did the ablations tell us about the agents?

On the 50-problem subset in [Appendix D](https://arxiv.org/html/2609.30059v3#A4), 19 problems improved with the full system and three with the local performance gate disabled. A rejection can trigger another search, so disabling the gate also removes some opportunities to make progress. We can’t say how many wins came from those retries. There was one run per configuration.

There’s a second wrinkle in the memory experiment. The [queue](https://github.com/TorchedHat/KernelOPT/blob/c760b25a3ab3d4caf6555bcac8ce7c7c9549eb9d/kernelopt/kernelopt/memory.py#L45-L61) keeps the last `capacity` entries using `memory[-capacity:]`. At zero that is `memory[0:]`, the entire list. The flag didn’t reliably produce an empty history. To isolate the effect, I’d check the actual context sent to the planner and repeat the comparison at equal token and GPU budgets.

## Try a released kernel

We packaged [26 kernels on Hugging Face](https://huggingface.co/KernelOPT/kernels). They come from 11 single operators, 10 composite problems and five architectures. Twenty-three came from optimized cases. GELU, hinge loss and a GroupNorm statistics kernel came from matched cases. A useful component can have a much narrower job than the model that produced it.

For instance, [the release based on B](https://huggingface.co/kernels/KernelOPT/fused-linear-sigmoid-residual) keeps the `tf32x3` dot product and FP32 accumulation. Its public wrapper handles input layout and it offers a smaller, tested set of configurations. The 1.43× belongs to the original L2-070 run.

Which packages should I load with version=2?

Use `version=2` for these seven kernels. Their v2 wrappers calculate the [launch grid](https://huggingface.co/kernels/KernelOPT/l3-047-vector-residual-norm/blob/v2/build/torch-cuda/__init__.py) from the active tile dimensions. In v1 a fixed grid could leave some outputs unwritten. The corrected wrappers passed all 97 configuration checks on H200, including comparison with eager PyTorch. L2-034 is a study example outside this collection.

| Corrected wrappers | Configurations checked |
| --- | --- |
| [L2-036](https://huggingface.co/kernels/KernelOPT/l2-036-layout-transform) and [L2-091](https://huggingface.co/kernels/KernelOPT/l2-091-softmax-add-sigmoid) | 10 + 10 |
| [L3-009](https://huggingface.co/kernels/KernelOPT/l3-009-layout-permute), [L3-015](https://huggingface.co/kernels/KernelOPT/l3-015-layout-transform) and [L3-032](https://huggingface.co/kernels/KernelOPT/l3-032-layout-transform) | 12 + 20 + 12 |
| [L3-046](https://huggingface.co/kernels/KernelOPT/l3-046-vector-residual-norm) and [L3-047](https://huggingface.co/kernels/KernelOPT/l3-047-vector-residual-norm) | 16 + 17 |

For a small example where it’s easy to check every result, try [L1-048](https://huggingface.co/kernels/KernelOPT/mean-dim1-fp32-048). It reduces dimension 1 of a rank-three FP32 CUDA tensor. Review the [pinned implementation](https://huggingface.co/kernels/KernelOPT/mean-dim1-fp32-048/blob/6ff139cb95cf99ea15edd414c5911c21c0987bdf/build/torch-cuda/__init__.py) before running it. The loader executes remote Python code. I used a CUDA PyTorch environment with Triton on an H200 MIG partition.

```bash
python -m pip install kernels==0.19.3
```
```python
import torch
from kernels import get_kernel

op = get_kernel(
    "KernelOPT/mean-dim1-fp32-048",
    revision="6ff139cb95cf99ea15edd414c5911c21c0987bdf",
    trust_remote_code=True,
)
x = torch.arange(84, device="cuda", dtype=torch.float32)
x = x.reshape(3, 7, 4).transpose(1, 2)
y = op.kernel_function(x)
torch.testing.assert_close(y, x.mean(dim=1), rtol=1e-4, atol=1e-3)
print(x.stride(), y.shape, y[0].tolist())
```
```
(28, 1, 4) torch.Size([3, 7]) [1.5, 5.5, 9.5, 13.5, 17.5, 21.5, 25.5]
```

The transpose makes dimension 1 contiguous. The first output averages 0, 1, 2 and 3. The next starts four floats later. Change the input to `x.contiguous()` and those two strides change while the means stay the same. That’s a useful test for a kernel that claims stride support. This callable is forward-only.

If you integrate one of these kernels into your model, benchmark the complete forward pass against `torch.compile` with the same inputs, shapes and precision settings. Include any layout conversions in the timed call. That way, if you need a copy such as `x.contiguous()`, its cost shows up in the speedup you report.