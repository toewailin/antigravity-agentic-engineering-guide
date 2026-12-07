# Chapter 05: Quality Gates, Context Economics & Git Strategy

[← Previous: 4-Step Workflow](./04-four-step-engineering-workflow.md) | [Next: Anti-Patterns & Publishing →](./06-antipatterns-and-publishing.md)

---

## 5.1 The 6-Layer Verification Pipeline

Agent ရေးပေးလိုက်သော Code သည် Production-ready ဖြစ်ကြောင်း အတည်ပြုရန် Layer ၆ ခုလုံးကို ဖြတ်ကျော်ရမည်။

| Layer | Command | What It Catches |
| :--- | :--- | :--- |
| **1. Route Sync** | `php artisan wayfinder:generate --with-form` | Backend route ↔ Frontend TypeScript route mismatch |
| **2. Frontend Static** | `bun check && bun run build` | TypeScript strict errors, unused imports, Vite bundle failures |
| **3. Cache Hygiene** | `php artisan optimize:clear` | Stale route, config, or view caches |
| **4. Code Formatting** | `composer lint:check` | PSR-12 / Laravel Pint formatting drift |
| **5. Static Analysis** | `composer types:check` | Null dereferences, wrong return types, undefined properties (PHPStan/Larastan) |
| **6. Automated Tests** | `php artisan test` | Functional regressions, RBAC bypasses, multi-branch IDOR leaks |

> **Important Sandbox Note:** အကယ်၍ Local Agent Sandbox policy က full `php artisan test` ကို ကန့်သတ်ထားပြီး targeted suites သာ Run ခွင့်ပေးပါက Merge မလုပ်မီ Developer ၏ Local Terminal တွင် **Full `php artisan test` ကို တစ်ကြိမ် မဖြစ်မနေ Run ပြီး 100% PASS ဖြစ်ကြောင်း ကိုယ်တိုင် အတည်ပြုပါ**။

---

## 5.2 Context & Rate-Limit Optimization

Pro / Enterprise coding agent များကို အချိန်ကြာမြင့်စွာ အထစ်အငေါ့မရှိ အသုံးပြုနိုင်ရန် Context Economics စည်းမျဉ်း ၄ ခုကို လိုက်နာပါ—

1. **Always `/clear` Between Phases:** Phase 1 ပြီးပြီး Commit တင်လိုက်သည်နှင့် Phase 2 ကို Session အသစ်ဖြင့် စပါ။
2. **Targeted File References:** "Look at the whole project" ဟု မခိုင်းဘဲ `First inspect: app/Services/TableTransferService.php, routes/operations.php` ဟု တိတိကျကျ ညွှန်ပါ။
3. **Never Paste Giant Logs:** Error log တစ်ခုလုံး (လိုင်း ၅၀၀) ကူးမထည့်ဘဲ Failing assertion + Stack trace ထိပ်ဆုံး ၁၅ ကြောင်းကိုသာ ပို့ပါ။
4. **Zero-Noise Repository:** `vendor/`, `node_modules/`, `public/build/`, `output.txt` များကို Agent ရှာဖွေမှုမှ ဖယ်ထုတ်ထားပါ။

---

## 5.3 Branching & Merge Strategy (`--no-ff`)

Agent-generated work ကို ခြေရာခံရလွယ်ကူစေရန်နှင့် Feature တစ်ခုလုံးကို တစ်ချက်တည်း Revert ပြန်လုပ်နိုင်စေရန် **3-Tier Branch Strategy** ကို သုံးပါ။

```mermaid
gitGraph
    commit id: "init"
    branch features/flow
    checkout features/flow
    branch feat/license-entitlements
    checkout feat/license-entitlements
    commit id: "phase-1: core"
    commit id: "phase-2: guards"
    commit id: "phase-3: ui+docs"
    checkout features/flow
    merge feat/license-entitlements id: "merge(--no-ff)"
    checkout main
    merge features/flow id: "release"
```

### Standard Release Commands

```bash
# 1. Commit atomic phase on feature branch
git status
git add -A
git commit -m "feat(domain): concise summary of phase deliverables"

# 2. Integrate into staging/integration branch preserving feature history
git checkout features/flow
git merge --no-ff feat/your-feature -m "merge: integrate <feature> into features/flow"
git push origin features/flow

# 3. Release to production-stable main after full verification
git checkout main
git merge --no-ff features/flow -m "merge: release <feature> to main"
php artisan optimize:clear
bun run build
php artisan test
git push origin main

# 4. Clean up merged local branch
git branch -d feat/your-feature
```

### Conventional Commit Prefix Standard
* `feat(<scope>):` — Feature အသစ် ထည့်သွင်းခြင်း
* `fix(<scope>):` — Bug သို့မဟုတ် Security issue ပြင်ဆင်ခြင်း
* `refactor(<scope>):` — Behavior မပြောင်းဘဲ Code structure သန့်ရှင်းခြင်း
* `chore(<scope>):` — Dependencies, lint cleanup, CI/docs maintenance
* `test(<scope>):` — Test coverage ထပ်တိုးခြင်း

---

[← Previous: 4-Step Workflow](./04-four-step-engineering-workflow.md) | [Next: Anti-Patterns & Publishing →](./06-antipatterns-and-publishing.md)