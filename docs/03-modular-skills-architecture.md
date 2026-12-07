# Chapter 03: Modular Skills Architecture (`.agents/skills/`)

[← Previous: Project Brain (`GEMINI.md`)](./02-project-brain-gemini-md.md) | [Next: 4-Step Workflow →](./04-four-step-engineering-workflow.md)

---

## 3.1 Progressive Disclosure Pattern

Project ကြီးလာသည်နှင့်အမျှ စည်းကမ်းချက်အားလုံးကို `GEMINI.md` တစ်ဖိုင်တည်းထဲ စုပြုံထည့်ပါက Agent ၏ Context window ဝန်ပိလာပြီး အရေးကြီးသော စည်းမျဉ်းများကို ကျော်ဖတ်မိ (Instruction Dilution) တတ်သည်။

ဖြေရှင်းနည်းမှာ **Progressive Disclosure** — ဆိုလိုသည်မှာ-
* **`GEMINI.md` (Always Loaded):** Project တစ်ခုလုံးနှင့်သက်ဆိုင်သော Global laws များသာ ထားပါ။
* **`.agents/skills/<skill-name>/SKILL.md` (On-Demand Loaded):** သက်ဆိုင်ရာ Task (ဥပမာ Feature အသစ်ဆောက်ခြင်း၊ Security Audit လုပ်ခြင်း၊ Migration ရေးခြင်း) ဝင်လာမှသာ Agent က ဖတ်ယူမည့် Specialized Checklists များကို ခွဲထားပါ။

```text
.agents/
└── skills/
    ├── feature-builder/
    │   └── SKILL.md          # End-to-end CRUD/Domain feature checklist
    ├── security-auditor/
    │   └── SKILL.md          # IDOR, RBAC, Race-condition audit checklist
    └── ui-monochrome/
        └── SKILL.md          # shadcn/ui layout, modal, table, i18n checklist
```

---

## 3.2 Anatomy of a Production `SKILL.md`

ကောင်းမွန်သော `SKILL.md` တစ်ခုတွင် အပိုင်း ၃ ပိုင်း ပါဝင်ရမည်—
1. **Trigger Scope:** ဘယ်အချိန်မှာ ဒီ Skill ကို သုံးရမလဲ။
2. **Step-by-Step Blueprint:** ဖိုင်တည်ဆောက်မှု အစီအစဉ်နှင့် Naming conventions။
3. **Definition of Done (DoD):** မပြီးမချင်း မကျော်ရမည့် Verification checklist။

### Concrete Example: `.agents/skills/feature-builder/SKILL.md`

```markdown
# Skill: Feature Builder

## When to Use
Invoke this skill whenever implementing a new domain feature, module, or stateful workflow across backend and frontend.

## Architectural Checklist
1. **Schema & Models**
   - Use explicit `$fillable` (never `$guarded = []`).
   - Add composite indexes on `(shop_id, status, created_at)` for filtered tables.
   - Use PHP Enums for all status columns.

2. **Service Layer (`app/Services/`)**
   - Encapsulate all multi-row writes inside `DB::transaction()`.
   - Acquire `lockForUpdate()` in deterministic ascending ID order to prevent deadlocks.
   - Emit Reverb/domain events strictly AFTER the transaction commits.

3. **HTTP Layer**
   - Create dedicated FormRequests using `ResolvesActiveShop`.
   - Enforce `ensureBranchMutable($user, $shopId)` on all branch write endpoints.
   - Return `JsonResource` payloads; never expose internal secrets or cross-role fields.

4. **Frontend (`resources/js/pages/<domain>/`)**
   - Use Neutral Monochrome `shadcn/ui` components (`p-4`, `gap-4`, `rounded-xl`).
   - Gate disabled license modules via `useFeatureGate()` (`hasModule` / `hasAnyModule`).
   - Add bilingual EN/MM keys to `lang/en.json` and `lang/mm.json`.

5. **Testing (`tests/Feature/<Domain>/`)**
   - Write class-based PHPUnit 12 tests (`extends TestCase`, `RefreshDatabase`, `$this->withoutVite()`).
   - Always test 4 mandatory dimensions:
     1. Happy path + DB state assertions
     2. Validation errors (`422`) & edge cases
     3. Cross-shop / Cross-tenant isolation (`403` / `422`)
     4. RBAC & License entitlement boundaries (`403` / `503`)
```

---

## 3.3 When to Create a New Skill

* Prompt တစ်ခုထဲက Instruction အတူတူကို **၃ ကြိမ်နှင့်အထက်** ထပ်တလဲလဲ ရိုက်နေရပြီဆိုလျှင် ၎င်းကို Skill အဖြစ် ခွဲထုတ်သင့်ပြီ ဖြစ်သည်။
* Skill တစ်ခုချင်းစီကို **100 lines အောက်** ကျစ်ကျစ်လျစ်လျစ် ထားခြင်းဖြင့် Agent က မလွတ်တမ်း လိုက်နာနိုင်သည်။

---

[← Previous: Project Brain (`GEMINI.md`)](./02-project-brain-gemini-md.md) | [Next: 4-Step Workflow →](./04-four-step-engineering-workflow.md)