---
title: "How does a robot vacuum draw its map? Not 'wall or no wall', but testimony that adds up"
description: "Lidar readings are not always right, so how does a robot draw a map you can trust? It splits the room into small cells and stores 'the chance something is here' in each one: a beam passing through lowers it, a beam hitting raises it, and repeated observations build confidence. Occupancy grid maps in plain numbers. Part 2 of the robotics series."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-12-03"
verifiedAt: "2026-12-03"
archived: false
order: 2
series:
  name: "How a robot vacuum measures, guesses and moves"
  part: 2
prerequisites: ["robot-vacuum-blindfold-compass"]
estimatedMinutes: 5
tags: ["機器人", "掃地機器人", "佔據格地圖", "SLAM"]
stuckOptions:
  "What is an occupancy grid": ["Why is the map cut into cells?", "Each cell stores a probability, not 'wall or not'?", "How small should the cells be?"]
  "How the numbers add up": ["How were +0.85 and -0.4 chosen?", "Why not just add the probabilities?", "Why is three hits 82%, not 93%?"]
  "When the map goes wrong": ["How can a sofa disappear from the map?", "What happens when there is too much noise?", "Can accumulating testimony fix a wrong position?"]
---

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> Do you think a robot vacuum's map paints walls black and everything else white? It doesn't. Each small cell on its map holds a number meaning "how sure am I". This is Part 2 of the robotics series. In 5 minutes you'll understand this "probability map".

Last time we saw that robot sensors lie, and even "where to measure from" is an estimate. So how do you draw a map under those conditions?

The intuitive idea: when lidar measures a point, draw a black dot there. But then one bit of noise puts a fake wall on the map. So the real approach is: **don't trust any single measurement. Collect testimony instead, and only believe it when enough testimony piles up.**

## First, cut the room into small cells

Think of the floor as graph paper. Each cell is a small patch of floor. In the open-source simulator, one cell is 5 cm × 5 cm.

Each cell stores just one number: **the probability that something occupies this cell**. This is called an **occupancy grid map**.

- At the start the robot knows nothing, so every cell is **50%** (unknown).
- The more it sees, the closer each cell's number moves to 0% or 100%.

## How one beam changes the cells

Lidar sends out a beam. The beam crosses a row of cells and is stopped at one of them.

- **Cells the beam passed through**: the light got through, so "nothing is there". Their probability **goes down**.
- **The cell where the beam stopped**: "something is there". Its probability **goes up**.

![One lidar beam through a row of cells: cells it passes through go down, the end cell goes up, and after three repeats confidence builds](/images/articles/robot-vacuum-occupancy-grid/beam-log-odds.svg)

With the numbers the simulator actually uses:

- One hit: add **0.85**.
- One pass-through: subtract **0.4**.

These are not probabilities but "scores", explained below. Converting scores back into probabilities:

| Event (starting from 0 points, i.e. 50% unknown) | Score | Probability |
|---|---|---|
| Passed through 1 time | −0.4 | about 40% |
| Passed through 3 times | −1.2 | about 23% |
| Hit 1 time | +0.85 | about 70% |
| Same cell hit 3 times in a row (the simulator caps it at 1.5) | +1.5 | about 82% |

(A negative score means "more likely empty than not", so the probability is below 50%.)

**Key point: a cell hit 3 times shows about 82% on the teaching site.** The simulator gives hit cells a safeguard: the score **tops out at 1.5**. Why a cap? The robot's position always has a small error, so the same wall can be marked in a neighboring cell. Without a cap, those wrongly marked "ghost wall" cells would pile up a very high score and be hard to correct later.

(Side note: without the cap, the plain formula gives 0.85 × 3 = 2.55 points, about 93%. That is only paper math; it never happens in the simulator.)

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: It's like a court hearing. Each time the beam "hits something", a witness says "I saw it right here with my own eyes"; each time the beam "passes through", a witness says "I just didn't see it". One witness can't settle the case; many accounts piling up do. And "I saw it" weighs more than "I didn't see it" (0.85 vs 0.4): not seeing it may just mean a bad angle or a mis-measured beam, while seeing it is direct evidence. If both kinds of testimony weighed the same, one wrong "didn't see it" would exactly cancel one "I saw it", a trap the simulator fell into early on.

## Why "scores" instead of adding probabilities?

You might ask: why not store probabilities and add or subtract a bit each time?

Because probabilities are awkward: they must stay between 0 and 100%, and combining new evidence with an old probability needs multiplication. Numbers keep shrinking, and computers handle that clumsily and make mistakes.

Mathematicians' fix: convert the probability into the "**log of the odds**" (log-odds; you don't need to remember the name). That gives two benefits:

1. **Combining evidence becomes addition and subtraction**: an "I saw it" account adds points, an "I didn't see it" account subtracts.
2. **0 points means "unknown" (50%)**; positive means more likely occupied, negative means more likely empty.

The computer has a fixed formula to convert back. You don't need to compute it. Just remember: score 0 → 50%, higher scores approach 100%, lower scores approach 0%.

## Maps fail too: where did the sofa go?

The project hit a real pitfall: **the sofa vanished from the map.**

How? Lidar occasionally gets a reading wrong: it reports a distance 0.3 to 0.4 m longer than the truth (the technical term is an outlier). That beam effectively "hit something behind the sofa", so to the robot it "passes through" the sofa's surface, the cell is treated as empty, and points are subtracted.

Calculate with scores: a cell on the sofa's surface is hit once first, score 0.85 (about 70%). Then 3 outlier beams pass through it, each subtracting 0.4: 0.85 − 0.4 − 0.4 − 0.4 = −0.35, so the probability drops to about **41%** and the cell is treated as empty. When the robot plans a route it thinks the way ahead is clear, and drives into the sofa.

Two fixes:

1. **Drop wrong beams**: a beam whose distance differs too much from its neighbors is simply not used.
2. **Cells already confirmed to have something are not easily overturned**: a surface hit again and again will not be flattened by a few beams at once, but if there is truly a lot of evidence that nothing is there, it can still slowly be overturned.

## Can accumulating testimony solve everything?

No. That is the most important sentence of this post.

Testimony accumulation is good against **random noise**: this reading comes out a bit large, the next a bit small, and the average becomes accurate.

But accumulated testimony can't beat **consistent bias**. An everyday example: a bathroom scale that always reads 2 kg too high stays 2 kg too high even if you weigh yourself a hundred times and average. The robot is the same: if its position estimate keeps leaning the same way, every account points at the "shifted position", and no matter how many accounts you collect, the wall is firmly drawn in the wrong place.

So we need another ability: **correcting its own position from the map.** That's the particle filter, next post.

## Go play with it now

- Interactive teaching site, Chapter 2, "Occupancy grid mapping": [robot-vacuum.launchdock.app/teach/](https://robot-vacuum.launchdock.app/teach/) (in Traditional Chinese). Hover over any cell to see its score and probability.
- Try dragging the `l_occ` and `l_free` sliders on the teaching site (no coding), and see whether the sofa disappears when "didn't see it" testimony outweighs "I saw it".
- For those who want the source code: [github.com/589411/lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum). The map logic is in `src/sim/algo/mapping.js`.

Next: [how a robot goes from "many guesses" to "I'm right here"](/en/articles/robot-vacuum-particle-filter/). Back to [Robotics](/en/robotics/).
