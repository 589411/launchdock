---
title: "Hand the Work to AI, Keep Your Time for the People Who Matter: The Theme Song of Ting Ge Xue AI"
description: "Inbox never empty, dinner with the kids pushed back again? This theme song of the Ting Ge Xue AI music series walks through four small steps: have AI turn your key points into a letter, connect it to read mail and only write drafts, then add a daily schedule. Includes the MV, the podcast, and a clear reminder to check your company's security policy before connecting a work mailbox."
contentType: "guide"
scene: "blog"
difficulty: "beginner"
createdAt: "2026-11-30"
verifiedAt: "2026-11-30"
archived: false
order: 11
prerequisites: ["start-ai-agent"]
estimatedMinutes: 8
tags: ["Agent", "Prompt", "整合", "設定"]
stuckOptions:
  "AI writes the letter": ["Can it write a letter from just three key points?", "What if it sounds too stiff or too long?", "My email has client data. Can I paste it into AI?"]
  "Connector": ["What is a connector, and how is it different from pasting the email in?", "Will it send emails on its own once connected?", "How do I make sure it only writes drafts?"]
  "Work mailbox": ["Can I connect my work mailbox?", "I don't know whether my company has a rule. Who do I ask?", "Is it okay to try with a personal mailbox first?"]
  "Schedule": ["Does a schedule mean it replies for me every day?", "Do I need a paid plan for scheduling?", "Does my computer have to stay on?"]
  "Which email matters": ["Can AI really tell which email is urgent?", "What if it misses an important one?"]
---

> **In one line:** A full inbox doesn't mean you aren't working hard enough. Start with one small step: ask AI to turn your three key points into a letter. Later, add "read my mail, write drafts only, have them ready every morning." **The person who presses Send is always you.**

First thing in the morning you open your inbox. One email after another. You answer clients, then suppliers, and when you look up it is dark outside. You have promised your kid dinner, and once again you said, "next time."

That is how the song 〈把時間留給最重要的人〉 ("Leave Your Time for the Ones Who Matter Most") opens. It is the theme song of the music series 聽歌學AI (Ting Ge Xue AI, "Learn AI by Listening to Songs"), and the first line of the chorus is: **學會將工作交給 AI，把時間留給最重要的人** — learn to hand your work to AI, and leave your time for the people who matter most.

The song runs about three and a half minutes (per the podcast description) and walks you through four small steps. The song and podcast are in Mandarin; this page is the written guide.

## Listen first

Watch it here, or [open it on YouTube](https://youtu.be/jfRwm_J3dGg).

<div class="video-wrapper">
  <iframe
    src="https://www.youtube-nocookie.com/embed/jfRwm_J3dGg?rel=0"
    title="聽歌學AI 主打歌｜把時間留給最重要的人：學會將工作交給 AI"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    loading="lazy"
    referrerpolicy="strict-origin-when-cross-origin"></iframe>
</div>

Prefer audio only:

- Podcast: [Ting Ge Xue AI, episode 9](https://podcast.launchdock.app/episodes/tinggexueai-09/) (in Mandarin)
- Show page: [Ting Ge Xue AI](https://podcast.launchdock.app/shows/ting-ge-xue-ai/) (from the 跟著Joseph學AI channel, produced by LaunchDock)
- Spotify: coming soon
- YouTube: you can also search for "聽歌學AI"

## The four small steps in the song

| Step | What the lyrics say | In plain words |
|------|--------------------|----------------|
| 1. AI writes the letter | You give three key points, AI writes the letter | You say the point, it writes the letter; ask for changes if you don't like it |
| 2. Add a connector (a channel that lets AI read your mailbox) | One by one, drafts written, waiting for you, not a single one sent | It can read your mail, and replies are saved only as drafts |
| 3. Add a schedule | Every morning at 7:30, reply drafts lined up for you | It prepares them at a fixed time |
| 4. Time for people | Walk with Mom, hear the kids talk about school | The time you save goes to the people who matter |

One line in the song is the key: don't hand over everything at once, start with one small step and connect things slowly. Below, we take the steps in that order.

## 1. AI writes the letter: you give the points, it writes

Step one needs no setup. Open the AI chat you already use and give it your points:

```text
Please write a reply to a client.
Points:
1. Thank them for their inquiry.
2. The quote will be sent by tomorrow afternoon.
3. If they need it faster, ask them to reply directly to me.
Tone: polite, but not too stiff.
```

While practicing, don't paste in client personal data or confidential content; use a simplified version you rewrote yourself.

Then the song's two lines apply:

- Too stiff? Ask it to be friendlier.
- Too long? Ask it to shorten.

Think of it as asking a new assistant for a first draft that you then edit. A **prompt (the instruction you give AI)** is like an order slip: the clearer you write it, the closer the result. To build that habit, see [How to Ask AI to Be Your Assistant](/en/articles/start-ai-agent/).

> <img src="/images/dock_head_s.png" alt="Duck editor" width="24" style="vertical-align: middle;"> **Duck's note**: The song says "it won't mind that you're wordy." That's true: you can ask it to rewrite ten times and it won't roll its eyes. But whether the letter is right, and whether to send it, is still up to you.

## 2. Add a connector: read mail, write drafts, send nothing first

Once letters go smoothly, you'll notice you still paste emails in one by one. That's when you can let AI read your inbox directly.

A **connector** is the channel through which you authorize AI to read a service, such as your mailbox. Think of it as a **visitor badge that opens only a few doors** for an intern: they can enter the rooms you named, and all the other doors stay closed. The common standard behind it is called MCP, which is basically the USB port of the AI world (feel free to skip this; nothing below depends on it). For details, see [MCP Protocol: The USB Port for AI](/en/articles/mcp-protocol/).

A **draft** is simply a letter that is written but not yet sent. You open it when you want to look, and it goes out only when you press Send.

The song goes on to sing (translated here, the original is in Mandarin):

> Then connect it with a connector
> And it can read your mail
> Which one is urgent, which can wait
> One by one, drafts are written
> Left waiting for you, not one sent first

The nuance matters: **the song teaches the safe setup of "drafts only." It does not claim a connector can never send email.** Some tools can send mail directly once authorized, so:

1. When authorizing, read the permissions and **grant only what's needed**.
2. Say it plainly in your instruction: "Only create reply drafts. Do not send any email."
3. For the first few days, **read every draft yourself and press Send yourself**.

As for "which one is urgent, which can wait": AI can help sort and prioritize, but **it is not guaranteed to get it right every time**. You review the drafts, and you spot-check the sorting, especially for clients, finance, and legal emails.

### ⚠️ Before you connect a work mailbox, check your company's security policy

Please don't skip this section.

A work mailbox often holds client data, quotes, and contracts. **Before connecting anything, find out what your company's security policy says:**

- Does the company specify which AI tools are allowed and which aren't?
- May the mailbox be authorized to an outside AI service?
- Can client personal data or contract content be handled by AI?

We are not saying "a work mailbox must never be connected," and we are not saying "once connected, it's all fine." **Check the policy first, then decide.** If you're unsure, ask the person responsible for IT or security. If you can't find a policy and nobody can answer, practice with emails that contain nothing confidential, such as your own personal mailbox.

## 3. Add a schedule: drafts ready every morning

The third step is the most vivid part of the song:

> Then add a schedule
> Every morning at 7:30
> Yesterday's mail, sorted
> Reply drafts, lined up for you
> You make a coffee, read slowly
> Send what should go, fix what should change

A **schedule** simply means you set a fixed time, and AI does the job on its own at that time. Common AI assistants tend to offer this kind of feature: ChatGPT has "scheduled tasks" and Gemini has "scheduled actions." You can tell it in plain language, for example "every weekday at 9 AM."

**Keep these in mind (as of 2026-11-30):**

- Names, plans, and limits change often; follow each vendor's official help pages. For example, Google's Gemini help page says: at most 10 active schedules at once, responses are prepared in advance, and any other app must be connected first.
- "7:30" is only an example from the song, not any tool's default.
- A schedule is **not** the same as auto-replying. What it prepares are drafts; whether to send and what to send is still your call.
- The schedule only gets things ready. It's done after you read and edit.
- Whether your computer has to stay on depends on whether the tool runs the schedule in the cloud or on your own machine. It differs by vendor, so check the official help first.

A good order: run it manually for a few days first, confirm the draft quality and confirm that it only writes drafts, then turn on the schedule.

## 4. The saved time goes to the people who matter

The bridge of the song says:

> It can write a hundred letters for you
> It never tires, never minds that you're wordy
> But walking with Mom
> Hearing the kids talk about school
> This time, only you can give
> You used to say: when I'm done with work
> Now you can say: I'm home

That's what the whole song is about: **handing work to AI isn't about doing more; it's about getting some of your time back.** Nobody says the time you save has to go to more work.

## 🚨 Common stumbling points

### 🚨 The letter looks right, but some details are made up

AI fills in details you didn't give, like amounts and dates, and it sounds convincing. State your points clearly and add one line: "Don't fill in anything I didn't mention. Flag what's missing and ask me."

### 🚨 A long list of permissions pops up during authorization

Stop and read it. "Read mail and create drafts" is enough; don't grant the rest yet. If it's a work mailbox, go back to the previous section and check your company policy first.

### 🚨 You can't find a scheduling feature

Scheduling often depends on the plan and account type, and differs across vendors. Check the official help page for your account. If you don't have it, that's fine; steps 1 and 2 already save a lot of time.

## One thing you can do tomorrow

1. **Do only step one**: pick an email you were going to write tomorrow anyway, give three key points, and ask AI to write it.
2. If it's too stiff, ask for friendlier; too long, ask for shorter; keep going until it sounds like you.
3. **Don't** connect your work mailbox tomorrow, and don't turn on any automation.
4. If you later want a connector, check your company's security policy first, then try "drafts only" on a personal mailbox.
5. Give the ten minutes you saved to someone you want to spend time with.

## More to watch and listen

- MV: [YouTube](https://youtu.be/jfRwm_J3dGg)
- Podcast: [Ting Ge Xue AI, episode 9](https://podcast.launchdock.app/episodes/tinggexueai-09/), [show page](https://podcast.launchdock.app/shows/ting-ge-xue-ai/)
- To see how connectors work in practice: [Connect ChatGPT to GitHub](/en/articles/chatgpt-connect-github/) (it connects GitHub, but the thinking about authorization and permissions is the same)
