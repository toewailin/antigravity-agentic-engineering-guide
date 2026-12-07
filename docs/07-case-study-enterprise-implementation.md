# Chapter 07: Real-World Case Study — Enterprise Multi-Branch RMS Implementation

[← Previous: Anti-Patterns & Publishing](./06-antipatterns-and-publishing.md) | [Back to README](../README.md)

---

## 7.1 Case Study Context

ဤအခန်းသည် **Antigravity App Agent** နှင့် 4-Step Engineering Workflow (`/clear` → `/plan` → Phase Execution → Loop-Fix) ကို တကယ့် Production-grade Enterprise System တစ်ခုဖြစ်သော **Multi-Branch Restaurant Management System (RMS)** ပေါ်တွင် လက်တွေ့အသုံးချခဲ့သည့် Architectural Case Study ဖြစ်သည်။

* **System Scale:** Multi-branch POS, QR Self-Ordering, Kitchen Display System (KDS), Cash Drawer Shifts (Z-Report), BOM Inventory, HR/Payroll, Double-Entry Accounting (GL), and Offline Ed25519 Licensing.
* **Tech Stack:** PHP 8.4, Laravel 13, Inertia.js, React, TypeScript, Tailwind CSS, shadcn/ui (Neutral Monochrome), Laravel Reverb (WebSockets), Bun, Pint, PHPStan, PHPUnit 12.
* **Core Challenge:** ရှိပြီးသား Feature များနှင့် Automated Test 180+ မပျက်စီးစေဘဲ Security-critical နှင့် Concurrency-heavy feature များကို Zero-regression ဖြင့် အကောင်အထည်ဖော်ရခြင်း။

---

## 7.2 Case Study A: Strict Entitlement-Based Offline Licensing (3-Phase Delivery)

### Problem Statement
System ၏ လက်ရှိ Offline Ed25519 Licensing စနစ်ကို Edition (`standalone` / `saas`) အဆင့်မှ **Strict Entitlement-Based Licensing (`plan`, `modules`, `limits`)** အဆင့်သို့ မြှင့်တင်ရန် လိုအပ်ခဲ့သည်။ Prompt တစ်ခုတည်းဖြင့် အကုန်မခိုင်းဘဲ Phase ၃ ခု ခွဲ၍ Phase တိုင်းကြား `/clear` နှင့် Atomic Commit ဖြင့် တည်ဆောက်ခဲ့သည်။

```mermaid
flowchart TB
    P1["Phase 1: License Core & CLI<br/>(Migration, SystemLicenseService, Seeder, Tests)"]
    R1{"Human /plan Review<br/>Caught 3 Critical Flaws"}
    P2["Phase 2: Backend Zero-Trust Guards<br/>(EnsureFeatureEnabled, Routes, Listeners, Limits)"]
    R2{"Human /plan Review<br/>Caught 2 Concurrency/RBAC Gaps"}
    P3["Phase 3: Frontend Monochrome UX & Docs<br/>(useFeatureGate, Lock Badges, Upgrade Dialog, GEMINI.md)"]
    R3{"Human /plan Review<br/>Caught Focus-Trap & Fail-Closed UI"}

    P1 --> R1 -->|"Commit + /clear"| P2 --> R2 -->|"Commit + /clear"| P3 --> R3 --> M["Merge (--no-ff) to main"]
```

### Critical Defects Prevented During `/plan` Review (Before Writing Code)

Agent ၏ Plan ကို တန်း Approve မပေးဘဲ Senior Architect ဘက်မှ စစ်ဆေးညှိနှိုင်းခဲ့ခြင်းကြောင့် အောက်ပါ Production bug ကြီး ၆ ခုကို Code မရေးခင်ကတည်းက ကြိုတင်တားဆီးနိုင်ခဲ့သည်—

| Phase | Defect Found in Initial `/plan` | Production Risk if Uncaught | Architectural Fix Applied |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Legacy token များဝင်လာလျှင် `enterprise` အဖြစ် Auto-fallback ပေးထားခြင်း | Malformed/old tokens silently bypass all paid module gates | Enforced **Strict Fail-Closed Validation** (`InvalidArgumentException`) + updated `DevLicenseSeeder` & test traits cleanly |
| **Phase 1** | License Invalid ဖြစ်ချိန် `limit()` မှ `null` ပြန်ပေးထားခြင်း | UI/Quota logic တွင် `null` သည် **Unlimited** ဖြစ်သဖြင့် Invalid license က Unlimited ဖြစ်သွားနိုင်သည် | Invalid license → return `0` (blocked); Valid unlimited → return `null` |
| **Phase 1** | `--remove-module` နှင့် Dependency auto-resolver conflict ဖြစ်ခြင်း | ဖြုတ်လိုက်သော module ကို တိတ်တဆိတ် ပြန်ထည့်ပေးမိခြင်း | Throw explicit `InvalidArgumentException` listing dependent active modules |
| **Phase 2** | `POST /orders` ကို `feature:pos,kds` ပေးထားရာ Basic plan တွင် `waiter` ဖြတ်ဝင်နိုင်ခြင်း | `kds` ပိတ်ထားသော်လည်း `pos` ပွင့်နေ၍ `waiter` bypass ဖြစ်နိုင်သည် | Added explicit controller guard blocking `waiter` (`403`) whenever `!hasModule('kds')` |
| **Phase 2** | Instance-wide `max_tables` quota ကို Branch တစ်ခုတည်း၏ `Shop` row ပေါ် Lock ချထားခြင်း | Multi-branch SaaS တွင် Branch 1 & 2 ပြိုင်တူထည့်ပါက Cap ကျော်သွားနိုင်သည် | Locked the active `SystemLicense` row via `lockForUpdate()` inside `DB::transaction()` |
| **Phase 3** | `FeatureUpgradeDialog` ထဲတွင် `LicenseRenewalModal` ကို Nested ဖွင့်ထားခြင်း | Radix UI nested `<Dialog>` focus-trap & scroll-lock crash | Rendered both as **Sibling Dialogs** (close upgrade dialog first, then open renewal modal) |

---

## 7.3 Case Study B: Concurrency-Safe Table Transfer, Merge & QR Session Continuity

### Problem Statement
စားသောက်ဆိုင် Floor Operations တွင် ဧည့်သည်စားပွဲပြောင်းခြင်း (**Table Transfer**) နှင့် ဝိုင်းပေါင်းခြင်း (**Table Merge**) လုပ်ဆောင်သည့်အခါ POS, Waiter, KDS နှင့် ဧည့်သည်ဖုန်း (Customer QR Menu) ၄ နေရာလုံး တစ်ပြိုင်နက်တည်း Data integrity မပျက်ဘဲ Sync ဖြစ်နေရန် လိုအပ်ခဲ့သည်။

### Engineering Solutions Achieved via Agentic Workflow

1. **Deadlock-Free Concurrency Control (`TableTransferService`):**
   * Table နှစ်ခုကို တစ်ပြိုင်နက် အပြန်အလှန် Transfer လုပ်မိသည့် Deadlock မဖြစ်စေရန် `Table` row များကို **Ascending ID order** (`orderBy('id')->lockForUpdate()`) ဖြင့် အမြဲ Lock ချခဲ့သည်။
   * Historical `paid` / `cancelled` order များကို မူလစားပွဲ၌ မထိဘဲ ချန်ထားပြီး Active unpaid orders နှင့် `TableSession` များကိုသာ ရွှေ့ပြောင်းစေခဲ့သည်။
2. **Dynamic Status Sync & Post-Commit Broadcasting:**
   * Target table ကို `occupied` ဟု Hardcode မထားဘဲ `payment_processing` / `checkout_requested` ပါနေပါက `bill_requested` အဖြစ် Dynamic တွက်ချက်စေခဲ့သည်။
   * Dedicated `TableTransferred` (`ShouldBroadcastNow`) event ကို `DB::transaction()` **အပြင်ဘက် (Commit ပြီးမှ)** Dispatch လုပ်စေခြင်းဖြင့် KDS တွင် "New Order" ခေါင်းလောင်းသံ အမှားမမြည်ဘဲ စားပွဲနံပါတ် ချက်ချင်းပြောင်းစေခဲ့သည်။
3. **Zero-Leakage WebSocket Payload Security:**
   * Broadcast payload ကို Cashier/Owner request မှ ထုတ်လွှတ်စဉ် `OrderResource` မှ `join_pin` ပါသွားပြီး `kitchen` (KDS) channel ဆီ မပေါက်ကြားစေရန် `TableTransferred::broadcastWith()` တွင် `join_pin` ကို Explicit strip လုပ်ခဲ့သည်။
4. **Real-World UX Audit Loop (Post-Implementation Refinement):**
   * ပထမအကြိမ် Smoke Test ပြီးနောက် တွေ့ရှိခဲ့သော လက်တွေ့ UX ပြဿနာ ၅ ခုကို Dedicated `/plan` Audit တစ်ခုဖြင့် တစ်ခါတည်း ရှင်းလင်းခဲ့သည်—
     * **Auto-Follow Cookie Redirect:** Transfer လုပ်ပြီးနောက် ဧည့်သည် #၁ မှ စားပွဲအဟောင်း URL (`/m/{source}`) ကို Refresh လုပ်လျှင် `410` မပြဘဲ Cookie အသစ်လဲပေးကာ `/m/{target}` ဆီ တိုက်ရိုက် Redirect လုပ်ပေးခြင်း။
     * **Merged Session Pointer (`merged_into_session_id`):** ဝိုင်းပေါင်းလိုက်၍ ပိတ်သွားသော Secondary session ၏ ဧည့်သည်ကို Master Session token ဆီ အလိုအလျောက် Auto-swap လုပ်ပေးခြင်း။
     * **Auto-Session Guarantee:** POS/Waiter မှ တိုက်ရိုက်ဖွင့်ထားသော Session-less order များအတွက် 4-digit `join_pin` ပါသော `TableSession` အလိုအလျောက် ဖန်တီးချိတ်ဆက်ပေးခြင်း။
     * **Staff Monochrome `JoinPinBadge`:** `qr_menu` module ဖွင့်ထားချိန်တွင် Authorized staff (`owner`, `manager`, `cashier`, `waiter`) များသာ မြင်ရသော Tap-to-copy PIN badge (`@/lib/clipboard`) ထည့်သွင်းပေးခြင်း (Unauthenticated guests & KDS များအား လုံးဝမပြပါ)။

---

## 7.4 Quantitative Delivery Results

| Metric | Outcome | Verification Method |
| :--- | :--- | :--- |
| **Feature Suites Added & Passing** | 146+ targeted feature tests (`TableTransferTest`: 9 tests / 296 assertions; `License`: 30 tests / 381 assertions) | `php artisan test` (PHPUnit 12) |
| **Frontend Static Hygiene** | 0 TypeScript errors, 0 errors/warnings across 13 new/modified files, clean Vite build | `bun run types:check`, `bunx vp check`, `bun run build` |
| **Backend Code Formatting** | 100% PSR-12 / Pint compliant | `composer lint:check` |
| **Vite Manifest Test Flakiness** | Eliminated across feature tests | Standardized `$this->withoutVite()` in test `setUp()` |
| **Pre-Existing Repo Tech Debt** | Isolated cleanly without blocking feature release | Scoped checks on modified files + tracked separate cleanup branch |

---

## 7.5 Key Engineering Takeaways

1. **Human Architecture Review Is the Highest-Leverage Step:** Agent သည် Code ရေးနှုန်းနှင့် Refactoring တွင် အလွန်မြန်ဆန်သော်လည်း Business invariants (`0` vs `null`, multi-branch lock scope, cross-channel WebSocket leakage) ကို **2-minute `/plan` review** တွင် Developer က ကြိုတင်ထောက်ပြပေးခြင်းက အကြီးမားဆုံး တန်ဖိုးဖြစ်သည်။
2. **Real-World Manual Smoke Testing Complements Unit Tests:** Automated tests 100% Pass ဖြစ်နေချိန်မှာပင် *"ဧည့်သည်က ဘယ် Join PIN နဲ့ ဝင်မှာလဲ?"* ကဲ့သို့သော Real-world FOH UX မေးခွန်းများက Product ကို Prototype အဆင့်မှ Market-ready Enterprise Software အဆင့်သို့ မြှင့်တင်ပေးသည်။
3. **Disciplined Phase Boundaries Prevent Context Collapse:** Feature ကြီးတိုင်းကို Core → Enforcement → UI/Docs ဟု ခွဲ၍ Phase တိုင်းကြား `/clear` + Commit လုပ်သွားခြင်းဖြင့် Large codebase (200+ files) ပေါ်တွင်ပင် Agent ၏ တိကျမှုကို အစမှအဆုံး ထိန်းသိမ်းနိုင်ခဲ့သည်။

---

[← Previous: Anti-Patterns & Publishing](./06-antipatterns-and-publishing.md) | [Back to README](../README.md)