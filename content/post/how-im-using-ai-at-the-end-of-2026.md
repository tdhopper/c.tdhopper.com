---
title: How I'm Using AI at the End of 2026
date: 2026-12-02
description: How I'm using AI for everyday tasks, from personal agents and voice mode to coding, 3D modeling, and transcription.
categories:
  - Article
tags:
  - ai
  - developer-tools
image: /images/how-im-using-ai-at-the-end-of-2026-preview-v3.png
---

It's been a wild year in AI.

A few weeks back, my personal agent proactively notified me that I'd booked a hotel room for a family trip on the wrong night. That paid for at least a few months of ChatGPT Pro for me.

Compared to a year ago, I'm spending a lot less time having agents build things for me and am instead handing my tasks off to agents to handle for me... and they do them with ease.

It's not a coincidence that this post is [longer than last year's](https://tdhopper.com/blog/how-im-using-ai-at-the-end-of-2025/).

## Chat

[ChatGPT](https://chatgpt.com/) is my main chat tool. I had a brief foray into [Gemini](https://gemini.google.com/), but returned to ChatGPT over the summer.

Chat helps me fix things around my house, do historical research, build and maintain my home network, dig into my curiosities, find activities to do with my kids, explore new cities, get better at my hobbies, and learn music theory, among other benefits. It even helped me recall what I've used it for to construct this list.

Chat has changed a lot over the last year. Hallucinations have gone way down as reasoning models have increased. Special modes like deep research have fallen out of regular use as reasoning sessions have been able to go longer and longer. Coding agent versus chat lines have blurred as ChatGPT has gained the ability to access my Mac mini running the ChatGPT desktop app.

One thing I hate about chat (and coding agents) is picking models. The model selector in ChatGPT currently lists 8 models with esoteric names and reasoning levels I'm not sure how to select. Model routing has improved to where default mode often works well, but I'll be glad when we're done with selecting models altogether.

## MCP

While I was aware of [MCPs](https://modelcontextprotocol.io/) a year ago, I had hardly used any. Now they're essential to my workflow. In my personal life, an MCP that can read and draft email has become invaluable, especially in conjunction with my personal agent.

## Personal Agent

After a few failed attempts at getting into [Hermes Agent](https://hermes-agent.nousresearch.com/), the appeal of personal agents has finally stuck with my [ChatGPT Dot](https://chatgpt.com/features/dots/).

It provides me with a running chat session that (1) can route queries to sub-sessions (preserving context), (2) make use of its memory of me and my past chats as input data sources, and (3) act proactively.

I've been using mine to monitor my smart home sensors, manage kids' school emails, use what it knows about me to find Black Friday sales, manage my Christmas shopping, plan trips, navigate health insurance claims, and design 3D models!

I was sold within a few days of using Dot when it noticed from my email that I booked a hotel room for a family trip on the wrong date.

We've recently gotten access to Dot at work, and I'm excited to dig into the possibilities.

## Voice Mode

Voice mode for agents has been limited by using fast models to get fast responses. Earlier this year, ChatGPT added the ability to trigger a reasoning model in its voice mode, which improves its usefulness significantly for me. When I'm on road trips alone, I love a conversation with an agent to teach me about various historical topics, and reasoning mode is essential to make that worthwhile.

I've started to try the Dot phone call mode, but it isn't a regular tool for me yet.

## Computer Use

The ability of ChatGPT to control my computer still blows my mind a bit. I've recently started taking music lessons and wanted to organize sheet music in [forScore](https://forscore.co/). All I had to do was point ChatGPT to my PDFs, and it organized them in the app with metadata by controlling my Mac.

## 3D Modeling

My kids and I love 3D printing. I've made halfhearted attempts at learning to model in [Autodesk Fusion](https://www.autodesk.com/products/fusion-360/overview), but I'm still mediocre at it. Recent models (like Astra 6.1) have proven incredible at turning my feeble descriptions into usable 3D models and iterating on them based on feedback. I am really excited for future possibilities here.

## Image Generation

Image generation has gotten incredibly good. The challenge now is the creativity of the prompt, not the ability of the generation. I still use Gemini's models because I have agent skills set up for them, but ChatGPT's model is amazing as well.

## Music

I'm not a power user, but I've enjoyed playing with [Suno](https://suno.com/) this year. It's been fun to make my kids songs about things they're interested in. They've enjoyed saving them to their [Yoto player](https://us.yotoplay.com/) to listen to later on.

## Code

Over the summer, I migrated my main agent at work from [Claude Code](https://code.claude.com/docs/en/overview) to [Codex](https://openai.com/codex/), although I could happily use any of the main harnesses. I still operate primarily from the TUI at work, where I live in a terminal anyway, though in my personal life I use the ChatGPT apps (especially now that I can run Codex sessions on my Mac mini from my phone). I doubt I wrote a single line of code by hand in 2026, though I produced a whole lot of it.

I still spend a lot of time reading and reviewing code. I mostly review in [GitHub](https://github.com/), which is less than ideal, but I haven't managed to get back in the habit of opening an IDE to review. I'm less and less worried about the correctness of generated code and more worried about controlling complexity and maintaining my own mental model of the codebase. I suspect that by this time next year, I'll spend a lot less of my time reviewing.

Earlier in the year, [I shared on a podcast](https://tdhopper.com/blog/how-im-using-agents/) about my agent workflows in my personal life. One thing that I've noticed shifting since then is that I'm spending less time using agents to build tools for me and I'm just giving my disparate tasks straight to the agents. (For example, I tried building a tool to help manage the flow of emails and assignments from my school; now I can just grab it all through my Dot with browser access to the learning platform and MCP access to my email.)

## Transcription

I landed on [Spokenly](https://spokenly.app/) for speech-to-text; it's replaced [Wispr Flow](https://wisprflow.ai/) and [Whisper Memos](https://whispermemos.com/) for me. The models are so incredibly good and seem to only be limited by my poor diction and lack of ability to think verbally. However, LLMs are incredibly forgiving consumers of transcripts and almost always accurately understand intent.

I've relied heavily on [AssemblyAI](https://www.assemblyai.com/) this year to transcribe all kinds of audio I have archived, including [all the podcasts I've done](https://tdhopper.com/categories/podcast/). Having text transcripts improves my SEO and provides high-quality input to agents (e.g. helping me summarize my own thoughts on various topics). AssemblyAI's ability to do speaker diarization perfectly still blows me away.

Earlier in the year, I gave a 90-minute in-person presentation. I recorded myself on my iPhone. Before I got in my car, I had uploaded the recording to my agent to transcribe and critique it, and to generate a [podcast episode](https://github.com/spotify/save-to-spotify/blob/main/README.md) in Spotify with notes on what did and didn't go well.
