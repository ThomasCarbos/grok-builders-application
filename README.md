# My application for Grok for Builders

This repository is a short look at the system I built with Grok Bot for a real community I run every day.

## Who I am

I am Thomas Augspach, an engineering student at ITBA in Buenos Aires. I am currently on exchange at EMLyon in Lyon, France.

I run the whole digital side of CARBOS.

## What CARBOS is

[CARBOS](https://carbos.com.ar) is a community of Argentine farmers and ranchers who regenerate their land.

The community has:

- Monthly live talks
- A weekly newsletter called El Mangrullo
- A grouped soil carbon credit program registered with Verra

Our X account is [@carbosarg](https://x.com/carbosarg).

I built and I run the site, the app, and all marketing.

Traction today:

- 415 community members
- About 7,900 Instagram followers
- A virtual live event with an average of 78 attendees over 2 hours 8 minutes

## The bot team I built with Grok Bot

I built a team of Grok Bot agents, each with its own routines, to run operations and research for CARBOS.

**Operations bot.** It takes requests from a Google Drive inbox, numbers them, and logs them in a tracking sheet. It assigns each request to the right bot, checks that every bot delivered on its day, and flags failures. It also runs a daily email triage at 8:00.

**X Radar.** It runs four times a day. It finds who to reply to and follow on X, in agriculture and regeneration topics. It only suggests. It never follows or replies on its own.

**X Replies.** After each [@carbosarg](https://x.com/carbosarg) post, it watches comments for two hours and prepares a reply in chat. Nothing is sent without my explicit approval for that specific reply.

**Weekly research bots.**

- Monday: Trends and farmers' questions
- Wednesday: Competition
- Saturday: News for El Mangrullo

**Doctor bot.** It fixes and improves the other bots' instructions.

Deliveries go out as Google Docs in a shared "For Claude" folder. Claude (Anthropic), running on a Mac mini, reads those docs to write and publish content.

Human in the loop is a hard rule. No bot posts, replies, follows, or sends anything without explicit approval. Every fact needs a link, an author, and a date. If we cannot find a source, we say so.

## How the work flows

```mermaid
flowchart TD
  A[Drive inbox] --> B[Ops bot]
  B --> C[Specialized bots]
  C --> D["Docs in For Claude folder"]
  C --> E[Tracking sheet]
  D --> F[Claude]
  E --> F
  F --> G[Thomas approves]
  G --> H[Published]
```

## What I would build with Ultra

I want to scale this bot team and go deeper on research without running out of usage. With more capacity I would run tighter checks, improve the weekly briefs, and grow the system under the same approval rules.

## Links

- [carbos.com.ar](https://carbos.com.ar)
- [x.com/carbosarg](https://x.com/carbosarg)
