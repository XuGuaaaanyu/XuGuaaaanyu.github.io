---
title: "Closed-Loop Subgoals for Dexterous Stacking with a Latent World Model"
date: 2026-12-12
homepage: true
excerpt: "Subgoals read from the camera frames every half second steer a goal-conditioned policy and a latent world model to stack four boxes with a dexterous hand."
header:
  teaser: /images/worldmodel/teaser.mp4
venue: "CIS 6280: World Models (Penn)"
links:
  - label: Report
    icon: "fas fa-file-pdf"
    url: ""
  - label: Code
    icon: "fab fa-github"
    url: "https://github.com/GuanyuXu04/cis6280-final-project"
  - label: Checkpoints
    icon: "fas fa-download"
    url: "https://huggingface.co/xuguanyu04/cis6280-final-project-model"
---

This is the final project for the CIS 6280 World Models course at Penn. A simulated 22-joint robot hand on a 3-DoF wrist has to stack four boxes into a tower within 180 s. It sees only the images of two fixed cameras, a front and a side view. Every half second (one *block*) it sends the next five actions. The course provided the simulator, a 20,000-episode demonstration dataset, and a baseline that plans with a learned world model. I kept the world model frozen and changed two things: how the candidate actions are sampled, and what the planner is told to aim for. My agent stacks **3.17 boxes** on average, against **1.41** for the baseline.

<video src="/images/worldmodel/demo.mp4" style="width:55%; display:block; margin:0 auto;" autoplay muted loop playsinline controls></video>

## The baseline, and where it fails

The baseline has three parts:
- a frozen **world model** in the style of [JEPA](https://arxiv.org/abs/2301.08243). It encodes the camera images into a 192-d latent and predicts the latents that a chunk of actions leads to;
- a **diffusion-forcing policy** ([Chen et al., 2024](https://arxiv.org/abs/2407.01392)) that samples 8 s chunks of actions from the current latent;
- a **planner** that samples 16 chunks, lets the world model predict where each one leads, and executes the first block of the chunk that ends closest to the current **subgoal image**. The subgoal images were taken every 80 steps from a scripted demonstration of the same scene.

In the logs and videos of the baseline and of my first planners, I saw two problems:
1. **The policy ignores the goal.** It samples chunks without knowing the subgoal. If none of the 16 heads there, ranking them cannot help.
2. **The subgoals are a fixed plan.** Once a box slips or a grasp fails, the next subgoal shows a state that no longer exists, and the hand chases it. Before the first failure of an episode, 88% of the subgoals are consistent with the scene; after it, only 17%.

![A stale subgoal](/images/worldmodel/stale_subgoal.png){: style="width:80%; display:block; margin:0 auto;"}
*The orange box has just slipped out of the hand and lies on the table (left). The provided subgoal still shows it on the tower (right), so no later state can match it.*

## Step 1: a policy that knows the goal

I gave the policy one more input token, the goal latent, and retrained it on the course's own demonstrations. The goal of each training frame is simply a later frame of the same episode, 0.5 to 12 s ahead (*hindsight relabelling*). At test time, the policy gets the current subgoal.

With the same subgoals and planner, this raised the score from 1.91 to about 3.04 boxes: the largest single gain of the project. Ranking still helps, but less: with one sample instead of 16, my final agent drops from 3.24 to 2.84 boxes. So most of the planner's benefit now comes from **sampling toward the goal**, not from choosing among the samples.

(The 1.91 already uses my planner, which beats the course planner's 1.41 with the course policy. It scores each chunk against the active and the next subgoal, and moves on to the next subgoal when a small probe on the latent says that a box is held.)

## Step 2: subgoals from the current scene

This is the core of the project. Instead of following a fixed list of images, the agent decides every half second, from what its cameras show, **what to do next and with which box**, and turns that decision into a subgoal. After a failure, the next decision is simply made from the new scene.

![The agent at every block](/images/worldmodel/pipeline.png)
*The agent at every block. Blue: my parts. Gray: the course's frozen world model and the simulator interface. Only the two camera images go in.*

### A teacher that sees everything

Since the task is to pick and place boxes, I decided that the subgoals should be the keyframes of picking, transporting and placing. I therefore defined 8 keyframes for each box: *descend* above the box, *close* the fingers around it, *lift*, *transport* it to a safe height, *lower* it over the tower, *release*, *retreat* with the hand open, and *return* up.

I first wrote a rule that reads the **true simulator state** and decides, every block, which of the 8 keyframes the hand should head to next, and for which box:
- **Which box next:** upright boxes before tipped ones, short before tall, then the one nearest the hand.
- **When to move on:** geometric tests. For example, the hand closes once its grasp point is within 1.5 cm of the box, and releases once the held box is within 1.5 cm of the tower top and less than 6 mm above it. Each test has one threshold to enter and a looser one to stay, so the decision does not flicker.
- **No special recovery mode:** the rule re-reads the state every block. After a drop, the hand simply has no box and goes for the next one.

With my goal-conditioned policy, this rule stacks **3.66** boxes, against 3.04 with the provided subgoals. So closed-loop subgoals are clearly worth having. But the rule reads the simulator, which the agent cannot do at test time, so it serves only as a teacher and as an upper bound. I ran it on 3,000 training scenes and logged every block: 970k blocks of camera images, latents, true states and the rule's decisions.

### Reading the rule's inputs from the cameras

The rule reads 26 quantities: what each box looks like (height, colour, size), where the boxes are and whether they are tipped or fallen, the wrist position, how closed the fingers are, contacts (held, on the tower, ...), and the distances its tests compare. I estimate each one from the cameras, with whichever of two inputs is better for it:
- **The world model's latent:** a small MLP per quantity on the current, recent and first latents.
- **The pixels:** the world model's ViT image encoder, fine-tuned on all image patches of the current and the first frame, with a small transformer decoder that has one query per box plus one for the scene, and one output head per quantity.

On held-out frames, the two inputs are good at different things:

| Held-out frames | Latent | Pixels |
|:--|--:|--:|
| Box colour / size (first frame) | 96.8% / 69.0% | **100% / 99.8%** |
| Position of a fallen or tipped box (median error) | 75 mm | **36 mm** |
| Wrist position (median error) | **2.9 mm** | 8.4 mm |
| Box tipped / on the tower, near a change | 62.5% / 79.0% | **74.3% / 84.7%** |

The latent was trained to predict the next latent, and it tracks the hand to a few millimetres. But it barely tells the boxes apart, and it places a fallen box only to about 7 cm. So 24 of the 26 quantities come from the pixels, and the other two (the wrist, and whether the fingers have stopped moving) from the latent.

One design choice mattered a lot. The rule's tests compare **differences** (grasp point to box, held box to tower top) with bands of 12–15 mm. When I estimated absolute positions and subtracted them, the millimetre errors added up: at the moments where the true decision changes, the rule on the estimates agreed with the rule on the true state only 75% of the time. Estimating each difference directly raised this to **86%**.

### From a decision to a goal

The planner needs a goal latent vector, not only a semantic description. A regressor (an MLP) takes the recent latents and the decision, one of 20 classes such as "close on the box from slot 2" or "lower over the tower", and outputs the goal latent. Given the right decision, its goal is closest to the teacher's goal for that decision on 99% of held-out frames.

The first closed-loop test added one guard. The finger-closure estimate crossed its threshold too early, so the agent lifted before the grasp was complete and released 50 boxes too early on 100 tuning episodes. Now a lift or a release must be proposed in two consecutive blocks before it is carried out, which brought the early releases down to 2.

### Learning from my own agent's mistakes

All estimators were trained on the states the teacher visits. When my agent drives, its own errors lead to states the teacher rarely sees, such as a box tipped over by a failed grasp, and that is exactly where the estimates got worse: the regressor's error was 7× larger on the agent's own states than on the teacher's. So I ran one round of [DAgger](https://arxiv.org/abs/1011.0686). The agent drove on 1,000 new training scenes while the privileged rule only labelled, and I fine-tuned all three learned parts with these 341k blocks as half of every batch.

After a failure, grasps aimed at the wrong box fell from 26% to 22%, and the hand swung back and forth between the tower and the next box 1.2 times per episode instead of 2.1. The score rose from 3.13 to **3.24** boxes (paired over the same 900 episodes, p = 0.011).

## Results

| Validation, 900 episodes | Mean boxes |
|:--|--:|
| Course baseline: one policy sample, no planner | 1.27 |
| Course baseline: planner with the provided subgoals | 1.41 |
| Course policy, my planner, provided subgoals | 1.91 |
| My goal-conditioned policy, provided subgoals | 3.04 |
| **My agent: goal-conditioned policy and closed-loop subgoals** | **3.17** |
| Privileged rule (reads the simulator; upper bound) | 3.66 |

*3.17 comes from the course's own evaluator. The other rows of my systems come from my batched evaluator (same scenes, seeds and metric, faster), on which my agent scores 3.24.*

My agent needs no subgoal images at all, yet it beats the provided ones by 0.16–0.22 boxes in paired runs. It uses 1.15× the baseline planner's compute, within the course's limit of 3×.

<video src="/images/worldmodel/compare.mp4" poster="/images/worldmodel/compare.jpg" style="width:100%;" autoplay muted loop playsinline controls></video>

*One validation scene with the same seed, at 8× speed, for each step of the table. The course baseline places one box. With the goal-conditioned policy and the provided subgoals, the hand drops the purple box once and ends with three. My agent stacks all four by 138 s.*

The gain sits where it was meant to: after failures. Over all 900 episodes, the share of episodes that end with at least 3 boxes rises from 41% to 68%. After a first failure with 2 boxes placed, another box goes up in 84% of the episodes, against 57–58% with the provided subgoals.

![Tower height at the end of the episode](/images/worldmodel/final_hist.png){: style="width:62%; display:block; margin:0 auto;"}
*Tower height at the end of each episode. With the provided subgoals, a tower often falls back to 1 or 2 boxes.*

**Where the rest of the gap is.** Compared with the privileged rule on the same episodes, my agent recovers from a failure about as often (70% vs. 76%), but it has a failure in more episodes (65% vs. 47%): mostly failed grasps (0.17 vs. 0.09 per attempt) and dropped tall boxes. After a failure, its decision equals the rule's on 65% of the blocks, against 92% before. Fallen and tipped boxes are where the estimates are worst, and they only occur after failures.

## Limitations and next steps

The decision logic is hand-written, and its concepts are labelled by the simulator: pixels, then named quantities, then a program, then a goal latent. This makes every error traceable to a quantity and a phase, but the agent cannot do better than its teacher. Next, I would run more DAgger rounds aimed at grasping disturbed boxes, filter the estimates over time instead of confirming over two blocks, and learn which subgoal to pursue from the outcomes of rollouts instead of imitating the rule, which could go beyond the teacher.

The [code](https://github.com/GuanyuXu04/cis6280-final-project) includes the evaluation results and the scripts that compute the numbers on this page; the trained weights are on [Hugging Face](https://huggingface.co/xuguanyu04/cis6280-final-project-model).


