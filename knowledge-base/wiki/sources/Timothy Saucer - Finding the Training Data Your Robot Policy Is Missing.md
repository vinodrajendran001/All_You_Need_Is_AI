---
type: source-summary
created: 2026-12-31
updated: 2026-12-31
source_id: src-2026-12-29-saucer-counterfactual-robot-data
source_title: "Finding the training data your robot policy is missing"
source_author: "Timothy Saucer"
source_url: "https://rerun.com/blog/counterfactual-learning"
tags:
  - source/summary
  - robotics
  - imitation-learning
  - training-data
  - data-tooling
source_ids:
  - src-2026-12-29-saucer-counterfactual-robot-data
status: active
---

# Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing

## Summary

This is a first-person reproduction and tutorial on Rerun's blog. It also showcases Rerun's SDK, Viewer
and Rerun DB, so it is vendor content. Saucer reproduces the method of *It's Not Just More Demos*
(D'urso et al., CSIRO, 2026, arXiv 2607.27261), which repairs brittle imitation-learning policies with a
few targeted examples.

The method has four steps:

1. Show the trained policy two versions of one recorded moment: the original camera frame and a
   *counterfactual* with a change that should not matter, such as different lighting, a different table
   color or an extra object.
2. Measure *action drift*: how far the policy's predicted action moves between the two. Large drift marks
   a fragile moment.
3. Select a small, varied set of high-drift counterfactuals.
4. Fine-tune on them, keeping the original demonstrated actions.

He runs it on ACT in the MuJoCo cube-transfer simulation the paper uses. He then runs it offline on a
public LeRobot dataset of real teleoperated demos.

In simulation, twenty drift-weighted examples raise success on the hardest condition from 5% to 70%.
Twenty random examples reach 58%. On real data the evidence is offline action error on one seed, which
the author calls "a good sign rather than proof".

Much of the post covers three measurement problems he found along the way:

- a flickering reward;
- counterfactual distractors that clipped through the cube;
- a success metric that counted dropped handoffs as successes.

## Key claims

### Setup and recording

- **Task.** ACT runs on `sim_transfer_cube_scripted`, where one arm hands a cube to the other. There are
  50 scripted demos of 400 steps each. The trained policy succeeds 95% of the time; the paper reports
  96%.
- **Full state.** Storing the simulator state mattered. ACT saves actions as float32, but the recorder
  stepped the simulation in float64, so "replaying the saved actions doesn't reproduce the episode".
  Re-rendering from stored state made every later check possible.
- **File size.** The demos are "17× smaller" as `.rrd` than in the original HDF5 files, "with no loss".
  This is a vendor claim.
- **Layers.** Each artifact was added as a *layer* on the same episode: QA metrics, counterfactual
  frames, predictions and a rebuilt 3D scene. Each demo ended up with 16 to 30 layers.

### Data QA found three measurement problems

- **Reward flicker.** The post compares the step where the reward first says "lifted" with the step
  where the cube has actually been off the table for a few steps. They are 4 to 9 steps apart in most
  demos, but 23 to 34 steps apart in 7 demos.
  - Cause: when a finger presses on the cube, the cube's contact with the table drops out of MuJoCo's
    contact list for one step.
  - Effect: demo success is unchanged, but partial-progress numbers are wrong. Of 14 failed rollouts,
    the original reward says 5 lifted the cube; only 1 did.
- **Uniform demos.** The handoff happens at step 291 or 292 in all 50 demos. The scripted demos differ
  only in where the cube starts, which the author reads as a hint about why the policy is brittle.
- **Counterfactuals that changed the task.** There were four families of visual change, each at four
  strengths, rendered at every 10th step: table color, lighting and shadows, distractor cubes, and a
  gray patch under the cube.
  - The distractors had no collision geometry, and physics stayed identical.
  - Even so, a geometric check against recorded state flagged 34 of 50 demos at the strongest
    distractor level. The cube passed through a distractor for 2 or 3 steps, by up to 7.1 mm. This was
    invisible from the policy's top-down camera.
  - After the distractors were moved outward, four demos still overlap by at most 0.3 mm, "well under
    a pixel at the top camera".
- **A lenient success metric.** ACT counts a success if the receiving gripper ever touches the lifted
  cube.
  - Hundreds of rollouts marked successful ended with the cube back on the table, and 318 of them had
    lifted it over 20 cm first.
  - A stricter metric requires the cube to be held at the end. It barely changes the unmodified scene
    (2 of 300 rollouts) but cuts success under the nearest distractors from 52% to 28%.

### Drift, selection and repair in simulation

- **Drift and failure agree.** Measuring drift took 44,000 frame pairs for three policies, in about
  16 minutes. Ranking the 11 conditions by mean drift gave nearly the same order as ranking them by
  closed-loop failure rate: Spearman 0.86, against the paper's 0.88.
- **What drift looks like.** Drift does not show in the frames, because both show the same recorded
  pose; it lives in the predicted action. The author rendered the predicted actions as "ghost" arms at
  the grasp of the highest-drift episode.
  - The command from the clean frame lands within about 2 cm of the demonstration.
  - The command from the lighting-changed frame lands 5 to 7 cm away, with the wrist rotated about
    34°. The cube is 4 cm wide.
  - In the author's words, "a drift of 1.5 means the policy would have grasped at thin air".
- **Selection.** The budget is 20 of 550 candidates (50 demos × 11 conditions).
  - Top-drift selection spent all 20 on the single hardest condition, "the same lesson 20 times".
  - Random selection put 4 picks on distractor and support changes that barely move the policy.
  - Drift-weighted coverage, the paper's method, kept half on the hardest condition and spread the rest
    over strong lighting and table color.
- **Fine-tuning.** Training started from the trained checkpoint. Each step used one batch of clean
  demos and one of counterfactuals, with the counterfactual loss weighted 0.5 as in the paper.
  - Each counterfactual frame kept the *original* action.
  - The repair set held 800 samples, read once in about 25 seconds and reused for 800 epochs (the
    paper's schedule).
  - The streaming loader for the clean demos read about 280 samples a second on one process.
- **Result.** On the hardest condition, random 20 took success from 5% to 58%, and drift-weighted 20
  took it to 70%. Clean performance "stayed at 99%".

### Real teleoperated data, offline only

- **Dataset.** `lerobot/aloha_static_cups_open` holds 50 human teleoperated episodes on ViperX arms,
  400 frames each at 50 Hz, with four cameras. It was ingested in 3 seconds, keeping the original AV1
  video.
- **Teleop QA.**
  - One episode had 102 gripper reversals; the median is 22 and the next highest 64.
  - 78% of episodes are still moving when the fixed 8-second recording stops, and nothing records
    whether the task finished.
  - The follower arm lags the operator by 80 to 100 ms.
  - Operators are idle 19% to 41% of the time.
  - Camera brightness varies by only ±3% across all 50 episodes, from one session in one room.
- **Edits instead of re-rendering.** Without a simulator, counterfactuals are masked edits of recorded
  frames.
  - Across 450 episode-and-edit combinations, no edit touched a keep-out pixel, and no distractor came
    closer than 6 px to anywhere the arms or cups went.
  - The masks are conservative. Generative inpainting would look more realistic but is "much harder to
    verify".
- **Sensitivity.** The real policy is most sensitive to lighting and table color; distractors "barely
  register".
- **Offline result.** The test is how well the policy reproduces the operator's actions on 10 held-out
  episodes.
  - The original policy's error rises 18% under the combined edit.
  - Twenty random examples bring the worst case down to 5%.
  - Twenty drift-weighted examples bring every edit within 1% of clean (95% confidence intervals).
  - The author's caveat: "That's offline evidence on one seed".

## Why it matters

[[Robot Training Data]] records that generative augmentation "multiplies pixels, not actions" and that
its vendor evidence had no policy-transfer results. This post supplies policy-level numbers for the
fixed-action form of that idea. A small set carries the result: twenty examples (800 frame samples). On
the hardest condition, random picks supplied most of the gain (5% to 58%), and choosing *which* variants
to train on, by the policy's own sensitivity, added the rest (to 70%).

It is also a case study in measurement hygiene. Each of the three problems would have skewed results
silently:

- the reward flicker;
- the clipping distractors;
- the touch-based success metric.

Each was caught by checking against recorded full state, not the policy's camera. The author thinks that
without this, "at least the dropped handoffs would have gone straight into the results". The method also
gives data collectors a target list: the drift ranking "tells the people collecting data which scenarios
to set up next".

## Tensions / open questions

- **Vendor content.** The post sits on Rerun's blog and promotes Rerun DB. Every script was written with
  a coding agent's help. The underlying paper is not in the vault, so its 96% and 0.88 figures are
  relayed.
- **Clean success does not reconcile.** The base policy "succeeds 95% of the time", yet after repair,
  clean performance "stayed at 99%". The post does not explain the difference.
- **Metric and counts unstated.** The post does not say whether the 5%, 58% and 70% repair results use
  ACT's original success metric or the stricter held-at-end metric. It gives no rollout counts or
  confidence intervals for them. Because the strict metric cuts one condition from 52% to 28%, the
  choice of metric matters.
- **No matched comparison.** Nothing compares counterfactuals with the same number of new real
  demonstrations. The post shows that selected counterfactuals help, not that they can replace new data.
- **Offline only on real data.** The real-data result measures imitation error on held-out episodes, not
  task success on a robot.

## Affected pages

- [[Robot Training Data]]
- [[Synthetic Data Flywheel]]

## Raw capture

- [[knowledge-base/raw/sources/Finding the training data your robot policy is missing]]

## Citations

- Source URL: <https://rerun.com/blog/counterfactual-learning> (the `utm_source` parameter has been
  removed).
- Attribution: Timothy Saucer, from the capture's author field.
- Date: published 2026-12-29 according to the capture; it was captured on 2026-12-31.
- Reproduced paper (not read): D'urso et al., *It's Not Just More Demos*, CSIRO, 2026,
  <https://arxiv.org/abs/2607.27261>.
- Code named in the post: `rerun-io/example_counterfactual_learning`.

## Related pages

- [[Robot Training Data]]
- [[Synthetic Data Flywheel]]
- [[Video Pre-training for Robot Policies]]
- [[World Models]]
- [[Elizabeth Goodman - Build World Models for Interactive Simulation with NVIDIA Cosmos]]
- [[Brian Potter - How to Train Your Robot]]
- [[David Watkins - What a Robot Does with a Billion Tokens a Day]]
