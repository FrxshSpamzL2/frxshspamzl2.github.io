---
title: "Bark"
tagline: "Impromptu meet-ups with friends: see who's nearby and up for it, right now."
order: 3
status: "Live web app · personal use"
platform: "Web (PWA)"
revised: 2026-11-30
stack: ["React", "Vite", "TypeScript", "Supabase", "Vercel", "Google APIs"]
ai_used: false
thumbnail: /assets/media/bark/thumb.png
demo:
  gif: /assets/media/bark/demo.gif
  live: ""
  repo: ""
---

* TOC
{:toc}

## 1. Executive summary

A web app for spontaneous meet-ups with friends, using Google APIs for location. Built with React, Vite and TypeScript, deployed on Vercel with Supabase as the backend.

## 2. Business context & problem statement

> What's wrong with just using a group chat? Who's the user: you, or your friend group?
{: .todo }

## 3. Requirements gathering
## 4. Options considered
## 5. Solution architecture

```mermaid
flowchart LR
  F[Friends' browsers] --> V[React app on Vercel]
  V --> G[Google location APIs]
  V --> S[(Supabase)]
  S -. planned .-> E[Edge Function<br/>web push via VAPID]
  E -. planned .-> F
```

## 6. AI decision points

> *TODO: Is there AI in Bark? If not, say so and why. If you're planning some (e.g. suggesting a venue that suits everyone), describe it as a future decision with its cost and privacy trade-offs.*
{: .not-ai }

## 7. Risks, testing & evaluation

> Location data is sensitive. How is it shared, and with whom, and for how long? Real delivery issues you solved are worth a line each: merge-conflict recovery, Vercel CDN caching serving a stale build.
{: .todo }

## 8. Outcome, lessons & next steps

Next: push notifications via Supabase Edge Functions and VAPID keys (planned).
