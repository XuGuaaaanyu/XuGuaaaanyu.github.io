---
title: "Whole-Body Shape Control of a Soft Continuum Robot"
date: 2026-12-10
homepage: true
excerpt: "Learned dynamics and model predictive control that drive every point of a simulated soft arm, not only its tip, to a target shape."
header:
  teaser: /images/softmpc/teaser.mp4
venue: "MEAM 5170: Control and Optimization (Penn)"
links:
  - label: Slides
    icon: "fas fa-file-pdf"
    url: "/files/SoftRobotMPC/slides.pdf"
  - label: Poster
    icon: "fas fa-file-pdf"
    url: "/files/SoftRobotMPC/poster.pdf"
  - label: Code
    icon: "fab fa-github"
    url: "https://github.com/GuanyuXu04/soft"
---

Soft continuum robots can reach into places that rigid arms cannot, such as the inside of the body or of an engine. There, the whole arm has to stay clear of its surroundings, not only the tip. So we control the **shape of the entire arm**: the 3D positions of all 36 disks along it (108 numbers), using 9 tendons.

![The simulated robot](/images/softmpc/robot.png){: style="width:62%; display:block; margin:0 auto;"}
*The simulated arm: three segments on one elastic backbone, with 12 disks and 3 tendons each. The motors of segments 2 and 3 ride on the arm.*

Everything runs in simulation. We built the robot in [PyElastica](https://github.com/GazzolaLab/PyElastica) as a Cosserat rod with tendons, disks and motor blocks. The simulator is accurate but slow, and it gives no gradients. So we asked two questions: can we **learn a fast, differentiable model** of the arm, and **when is that model worth having**?

## Learning the dynamics

We excite the simulated arm with random tendon speeds and train a model to predict the next shape from what a real robot could measure: the last two shapes, the tendon lengths and the tendon speeds. We compared two Koopman models, which lift the state so that its dynamics become linear, with a plain black-box MLP.

| Error on held-out episodes [mm] | One step | 5 s rollout (average) |
|:--|--:|--:|
| Assume the arm does not move | 16.1 | 51.5 |
| Koopman, polynomial lifting | 16.1 | 45.6 |
| Koopman, MLP lifting | 16.6 | 50.3 |
| **Black-box MLP** | **3.6** | **6.2** |

On this 108-dimensional state, the Koopman models are no real improvement over assuming that nothing moves. The black-box MLP clearly is, so it is the one we use for control.

![Training curves of the three models](/images/softmpc/model_comparison.png){: style="width:75%; display:block; margin:0 auto;"}
*One-step error during training (solid) and on held-out episodes (dashed).*

## Moving to a target shape

With the learned model we built three controllers:
- **Quasi-static:** assume that the tendon lengths alone decide the shape. Find the lengths whose rest shape is the target, and drive the tendons straight there.
- **MPC:** optimize the next 10 tendon speeds by gradient descent through the learned model, apply the first one, and repeat.
- **MPPI:** the same problem, solved by sampling 1024 candidate plans instead of using gradients.

We tested them on 300 random moves between two shapes, and count a move as a success if the final RMS error over all disks is below 10 mm.

| | MPC | MPPI | Quasi-static |
|:--|--:|--:|--:|
| Success | **91.7%** | 85.7% | 84.0% |
| Median final error [mm] | 4.1 | **3.3** | 4.7 |

MPC succeeds most often, and MPPI is the most precise when it succeeds. But the simple quasi-static controller is not far behind, which leads to the second question.

## When is a learned model worth it?

To find out, we let the target shape swing back and forth, faster and faster. The quasi-static controller is given the exact tendon lengths of the moving target, so it is as good as such a controller can get.

<video src="/images/softmpc/oscillation.mp4" style="width:100%;" autoplay muted loop playsinline controls></video>

*Tracking a target (green) that swings at 1.2 Hz, in real time. Left: quasi-static. Right: MPC on the learned model.*

![Tracking error against the frequency of the target](/images/softmpc/error_vs_frequency.png){: style="width:62%; display:block; margin:0 auto;"}
*Tracking error against the frequency of the target.*

- **Slow targets (below about 0.8 Hz):** quasi-static control is better. The arm is always close to rest, and the MPC is limited by the error of its model.
- **Near the arm's natural frequency (about 1.2 Hz):** the quasi-static controller excites the resonance and its error grows to 101 mm. The MPC stays at 20 mm.
- **Fast targets (above about 1.8 Hz):** neither controller really follows the target anymore.

So the learned model pays off when the arm's own dynamics matter, and not before.

## Threading a ring

When the arm can move slowly, quasi-static control is all it takes. To pass the arm through a ring, we search the space of tendon lengths with a **rapidly-exploring random tree (RRT)**. The learned model predicts the body shape along every candidate motion, and any motion that comes within 10 mm of the ring is rejected. The tendons then simply follow the path, with no feedback. Going straight to the final tendon lengths instead, the arm hits the ring and never gets through.

<video src="/images/softmpc/ring.mp4" style="width:100%;" autoplay muted loop playsinline controls></video>

*The arm threads the ring, seen from two sides, in real time. Thick green: the final shape. Thin green: the shapes predicted along the path.*
