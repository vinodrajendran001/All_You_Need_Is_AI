In recent months, looped transformers have started to become a key component of local AI models. Standard transformer-based language models get smarter as you add more layers to them. But extra layers come at higher GPU memory costs.

Looped transformers pass each token through their middle layers multiple times to add more computational depth without adding more parameters. Models like Thinking Machines' Inkling 2 Mini and Nvidia's Dory 1.0 4B show the power of looped transformers on coding and agentic tasks.

But we’re also seeing the emergence of custom-made looped transformers. For example, FermiSense recently retrofitted Google's Gemma 4 31B into a looped transformer to customize it for special tasks without relying on large cloud-based models.

For local AI applications, looped transformers are becoming a practical foundation that engineers can build on.

**[Click here to read this on our website.](https://app.alphasignal.ai/c?uid=UAgHxHqamCwtKyAh&cid=6e3b1920e35b7248&lid=TJroPs8drPgqsozS&mid=99ffb95e-317f-489d-8762-7855905f70da)**

**How looped transformers trade compute for memory**

In a standard language model, each token passes exactly once through every transformer block before the next token is predicted. Each block has its own set of weights hosted in GPU memory.

In contrast, a looped transformer has a stack of middle layers through which the token runs multiple passes. This structure reduces the memory required for the model’s weights. But the math operations remain the same and each pass repeats the matrix multiplications of the looped layers.

Consumer devices and single-GPU servers are usually memory bound, so trading extra compute for a smaller memory footprint is an advantageous tradeoff.

![alpha_signal_image_1](https://ci3.googleusercontent.com/meips/ADKq_NboNRiId9jMDNucafc7tu9d2Zxc1GUFY2XLZ3QJD231zalzu_IIyR2cxhd_utCw5N26TocRolWJsUSE4_6l-On1gviK2ImievJryGAaovIX-LBmNVUIS7ADrjB5iw=s0-d-e1-ft#https://alphasignal.ai/image/uploads/1797777828891-805002e102dd0b00.png)

Thinking Machines' [Inkling 2 Mini](https://app.alphasignal.ai/c?uid=UAgHxHqamCwtKyAh&cid=6e3b1920e35b7248&lid=QQOY1efUGdmMTrqT&mid=99ffb95e-317f-489d-8762-7855905f70da) is a mixture-of-experts (MoE) model that uses the looped transformer architecture. It comes with a 1-million-token context window and image input, and it shows what a looped transformer achieves at laptop scale:

- **Architecture:** Inkling Mini 2 has 24 decoder layers split into four blocks of six. The first and last six-layer blocks run once, while the middle 12 layers are looped three times. This gives each token 48 layer executions.
- **Parameters:** Inkling Mini 2 has 26.4B total parameters. Each token activates 3.4B unique parameters (5.4B if you consider the loop-counted parameters). The model fits in roughly 20 GB, small enough for 32 GB Apple Silicon Macs and NVIDIA DGX Spark servers.
- **Efficiency:** Inkling 2 Mini scores 20 on the [Artificial Analysis Intelligence Index](https://app.alphasignal.ai/c?uid=UAgHxHqamCwtKyAh&cid=6e3b1920e35b7248&lid=sZxw5Sa9X3EBSFxq&mid=99ffb95e-317f-489d-8762-7855905f70da), matching the dense Qwen3.8 27B while being roughly 6x cheaper and 4x faster than the latter.

Another example is Nvidia’s [Dory 1.0 4B](https://app.alphasignal.ai/c?uid=UAgHxHqamCwtKyAh&cid=6e3b1920e35b7248&lid=10m1Z2Nc22zGZAUuE&mid=99ffb95e-317f-489d-8762-7855905f70da), a looped transformer that supports inference-time flexibility. Dory requires just 3.2 GB of VRAM, small enough to fit on edge devices.

Dory has an 8-layer input block, a 20-layer shared recurrent block, and an 8-layer output block. Interestingly, instead of settings a fixed loop count, Dory allows developers to set 1, 2, or 4 loops at inference time, allowing for 36 to 96 layers of execution:

- **Coding and agent gains:** On SWE-bench Verified, Dory scores 50.3% at one loop. At four loops, it scores 61.8%, surpassing Gemma 4 26B-A4B (57.4%) and matching Qwen3.5-9B (61%).
- **Shorter outputs:** By increasing loop counts, Dory solves tasks with fewer tokens by letting the extra work take place inside internal layer states (no everyone is a fan of this though).

**Retrofitting dense models for private workflows**

Most engineering teams don’t have the resources to pretrain a looped transformer from scratch. AI lab [FermiSense](https://app.alphasignal.ai/c?uid=UAgHxHqamCwtKyAh&cid=6e3b1920e35b7248&lid=17ViVkaV4RWY5vV40&mid=99ffb95e-317f-489d-8762-7855905f70da) recently demonstrated an alternative. They converted a dense open-weight model into a looped transformer for a specific task.

FermiSense wanted a model that could run inside each customer's own IT environment to meet security rules and keep sensitive information private. Frontier cloud APIs were off the table, and an off-the-shelf local model fell short on the task's reasoning demands.

![alpha_signal_image_2](https://ci3.googleusercontent.com/meips/ADKq_NbOh-Pko8zgqAz61VFAhbvqCYf75_2bdT3qs6hlUXvsYDvApyXZW8XyAJSknOmU--CnchnXrzB0z71qSxhsZMTvxr3f8lhZGD18PEU0wgJC37pnDuZsCTMxQNx4Zg=s0-d-e1-ft#https://alphasignal.ai/image/uploads/1797777895840-c19b9080f42031a1.png)

FermiSense modified the open-source Gemma 4 31B by borrowing the post-training technique used by Inkling 2 Mini. They trained the middle layers for looping using On-Policy Self-Distillation (OPSD).

In standard distillation, a larger model acts as a teacher and a smaller one as the student. In OPSD, a frozen version of the student model also acts as its own teacher, using extra information such as the ground-truth answers. The student generates its own responses and tunes the parameters of the looped layers to align with the correct teacher responses.

FermiSense tested two looped variants on a medical-device tender compliance task: a narrow loop repeating 12 middle layers and a wide loop repeating 24 layers. Both trained via OPSD on a small dataset of 61 products in just a few hours on a single GPU.

![alpha_signal_image_3](https://ci3.googleusercontent.com/meips/ADKq_NYE-orfhtqoFCfv-n71nj5bfqSFRAjFKvksvoZ6Mqz809uLGvliEyiG5-PT2fYL2PRBTFaxZ1FKZgFJBLdbg6OlVzzJcIq76Inejs35N2mBNmK_6aKCNTanCE3b2Q=s0-d-e1-ft#https://alphasignal.ai/image/uploads/1797777865835-c9fbe2b29972510a.png)

On their unseen tasks, both models peaked at three loops: the narrow loop reached 84.7% accuracy and the wide loop hit 85.9%, beating the base Gemma 4 (83.1%) by 2.8 percentage points while also reducing errors to a sixth of the baseline.

**Trade-offs of looped transformers**

Looped transformers solve specific bottlenecks, so they require deliberate architecture choices rather than blind drop-in adoption. The benchmarks results of Inkling 2 Mini and Dory 1.0 4B show four engineering constraints to plan around:

- **Reasoning vs knowledge:** Adding loops to a model improves coding, tool calling, and instruction following. However, factual recall doesn’t change. Thinking harder in internal layers cannot retrieve facts missing from the weights.
- **Less visible reasoning:** Because looped models perform more work inside hidden activations instead of producing chain-of-thought (CoT) tokens, developers have less visibility into the model’s reasoning process.
- **KV cache management:** LLMs use key-value (KV) cache to store previous token states so they do not recompute the full conversation on every step. Standard caching saves separate entries for every loop pass, making memory grow linearly with loop count. Dory has an optional “last_loop” mode that only keeps the last loop values, keeping KV memory flat with a minimal accuracy penalty.
- **New runtime paths:** Looped execution requires explicit inference-engine support. Native implementations already exist across vLLM, SGLang, Ollama, and llama.cpp.

Despite these caveats, looping provides AI applications a new lever to control costs and accuracy. Getting stronger reasoning out of local hardware setups no longer depends solely on waiting for the next generation of GPUs.