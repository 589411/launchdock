---
title: "Same Model, Same Job, 3x the Cost Depending on the Tool: Where Do Your Tokens Go?"
description: "We ran the same model on the same small tasks through three different AI tools. Hermes was the most expensive: 3.4x the lean loop. The difference wasn't the model, it was what the tool quietly resends on every request. This guide breaks down where tokens go, how one day burned $32, and what you can check tomorrow."
contentType: "guide"
scene: "blog"
difficulty: "intermediate"
createdAt: "2026-12-05"
verifiedAt: "2026-12-05"
archived: false
order: 2
prerequisites: ["token-economics"]
estimatedMinutes: 12
tags: ["Token", "Agent", "API", "LLM", "成本控制"]
stuckOptions:
  "What eats tokens": ["I only asked one sentence. Why is the input tens of thousands of tokens?", "What does \"fixed baggage\" mean?", "Do cache reads cost money too?"]
  "Reading the experiment": ["Did all three tools do the same job?", "Why not compare which answer is better?", "Does this experiment represent my situation?"]
  "What happened on Dec 3": ["Why is output only 0.7% while input is the expensive part?", "What does \"uncompressed\" mean?", "Why does sending requests too fast cost more?"]
  "Checking your own usage": ["Can I check if I don't write code?", "How do I calculate the output share?", "What is the logging proxy?"]
---

> **In one sentence**: We gave the same model the same small tasks and only swapped the **tool**. Hermes was the most expensive: **3.4x** the lean loop. The extra money didn't buy a smarter model, it paid for the tool **resending a big pile of unused stuff on every single request**.

**Keywords**: Token, system prompt, cache read, conversation compaction, agent tools, usage check

---

## What we saw on the bill

On December 3, we were building a "robot vacuum simulator" using an API we pay for ourselves. That day's record:

- 1,232 requests (1,183 succeeded, 49 failed)
- about 95.2 million tokens
- **$32.17** spent

The strangest part: **output was only 0.7%.** Two quick definitions: "input" is what you (or the tool) send for the AI to read, "output" is what the AI sends back, and both are billed in tokens. One "request" is one time the tool asks the AI something. Output at 0.7% means the AI wrote almost nothing, and nearly all the money went to "reading".

Our question was simple: is the tool bad, or the model? So we ran a controlled comparison.

> <img src="/images/dock_head_s.png" alt="Duck note" width="24" style="vertical-align: middle;"> **Duck's note**: If you haven't read [Token Economics](/en/articles/token-economics/), one line is enough: a token is like the billing unit on a phone bill, the more you talk, the more you pay. This article adds: **you pay not only for what you say, but also for the operator reading the entire call history back to you at the start of every call.**

---

## What eats tokens? Four common sources

An AI model has no memory. On every request, the tool must resend "everything about this job so far". So cost mostly depends on these four things:

1. **Fixed baggage**: the **system prompt** (the AI's working rules) and the **tool descriptions** (what features the AI may use) that ride along at the start of every request. More tools and longer descriptions mean heavier baggage, and it is sent **every time**.
2. **Uncompressed conversation**: files the AI has read and test logs it has seen snowball round after round if nothing summarizes them, and the whole pile is resent each round.
3. **Polling to "take a look"**: while tests run in the background, the AI asks "done yet?" every few seconds. Each ask is a full resend.
4. **Too many in parallel**: several sessions at once (one session = one independent conversation), each resending its own full history.

One easily missed detail: **cache read** (prompt caching). If what the tool resends is identical to last time, the provider charges a lower rate. It's cheap, not free, and at large volume it can still become the biggest line item (see the Dec 3 breakdown below).

> <img src="/images/dock_head_s.png" alt="Duck note" width="24" style="vertical-align: middle;"> **In other words**: It's like calling support and the agent first reads every previous call record from the top before answering, and you pay for that time. "Caching" is the agent saying "we just read this part, big discount", but with a long enough record, even the discounted amount adds up.

---

## The experiment: same model, same job

### How we did it

- **Fixed model**: all three used the same model (glm-5.3). It is just the model used in this experiment, **not a recommendation**.
- **Fixed tasks**: in the robot vacuum codebase, add a statistics method with tests, then write a comparison script. Three rounds (task 1 twice, task 2 once).
- **Three tools**:
  1. **Hermes** (Nous Research's Hermes Agent v0.20.5): full-featured, 21 tools, with memory, skills, and the ability to hand work to helpers.
  2. **pi** (the open-source pi coding agent): by default only 4 tools (read, write, edit files, run commands), with built-in automatic conversation compaction.
  3. **Lean loop**: a ~80-line loop we wrote ourselves: 4 tools, a very short system prompt, and long command output gets trimmed before sending.
- **How we measured**: in front of all three tools we put the same small logging proxy (think of it as a mail relay: the letter goes out unchanged, and we only note its weight), recording just how many tokens each request used, without modifying the request.
- **Result**: all three **did the job correctly** and passed their tests. So the comparison isn't "who is right" but "who spent less".

### Results

![Same job, three tools: Hermes was the most expensive at 3.4x the lean loop](/images/articles/token-usage-harness/cost-per-tool-en.svg)

| Tool | Requests | First-request input | Avg input per request | Output total | Cost over 3 rounds (estimated) | vs lean loop |
|---|---|---|---|---|---|---|
| Hermes | 20 | 18,410 tokens | 18,419 | 4,736 | $0.2036 | 3.35x |
| pi | 23 | 1,688 tokens | 4,080 | 4,054 | $0.0789 | 1.30x |
| Lean loop | 19 | 765 tokens | 3,848 | 3,340 | $0.0607 | baseline |

Hermes was the most expensive: about 2.6x pi and 3.4x the lean loop. Look at "Output total": all three are between 3,300 and 4,700 tokens, **roughly the same**. The gap is almost entirely input.

![Side-by-side summary](/images/articles/token-usage-harness/summary-table-en.svg)

### Why the gap is so large

**First, fixed baggage.** Before any work starts, Hermes sends a system prompt (~25 KB) plus 21 tool descriptions (~52 KB), about 18,400 tokens in the first request, including browser, voice, and scheduling tools that coding never needs. pi is about 1,700 tokens, the lean loop about 770.

![First-request baggage differs by 10x or more](/images/articles/token-usage-harness/fixed-overhead-en.svg)

![Average input per request](/images/articles/token-usage-harness/avg-input-per-request-en.svg)

**Second, the conversation grows.** Within one task, input gets bigger with every round:

![Input grows with every round](/images/articles/token-usage-harness/input-growth-en.svg)

There's an interesting detail: the lean loop starts lightest, but it **never compresses**, so it keeps growing, reaching 7,753 tokens by request 9, heavier than pi. pi compacts, so it grows much more slowly. Two takeaways:

- Fixed baggage matters more than conversation growth (Hermes stays on the top line the whole time).
- But a tool without compaction will still bloat during a long development session. So if we want our lean loop for long sessions, we have to add compaction.

> <img src="/images/dock_head_s.png" alt="Duck note" width="24" style="vertical-align: middle;"> **Duck's note**: Conversation compaction is like asking someone mid-meeting to summarize: "the key points so far are these three", and then putting away the thick verbatim transcript. A meeting with no summarizer, three hours in, makes everyone flip through the whole transcript from the start.

---

## Dec 3: how $32 burned

The experiment used small tasks. The real development that day was much bigger, so we broke down that day's usage:

![Where the money went on Dec 3](/images/articles/token-usage-harness/cost-breakdown-1203-en.svg)

| Item | Tokens | Share of all tokens | Estimated cost | Share of cost |
|---|---|---|---|---|
| Cache read | 90.65M | 95.2% | ~$23.57 | 73.6% |
| New input | 3.85M | 4.0% | ~$5.39 | 16.8% |
| Output | 0.70M | 0.7% | ~$3.08 | 9.6% |
| Total | | | ~$32.04 | |

Cost is estimated using this experiment's unit prices ($1.4 per million new-input tokens, $0.26 per million cache-read tokens, $4.4 per million output tokens). The estimated total of ~$32.04 is within 1% of the $32.17 bill.

**The point: cache is cheap, but the volume is so large it is still over 70% of cost.** Sending less beats relying on the cache discount.

As for why the volume was so large, based on our records and settings at the time, it currently looks like four causes:

1. **The conversation was never compressed (the biggest cause).** The tool we used that day couldn't detect this model's context window (how much it can read at once) and applied a very large default (about 1 million tokens). It only compresses at roughly half of that (about 520,000), while the average request was only about 80,000, so compaction **never triggered all day**. Whole files and full test logs were resent in full every round.
2. **Cache reads cost money too**, 73.6% of the bill.
3. **About 18,700 tokens of fixed baggage** on every request (system prompt plus 21 tool descriptions).
4. **Too dense.** According to our records, 398 calls were just "waiting for background tests to finish", and each still resent the full conversation. The dispatch script ran up to 3 sessions at once, sending too many requests in a short time, so the service sometimes temporarily blocked us, and each retry cost again.

One side note: that tool's default model was actually a much cheaper "flash" variant; our dispatch script forced the pricier one. **Tool settings can cost more than the model you pick.**

---

## How to check your own usage: six things you can do tomorrow

Whatever tool you use, these work. Start with the first two, which only require looking at numbers.

1. **Look at three numbers**: average input tokens per request, the output share, and requests per minute. **If output is under 1%, you are almost certainly resending old material.**
2. **Look at how big the first request is.** That is your fixed baggage. Turn off tools you don't use (browser, voice, scheduling).
3. **Set a compaction threshold.** Summarize when the conversation reaches half of the model's context window (how much it can read at once), not when it's nearly full.
4. **While waiting on background work, don't poll the model to "take a look".** Let the command finish, then come back.
5. **Limit concurrent sessions** (2 at most is a good start) and set a maximum number of rounds.
6. **Put a small logging proxy in front of your tool**, recording only tokens per request (not content). Only accumulated usage reveals trends. That is what we're doing next.

> <img src="/images/dock_head_s.png" alt="Duck note" width="24" style="vertical-align: middle;"> **Duck's note**: If you use a hosted service and can't add a proxy, that's fine. Most services have a usage page showing input and output tokens. Just calculating the output share already tells you more than most people know about where the money goes.

---

## What we decided afterwards

This project is experimental and occasional spikes are fine, so we're not squeezing costs to the limit. We only need someone to keep watching the numbers:

- Robot vacuum development moves to pi, with the compaction threshold at about 48,000 tokens.
- No extra strict rate limits or spending limits, and we won't spend many tokens on this.
- We'll stop keeping Hermes: first save the tasks and pitfalls from using it, then remove it.
- The logging proxy stays, recording only tokens, so usage analysis keeps accumulating.

Our rough estimate is that the same day's development would drop from about $32 to $10 to $12. **That is an estimate, not a measurement.**

---

## Limits of this experiment (read before drawing conclusions)

- **Only 3 rounds, small tasks.** A tiny sample that doesn't represent every situation.
- **Costs are estimated from unit prices**, not itemized from the bill. The experiment actually cost about $0.29 (including a few probe calls).
- **The long-session gap** comes from the Dec 3 records, **not from the same experiment**. The two can't be multiplied or divided together directly.
- **$32 down to $10 to $12 is an estimate**; we haven't measured it.
- Tool versions change fast (Hermes Agent v0.20.5, pi 0.73.1, as of 2026-12-05). Defaults you see today may differ.
- This article **doesn't recommend any tool, nor the model used in the experiment**. The point is the method: knowing where tokens go and how to check your own tools.

---

## Do just this one thing today

Open the usage page of the AI tool or service you use, find **yesterday's input and output tokens**, and work out what percent is output. If it's under 1%, next look at how big the first request is and whether the conversation is compacted. To build the basics first, read [Token Economics](/en/articles/token-economics/); to learn what the layer wrapped around the model actually does, read [Anatomy of an AI Agent](/en/articles/ai-agent-anatomy/).
