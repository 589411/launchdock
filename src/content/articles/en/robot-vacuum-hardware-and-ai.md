---
title: "Hardware keeps getting more accurate and AI keeps getting stronger. Why does a robot vacuum still 'measure first, then estimate'?"
description: "Sensors and IMUs keep getting smaller and more accurate, and AI helps robots recognize and decide better, but the problem of wheels touching the floor can't be eliminated. This post explains why the 'measure first, then estimate' skeleton still looks to be here, with AI making it stronger rather than replacing it. A viewpoint as of 2026-12-03. Part 5 of the robotics series."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-12-03"
verifiedAt: "2026-12-03"
archived: false
order: 5
series:
  name: "How a robot vacuum measures, guesses and moves"
  part: 5
prerequisites: ["robot-vacuum-astar-slam"]
estimatedMinutes: 7
tags: ["機器人", "掃地機器人", "AI", "SLAM"]
stuckOptions:
  "Will hardware get better": ["What is an IMU? What does drift mean?", "If parts get more accurate, will the robot stop getting lost?", "Why can't better parts solve the wheel problem?"]
  "Will AI replace it": ["Will AI make maps and localization unnecessary?", "Can deep learning just guess the position directly?", "Is this post's conclusion absolute?"]
  "Judging for yourself": ["When I see robot news, how do I tell whether the skeleton changed?", "Do the AI tools I use have similar problems?"]
---

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> Robot vacuum parts keep getting smaller and cheaper, and AI keeps getting stronger. So will the "measure first, then estimate" approach from the first four posts soon be obsolete? This is the last post of the robotics series, and in 7 minutes we'll cover two things: why better hardware is not enough, and whether AI is more like strengthening this skeleton or replacing it. A heads-up: the second half is an evidence-based viewpoint, not a verdict. The date is 2026-12-03, and I'll mark which parts have weaker evidence.

Two terms first: **"measure first, then estimate"** = first measure with sensors, then work out roughly where you are and what the world looks like; **"the skeleton"** = the whole process of the first four posts: measure, draw, guess, move.

## Back to the metaphor

Remember Part 1's metaphor? Walking blindfolded with a compass that slowly drifts.

Hardware progress means: **the compass drifts more and more slowly** (here the compass corresponds to the part that measures turning, the IMU). That's real and important. But ask: will it **stop drifting**? And "wheels on the floor" is a separate matter, coming up.

## What keeps getting better: sensing and computing

One class of core parts really has been improving:

- **IMU (inertial measurement unit)**: think of it as the robot's "inner ear", sensing how fast it turns; add it up and you know how far it turned. The catch is that it has a tiny bias of its own, which turns into heading error when summed. The good news: as parts improve, that bias builds up more slowly than before. If you want numbers, here is **a commonly cited industry figure**: for this kind of tiny gyroscope, drift of around 10 degrees per hour was the standard for many years, and 1 to 5 degrees per hour is now feasible. (I have only seen it relayed in trade press and could not open the full article to check the wording, so I am not presenting it as a verified fact. It describes the industry as a whole, not the spec of any robot vacuum model; treat it as a trend only.)
- **Motors, lidar, computing chips**: generally smaller, cheaper and faster. I found no numbers I could cite for this part, so I'm not writing any.

With a more accurate heading, the "crooked wall" problems of Part 1 shrink. That is the real value of hardware progress.

## What doesn't go away: wheels touching the floor

But one thing better parts can't fix: **what happens between the wheel and the floor.**

Remember Part 1? Odometry's principle is "count how many times the wheel turned". When a wheel slips on carpet, it turned once while the robot did not move forward once, and the sensor still records "one turn". Patent documents about robot vacuums describe the problem the same way: this error accumulates with movement, so systems relying on this method alone become unreliable over long runs.

![Left: parts that keep getting better (motors, IMU, lidar and chips). Right: a problem that does not go away, wheels slipping on carpet, spills and dust, where a turning wheel does not mean the robot really moved](/images/articles/robot-vacuum-hardware-and-ai/hardware-vs-contact.svg)

Notice where this problem lives: **not inside the parts, but at the contact surface between the parts and the world.** A motor can make a wheel turn very precisely, but it can't guarantee "precise wheel turns mean precise robot movement", because the floor belongs to someone else: carpet, spills, dust, door thresholds, none under your control.

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's Note**: Even the fanciest running shoes still slide on an icy road. A better shoe can't change the friction between the shoe and the ice.

So better parts alone are not enough; the robot still needs an external measurement that **doesn't depend on wheels** (such as lidar) to tell it "you didn't actually go that far". That's the first reason "measure first, then estimate" will stay.

## And AI?

AI does help robots in many ways. For example:

- **Recognizing things**: high-end robot vacuums use cameras plus AI image recognition to identify cables, slippers and pet waste, and even see low obstacles that lidar misses (from the project's research notes).
- **Smarter decisions**: where to clean first, how to go around.
- **Combining several sensors** (the technical term is sensor fusion): letting the system learn "can this sensor be trusted right now".

(The AI here means image recognition and learning-based algorithms, not a chatbot like ChatGPT.) These all make "measure", "guess" and "move" better. The question is: **can AI simply replace this whole skeleton?**

### My view (as of 2026-12-03)

My view: **at the moment, it doesn't look like it.** But I want to be clear about how strong the reasons and evidence are.

**Reason 1: AI also needs "measurements" as input.** Even the strongest model has nothing to look at if no sensor gives it data. And wherever there are sensors, there's noise and bias. So AI did not make "data is noisy" go away.

**Reason 2: "how sure am I" needs to be taken seriously.** Part 3's particle filter doesn't give just one answer; it gives a spread of guesses. The robot needs to know "I'm around here, with this much uncertainty" to decide whether to trust the current lidar data. This way of thinking, "estimate plus uncertainty", is the core of this skeleton.

**Evidence (of limited strength)**: (This part is more advanced; feel free to skip to "If you take away just one thing".) I looked at recent research directions and found that many newer approaches **attach a learned model to the existing estimation method (the filter)** rather than throw it away. For example:

- TLIO from 2020 ([arXiv:2007.01867](https://arxiv.org/abs/2007.01867)) improves inertial odometry with learning, but still inside a Kalman filter framework.
- A June 2026 preprint, "Uncertainty-Aware Adaptive Sensor Fusion for Autonomous Navigation" ([arXiv:2606.05437](https://arxiv.org/abs/2606.05437)), combines deep learning with a kind of Kalman filter (UKF).

I read only titles and abstracts. These are academic papers and **don't mean products widely do this**; I also couldn't find industry adoption rates.

### In fairness: the other road exists

Some research also argues for deep learning models that go "in one step" from sensor data straight to position (the technical term is end to end), for example [arXiv:2503.05088](https://arxiv.org/abs/2503.05088) from 2025 (about autonomous-vehicle localization). Proponents of this route argue that traditional methods often need hand-tuned parameters and assume noise is very regular, which can't describe very complex real situations.

So the honest statement is: **at the moment, the mainstream looks like "AI strengthens the skeleton", not "AI replaces the skeleton"; but this could change and I can't promise otherwise.** If you later see a convincing end-to-end system that has been tested for a long time in real environments, please revise this view.

## If you take away just one thing

The whole series condenses to this:

1. A robot **can't see the truth**. It can only **estimate** where it is and what the world looks like from noisy measurements.
2. Error **accumulates**, so external measurements must keep pulling it back.
3. The point is not to eliminate error (impossible) but to **know how big it is and control it**.
4. Hardware will get better and AI will get stronger, which makes error smaller and decisions smarter; but the logic of "measure → estimate → correct" still looks to be the skeleton underneath.

Next time you see news like "some robot uses the latest AI", ask a simple question: **where does its input data come from? How trustworthy is it? How does it know when it's wrong?** These three questions are just as useful for the AI tools you use every day. For example, when you look something up with ChatGPT you can ask too: where is the source it mentions? Can I check it myself?

## Go play with it now

- Interactive teaching site: [robot-vacuum.launchdock.app/teach/](https://robot-vacuum.launchdock.app/teach/) (in Traditional Chinese). Play from Chapter 1 to Chapter 6; every chapter has a "failure case" where you can see how the problem happens and how the fix takes effect.
- Tweak parameters yourself: increase odometry error, increase lidar noise, and watch how the whole system collapses and gets pulled back.
- Open-source project: [github.com/589411/lab-robot-vacuum](https://github.com/589411/lab-robot-vacuum) (MIT license). Feel free to modify it.

Start over from [Robotics](/en/robotics/).
