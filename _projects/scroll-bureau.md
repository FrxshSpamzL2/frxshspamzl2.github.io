---
title: "Scroll Bureau"
tagline: "Turns time spent scrolling into its money equivalent, so you think twice before the next hour disappears."
order: 2
status: "Preparing for Google Play"
platform: "Android"
revised: 2026-11-30
stack: ["TODO: framework", "Google Play", "GitHub Pages (privacy policy)"]
ai_used: false
thumbnail: /assets/media/scroll-bureau/thumb.png
demo:
  video: /assets/media/scroll-bureau/demo.mp4
  apk: ""
  apk_note: ""
---

* TOC
{:toc}

## 1. Executive summary

An Android app built on a simple premise: time is money and money is time. An hour spent scrolling is an hour of wages thrown away. Putting a price on it is meant to make people pause before they open the feed again.

## 2. Business context & problem statement

> Why does a money framing work better than a screen-time number? (Phone screen-time reports already exist and people ignore them.) Any research or personal observation that backs this up?
{: .todo }

## 3. Requirements gathering

### User stories

| ID | As a… | I want to… | So that… | Priority |
|---|---|---|---|---|
| US-01 | user | set my hourly value | the cost reflects my own time | *TODO* |
| US-02 | user | see what today's scrolling has "cost" me | *TODO* | |

### Non-functional & compliance requirements

| ID | Requirement | How it's met |
|---|---|---|
| NFR-01 | Publicly hosted privacy policy for the Play Store listing | Hosted on GitHub Pages. Play requires the content to be served directly, without redirects |
| NFR-02 | *TODO: what usage data is read, and where it's stored* | |

## 4. Options considered
## 5. Solution architecture

> Which Android API gives you scroll/usage time, and what permission does it need? A permissions table is a strong, reassuring detail for a privacy-sensitive app.
{: .todo }

## 6. AI decision points

> **No AI in this app, and that's deliberate.** *TODO: say why. e.g. the core is arithmetic on usage data: deterministic, private, works offline, costs nothing to run. A model would add cost and send personal usage data off the phone for no gain.*
{: .not-ai }

## 7. Risks, testing & evaluation
## 8. Outcome, lessons & next steps

> Include the go-to-market work: writing the Play Store short and full descriptions, meeting the privacy-policy requirement. That's real product delivery, not just code.
{: .todo }
