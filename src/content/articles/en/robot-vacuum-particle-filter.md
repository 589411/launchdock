---
title: "How does a robot vacuum know where it is? Particle filter: send out 200 clones to guess"
description: "A robot's position estimate drifts and the map can't be fully trusted either. A particle filter sends out many 'I might be here' guesses; with each new lidar reading it discards the ones that don't fit and copies the ones that do, until many guesses converge into one. Predict, weight, resample in plain words. Part 3 of the robotics series."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-12-03"
verifiedAt: "2026-12-03"
archived: false
order: 3
series:
  name: "How a robot vacuum measures, guesses and moves"
  part: 3
prerequisites: ["robot-vacuum-occupancy-grid"]
estimatedMinutes: 5
tags: ["機器人", "掃地機器人", "粒子濾波", "SLAM"]
stuckOptions:
  "What is a particle": ["Is a particle a real thing or a metaphor?", "Why 200 particles instead of 1?", "Are more particles always better?"]
  "The three steps": ["What do predict, weight and resample each do?", "Why discard the particles that don't fit?", "Why isn't resampling done every time?"]
  "Being picked up": ["What happens if the robot is carried to another room?", "How does it know it was moved?", "Why not just scatter new particles every time?"]
---

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> If you were blindfolded and dropped into a big building, how would you find where you are? One way: send out 200 clones to stand at different places, and have each clone look around. Clones whose view doesn't match yours are dismissed; the ones that match get copied. That is the particle filter robots use. This is Part 3 of the robotics series.

In the first two posts we learned two things: counting wheel turns (odometry) drifts more and more; accumulating testimony on the map resists random noise but can't rescue a position that is consistently off. This post tackles: **where on the map is the robot actually standing?**

## The answer is a cloud, not a point

Two things first. One: **particles are not 200 real robots**, just 200 sets of "position + heading" numbers inside a computer. Two: this post assumes the **map already exists** (the one drawn last post); particles use it to "check their answers".

When you're unsure where you are, the honest answer is not "I'm 3.2 meters from the left wall and 1.5 meters from the bottom wall" but:

"I'm probably around here, but I could be over there."

A particle filter draws that "probably" directly: **use a bunch of dots, each dot is one possibility.** These dots are called **particles**.

- One particle = one concrete guess: "if I were standing at this spot facing this way, what would happen?"
- The open-source simulator uses 200 particles by default (the teaching animation uses 300).
- The robot's **own best estimate** is where the cloud is most concentrated. (The orange ring in the figure is the "true position", which only we, looking at the figure, know; the robot can't see it.)

![Particle filter sketch: particles start scattered over the whole map, gather after a few looks at the walls, and end up in one clump; the orange ring is the robot's true position](/images/articles/robot-vacuum-particle-filter/particles-converge.svg)

If the robot has no idea where it is (for example right after power-on), particles are scattered across the whole map; if it knows roughly where it started, a small clump is placed nearby.

## Three actions every round

Every time the robot moves and looks around, the particles do three things.

### 1. Predict: everyone moves together

The robot moved forward 10 cm (information from odometry), so every particle moves forward 10 cm too. But odometry has noise, so each particle also **jitters randomly**: some move a bit more, some a bit less.

Why jitter on purpose? Because we're not sure it really moved 10 cm, so the guesses should spread out a little too. Odometry's weakness (it drifts) is treated as "the cloud spreads out a little", instead of being pretended away.

### 2. Score: the ones that don't fit get lower scores

Then the lidar scans a full circle. For every particle, ask:

> "**If you were standing here**, would lidar see wall distances like the ones just measured?"

The way to do it: from the particle's position, compute on the map "the distances that should be seen" and compare them with what the robot really measured. **The closer the match, the higher the score (the formal name is weight); the bigger the difference, the lower.**

This is where last post's map comes in: the map is the answer key.

### 3. Drop low scores, copy high scores (formal name: resampling)

Finally, keep a new generation according to the scores: high-scoring particles are copied several times, low-scoring ones disappear. This is **survival of the fittest**, spending computing power on reasonable guesses.

After a few rounds, the particles converge from "all over the place" to "one clump".

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: Imagine 200 clones looking for you in a building. Each round every clone looks around. Those matching your description, "a water cooler on the left, a dead end ahead", stay; the rest are dismissed. Then the clones that stayed are copied to search nearby. After a few rounds all remaining clones are crowded in one place, and that is you.

## A small detail: don't drop too often

If you drop low scorers every round, the particles become more and more alike, and with everyone looking the same there's no way to correct a mistake. So the simulator first checks "how many particles still really have a say" and only drops when too few are left. No need to remember the details; just remember "don't drop too often".

## The hardest case: the robot gets picked up

This problem has a name, the **kidnapped robot**, which simply means: you carry the robot from the living room to the bedroom.

All the particles are still crowded in the living room, but the lidar sees the bedroom. **Every particle fails to match**, all scores collapse, and the robot has no idea where it is.

How to detect it? The simulator watches two average scores: a long-term one and a recent one. If the recent one falls far below the long-term one, it suspects "I was moved", and only then scatters a batch of random particles to find itself again across the whole map.

One caution: false alarms are costly. If random particles are scattered during normal driving, they can destroy a position that was correct. So this fix should be "slow rather than wrong".

## Guessing well also needs the heading fed correctly

The project's measurement log has an interesting finding. In the same simulator, an early version had an average localization error between 0.27 and 1.9 meters. After the fixes, across 9 virtual tests, the worst average error was just 0.05 m (about 5 cm). (That is the result of the whole system, not the particle filter alone, and it's a simulation, not a real robot.)

At first everyone blamed the particle filter itself for drifting. The real main cause was: **the heading estimate was contaminated by wheel data**. Once that was fixed, localization became stable.

This echoes Part 1: **position and heading estimates affect everything that follows.** Once the heading is contaminated, clever guessing doesn't help.

## Go play with it now

- Interactive teaching site, Chapter 3, "Particle filter localization": [robot-vacuum.launchdock.app/teach/](https://robot-vacuum.launchdock.app/teach/) (in Traditional Chinese).
- In the teaching site's sandbox, drag the particle-count slider from 50 to 800 and see how convergence speed and stability change. More is not always better, and fewer is not either.
- Try "kidnapped" and watch the particles find themselves again.
- Source code: [github.com/589411/lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum). The localization logic is in `src/sim/algo/localization.js`.

Next: [once you know where you are and have a map, how do you find a path?](/en/articles/robot-vacuum-astar-slam/) Back to [Robotics](/en/robotics/).
