---
title: "How does a robot vacuum find its way? A* path planning, and SLAM, the loop that ties measure, guess, draw and move together"
description: "With a map and a rough idea of where it is, the robot still has to decide how to move. This post explains A* in plain words: for each cell, look at 'distance traveled so far plus estimated distance left', compared with Dijkstra and greedy search. Then it ties everything into the SLAM loop and explains why the point is to 'control error', not 'eliminate error'. Part 4 of the robotics series."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-12-03"
verifiedAt: "2026-12-03"
archived: false
order: 4
series:
  name: "How a robot vacuum measures, guesses and moves"
  part: 4
prerequisites: ["robot-vacuum-particle-filter"]
estimatedMinutes: 6
tags: ["機器人", "掃地機器人", "A*", "SLAM"]
stuckOptions:
  "What is A*": ["What does the star in A* mean?", "What is f = g + h?", "Does A* always find the shortest path?"]
  "Compared with others": ["How is Dijkstra different from A*?", "Why does greedy search walk into dead ends?", "How is a diagonal step counted on a grid?"]
  "SLAM": ["Is SLAM one algorithm or a whole approach?", "Why 'control error' instead of 'eliminate error'?", "What is loop closure?"]
---

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> We have a map, and we roughly know where we are. Then what? "Get from here to there" sounds simple, but the room is cut into thousands of small cells, and every step has several directions to choose from. This is Part 4 of the robotics series and the last of "measure, guess, move": first how to find a path, then how to tie everything into one loop.

## First, how to move: finding a path on a grid map

Last post's map is graph paper: some cells are walls (can't walk), some are open floor (can walk). Path finding becomes:

> From the start cell to the goal cell, **which route costs the least effort?**

A straight step costs 1; a diagonal step costs about 1.41 (roughly 40% more effort, because the diagonal is longer). We want the route with the smallest total cost.

### Method 1: greedy search, looking only at what's in front

Greedy search picks, at every step, the cell that "looks closest to the goal".

It sounds reasonable, but a wall ruins it: it dives into the dead end in front of the wall, because that spot is "closest to the goal" yet can't be passed.

### Method 2: Dijkstra, checking everything

Dijkstra starts from the start and each time expands the cell with the **least total cost so far**, spreading out like ripples.

It guarantees the shortest path. The downside is that it's **blind to direction**: the goal is to the right, yet it checks cells to the left and behind too.

### Method 3: A*, watching where the goal is while walking

A* (say "A star") combines the two ideas. For every candidate cell it computes two numbers:

- **Cost so far** (labeled g): how much it has **already cost** from the start to this cell.
- **Estimated cost left** (labeled h): how much it is **estimated to still cost** from this cell to the goal (an optimistic guess, such as straight-line distance).

Then each time it expands the cell with the smallest "**cost so far + estimated cost left**" (labeled f). Meaning: "roughly how long is the whole route that passes through this cell?"

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: It's like car navigation. greedy is "turn onto whichever road looks closest to the destination", Dijkstra is "search outward from the start in rings in every direction", and A* is "kilometers already driven plus kilometers that look left on the map, search first along whichever sums shortest".

As long as the "estimated cost left" guess **doesn't overestimate** (it's optimistic or exactly right), the first route A* finds is the shortest. The method comes from a 1968 paper and is still the standard way to find paths on grid maps today.

![Search areas of Dijkstra and A* on the same grid: Dijkstra looked at 64 cells, A* at 40, and both found a shortest path of 11 steps](/images/articles/robot-vacuum-astar-slam/astar-vs-dijkstra.svg)

The figure is a small grid I drew myself (10 × 7 cells, illustrative, simplified to four directions): both methods find the shortest path of 11 steps, but Dijkstra looked at 64 cells and A* only 40. These numbers belong to this small figure only and are not a general ratio. The open-source simulator uses eight directions and an "eight-direction distance" as h.

### One more trick: shrink the robot into a point

A robot has size; it's not a point. If you only check whether a cell is a wall, the route may hug the wall and the body gets stuck. So before planning, the walls' edges are thickened outward (the technical term is "inflation") by the robot's radius. As long as the robot's center doesn't touch the thick line, its body won't hit the wall, so the robot can be treated as a single point.

Inflate too much and narrow gaps (like between two chairs) get sealed shut; too little and the robot scrapes. The radius must match the robot's real size.

## Tying it all into a loop: SLAM

By now we have four things:

- **Measure**: lidar, odometry (Part 1)
- **Draw**: occupancy grid map (Part 2)
- **Guess**: particle filter localization (Part 3)
- **Move**: A* planning (this post)

Connect them and you get **SLAM** (Simultaneous Localization and Mapping). The name means: **at the same time, localize and map.**

![The SLAM loop: sense, localize, map, plan and control joined in a circle, with 'control error, don't eliminate error' in the middle](/images/articles/robot-vacuum-astar-slam/slam-loop.svg)

The loop turns like this: sense (what lidar sees) → localize (where am I) → map (where are the walls) → plan (where to go) → control (tell the wheels to turn) → after a step, sense again.

### What makes it hard? Every step eats the previous step's "estimate"

The trouble with this loop: **each module's input is the previous module's output, and those outputs are estimates, not truth.**

So errors amplify as they go around. As the project's teaching site puts it, the chain reaction goes like this:

- Localization is off by 5 cm, so mapping draws the wall 5 cm crooked.
- With a crooked map, the score of matching a new scan against it drops, and localization becomes less sure.
- Planning on a crooked map sends the robot into a wall.
- The bump makes the wheels slip, so odometry becomes less trustworthy.

See, this is the full version of Part 1's "blindfold plus a drifting compass".

### So the point is: control error, don't eliminate it

We can't make error zero. This is the sentence this series most wants to say: **a robot doesn't work because it has no error, it works because it keeps knowing how big the error is and keeps pulling it back.**

In this simulator, "pulling it back" is not some special new algorithm but a series of very practical safeguards, for example:

- Localize first, then map (avoid drawing the map from a bad position).
- When the lidar match score is too low, trust odometry and the gyroscope (the part that measures how much it has turned) rather than being dragged away by a bad match.
- After a collision, temporarily stop updating the map.
- Drop wrong beams (the ones from last post).

None of this is fancy math; all of it is very practical small insurance. The hard part of integration is knowing which insurance to add and where.

One more note (skippable): when a robot goes around and returns to a familiar place and recognizes "I've been here", it can fix the drift accumulated along the way in one go. This is called loop closure, a common trick in large spaces; this simulator doesn't implement it.

### How well does it work? (the simulator's records)

The project tested 3 kinds of virtual rooms (an empty room, a living room, a two-room layout), 3 runs each, 9 in total. The robot may use only its sensors and its own estimates and can't peek at its true position. Results:

- Cleaning coverage: about 86% in the hardest room type, about 94% in the easiest.
- Worst average localization error: 0.05 m (about 5 cm).

These numbers come from the 2026-12-03 test record. They are simulator results and not the same as a real robot. (Full numbers, including the map similarity score, are in the project's `docs/sim-results.md`.)

To read the theory, the classic introduction to SLAM is a pair of tutorial papers from 2006 (Part I: [Simultaneous localization and mapping: part I](https://doi.org/10.1109/MRA.2006.1638022)). It's academic, though, and for a total beginner playing with the teaching site is enough.

## Go play with it now

- Interactive teaching site, Chapter 4, "A* path planning" and Chapter 6, "The full SLAM loop": [robot-vacuum.launchdock.app/teach/](https://robot-vacuum.launchdock.app/teach/) (in Traditional Chinese). Chapter 5 is "Coverage path planning", comparing three cleaning patterns (back-and-forth, spiral, random bounce); this series doesn't expand on it, but feel free to play.
- In Chapter 6, switch the "fixes" off one by one and watch coverage and localization error collapse. You'll see the value of the small insurance first-hand.
- You can even drive the robot yourself with the keyboard and see whether localization holds up when you drive badly.
- Source code: [github.com/589411/lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum).

Last post: [Hardware keeps getting better, so why is the "measure first, then estimate" skeleton still here? Will AI replace it?](/en/articles/robot-vacuum-hardware-and-ai/) Back to [Robotics](/en/robotics/).
