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

## 1. Executive summary

A personal mobile app for cataloguing my wardrobe and getting outfit suggestions. The core design decision is a **hybrid AI architecture**: lightweight, repetitive work (tagging garments from a photo) runs on the device; reasoning-heavy requests go to Claude through a rate-limited Supabase Edge Function. When I modelled token costs, they came out lower than I'd expected, which changed how freely I could use the server-side model.

> Two or three sentences on the outcome: what the app does today, how often you actually use it, and the one thing you're proudest of in the design.
{: .todo }

## 2. Business context & problem statement

> Write this as you would for a client. What was the pain? (e.g. "I forget what I own", "I buy duplicates", "getting dressed takes too long"). Who else has this problem? What would "solved" look like, in measurable terms if you can?
{: .todo }

**Problem statement:** *[One sentence: "As someone who …, I need … so that …"]*

## 3. Requirements gathering

### Stakeholders & personas

| Stakeholder | Interest | How I captured their needs |
|---|---|---|
| Me (primary user) | *TODO* | Self-observation over *[n]* weeks / diary of getting dressed |
| *TODO — friends who tested it?* | | |

### User stories

| ID | As a… | I want to… | So that… | Priority |
|---|---|---|---|---|
| US-01 | user | photograph a garment and have it tagged automatically | I don't type in colour, type and season by hand | Must |
| US-02 | user | ask for an outfit for a situation | *TODO* | Must |
| US-03 | *TODO* | | | |

### Non-functional requirements

| ID | Requirement | How the design meets it |
|---|---|---|
| NFR-01 | AI running costs stay predictable | Server-side calls are rate-limited at the proxy; tagging runs on-device at zero marginal cost |
| NFR-02 | No secret keys on the device | Claude is called only from the Supabase Edge Function |
| NFR-03 | *TODO: latency? offline use? photo privacy?* | |

## 4. Options considered

| Option | Pros | Cons | Decision |
|---|---|---|---|
| A. Everything via a cloud LLM | Simplest to build | Pay per tag, every photo leaves the phone | Rejected — *TODO: confirm reason* |
| B. Everything on-device | Free to run, private | A small model can't do multi-step outfit reasoning | Rejected |
| **C. Hybrid: on-device tagging + Claude via proxy** | Each task goes to the cheapest model that can do it | Two AI paths to maintain | **Chosen** |

## 5. Solution architecture

```mermaid
flowchart LR
  U[User] --> App[Mobile app]
  App -->|garment photo| Local[On-device vision model<br/>tagging]
  Local --> DB[(Wardrobe data)]
  App -->|"what should I wear?"| Proxy[Supabase Edge Function<br/>rate limit + API key]
  Proxy --> Claude[Claude API]
  Claude --> Proxy --> App
```

> Check the diagram matches what you actually built: where is wardrobe data stored (on the phone, Supabase Postgres)? Which on-device model did you use?
{: .todo }

## 6. AI decision points

This is where the paper should earn its keep: each decision says what the alternative was and why I didn't pick it.

> **Garment tagging → on-device model, not Claude.**
> Tagging is high-volume, repetitive, and has a narrow output (category, colour, season). Sending every photo to a frontier model would be paying for reasoning the task doesn't need.
> *TODO: add your real reasons — cost, latency, offline, privacy of photos — and which model.*
{: .ai-decision }

> **Outfit reasoning → Claude via a server-side proxy.**
> Combining garments for an occasion, weather or style needs real reasoning over the whole wardrobe, so this is where a frontier model is worth the cost.
> The proxy keeps the API key off the device and enforces a rate limit, so one user (or a bug in a loop) can't run up the bill.
{: .ai-decision }

> **Token economics.** Before committing, I estimated the cost per request and per month. It came out lower than I'd anticipated.
> *TODO: show the working — tokens in/out per request × price × requests per day = £/month. A small table of the numbers is very persuasive here.*
{: .ai-decision }

> **Where I deliberately didn't use AI.** *TODO: e.g. storing, filtering and searching the wardrobe is plain database queries. Deterministic, instant and free.*
{: .not-ai }

## 7. Risks, testing & evaluation

| Risk | Mitigation |
|---|---|
| Cost runaway | Rate-limited proxy |
| Wrong tags from the small model | *TODO: can the user correct tags? Did you measure accuracy on n photos?* |
| *TODO* | |

> How did you judge whether the outfit suggestions were *good*? Even an informal rubric scored on 20 requests is worth showing.
{: .todo }

## 8. Outcome, lessons & next steps

> What did you learn that you'd tell a client? What would you build next? Keep it honest: "what I'd do differently" reads as maturity, not weakness.
{: .todo }
