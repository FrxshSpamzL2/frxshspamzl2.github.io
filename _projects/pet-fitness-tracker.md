---
title: "TODO: name — virtual-pet fitness tracker"
tagline: "A health and fitness tracker with a virtual pet that thrives when you do, using an LLM for nutrition information and tailored plans."
order: 4
status: "Personal build · not on a store"
platform: "TODO"
revised: 2026-11-30
stack: ["TODO", "LLM API"]
ai_used: true
ai_summary: "Nutrition information and personalised health plans"
thumbnail: /assets/media/pet-tracker/thumb.png
demo:
  video: /assets/media/pet-tracker/demo.mp4
---

* TOC
{:toc}

## 1. Executive summary
## 2. Business context & problem statement
## 3. Requirements gathering
## 4. Options considered
## 5. Solution architecture
## 6. AI decision points

> **Nutrition info and tailored plans → LLM.** *TODO: which model, and how the prompt is structured. Do you ask for structured JSON output so the app can feed the pet's state?*
{: .ai-decision }

> **Guardrails for health advice.** This is the section interviewers will look at hardest. *TODO: what stops the model giving unsafe advice (extreme calorie targets, medical claims)? System-prompt constraints, output validation, a disclaimer, hard limits in code?*
{: .ai-decision }

> **Where I deliberately didn't use AI.** *TODO: e.g. the pet's health score is a deterministic formula, so it's predictable and testable.*
{: .not-ai }

## 7. Risks, testing & evaluation
## 8. Outcome, lessons & next steps
