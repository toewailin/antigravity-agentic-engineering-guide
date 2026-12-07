# Chapter 04: The 4-Step Engineering Workflow

[← Previous: Modular Skills](./03-modular-skills-architecture.md) | [Next: Quality Gates & Git Strategy →](./05-quality-gates-and-git-strategy.md)

---

## 4.1 Workflow Lifecycle Diagram

```mermaid
sequenceDiagram
    actor Dev as Developer (Architect)
    participant Git as Git Repo
    participant Agent as Antigravity Agent
    participant Gates as Quality Gates (CLI)

    Dev->>Git: Step 1: git checkout -b feat/module-name
    Dev->>Agent: /clear (Start Fresh Session)
    Dev->>Agent: Step 2: /plan + Scope + Constraints
    Agent->>Agent: Inspect real files & schema
    Agent-->>Dev: Structured Plan (Files, Edge Cases, Test Matrix)
    Dev->>Dev: Review Security, Concurrency & UX Gaps
    Dev->>Agent: Approve + Edge-Case Refinements
    Agent->>Agent: Step 3: Implement Phase Code & Tests
    loop Step 4: Self-Healing Verification
        Agent->>Gates: Lint + Types + Build + PHPUnit
        Gates-->>Agent: Errors / Warnings?
        Agent->>Agent: Root-Cause Fix
    end
    Gates-->>Dev: 0 Errors, 0 Warnings, 100% PASS
    Dev->>Git: Manual Smoke Test -> Commit -> Next Phase (/clear)
```

---

## 4.2 Step-by-Step Execution Protocol

### Step 1: Branch Isolation & Fresh Session (`/clear`)
Feature အသစ် သို့မဟုတ် Phase အသစ် မစတင်မီ အမြဲတမ်း—
1. Feature branch အသစ်ခွဲပါ (`git checkout -b feat/table-transfer`)။
2. Antigravity Chat တွင် **`/clear`** ရိုက်ပြီး Context အဟောင်းများကို ရှင်းလင်းပါ။

> **Why `/clear` is mandatory:** ယခင် Phase မှ Error logs များနှင့် Code diffs များ ကျန်နေပါက Agent ၏ Attention ဝေဝါးသွားပြီး Token rate limit ကို ၃–၅ ဆ ပိုမိုကုန်ကျစေသည်။

---

### Step 2: Architecture Planning (`/plan`) & Human Review
Code တိုက်ရိုက်မရေးခိုင်းဘဲ `/plan` prompt ဖြင့် Agent ကို Codebase အရင်ဖတ်ခိုင်းပါ။

#### High-Signal `/plan` Prompt Formula
ကောင်းမွန်သော `/plan` prompt တစ်ခုတွင် အောက်ပါ ၅ ချက် ပါဝင်ရမည်—
1. **Explicit Phase Boundary:** `Phase 1 ONLY: Backend, Services & PHPUnit Tests (do NOT touch React UI yet).`
2. **Mandatory Inspection Targets:** Agent ဖတ်ရမည့် လက်ရှိ ဖိုင်အမည်အတိအကျများ။
3. **Non-Negotiable Invariants:** Fail-closed validation, locking order, zero fallback, schema choices။
4. **Test Matrix Expectations:** Happy path, validation, security/RBAC, multi-tenant isolation။
5. **Approval Gate:** `Present the complete plan for approval before editing any files.`

#### Human Architect Review Checklist (Approve မပေးခင် စစ်ရမည့် ၅ ချက်)
Agent မှ Plan ထုတ်ပေးလာလျှင် တန်းပြီး "Yes" မပြောပါနှင့် — အောက်ပါ ၅ ချက်ကို ၂ မိနစ်အချိန်ပေး စစ်ဆေးပါ-
* **Concurrency & Locking:** Transaction ထဲမှာ Lock ချထားသည့် Scope မှန်သလား? Broadcast/HTTP call များကို Transaction အပြင်ထုတ်ထားသလား?
* **Fail-Closed Defaults:** Invalid state တွင် `null` (Unlimited) နှင့် `0` (Blocked) ရောထွေးနေသလား?
* **Cross-Role / Cross-Tenant Leakage:** Shared endpoints သို့မဟုတ် WebSocket payloads များမှတစ်ဆင့် Sensitive fields (`join_pin`, cost price, internal IDs) ပေါက်ကြားနိုင်သလား?
* **Test Database Compatibility:** SQLite (tests) နှင့် MySQL (production) နှစ်မျိုးလုံး အလုပ်လုပ်သော Query ဖြစ်သလား?
* **Schema & Migration Discipline:** Pre-production တွင် Direct migration edit vs. Production တွင် Additive migration မှန်ကန်စွာ ရွေးထားသလား?

---

### Step 3: Phase-by-Phase Execution
Feature ကြီးတစ်ခုကို Prompt တစ်ခုတည်းဖြင့် တစ်ခါတည်း အကုန်မခိုင်းပါနှင့်။ အောက်ပါအတိုင်း Phase ခွဲပါ—

| Phase | Deliverables | Exit Criteria |
| :--- | :--- | :--- |
| **Phase 1: Core & Schema** | Config, Migrations, Models, Services, CLI, Core Unit/Feature Tests | `migrate:fresh --seed` + Backend gates 100% PASS → **Commit + `/clear`** |
| **Phase 2: Enforcement & API** | Middleware, Routes, FormRequests, Controllers, Listeners, Security Tests | Full backend test suite 100% PASS → **Commit + `/clear`** |
| **Phase 3: Frontend UX & Docs** | Shared Props, TS Types, Hooks, Monochrome UI, i18n, `GEMINI.md` | Full frontend + backend gates 100% PASS + Browser Smoke Test → **Commit & Merge** |

---

### Step 4: Automated Loop-Fix Verification
Approval Prompt ၏ အဆုံးတွင် Agent ကို Quality Gate command များအားလုံး တန်းစီ Run ပြီး Error ရှိလျှင် ကိုယ်တိုင် Loop-fix လုပ်ခိုင်းပါ—

```text
Approved with the 3 refinements above. Implement cleanly preserving existing comments, then run all verification gates sequentially until 0 errors, 0 warnings, and 100% PASS:
1. php artisan wayfinder:generate --with-form
2. bun check && bun run build
3. php artisan optimize:clear
4. composer lint:check
5. composer types:check
6. php artisan test
```

---

[← Previous: Modular Skills](./03-modular-skills-architecture.md) | [Next: Quality Gates & Git Strategy →](./05-quality-gates-and-git-strategy.md)