---
title: "What Is Herdr? A Duty Room Where Claude Code and Codex Can Call Each Other and Hand Off Work"
description: "Herdr is not another AI assistant. It's a free, open-source place for the terminal assistants you already use (like Claude Code and Codex) to live, call each other, and report back. This guide explains in plain language how they hand off work with a command called hc, and what \"handing off context\" really does and doesn't pass along."
contentType: "guide"
scene: "core"
difficulty: "intermediate"
createdAt: "2026-11-24"
verifiedAt: "2026-11-24"
archived: false
order: 5
prerequisites: ["start-ai-agent"]
estimatedMinutes: 10
tags: ["Agent", "Claude Code", "Codex", "整合", "CLI"]
stuckOptions:
  "Understanding what Herdr is": ["Is Herdr another AI?", "How does it relate to Claude Code and Codex?", "What's the difference between Herdr, herdr-core and Herdr TUI?"]
  "Handing off context": ["Do the AIs share memory automatically?", "What actually gets handed over?", "How is hc different from the herdr command?"]
  "Should I install it": ["Can I install it on an Intel Mac?", "Can I use it if I've never used a terminal?", "Herdr is free, so is the AI inside free too?", "Is the one-line install command safe?"]
  "Closing and rebooting": ["If I close the window, do the assistants stop?", "If I restart my computer, does half-finished work continue?"]
---

> **In one sentence**: Herdr isn't one more AI assistant. It's **a shared workroom for the assistants you already have** (Claude Code, Codex and the like). Each one gets a seat, signals when it's done, lights up when it needs you, and one assistant can **use a command to ask another for help and get the report back**, so you stop copying and pasting between windows.

**Keywords**: Herdr, herdr-core, hc, multi-agent collaboration, Claude Code, Codex, terminal, handing off context

---

## Are your AI assistants multiplying faster than you can keep track?

If you've tried the approach in [How Do You Ask AI to Be Your Assistant?](/articles/start-ai-agent/), you've probably noticed that one assistant doing the work and another checking it beats one assistant doing everything.

Then the juggling starts. You have three windows open: one writing, one reviewing, one running tests. You watch each of them, work out who's finished and who's waiting for your answer, and **copy** A's result and **paste** it into B.

**Herdr is built to fix exactly that.** This article doesn't walk you through installing it step by step. It first helps you understand what it is, what it isn't, and how a "handoff" actually happens. Then you can decide whether to try it.

---

## First, what Herdr is not

This is the part people get wrong most often:

- **Herdr is not an AI assistant.** It doesn't write code or think. The work is still done by the assistants you already use, such as Claude Code (from Anthropic) or Codex (from OpenAI), both coding assistants that live in the terminal.
- **Herdr doesn't give assistants a shared brain.** It doesn't pour A's whole conversation history into B. We'll look at what it does hand over below.
- **Herdr being free doesn't make the assistants inside it free.** Claude Code and Codex are still billed under their own plans. Those are two separate things.

> <img src="/images/dock_head_s.png" alt="Duck Editor" width="24" style="vertical-align: middle;"> **Duck's note**: Think of the assistants as specialists who each draw their own salary. Herdr is the **office's duty room and switchboard**: it provides seats, phones and a status board, and doesn't hire anyone. A free office doesn't mean your staff work for free, right?

---

## Three names to tell apart (so you don't install the wrong one)

Herdr's site has several similar-sounding names. Here they are separately:

| Name | Plain meaning | Command you'll see |
|------|---------------|--------------------|
| **Herdr (the app)** | The desktop app with a graphical window, plus a phone version. This article's subject | You use the app |
| **herdr-core** | The small program behind the app where the assistants actually "live." The app is its window | `hc` |
| **Herdr TUI** | What the official site calls "the original Herdr": a text-only terminal interface, a separate program | `herdr` |

The most important point: **the official FAQ says the new app and Herdr TUI each have their own server and don't share assistants.** Something started in one doesn't appear in the other (source: the FAQ at [herdr.dev](https://herdr.dev/)). So if another tutorial uses commands starting with `herdr`, it's most likely about the TUI. Don't apply it to the new app. This article covers the new app and `hc`.

---

## Two pictures of what it looks like

> A note up front: the two images below are **"example layouts"** released by the Herdr team, made for their release video. **They are not the only look, and not the default look.** Herdr's layout can be changed by simply telling your assistant what you want, so everyone's looks different.

![Herdr example layout "Board": agents shown as cards in four columns (Needs you, Working, Done, Idle), with Claude Code and Codex terminals side by side below](/images/articles/herdr/herdr-layout-board.webp)

*Figure 1: The official example layout "Board." The top half is a status board (Needs you, Working, Done, Idle); the bottom half shows two assistants' terminals. Image source: [herdr.dev](https://herdr.dev/) and [herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples), licensed under Apache 2.0, resized and converted to WebP.*

The one thing to take from this picture: **you don't have to check each window.** The board tells you who's busy, who's done, and who "needs you." You step in only when it's your turn.

![Herdr example layout "Code": an editor-style look with Claude Code and Codex terminals side by side below, each working on a different part of the same web page](/images/articles/herdr/herdr-layout-code.webp)

*Figure 2: The official example layout "Code." It looks like a code editor; below, Claude Code and Codex each work on a different part of a pricing page in the same window. This is a layout look, not a sign that Herdr includes a built-in editor. Image source: [herdr.dev](https://herdr.dev/) and [herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples), licensed under Apache 2.0, resized and converted to WebP.*

What both have in common: **assistants from different companies sit side by side in one window, each doing its own job.**

---

## The key part: how do assistants "call each other" through the CLI?

First, a quick term. The **CLI (command line)** means operating a computer by typing commands, and the **terminal** is the window where you type them. If you've never touched either, spend 10 minutes on [What Is the CLI?](/articles/cli-guide/) first. Assistants like Claude Code and Codex already live in the terminal, so they "speak commands" natively.

Herdr's approach is to give assistants a tool called **`hc`** (the command for herdr-core). When an assistant types `hc` in the terminal, it can do a few things. The official homepage example looks like this:

```bash
hc run --bg codex "review my diff. Done: hc send t1"
hc send t3 "take another look"
```

You don't need to understand every word. In plain language:

| Command | Plain meaning |
|---------|---------------|
| `hc run --bg codex "..."` | Ask Codex to start work, with the task in the quotes. `--bg` means "do it in the background," so your assistant doesn't have to stop and wait |
| `Done: hc send ...` | The last line of the task: "when you're finished, notify so-and-so with `hc send`" |
| `hc send t3 "..."` | Send a message to terminal number 3 (it types it for the other side and presses Enter) |

There's also `hc wait` (wait until the other side finishes) and `hc read` (read the other side's screen to see what it did). The fuller example on the official core page is:

```bash
hc run --bg --name review codex "review src/x.rs. Done: hc send $HC_TERMINAL_ID"
hc wait review
hc read --lines 60 review
hc send review "also check the tests"
```

Those four lines mean: ask a Codex named `review` to check a file and report back to me → I wait for it → I read what it did → I add "also check the tests."

Two IDs to recognize: `$HC_TERMINAL_ID` is "the ID of my own terminal" (so the other side knows where to send the report), and `t1`, `t3` in the homepage example are IDs of individual terminals, not fixed values. **Don't worry if the symbols look foreign. Just hold on to the four actions: call someone, wait, read the result, add a note.**

> <img src="/images/dock_head_s.png" alt="Duck Editor" width="24" style="vertical-align: middle;"> **In other words**: It's like a manager (Claude Code) telling a colleague (Codex), "Review this document and call me on the intercom when you're done." Then the manager carries on and doesn't stand there waiting. Herdr supplies the **intercom** and the **seating chart**, not the manager or the colleague.

### What does "handing off context" actually hand over?

This is the most commonly misunderstood part, so let's be precise.

**What does get handed over:**
- **The task description you write in the command**: which file to look at, what to check, who to report back to.
- **The other side's report when it's done**: the official wording is that the report "shows up in your agent's input, so you never copy anything between windows."
- **Extra instructions at any time**: `hc send` can change the task or answer a question while the other side is working.

**What doesn't:**
- The official site doesn't say it automatically pours assistant A's whole conversation history into B. How much B knows depends on what you (or the main assistant) wrote in the task, and whether B goes and reads files or the screen on its own.

So "handing off" is closer to **writing a handoff note** than **copying a brain**. The clearer the note, the better the work. It's the same lesson as in [Prompt Engineering, Context Engineering, Loop and Harness](/articles/ai-agent-jargon/): **what you feed it decides whether it gets it right.** As for who checks the results and how the work gets split up, Herdr doesn't decide that for you. That's still your job, or the job of the workflow you design; see [Anatomy of an AI Agent](/articles/ai-agent-anatomy/).

---

## If I close the window, do the assistants stop?

The official FAQ separates two cases:

| Situation | What happens |
|-----------|--------------|
| Close or update the Herdr app window | **No effect.** The assistants live in herdr-core and keep working |
| The whole computer restarts, or herdr-core stops | **The programs stop too.** The panes come back at the shell in the same folder, but **Herdr doesn't resume work that was in progress.** You have to start it again |

In short: **closing the window is fine; rebooting means starting over.** For long jobs, think before you restart your computer.

(The older Herdr TUI has its own "session restore" feature. That's a different program with different rules and doesn't apply to the new app.)

---

## Is it worth trying? Check these four things

As of 2026-11-24, here's what the official site says. **Treat the official site as the source of truth**, because tools like this change fast:

| Item | Details |
|------|---------|
| Cost | The Herdr app, herdr-core and Herdr TUI are free and open source (Apache 2.0; in plain terms, the code is public and the license is permissive, so you can use it for free). Claude Code and Codex inside it are billed separately under their own plans |
| Computer | macOS (**Apple silicon only**; no installer for Intel Macs), Linux, Windows. Phone versions for iPhone, iPad and Android. How to tell which Mac you have: Apple menu (top left) → "About This Mac"; "Chip: Apple M…" means Apple silicon, "Processor: Intel" means Intel |
| Account | The official site says no Herdr account is needed, and your terminal contents don't pass through their servers |
| Prerequisite | You already have at least one terminal assistant (like the one in [How to Install Claude Code](/articles/install-claude-code/)) |

**Good fit**: you already use Claude Code or Codex, you're starting to want them to split up work, and you're not afraid to open a terminal.
**No rush**: you're still chatting in the web version of ChatGPT and haven't touched a terminal. Get comfortable with [How Do You Ask AI to Be Your Assistant?](/articles/start-ai-agent/) first, then come back. If this article didn't quite click, that's fine too: Herdr is meant for people who already use terminal assistants, so you can skip it for now.

If you want the big picture of "several AIs dividing up work" beyond Herdr, read [Multi-Agent Collaboration and Swarm Intelligence](/articles/multi-agent-swarm/). This article covers one specific tool.

---

## 🚨 Common worries

### 🚨 Is the `curl ... | sh` line on the site safe?

The site's install method is copying one line into the terminal. That line means "download the official installer script and have your computer run it right away." It's common among developer tools, but it means **you're trusting that web address**. So:

- **Copy it only from the official site [herdr.dev](https://herdr.dev/)**, never from a version someone pasted on a forum or social media.
- On an Apple-silicon Mac, the official site also offers a `.dmg` file: **download it and drag it into Applications**, no command needed.
- I read the script and saw no step asking for administrator rights (`sudo`); files go into your own user folder. But I can only confirm the script matches the official documentation. **I can't guarantee it's perfectly safe.** If you're not comfortable, don't install it. Looking at the pictures and docs is fine too.

### 🚨 It says Intel Macs aren't supported

That's not your mistake. Officially only Apple-silicon builds are provided. Intel Macs have to compile it themselves, which I don't recommend for beginners.

### 🚨 The commands I found online don't match this article

Check whether they start with `hc` or `herdr`. Commands starting with `herdr` are most likely for the older Herdr TUI. This article is about `hc`. They aren't interchangeable.

---

## One thing you can do tomorrow

Don't try to build a whole multi-assistant pipeline at once. Keep it small:

1. **Open [herdr.dev](https://herdr.dev/) and read the "Your agents run agents" section on the homepage** (5 minutes, nothing to install).
2. On a sticky note, write one sentence in your own words: **"If I had two assistants, I'd ask A to do ___ and B to check ___."** That's your first "handoff note."
3. If you already have Claude Code or Codex, an Apple-silicon Mac, and you're not afraid of terminals, consider installing from the official download page with the `.dmg`. Once Herdr is open, use the `+` in the tab bar to start **one** assistant (Claude Code or Codex) and just say hello; don't ask it for anything big. Add the second one once you're comfortable.

> <img src="/images/dock_head_s.png" alt="Duck Editor" width="24" style="vertical-align: middle;"> **Duck's note**: The biggest trap of multi-assistant work isn't a weak tool. It's not having worked out who does what and how it gets handed over. You can install the tool later; you can write that note today.

---

## Sources and versions (as of 2026-11-24)

- Official site: [herdr.dev](https://herdr.dev/), the [herdr-core page](https://herdr.dev/core/), the [download page](https://herdr.dev/download/)
- Source code and license (Apache 2.0): the [herdrdev organization](https://github.com/herdrdev)
- Image source: [herdrdev/herdr-layout-examples](https://github.com/herdrdev/herdr-layout-examples)
- Version tags: herdr-core v0.1.22, Herdr app v0.1.17, Herdr TUI v0.9.5. For versions, platforms and cost, check the official site.
