---
type: social-post
created: 2026-12-31
updated: 2026-12-31
tags:
  - post
  - robotics
  - computer-vision
platforms:
  - linkedin
  - x
pages_used:
  - "[[Robot Training Data]]"
  - "[[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]]"
  - "[[David Watkins - What a Robot Does with a Billion Tokens a Day]]"
  - "[[Post Archive]]"
  - "[[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]"
  - "[[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]]"
  - "[[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]"
  - "[[Drew Breunig - Can You Master a Tool You Can't Understand]]"
topics:
  - robot grasping
  - lighting changes
  - simulated versus real sensors
  - timed pickup tests
covers_from: 2026-12-24
covers_through: 2026-12-31
status: draft
---

# The Robot Wants a Lighting Crew

## LinkedIn post

Robot job interview: "Can you pick up this cube?" "Sure. Can I bring my lighting crew?"

In one company's simulation, a developer froze the moment a robot reached for a cube 4 cm wide. The model aimed within about 2 cm of the spot it had been shown. With only the lighting changed, it aimed 5 to 7 cm from that spot, at thin air. Those were predictions for the example most sensitive to light. The arm never moved.

A different reach can still work. If time on the real robot is tight, I'd try the lighting setups that changed its aim the most, using its own camera. A separate report describes a robot that couldn't grab a charger plug. The suspected culprit was a surprisingly generous simulator: it gave the robot cleaner images and depth readings than its sensors could deliver.

For the second interview I'd put the cube by a window. Given the same time to pick it up, how often is the robot still holding it at the buzzer? I'd score blinds open and blinds closed separately. One tidy average could get me a robot that takes sunny afternoons off.

#Robotics #ComputerVision #PhysicalAI

Sources:
https://rerun.com/blog/counterfactual-learning
https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion

## X post

Counts include line breaks and 23 characters per link. Numbering and fences are outside the copy.

**A) Standalone** (254 chars):

```text
"Grab this cube."
"Who's doing my lighting?"

In one simulated replay, changing only the light left a robot aiming at thin air.

I'd test with blinds open and shut. Is the real robot still holding the cube at the buzzer? #Robotics
https://rerun.com/blog/counterfactual-learning
```

**B) Thread:**

1. (201 chars)

```text
Robot job interview: "Can you pick up this cube?"
"Sure. Can I bring my lighting crew?"

I'd hold the second interview by a window. Open the blinds and ask the robot to do the exact same job. #Robotics
```

2. (221 chars)

```text
A developer at a robotics software company froze a simulation just as an arm reached for a cube. Show the model that scene under different lighting and you can compare where it plans to grab without moving a single motor.
```

3. (224 chars)

```text
In the example most sensitive to light, the original prediction put the gripper within about 2 cm of the spot in the demonstration. Change just the lighting and it aimed 5 to 7 cm from that same spot. The cube was 4 cm wide.
```

4. (217 chars)

```text
A separate report describes a real robot that couldn't grab a charger plug. The suspected culprit was a very generous simulator. It gave the robot cleaner images and depth readings than the real sensors could deliver.
```

5. (241 chars)

```text
That doesn't tell me the charger needed better lighting. It tells me to test with the camera that ships. If time on the robot is tight, I'd replay the cube scene under different lights first and start with the ones that shifted its aim most.
```

6. (233 chars)

```text
A different reach can still work. And in the cube simulation a handoff counted if the receiving arm touched the lifted cube, even if it dropped it. I'd set a timer on the real test and check what's still in the gripper at the buzzer.
```

7. (203 chars)

```text
Back at the interview, I'd score blinds open and blinds closed separately. One tidy average could get me a robot that takes sunny afternoons off.

Sources:
https://rerun.com/blog/counterfactual-learning
https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion
```

**Ship:** the thread, with the comic on post 1. It shows why the real camera matters and
why a robot can get credit for a cube it dropped. The standalone is the single-post option.

## Post image

## Hook variants

1. **Comic:** Robot job interview: "Can you pick up this cube?" "Sure. Can I bring my lighting crew?"
2. **Dry:** The robot can have the job. I'd just like to see it work with the blinds open.
3. **Factual:** In one simulated replay, changing the light left a robot planning to grab thin air. The cube hadn't moved.

**Recommended:** 1 for LinkedIn and the thread. The request for a lighting crew is absurd
until the reader sees how much a shadow could matter. The standalone cuts straight to the dialogue.

## Why this topic

The last active draft covers through December 24. The inclusive December 24-31 window has
45 summaries from the first ingest and 48 from the second. Git shows the same 93 additions.
All six shortlisted articles are tracked December 31 entries. Dates below are their publication
fields in the captures, not dates assigned to the studies they discuss.

Scores out of 5. Clarity, completeness and lens fit each require at least 4.

| Angle | Clarity | Completeness | Lens fit | Surprise | Concreteness | Reach | Freshness | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| The robot wants a lighting crew | 5 | 4 | 5 | 5 | 5 | 5 | 5 | 34 |
| Can the repaired test still fail? | 4 | 4 | 4 | 5 | 4 | 4 | 5 | 30 |
| The cost of picking up where you left off | 3 | 4 | 5 | 4 | 5 | 3 | 3 | 27 |

- **Selected:** [[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]]
  (December 29, simulated replay and scoring) shows how to find a risky lighting change
  before moving an arm. [[David Watkins - What a Robot Does with a Billion Tokens a Day]]
  (December 28, reported sensor mismatch) explains why the next test needs the actual camera.
  Together they suggest how to spend limited robot time: vary the image first, then score
  timed holds under each lighting condition on the device. A caped strongman can grab a cube
  with the blinds closed and only its shadow in the sun.
- **Repaired test:** [[Philip Zeyliger - Let Your Browser Tests Heal Themselves]]
  (December 30, automatic changes to stored browser steps after successful repair) and
  [[Assaf Gerner - Zero-Training Reward Hack Detection with ADR]] (December 29, rechecking
  known good and bad examples after a grader change). I'd try the repaired check on a
  deliberately broken page too. A hero moves the finish line, then has to explain why the
  parked car won. No false-pass rate is reported for the browser tool.
- **Resuming work:** [[vLLM-Router Team - Agent-Aware Scheduling in vLLM-Router]]
  (December 28, waiting for a busy server despite cached work) and
  [[Drew Breunig - Can You Master a Tool You Can't Understand]] (December 30 per capture,
  one user's file rereads after a summary). Time the return to useful work, including both
  waiting and rebuilding context. A speed reader with a bookmark waits for the book.
  These are separate systems, with no shared timing result. Too much setup, and close
  to the December 18 discussion of hand-offs.

**Anti-repeat:** Neither the spine nor the two selected articles appear in the 18 active
posts. December 24 asked how late someone can correct a voice command. Here the task stays
fixed and the test changes what the camera sees. No active cooldown applies.

## Reader check

## Fact check

## Takeaway and opinion basis

- [[Robot Training Data#Which visual differences should leave the action unchanged?]]
  connects the fixed-action image edits to the gap between simulated and physical sensors.
  I'd use the size of the change in predicted grip to choose which scenes get robot time.
  A different movement can still finish the job.
- [[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]] describes
  both the side-by-side grasp predictions and dropped handoffs counted as successes.
  Checking for a held cube at a common deadline is my proposed acceptance test.
- [[David Watkins - What a Robot Does with a Billion Tokens a Day]] reports a failure
  with the real plug and a possible reason why. Using the actual camera and reporting the
  two lighting conditions separately are my design choices. Neither article tests blinds.

## Attribution

- Grasp prediction and scoring: **Timothy Saucer**, "Finding the training data your robot policy is missing" - https://rerun.com/blog/counterfactual-learning
- Physical sensor limitation: **David Watkins**, "What a Robot Does with a Billion Tokens a Day" - https://whattotelltherobot.com/p/what-a-robot-does-with-a-billion

## Hashtags

LinkedIn: `#Robotics #ComputerVision #PhysicalAI`

X standalone and thread opener: `#Robotics`

## Related pages

- [[Post Archive]]
- [[Robot Training Data]]
- [[Timothy Saucer - Finding the Training Data Your Robot Policy Is Missing]]
- [[David Watkins - What a Robot Does with a Billion Tokens a Day]]
