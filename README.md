# Grok for Builders: my application

**I run a real community of Argentine farmers with a team of Grok Bot agents and a Claude-built platform. I want to take the Grok side much further, and tell the Grok team exactly where it works and where it breaks.**

- Category: **Builder or Creator**
- Community: [carbos.com.ar](https://carbos.com.ar)
- X: [@carbosarg](https://x.com/carbosarg)
- GitHub: [ThomasCarbos](https://github.com/ThomasCarbos)

## The short version

- I am Thomas Augspach, an engineering student at ITBA in Buenos Aires, currently on exchange at EMLyon in Lyon, France.
- I run the whole digital side of CARBOS, a community of Argentine farmers and ranchers who regenerate their land.
- I built the site, the community platform, the mobile app, and the marketing machine around it.
- Since late November 2026, a team of Grok Bot agents does the daily operations and X research for it.
- This is not a demo. It runs every day, for real people, in Spanish, in agriculture.

## Real traction

| What | Number |
|---|---|
| Community members | 415 |
| Instagram followers | About 7,900 |
| Virtual live event | 78 attendees on average, over 2 hours 8 minutes |

What the community offers:

- Monthly live talks
- A weekly newsletter called El Mangrullo
- A grouped soil carbon credit program registered with Verra

Farmers are not early adopters of AI tools. Keeping 78 of them on a live call for more than two hours is the audience I build for.

## What I built

### 1. The Grok Bot team (the part I want to grow)

Each bot has its own routine and its own job. They hand work to each other through files and a tracking sheet, so every step can be checked.

| Bot | What it does | When |
|---|---|---|
| **Operations bot** | Takes requests from a shared inbox, numbers them, logs them in a tracking sheet, assigns each one to the right bot, checks that every bot delivered, and flags failures. | Several times a day |
| **X Radar** | Looks on X for farmers, researchers, and organizations in agriculture and regeneration worth replying to or following. It only suggests. | 4 times a day |
| **X Replies** | After each post on [@carbosarg](https://x.com/carbosarg), it watches the comments for two hours and drafts replies in chat. | Around each post |
| **Trends and questions** | Weekly research on what the community and the sector are talking about, and what farmers ask. | Monday |
| **Competition** | Weekly look at what similar projects in the sector are doing. | Wednesday |
| **El Mangrullo research** | Collects the week's agriculture and regeneration news for the newsletter. | Saturday |
| **Doctor bot** | Reads how the other bots behave and fixes their instructions when something fails. | When needed |

Rules that every bot follows:

- **Human in the loop.** No bot posts, replies, follows, or sends anything for CARBOS without my explicit approval for that specific item. A tap or a generic "send" is not enough.
- **Sourced facts only.** Every fact comes with a link, an author, and a date. If a bot cannot find a source, it says so.
- **Clear lanes.** The Grok bots search X and watch comments. They do not write or publish the content. That is the job of the other half of the system.
- **Nothing is deleted.** Finished requests move to an archive.
- **Deliveries are documents, not emails.** Each bot leaves a dated document in a shared folder, plus a row in the tracking sheet.

### 2. The platform built with Claude

The rest of the system lives in one private repository, built with Claude Code on a Mac mini. I describe it in words here because the code is private and it holds community data.

**What it is**

- The community website and a member area: sign-up, profiles, channels, direct messages, live events, and a space for the carbon credit program.
- A mobile app for iOS and Android, built from the same web code.
- A database and a serverless backend.
- A set of cloud agents that run inside the product: one posts events and summaries after an admin confirms, one answers members' questions in the community channels using only what the community already discussed, one reads incoming invoices and proposes the entry for a person to review, and one prepares the weekly newsletter for approval.

**How it is organized**

- More than 45 reusable skills. Each one is a written procedure for a repeated job, such as writing a video script, editing a video, building a carousel, preparing the newsletter, running an SEO audit, or publishing to the site.
- About 24 specialist subagents with defined roles: scriptwriter, editor, reviewers for text and video, data analysts, a security checker, a database agent, and a site builder. Judge agents review work before it reaches me.
- Scheduled jobs on the Mac mini for the daily numbers, weekly trends, a morning health report, and monthly clean-ups. A cloud fallback takes over if the Mac is off.
- A memory file and a change log for every area, so any new session starts with the current state and the reasons behind past decisions.

**Safety rules built into the workflow**

- The live site is production. Changes reach it only through a pull request that I approve. Claude does not push to the main branch or merge.
- A scanner for personal data must pass before every commit.
- Agents never ask for or accept passwords or secret keys. Keys are stored by scripts that never print them.
- The same rule as the Grok team: sourced facts only. A claim without a label does not get written.

The repository has more than 4,000 commits, and changes go through numbered pull requests.

## How Grok and Claude work together

```mermaid
flowchart TD
  T[Thomas] --> I[Shared inbox]
  I --> O[Grok Bot: operations bot]
  O --> R[X Radar]
  O --> P[X Replies]
  O --> W[Weekly research bots]
  D[Doctor bot] -. fixes instructions .-> R
  D -. fixes instructions .-> P
  D -. fixes instructions .-> W
  R --> L[Dated documents and tracking sheet]
  P --> L
  W --> L
  L --> C[Claude: plans, writes, reviews]
  C --> A{Thomas approves}
  A -->|yes, for that item| X[Published on X, site, app, newsletter]
  A -->|no| C
  X --> M[Community: 415 members]
  M --> P
```

In plain words:

1. Grok finds things: who to talk to, what the sector is saying, what competitors do, which news matters.
2. Grok hands the result over as a sourced document.
3. Claude turns it into content and product changes, and reviews them.
4. I approve each item. Only then does anything go out.
5. The community reacts, the replies bot watches the comments, and the loop starts again.

I use Grok where it is strongest for this job, which is live X search and watching conversations as they happen. That is the core of the community's outreach.

## What I would build with Ultra

The main limit today is usage. My bots have stopped before because the account ran out of capacity, and routines failed during that time. With Ultra I would:

1. **Run the full research loop without gaps.** Today the weekly research bots and the four daily X runs compete for the same usage. I would add more sources and deeper checks on every claim before it reaches me.
2. **Build a Spanish-language agriculture listening tool.** Farmers and researchers talk about soil, cover crops, and regeneration on X in Argentine Spanish. I would have Grok Bot track those conversations and prepare a weekly briefing for the community, with every item linked and dated.
3. **Test Grok Build and the Grok API on real work.** I would try them on the site and app tasks I now do with Claude, and publish an honest comparison: what Grok does better, what it does worse, and where each fits.
4. **Use the API for community support in Spanish.** I would prototype a helper that answers members' common questions from the community's own material, always with a human review step.
5. **Open source the pattern.** I would publish a clean, public template of the approval-gated multi-agent setup: the request inbox, the numbering, the delivery format, the checks, and the human approval rule. No community data, only the method.
6. **Share what I learn in public.** I post about the community on X already, and I would write up what works with Grok Bot in a real business.

Everything stays under the same rules: sourced facts, and nothing sent without my approval.

## Feedback I can give the Grok team

I use a multi-agent Grok setup every day in a non-technical industry, in Spanish. That is a view the team may not get from developers. Specifically:

- **Usage and routines.** What happens when usage runs out in the middle of a scheduled routine, how clearly the user is warned, and how to make routines fail loudly instead of silently.
- **Agents handing work to agents.** What it takes to make a "head of operations" bot reliably assign, track, and check other bots.
- **Human approval flows.** Where approval for a single item works well, and where an agent could mistake a tap for a go-ahead.
- **Language quality.** How Grok handles Argentine Spanish with voseo and farming vocabulary, and where it slips into neutral or corporate Spanish.
- **Non-developer onboarding.** What a farmer-facing team needs to get value from agents without writing code.

I can also test new models and features early, on real daily work, and report back with specifics.

## What is public and what is private

Public and easy to verify:

- The community: [carbos.com.ar](https://carbos.com.ar)
- The X account: [@carbosarg](https://x.com/carbosarg)
- This write-up

Private, and described here only in words: the platform repository, the bots' instructions, and all community and personal data. I keep them private on purpose, because they hold member information.

## Links

- [carbos.com.ar](https://carbos.com.ar)
- [x.com/carbosarg](https://x.com/carbosarg)
- [github.com/ThomasCarbos](https://github.com/ThomasCarbos)

