---
type: concept
created: 2026-05-18
updated: 2026-12-11
tags:
  - concept
  - neural-networks
  - pytorch
  - optimization
  - backpropagation
source_ids:
  - src-2026-05-18-pocketflow-tutorial-docs
  - src-2026-05-18-hanfang-pytorch-practice
  - src-2026-05-21-leetcode-templates
  - src-2026-06-03-fareed-khan-train-llm-from-scratch
  - src-2026-06-23-mayank-pratap-singh-diffusion-visual-breakdown
  - src-2026-06-30-alisa-liu-book-of-llms
  - src-2026-06-30-alisa-liu-math-notes
  - src-2026-07-01-anastasiia-alekseeva-parallel-training
  - src-2026-09-07-rai-lejepa
  - src-2026-10-15-li-gradient-is-covariance
  - src-2026-11-02-takehi-weight-space-programming
  - src-2026-11-06-doubleai-llms-redesign-themselves
  - src-2026-11-17-strauss-weight-space-experiments
  - src-2026-11-18-toumbourou-wsp-1990s-researcher
  - src-2026-11-09-erik-hoel-qualiaphobic-networks
  - src-2026-12-08-weightspacelabs-theta
status: active
---

# Neural Network Fundamentals

## Definition

Neural network fundamentals are the small set of ideas that make modern deep learning work: tensors, linear layers, forward passes, loss functions, gradients, backpropagation, and iterative parameter updates through optimizers.

## Why it matters

This vault has several higher-level pages about LLMs and RL, but those topics depend on a compact substrate of optimization and implementation knowledge. The PocketFlow tutorials make that substrate explicit and teach it from first principles.

## Current synthesis

- The `nn` tutorial reduces learning to a simple loop: define an error surface, compute gradients, and repeatedly step downhill. It connects gradient descent, partial derivatives, and the chain rule into one story about assigning credit through layered computation.
- A durable takeaway from that lesson is that backpropagation is not a separate magical algorithm; it is just the **chain rule applied systematically through a computation graph**.
- The `pytorch` tutorial translates that math into the five-step training loop used everywhere: **prediction → loss calculation → backward pass → parameter update → gradient reset**. That loop scales from toy regression models to LLM training.
- PyTorch's `requires_grad`, computation graphs, and `loss.backward()` are valuable because they automate differentiation without changing the underlying math. The abstraction is ergonomic, not conceptual.
- The collection also keeps returning to the `nn.Linear` layer as the workhorse primitive. Much of modern deep learning, including the inside of a Transformer block, is still repeated affine transformation plus nonlinearity.
- The `adam` tutorial gives the optimizer layer of the story: Adam combines
  - **momentum / first-moment tracking** for directional stability,
  - **second-moment tracking** for adaptive per-parameter step sizes, and
  - **bias correction** to avoid tiny early updates.
- That makes Adam a practical answer to two weaknesses of vanilla gradient descent: memoryless updates and one-size-fits-all learning rates.
- Taken together, these tutorials imply a strong vault-level pattern: before treating Transformers and RLHF as special, first recognize that they are compositions of the same core objects—tensors, matrix multiplies, gradients, losses, and optimizers.
- [[Han Fang - PyTorch Practice]] complements that conceptual story with runnable interview-style implementations of stable softmax, custom BatchNorm, a hand-built SGD-with-momentum optimizer, and masked attention, making the page's abstractions feel like ordinary PyTorch building blocks rather than separate theory.
- [[Fareed Khan - Train LLM From Scratch]] reinforces the same point at the LLM scale: a language model still reduces to familiar PyTorch pieces such as embeddings, MLPs, attention modules, batch iterators, AdamW updates, and cross-entropy loss. The repo is a useful reminder that "LLM training" is mostly these standard components composed at larger scale.
- [[Mayank Pratap Singh - Diffusion Model Visual Breakdown]] adds a complementary generative-model example. A diffusion model still fits the same neural-network training loop — prediction, loss, backward pass, optimizer step — but the target is known Gaussian noise added by the training code, not the next token. This makes [[Diffusion Models]] a clean contrast case for how changing the supervised target changes the whole generative behavior.
- For the complementary DSA side of interview preparation, [[Algorithm Templates for Interviews]] covers the reusable array, graph, DP, and data-structure patterns that often appear alongside ML-specific coding rounds.
- [[Alisa Liu - Book of LLMs]] consolidates these fundamentals from an interview-cram angle: it restates the MLP as `h = f(Wx + b)`, stresses that non-linearities are what make depth matter (without them `W₁W₂x = Wx` collapses to one linear map), and adds the numerical-stability tricks (stable softmax / log-sum-exp) and information-theory basis (entropy, cross-entropy, KL) that sit under every loss function. [[Alisa Liu - Math Notes]] supplies the probability/statistics substrate — **maximum likelihood estimation** and the **bias–variance decomposition** — that this page's optimization story ultimately rests on. Both feed [[ML Research Interview Preparation]].
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]] adds the *memory* footprint of this same loop at scale. Mixed-precision **Adam** costs ~16 bytes per parameter — 2 (fp16 weight) + 2 (fp16 gradient) + 12 (fp32 master weight plus the first- and second-moment estimates) — so the optimizer state, not the weights, dominates memory and is the quantity [[Distributed Training Parallelism]] is engineered to shard.

## Dimensional collapse is silent, and the fix can be derived rather than tuned

[[Siddhant Rai - LeJEPA Provable and Scalable Self-Supervised Learning]] is a clean worked example of converting a training heuristic into a derived
objective, and the failure mode it addresses generalises well beyond self-supervised vision.

**The failure is silent.** Complete collapse — a constant encoder — is loud and obvious. **Dimensional
collapse**, where the encoder uses a low-rank subspace, is a spectrum, and **"nothing in your training run
will tell you it is happening."**

**Moment matching cannot fix it, provably.** Because `Cov(P) = Cov(Q) ⟹ g(P) = g(Q)`, any criterion
constraining finitely many moments cannot fully specify a distribution. VICReg's failure here is by
construction, not by tuning.

**The derivation runs in two halves.** *Which target distribution?* A linear probe's worst-case
ridge-regression bias is governed by the **smallest** eigenvalue under a fixed trace, so minimising it
gives **isotropy** — but a linear probe only sees `ZᵀZ` and cannot ask for more, "which is exactly the
result VICReg already had." A **radius-based k-NN probe** is biased in proportion to `∇log p`; integrating
gives **Fisher information**, and `J(p) ≥ tr(Σ⁻¹)` holds **with equality iff p = N(0, Σ)**. Together they
give **Q = N(0, σ²I_K)**, which maximum entropy under a covariance constraint also yields.

*Which divergence?* Treat distribution matching as a **hypothesis test and use the test statistic as the
loss** — uniquely, this gives a **scale**, comparable against a critical value. Direct multivariate
testing is hopeless (256 samples in 1024 dimensions), so **Cramér–Wold (1936)** reduces it to
one-dimensional projections: **SIGReg** samples M random unit directions, runs a cheap univariate
**Epps–Pulley** characteristic-function test on each, and averages.

**Boundedness is visible in the code rather than only in a theorem.** The empirical characteristic
function has magnitude at most one, so **"no single input can dominate this statistic"** — whereas a
kurtosis penalty would let an embedding at 10⁶ contribute 10²⁴. That argument transfers to any loss built
on characteristic functions.

**Training loss predicts downstream accuracy without labels**: Spearman **~85%** against linear-probe
accuracy, rising to **~99%** under the rescaling `C(α) = ρ_s(train_loss/λ^α, test_accuracy)` at
**α ≈ 0.4**. Rai's phrasing is careful — the loss **"does not predict performance, it measures it."**

Two honest caveats: SIGReg **averages over directions rather than maximising**, which is the statistically
correct test, and what the averaged statistic misses is not characterised; and **"one hyperparameter"**
excludes learning rate, weight decay, batch size, augmentation and architecture — what is removed is the
anti-collapse knob, not tuning.

## "Fisher" names two different quantities in this vault

The LeJEPA section above uses the Fisher information of a **distribution** with respect to its
input, built from `grad log p`. [[Yingru Li - The Gradient Is a Covariance]] uses the Fisher with
respect to **parameters**. The two share a name and a log-derivative, not a role.

On the model's own samples, the score `d log p_theta(y|x) / d theta_i` has zero mean. Its second
moment is therefore a variance, the diagonal Fisher `F_i`. The full Fisher also equals the
expected negative Hessian of the log-probability. Li adds two cautions that matter whenever
"Fisher" is used as a curvature or importance estimate:

- It must be estimated on responses **the model samples**. The same formula evaluated on dataset
  labels gives the **empirical Fisher**, a different quantity.
- The identities need positive probabilities, a finite response space, and a reward and prompt
  distribution that do not depend on the parameters. Sampling truncated by top-k or top-p breaks
  the first condition.

Li then uses the parameter Fisher to bound each coordinate's expected policy gradient. That
application is developed on [[Reinforcement Learning]].

## The training loop is not the only way to write weights

The synthesis above treats weights as what the optimizer loop produces.
[[Rikiya Takehi et al - Sparks of Weight-Space Programming]] names three existing writers:
optimization, custom networks trained to write weights, and compilers from formal programs. It
then reports a fourth, a frontier LLM reasoning about what each layer should compute. Without
data, loss, gradients, tools or rollouts, GPT-6 Astra wrote MinAtar policies (600→32→32→6,
tanh) starting from zeros. Its Breakout network scored **517.4**, against **25.3** for PPO after
500 million steps. For 9×9 Go it wrote the network "as a small Go program, layer by layer, in
Python". Early layers mark stones and liberties, middle layers carry them along chains, and the
last layer scores moves. With no forward passes this took a single **336**-line run.

The Go case is closer to compiling a hand-designed algorithm into weights than to learning, a
route the vault also sees in the compiled-CPU derivative on [[Qwen]]. The fundamentals here still
explain how such networks compute: forward passes through linear layers and nonlinearities.
What changes is where the parameters come from. The evidence is bounded. The networks are small,
the PPO baselines are best-of-seeds at fixed budgets, only one LLM was tested, and the post is a
preliminary blog. Nothing in it shows reasoning-written weights replacing gradient training for
large models learned from data.

Two independent follow-ups test the writing side with other models. [[Jacob Strauss - Experiments in Weight-Space Programming]] gave Claude Opus 5.5 a
NumPy-only sandbox, "a dozen or so" training samples per draw and a capped number of validation calls,
on six small TensorFlow networks. Where a compact known rule exists it scored perfect or
near-perfect: CartPole perfect "in just a few turns", Two Spirals **99.9%** on test (no trained
baseline given for either), bracket matching **100%** at every length against a cited trained
network's **96.6%**. On data-heavy tasks it lost or tied: IMDB **86.2%** against **87.0%** for the
same model
with gradient descent, MNIST **64.1%** by stroke-drawn templates against ">85% in under 20 seconds" of
training, and editing an undertrained Shakespeare LSTM moved it **39.9% → 40.5%**, "roughly half an
epoch". Strauss concludes WSP "isn't an effective replacement for training loops" and that the agent
"seems better at deciding what a network should look like than at choosing its exact numbers". Each
experiment is a single run, and rule compliance was checked by another LLM.

[[Lex Toumbourou - Weight-Space Programming Builds Neural Networks Like a 1990s Researcher]] reaches the same split with a richer feedback channel. Claude Fable 5.2 set all **5,994**
weights of a fixed MNIST CNN over up to **50** steps, seeing loss, accuracy and a confusion matrix on
**10,000** training images each step. Three runs landed "around 90%" on test, the best at **91.3%**,
"roughly where 50 steps of training with Adam gets us". The author flags this as not like-for-like:
Adam's 50 steps see **3,200** images, while Claude got scores over all 10,000 at every step. The
transcripts show how. The model repurposed the output layer to measure how often each hand-built
feature fired per digit, then built a naive Bayes-style classifier from those rates: "it's fitting a
classifier by hand", without breaking the no-fitting rule. On 64×64 cats versus dogs the approach
reached **61.6%** (Adam: **55%** after 500 steps, **74%** after 5,000). Re-reading Astra's Go network,
Toumbourou finds a classical rule-based Go program driven by a config of **26** hand-set numbers, which
supports the "closer to compiling" reading above. His tentative conclusion, "from these experiments
at least", is that LLMs "aren't so much 'writing in weight-space' as brilliantly chaining together
hand-designed techniques". It is three runs of one model.

The cross-source pattern, that writing succeeds where a compact human-known algorithm exists and
gradient descent ties or wins where performance rests on many statistical regularities, is collected
on [[Weight-Space Programming]].

The second writer on Takehi's list, a network trained to write weights, now has a large example.
[[Weight Space Labs - Introducing Theta]] trains a transformer autoencoder on **50,000** open-weight
models, cutting each weight matrix "row by row, that is neuron by neuron" into **256**-weight tokens
and compressing each to a **128**-d latent. Weights can then be written as
`w = w0 + dec(z) − dec(z0)`, running Adam on latents `z` through the frozen decoder with the task's
own loss. On a small CIFAR-10 CNN this reached 66% in **2,822** steps against **7,934** for Adam on
the weights at the published rate (**5,804** tuned); with a fixed random decoder it was level with
or slower than tuned Adam, so "the trained decoder is what helps". The gains are in steps, "not
time": a latent step costs **4–6×** an Adam step with Theta-200M and about **40×** with the 3B.
First-party, three small tasks, median of 10 seeds.

## Activation gradients and architecture edits during training

[[DoubleAI - Can LLMs Redesign Themselves as They Train]] uses two textbook pieces of the training
loop in an unusual way.

**Backpropagation already computes gradients for activations, not only weights.** The post's
"phantom gradient" is ∂L/∂h at a layer: the loss gradient with respect to that layer's
representation, with shape `[B, T, D]`, one vector per token. The weight gradient aggregates
such per-token signals, so a per-token map shows "the change the network wants", which "ordinary
gradients average away". The name comes from an imagined zero-initialized weight added to every
token's representation, whose gradient this would be. Two practical details matter:

- Each wrong token's loss is backpropagated on its own, so other tokens' errors stay out of the
  measurement.
- The raw vectors are dominated by which token the answer is. They become useful only after
  centring: subtracting the mean over documents with the same correct next token.

The quantity itself is the standard activation gradient. What the post adds is how it is used, and
the authors say it "does not predict reliably" how an edit will perform once trained.

**A zero-initialized gate turns an architecture edit into a smooth one.** A new layer is added to
the residual update as `g · code(h)`, with `g` a learnable scalar that starts at zero. At insertion
"the network is exactly identical to what it was". The gradient on `g` then decides whether the
layer is used, and in the post's runs the gate opens "within about 100 steps". This "turns a
discrete edit to the architecture into a continuous one for the gradient-based optimiser".

**When a component arrives can change what the network learns.** A 124M-parameter model with a
500-token attention window got the same parameter-free lookup layer either from step 0 or at step
1,200. Recall of a variable defined 600 to 4,000 tokens earlier was **72%** with the late insertion
and **55%** with the early one, "despite near-identical loss curves". The authors "believe" the
early network leaned on the layer instead of building its own circuits, a form of shortcut
learning. This is one comparison with no reported seeds. Even so, it is a concrete case where
matching loss curves hide different learned skills.

The post also controls for added capacity. Each candidate layer races a twin run with the layer
switched off, and shams with the same shape and parameters but scrambled information. If a sham
does almost as well, the gain came from extra parameters, not from what the layer computes.

## Distance from a lookup table as a proposed safety measure

[[Erik Hoel - Qualiaphobic Artificial Neural Networks]] uses this page's basic distinctions for a
purpose the vault has not seen: judging how far a network is from a system that no theory of
consciousness could plausibly call conscious. The anchor is a **lookup table**, which "reads an
input then immediately transforms it into an output as a single IF-THEN step" and offers almost no
internal states, dynamics, or structure for a theory to use. Distance is judged by how easily a
specifiable transformation reaches that anchor. On that measure "a single-hidden-layer feedforward
artificial neural network is quite close to a lookup table", while a recurrent network "would first
need to be transformed into a feedforward network via unfolding it". The ladder is built from this
page's primitives: depth, which the non-linearity point above shows is real rather than collapsible
into one linear map; feedforward versus recurrent computation ([[Recursive Architectures]]); and the
matrix multiplications inside each layer.

Hoel's proposed "lookup-ification" keeps the input-to-output behavior approximately while removing
intermediate computation. His candidates, all built for other purposes, are distillation into
shallower networks ([[Knowledge Distillation]]), nearest-neighbor retrieval of cached internal
representations, n-gram language models, and replacing significant portions of matrix multiplication
with lookup tables. He says many of these "could already be used" on frontier models, but the paper
applies none of them, and it does not define how close a distilled or partly lookup-based network
must be to count as near the anchor. Hoel concedes that some approximations may cost behavior or
compute, but calls the concern that resource limits would leave only the weakest forms usable on
frontier models "speculation at this point". The wider argument is on
[[AI Consciousness and Moral Patienthood]].

## Open questions

- Which additional fundamentals deserve their own pages next: initialization, normalization, regularization, or batching/data pipelines?
- How much of modern model behavior is still well explained by these fundamentals versus by scale-specific phenomena?
- For which network sizes and tasks can reasoning-written weights compete with gradient training, and is that competition mostly against weak baselines?
- Does the insertion-timing effect (late-inserted layer beating the same layer from step 0) hold across seeds, tasks and model sizes, and is there a rule for when to add a component?
- Can a network's distance from a lookup table be measured, so that depth, recurrence, distillation, or partial lookup replacement could be compared, as Hoel's qualiaphobia program requires?

## Related pages

- [[Yingru Li - The Gradient Is a Covariance]]
- [[Reinforcement Learning]]
- [[Rikiya Takehi et al - Sparks of Weight-Space Programming]]
- [[DoubleAI - Can LLMs Redesign Themselves as They Train]]
- [[Mechanistic Interpretability]]
- [[The Pocket - PocketFlow Tutorial Docs]]
- [[The Pocket]]
- [[Han Fang - PyTorch Practice]]
- [[Fareed Khan - Train LLM From Scratch]]
- [[Transformer Architecture]]
- [[Diffusion Models]]
- [[Mayank Pratap Singh - Diffusion Model Visual Breakdown]]
- [[LLM Training Pipeline]]
- [[Distributed Training Parallelism]]
- [[Anastasiia Alekseeva - The Simple Maths Behind Parallel Training]]
- [[Model Quantization and Efficiency]]
- [[Algorithm Templates for Interviews]]
- [[ML Research Interview Preparation]]
- [[Alisa Liu - Book of LLMs]]
- [[Alisa Liu - Math Notes]]
- [[AI Knowledge Base Overview]]
- [[Siddhant Rai - LeJEPA Provable and Scalable Self-Supervised Learning]]
- [[Joint-Embedding Predictive Architecture]]
- [[Siddhant Rai]]
- [[Jacob Strauss - Experiments in Weight-Space Programming]]
- [[Lex Toumbourou - Weight-Space Programming Builds Neural Networks Like a 1990s Researcher]]
- [[Weight-Space Programming]]
- [[Erik Hoel - Qualiaphobic Artificial Neural Networks]]
- [[AI Consciousness and Moral Patienthood]]
- [[Knowledge Distillation]]
- [[Recursive Architectures]]
- [[Weight Space Labs - Introducing Theta]]
