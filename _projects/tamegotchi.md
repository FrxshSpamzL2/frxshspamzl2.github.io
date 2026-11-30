---
title: "Ta-me-gotchi"
tagline: "A health and fitness tracker for yourself, inspired by the retro Tamagotchi UI, using an LLM for nutrition information and tailored plans."
order: 4
status: "Personal build · not on a store"
platform: "Android"
revised: 2026-11-30
stack: ["TODO", "LLM API"]
ai_used: true
ai_summary: "An LLM looks up nutrition info and builds personalised health plans"
thumbnail: /assets/media/pet-tracker/thumb.png
demo:
  video: /assets/media/pet-tracker/demo.mp4
---

* TOC
{:toc}

## 1. Problem

> Why a Tamagotchi-style tracker? What doesn't work for you about ordinary fitness apps?
{: .todo }

## 2. Requirements

| ID | Requirement | Type | Priority |
|---|---|---|---|
| R-01 | Get nutrition information for what I eat | Functional | *TODO* |
| R-02 | Get a health plan tailored to me | Functional | *TODO* |
| R-03 | AI advice stays safe and sensible | Non-functional | Must |
| R-04 | *TODO* | | Won't |

## 3. Architecture
## 4. Solution design
## 5. AI integration

> **Nutrition information and tailored plans → LLM.** *TODO: which model, and how the prompt is set up. Do you ask for structured JSON so the app can update the pet's state?*
{: .ai-decision }

> **Guardrails for health advice.** This is the part interviewers will look at hardest. *TODO: what stops the model giving unsafe advice, like extreme calorie targets or medical claims? Instructions in the system prompt, checks on the output, a disclaimer, hard limits in code?*
{: .ai-decision }

> **Where I deliberately didn't use AI.** *TODO: e.g. the pet's health score is a fixed formula, so it's predictable and testable.*
{: .not-ai }
