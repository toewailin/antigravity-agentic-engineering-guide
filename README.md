# Agentic Software Engineering with Antigravity App

> **A Production-Grade Developer User Guide & Architectural Reference for Building Full-Stack Enterprise Applications with AI Coding Agents.**

[![Documentation](https://img.shields.io/badge/Docs-GitHub%20Pages-0f172a?style=flat-square)](./docs/01-methodology-and-workspace-setup.md)
[![Workflow](https://img.shields.io/badge/Workflow-4--Step%20Agentic%20Loop-18181b?style=flat-square)](./docs/04-four-step-engineering-workflow.md)
[![Quality](https://img.shields.io/badge/Verification-Zero--Error%20Gates-16a34a?style=flat-square)](./docs/05-quality-gates-and-git-strategy.md)

---

## Abstract

AI coding assistant များကို Ad-hoc prompt များဖြင့် ကြုံသလို Code ရေးခိုင်းခြင်း ("Vibe Coding") သည် Prototype အဆင့်တွင် မြန်ဆန်သော်လည်း Production-grade enterprise စနစ်များတွင် Architecture ပျက်စီးခြင်း၊ Security ဟာကွက်ဖြစ်ခြင်း၊ Context drift ဖြစ်ခြင်းနှင့် Regression bug များ ထပ်တလဲလဲ ပေါ်ပေါက်ခြင်းတို့ကို ဖြစ်စေသည်။

ဤ Developer Guide သည် **Antigravity App Agent** ကို Software Engineering team member တစ်ဦးကဲ့သို့ စနစ်တကျ ချိတ်ဆက် (Integrate) ပြီး **Deterministic, Verifiable, and Maintainable Software** တည်ဆောက်သည့် End-to-End Methodology ကို သုတေသနစာတမ်းပုံစံဖြင့် မှတ်တမ်းတင်ထားခြင်း ဖြစ်သည်။

---

## Core Architecture Overview

```mermaid
flowchart LR
    A[Developer / Architect] -->|1. Branch + /clear| B[Fresh Agent Session]
    B -->|Reads Automatically| C[(GEMINI.md<br/>Project Brain)]
    B -->|Loads On-Demand| D[(.agents/skills/<br/>Reusable Checklists)]
    A -->|2. /plan Prompt| B
    B -->|Inspects Codebase| E[Implementation Plan]
    E -->|Human Review & Approval| F[Phase-by-Phase Execution]
    F --> G{Automated Quality Gates<br/>Lint / Types / Build / Tests}
    G -->|Fail: Loop-Fix| F
    G -->|100% Pass| H[Commit & Merge to main]
```

---

## Table of Contents

| Chapter | Document | Focus Area |
| :--- | :--- | :--- |
| **01** | [Methodology & Workspace Setup](./docs/01-methodology-and-workspace-setup.md) | Agentic Engineering အခြေခံမူ၊ Workspace ချိတ်ဆက်ပုံနှင့် Noise Exclusion Rules |
| **02** | [The Project Brain (`GEMINI.md`)](./docs/02-project-brain-gemini-md.md) | `GEMINI.md` တည်ဆောက်ပုံ ၆ ချက်နှင့် အသင့်သုံး Production Starter Template |
| **03** | [Modular Skills Architecture](./docs/03-modular-skills-architecture.md) | `.agents/skills/` ဖြင့် Domain Checklist များ ခွဲထုတ်တည်ဆောက်ခြင်း |
| **04** | [The 4-Step Engineering Workflow](./docs/04-four-step-engineering-workflow.md) | `/clear` → `/plan` → Phase Execution → Loop-Fix လက်တွေ့လုပ်ငန်းစဉ် |
| **05** | [Quality Gates & Git Strategy](./docs/05-quality-gates-and-git-strategy.md) | Lint, Static Analysis, Testing, Rate-Limit ထိန်းချုပ်မှုနှင့် `--no-ff` Git Flow |
| **06** | [Anti-Patterns & GitHub Pages Deploy](./docs/06-antipatterns-and-publishing.md) | ဖြစ်လေ့ရှိသော အမှားများ ဖြေရှင်းနည်းနှင့် ဤ Docs ကို GitHub Pages တင်နည်း |
| **07** | [Real-World Enterprise Case Study](./docs/07-case-study-enterprise-implementation.md) | Multi-Branch RMS ပေါ်တွင် Strict Licensing နှင့် Table Transfer/Merge အကောင်အထည်ဖော်မှု သုံးသပ်ချက် |

---

## Quick Start Checklist

1. Project Root တွင် Git repository initialized ဖြစ်နေပြီး `main` branch သန့်ရှင်းနေကြောင်း စစ်ဆေးပါ။
2. Project Root ၌ [`GEMINI.md`](./docs/02-project-brain-gemini-md.md) ကို ဖန်တီးပြီး Tech stack, Security rules, Exclude paths နှင့် Quality gate commands များ ထည့်သွင်းပါ။
3. ထပ်ခါတလဲလဲ လုပ်ရမည့် Domain workflow များအတွက် [`.agents/skills/`](./docs/03-modular-skills-architecture.md) ဖိုင်များ တည်ဆောက်ပါ။
4. Feature အသစ်တိုင်းကို Feature branch ခွဲပြီး [`/clear` → `/plan` → Approve → Verify](./docs/04-four-step-engineering-workflow.md) အစီအစဉ်အတိုင်း အကောင်အထည်ဖော်ပါ။

---

## Reference Technology Stack

ဤ Guide ပါ လက်တွေ့ဥပမာများသည် Production full-stack monolithic architecture (Laravel, Inertia.js, React, TypeScript, Tailwind CSS, shadcn/ui, Bun, PHPStan/Larastan, Pint, PHPUnit) ကို အခြေခံထားသော်လည်း မူဝါဒနှင့် Workflow အားလုံးသည် **Go, Python, Next.js, Node.js, Rust** စသည့် မည်သည့် Tech stack တွင်မဆို တိုက်ရိုက်အသုံးချနိုင်ပါသည်။

