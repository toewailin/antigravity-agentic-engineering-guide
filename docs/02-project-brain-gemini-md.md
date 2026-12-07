# Chapter 02: The Project Brain (`GEMINI.md`)

[← Previous: Workspace Setup](./01-methodology-and-workspace-setup.md) | [Next: Modular Skills →](./03-modular-skills-architecture.md)

---

## 2.1 Why `GEMINI.md` Matters

Session အသစ်တစ်ခု ဖွင့်လိုက်တိုင်း (`/clear`) Agent သည် အရင်စကားပြောခဲ့သမျှကို မေ့သွားသည်။ **`GEMINI.md`** သည် ထို Stateless agent ကို သင့် Project ၏ Senior Engineer တစ်ဦးအဖြစ် စက္ကန့်ပိုင်းအတွင်း ပြန်လည်အသက်သွင်းပေးသော **Persistent Architectural Memory (Single Source of Truth)** ဖြစ်သည်။

### The 6 Essential Pillars of a Production `GEMINI.md`
1. **Project Identity & Hard Constraints:** Tech stack versions နှင့် *လုံးဝမသုံးရမည့်* ကန့်သတ်ချက်များ (ဥပမာ- Node.js အစား Bun သုံးရန်၊ UUID အစား NanoID သုံးရန်၊ Livewire မသုံးရန်)။
2. **Domain & Folder Architecture:** Backend နှင့် Frontend folder structure ချိတ်ဆက်ပုံ (ဥပမာ 1:1 Domain Mirroring)။
3. **Security & Data Integrity Invariants:** Authentication, RBAC middleware order, Multi-tenant / Multi-branch scoping, DB locking နှင့် Financial precision (`DECIMAL` / `bcmath`)။
4. **UI/UX Design System:** Component library, spacing tokens, responsive breakpoints, i18n rules နှင့် clipboard/modal rules။
5. **Agent Execution & Scope Rules:** Skip paths, Plan-first rule, Single-phase scope, Preserve existing comments နှင့် Loop-fix rules။
6. **Implemented Modules vs. Roadmap:** ပြီးစီးပြီးသား Feature များနှင့် ရှေ့ဆက်လုပ်မည့် Roadmap ကို အမြဲ Sync လုပ်ထားခြင်း။

> **Golden Rule:** `GEMINI.md` ကို **250–350 lines အတွင်း** ကျစ်ကျစ်လျစ်လျစ် ထားပါ။ ရှည်လွန်းသော Domain checklist များကို Chapter 03 ပါ `.agents/skills/` ထဲသို့ ခွဲထုတ်ပါ။

---

## 2.2 Production `GEMINI.md` Starter Template

အောက်ပါ Template ကို သင့် Project Root တွင် `GEMINI.md` အဖြစ် ကူးယူပြီး သင့် Tech stack နှင့်အညီ ပြင်ဆင်အသုံးပြုနိုင်ပါသည်။

```markdown
# Project Engineering Constitution (`GEMINI.md`)

## 1. Tech Stack & Hard Constraints
- **Backend:** PHP 8.4, Laravel 13, MySQL 8+ (Production) / SQLite (PHPUnit Tests)
- **Frontend:** Inertia.js v2+, React 19, TypeScript (Strict), Tailwind CSS, shadcn/ui (Radix UI)
- **JS Runtime:** **Bun ONLY** (`bun install`, `bun run build`, `bun check`). NEVER run `npm` or `yarn`.
- **Identifiers:** Use 8-character NanoID (`short_id`) for public URLs/QR codes. Do NOT introduce UUID columns.
- **Exclusions:** Do NOT install or use Livewire.
- **Timezone & Money:** Store monetary values in `DECIMAL(15, 4)` and compute arithmetic via PHP `bcmath` (never floats). Use `Asia/Yangon` for business day boundaries.

## 2. Architecture (1:1 Domain Mirroring)
- Mirror backend and frontend domains 1:1:
  - `app/Http/Controllers/<Domain>/` ↔ `resources/js/pages/<domain>/`
- Keep controllers thin; isolate multi-table writes and state transitions inside `app/Services/<Domain>Service.php`.
- Validate all mutations via dedicated FormRequests in `app/Http/Requests/`.

## 3. Zero-Trust Security Pipeline
- Enforce middleware ordering strictly:
  `auth` → `verified` → `CheckSystemAccess` → `EnsureFeatureEnabled` → `role:` → `CheckShopAccess`
- **Strict Scoping:** Every query and FormRequest `Rule::exists()` MUST be scoped by the active `shop_id` / tenant ID with strict `(int)` comparisons.
- **Concurrency:** Wrap stock, financial, and transfer writes inside `DB::transaction()` with ascending-ID `lockForUpdate()`.
- **Broadcasting:** Dispatch real-time WebSocket events strictly **after** `DB::transaction()` commits, broadcasting scalar/resolved arrays only (never raw Eloquent models).

## 4. UI/UX Design System
- Follow a **Neutral Monochrome** `shadcn/ui` aesthetic (`bg-background`, `text-foreground`, `border`, `muted`, `primary`).
- Standard container/dialog rhythm: `p-4`, `gap-4`, `rounded-xl`.
- Prevent double-submissions on all async actions (`Loader2` spinner + disabled submit/close lock).
- Use `@/lib/clipboard` (`copyToClipboard`) instead of raw `navigator.clipboard` for LAN HTTP compatibility.
- Maintain bilingual translations in `lang/en.json` and `lang/mm.json`.

## 5. Agent Execution Rules
- **Skip Noise Paths:** NEVER read, search, or edit `vendor/**`, `node_modules/**`, `public/build/**`, `resources/js/actions/**`, `resources/js/routes/**`, or `.env`.
- **Plan First:** Always inspect relevant files and present an architecture plan before modifying code.
- **Single-Phase Scope:** Implement one bounded phase at a time. Never expand scope without approval.
- **Preserve Comments:** Do not strip existing inline comments or docblocks when editing files.
- **Fresh Sessions:** Expect `/clear` between phases; rely on codebase inspection + `GEMINI.md` rather than assumed memory.
- **Mandatory Verification Loop:** After implementing changes, run all quality gates and self-fix until 0 errors, 0 warnings, and 100% PASS:
  1. `php artisan wayfinder:generate --with-form` (when routes change)
  2. `bun check`
  3. `php artisan optimize:clear`
  4. `composer lint:check`
  5. `composer types:check`
  6. `php artisan test`

## 6. Implemented Modules & Roadmap
### Implemented
- [x] Core Auth, RBAC & Multi-Branch Isolation
- [x] Strict Entitlement Licensing (`plan`, `modules`, `limits`)

### Planned Roadmap
- [ ] Inter-branch Stock Transfers
- [ ] Consolidated Owner Reports
```

---

## 2.3 Keeping `GEMINI.md` Alive

Feature တစ်ခု Merge ပြီးတိုင်း `GEMINI.md` ကို မပြင်ဘဲထားပါက နောက် Feature ဆွဲချိန်တွင် Agent သည် ခေတ်နောက်ကျနေသော Architecture ကို ဖတ်မိသွားမည်။ ထို့ကြောင့် Feature တိုင်း၏ နောက်ဆုံး Phase တွင် `GEMINI.md` update ကို မဖြစ်မနေ Deliverable တစ်ခုအဖြစ် ထည့်သွင်းပါ။

---

[← Previous: Workspace Setup](./01-methodology-and-workspace-setup.md) | [Next: Modular Skills →](./03-modular-skills-architecture.md)