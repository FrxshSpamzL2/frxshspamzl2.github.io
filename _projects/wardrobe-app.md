---
title: "Wardrobe"
tagline: "A mobile wardrobe to help improve my outfits, and reduce fashion waste and money from unnecessary purchases."
order: 1
status: "Personal build · not on a store"
platform: "Android"
revised: 2026-11-30
stack: ["Claude API", "On-device vision model", "Supabase Edge Functions", "TODO: app framework"]
ai_used: true
ai_summary: "Garment tagging (on-device model) and outfit reasoning (Claude, via a rate-limited server-side proxy)"
thumbnail: /assets/media/wardrobe/thumb.png
demo:
  video: /assets/media/wardrobe/demo.mp4
  poster: /assets/media/wardrobe/poster.png
  apk: ""   # e.g. https://github.com/YOU/YOU.github.io/releases/download/wardrobe-v0.1/wardrobe.apk
  apk_sha256: ""
  apk_note: "Claude calls go through a server-side proxy, so no Anthropic API key ships in the APK."
  caption: "Adding a garment, auto-tagging it, then asking for an outfit suggestion."
---

* TOC
{:toc}

## 1. Problem

I want to make better use of the clothes I already own: put together better outfits, and stop buying things I don't need. That cuts down on fashion waste and saves money.

> Make it concrete. What happened that made you build this? (e.g. buying something similar to what you already had, or forgetting what's in the wardrobe.) If you can, say what "solved" looks like in a way you could measure, like fewer purchases per month.
{: .todo }

## 2. Requirements

Prioritised with MoSCoW: **M**ust, **S**hould, **C**ould, **W**on't (this time).

| ID | Requirement | Type | Priority |
|---|---|---|---|
| R-01 | Photograph a garment and have it tagged automatically (category, colour, season) | Functional | Must |
| R-02 | Ask for an outfit suggestion for an occasion | Functional | Must |
| R-03 | AI running costs stay predictable | Non-functional | Must |
| R-04 | No secret API keys stored on the device | Non-functional | Must |
| R-05 | *TODO: e.g. flag when a planned purchase duplicates something I own* | Functional | Should |
| R-06 | *TODO* | | Could |
| R-07 | *TODO: what did you deliberately leave out? e.g. sharing, a shopping integration* | | Won't |

## 3. Architecture

```mermaid
flowchart LR
  U[User] --> App[Mobile app]
  App -->|garment photo| Local[On-device model<br/>tagging]
  Local --> DB[(Wardrobe data)]
  App -->|"what should I wear?"| Proxy[Supabase Edge Function<br/>rate limit + API key]
  Proxy --> Claude[Claude API]
  Claude --> Proxy --> App
```

> Check the diagram matches what you built. Where is the wardrobe data stored (on the phone, or in Supabase)? Which on-device model did you use? What is the app built with?
{: .todo }

## 4. Solution design

The main design choice was where each piece of work should run.

| Option | Pros | Cons | Decision |
|---|---|---|---|
| A. Everything through a cloud LLM | Simplest to build | Pay for every photo tagged; every photo leaves the phone | Rejected |
| B. Everything on the device | Free to run, private | A small model can't reason across a whole wardrobe | Rejected |
| **C. Hybrid: tag on the device, reason with Claude through a proxy** | Each task goes to the cheapest model that can do it | Two AI paths to maintain | **Chosen** |

How the design meets the non-functional requirements:
- **R-03 (cost):** tagging runs on the phone, so it costs nothing per photo. Server-side calls are rate-limited at the proxy.
- **R-04 (no keys on device):** only the Supabase Edge Function holds the Claude API key.

## 5. AI integration

> **Garment tagging → on-device model, not Claude.**
> Tagging happens for every photo, it's repetitive, and the output is narrow (category, colour, season). Sending each photo to a frontier model would mean paying for reasoning the task doesn't need.
> *TODO: add your real reasons (cost, speed, offline use, photo privacy) and which model you used.*
{: .ai-decision }

> **Outfit suggestions → Claude, through a server-side proxy.**
> Putting outfits together for an occasion or the weather needs reasoning across the whole wardrobe, so this is where a frontier model is worth paying for. The proxy keeps the API key off the phone and enforces a rate limit, so a bug in a loop can't run up the bill.
{: .ai-decision }

> **Token costs.** Before committing, I worked out the cost per request and per month. It came out lower than I'd expected.
> *TODO: show the sum: tokens in and out per request × price × requests per day = £ per month.*
{: .ai-decision }

> **Where I deliberately didn't use AI.** *TODO: e.g. storing, filtering and searching the wardrobe are plain database queries: predictable, instant and free.*
{: .not-ai }
