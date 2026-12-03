---
title: "How does a robot vacuum know where it is? Walking blindfolded with a compass that slowly drifts"
description: "A robot vacuum's lidar is off by only a few centimeters per reading, yet it still draws walls crooked. This post uses wheel odometry and lidar to explain the biggest problem with robot 'measuring': it can only trust its own noisy estimate and never sees the true path. Part 1 of the robotics series, written for beginners."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-12-03"
verifiedAt: "2026-12-03"
archived: false
order: 1
series:
  name: "How a robot vacuum measures, guesses and moves"
  part: 1
prerequisites: []
estimatedMinutes: 7
tags: ["機器人", "掃地機器人", "感測器", "SLAM"]
stuckOptions:
  "What is odometry": ["Is odometry the same thing as GPS?", "Why does counting wheel turns give the wrong position?", "Does odometry always need wheels?"]
  "Lidar": ["How is lidar different from radar?", "Lidar is accurate, so why is the map still crooked?", "Is lidar harmful to eyes?"]
  "Reading the figure": ["Which is the real path, the orange line or the blue dashed line?", "Why can't the robot see its true path?", "Are the numbers in the sketch real measurements?"]
---

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> Your robot vacuum's lidar is off by only a few centimeters each time it measures a distance. Yet it can still draw a perfectly straight wall as a crooked one. The problem is not the measuring. It is *where it measures from*. This is Part 1 of the robotics series: using a robot vacuum as our hero, we'll spend 7 minutes making that clear.

## The metaphor first

Imagine you are blindfolded and dropped into an unfamiliar living room. Your job: clean the whole floor.

You have two things:

1. A **compass**, but a slightly broken one that **slowly drifts**. (For the robot: its estimate of "which way I'm facing" slowly goes off.)
2. A very accurate **tape measure**: you can reach out and measure "how far is the nearest thing in front of me". (For the robot: lidar.)

With every step you note in your head: "I moved about one meter forward and turned about 90 degrees." After a while you feel sure you're in the middle of the room. But the compass has been quietly drifting, your "abouts" have piled up, and where you actually stand is far from where you think you stand.

That is what a robot vacuum does every day. It has no eyes and no GPS (it doesn't work indoors). It only has sensors (parts that turn the outside world into numbers). Every sensor's numbers carry **noise**, meaning small random errors away from the truth. That is its lie.

This whole series (5 posts) answers one question: **how does a robot clean a floor while blindfolded and holding a drifting compass?** Three verbs: **measure, guess, move**. This post covers "measure".

## Lie #1: counting wheel turns (wheel odometry)

The cheapest "how far did I go" sensor on a robot is called **wheel odometry**.

The idea is simple: each wheel has a small sensor that counts how many times it turned. If the left wheel turns more than the right, the robot is turning; if both turn equally, it is going straight. Multiply by the wheel's circumference and you get distance and rotation.

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: It's like walking with your eyes closed and estimating distance by counting steps. When your steps are even and the floor isn't slippery, counting works well. But if your shoe has oil on it, or one leg takes a longer step, your "10 steps = 5 meters" starts lying to you.

There are two main reasons for the lie:

- **Wheel slip**: carpet, dust and spills make wheels spin in place. The wheel turned once but the robot did not move once, yet the sensor honestly recorded "one turn".
- **Imprecise dimensions**: if the two wheels differ slightly in diameter, or the distance between them (the wheelbase) is measured slightly off, both distance and angle come out biased.

The worst part: **these errors only accumulate. They never come back by themselves.** A little off each step adds up to a lot.

### The figure: orange solid line vs blue dashed line

![Wheel odometry drift sketch: the orange solid line is the true path, the blue dashed line is the robot's estimate, and the two drift apart](/images/articles/robot-vacuum-blindfold-compass/odometry-drift.svg)

- **Orange solid line**: the path the robot really traveled.
- **Blue dashed line**: the path the robot *thinks* it traveled.

The key point: **the robot can only see the blue dashed line.** The orange line is the truth, but the robot has no direct way to know it. Every decision it makes is based on that noisy estimate.

### Not made up: numbers from the simulator

The figure is a sketch, so its path is only for illustration. For real numbers I used the simulator in the open-source project [lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum) (a simulator is a virtual robot inside a computer; no real robot needed). The headline first: **the same robot, driving a 5-meter-per-leg route, ends up believing it is almost 4 meters away from where it really is.** The setup: each wheel has a ±2% scale error plus a little slip noise, and the robot drives "straight, turn right 90 degrees, straight again".

| Length of each straight leg | End-point error (estimate vs truth) |
|---|---|
| 1 meter | about 0.14 m |
| 2 meters | about 0.57 m |
| 5 meters (default) | about 3.69 m |

Notice: from 1 m to 2 m the error grows about 4 times; from 2 m to 5 m (2.5 times the distance) it grows more than 6 times. Why isn't it proportional? Once the heading is off, every later step goes in the wrong direction: 1 degree off means only about 1.7 cm sideways after 1 m, but about 1.7 m after 100 m. It keeps adding up.

If you set the wheel-diameter error to 0 and keep only slip, the end-point error for 5-meter legs drops from about 3.69 m to about 0.07 m. In other words, most of the error in this simulation comes from the two wheels not being the same size.

(I reran the same calculation with the project's code to get these numbers. You can verify them yourself by dragging the sliders in the teaching site linked at the end.)

### What goes wrong when you only trust the estimate?

Chapter 1 of the teaching site has an animation: the robot should turn at "0.3 m from the wall". But it judges "how far from the wall" using the blue dashed line. The animation deliberately exaggerates the error (the estimate runs 20% faster than reality). The robot believes it is 0.3 m from the wall, while its true position is still about 0.72 m away (roughly an arm's length; the teaching-site animation shows this number on screen).

So it makes a very serious turn in the middle of an empty room.

## Lie #2: lidar measures accurately, but "from where" is not accurate

If wheels can't be trusted, what about **lidar** (laser ranging)?

The little spinning bump on top of a robot vacuum is the lidar. Each rotation it shoots a beam in every direction and measures "how far is the nearest thing in this direction". That step really is accurate: in the simulator, a wall 3 meters away is measured with an error of only about 2.5 cm.

Here is the catch: after measuring "there is a wall 3 m ahead", **where on the map do you draw that wall?**

The answer: 3 m forward from "where the robot *thinks* it is and which way it *thinks* it faces". So **the distance measurement is accurate, but its starting point (position and heading) is an estimate.**

![Lidar is accurate but the starting pose is off, so the wall is drawn crooked: orange is the real wall, the blue dashed line is the wall the robot draws](/images/articles/robot-vacuum-blindfold-compass/lidar-tilted-wall.svg)

A worked example: if the robot thinks its heading is off by about 6 degrees, a wall 3 m away is drawn off by about 30 cm (trigonometry gives 3 m × sin 6° ≈ 0.3 m; no need to compute it yourself).

Is 6 degrees a lot? In the project's records, when the heading was estimated from the wheels alone, it could drift 6 to 10 degrees for every meter driven straight. So this is not a tiny theoretical issue. It really does draw walls crooked.

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: It's like measuring with a very accurate tape and finding "a wall 3 meters ahead", but you don't realize you've already turned 5 degrees, so you place that wall crooked in your head. The tape didn't lie. Your standing position did.

## So what's next?

Put the two lies side by side:

- Odometry knows "roughly how far I moved", but the error accumulates.
- Lidar knows "what is around me", but where it draws it depends on the position estimate.

Neither can be trusted alone. So the robot **builds a map with lidar while correcting its own position with that map**, two jobs pulling on each other. The next posts take them apart:

1. **Measure** (this post): where sensor error comes from.
2. [**Draw**: drawing walls with probabilities (occupancy grid map)](/en/articles/robot-vacuum-occupancy-grid/)
3. [**Guess**: lots of "I might be here" guesses (particle filter)](/en/articles/robot-vacuum-particle-filter/)
4. [**Move**: finding a path on a grid map (A*), then closing the whole loop (SLAM)](/en/articles/robot-vacuum-astar-slam/)
5. [**The skeleton**: hardware keeps improving, so why does this logic remain?](/en/articles/robot-vacuum-hardware-and-ai/)

The series hub is [Robotics](/en/robotics/).

## Go play with it now

No coding needed, just a browser:

- Interactive teaching site (just click the link and play in your browser; nothing to install, nothing can break): [robot-vacuum.launchdock.app/teach/](https://robot-vacuum.launchdock.app/teach/). This post matches **Chapter 1, "Sensors and lidar noise"** (the site itself is in Traditional Chinese).
- Find the "odometry drift" sandbox, set "distance of each leg" to 2 m, and check whether the end-point error is close to 0.57 m.
- Then set the wheel-diameter error limit to 0 and see how much the error drops. You'll get a feel for it: **making a robot more accurate does not mean making it perfect. It means knowing where the error comes from.**
- Want the source code? [github.com/589411/lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum) (MIT license).

Next post: how a robot turns noisy distance readings into a map you can trust.
