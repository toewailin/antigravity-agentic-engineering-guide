# Chapter 01: Methodology & Workspace Setup

[← Back to README](../README.md) | [Next: Project Brain (`GEMINI.md`) →](./02-project-brain-gemini-md.md)

---

## 1.1 From Prompt-Coding to Agentic Engineering

သာမန် Chat-based coding နှင့် Agentic Engineering အကြား အဓိကကွာခြားချက်မှာ **Developer ၏ အခန်းကဏ္ဍ** ဖြစ်သည်။

| Dimension | Ad-hoc Prompt Coding | Structured Agentic Engineering (Antigravity) |
| :--- | :--- | :--- |
| **Context Source** | Chat history ထဲတွင် အကြိမ်ကြိမ် ပြန်ရှင်းပြရသည် | Root `GEMINI.md` + On-demand `.agents/skills/` |
| **Execution Style** | Code တိုက်ရိုက်ရေးခိုင်းပြီး Error တက်မှ လိုက်ပြင်သည် | Inspect → `/plan` → Human Approval → Phase Execution |
| **Verification** | မျက်စိဖြင့်သာ စစ်ဆေးသည် | Automated Lint + Type Check + Static Analysis + Unit/Feature Tests |
| **Blast Radius** | ဖိုင်ပေါင်းများစွာ တစ်ပြိုင်နက် ပျက်စီးနိုင်သည် | Feature Branch + Atomic Phase Commits |
| **Developer Role** | Copy-Paste Operator | Software Architect & Code Reviewer |

### Core Design Principles
1. **Specification Before Implementation:** Code တစ်ကြောင်းမျှ မပြင်မီ Agent သည် သက်ဆိုင်ရာ Codebase ကို အရင်ဖတ်ပြီး Written Plan တင်ပြရမည်။
2. **Bounded Context Sessions:** Phase တစ်ခုပြီးတိုင်း `/clear` ဖြင့် Session အသစ်ဖွင့်ခြင်းဖြင့် Hallucination နှင့် Token bloat ကို တားဆီးရမည်။
3. **Deterministic Quality Gates:** Agent ၏ "Done" ဟူသော စကားကို မယုံဘဲ Compiler, Static Analyzer နှင့် Test Suite ၏ Exit Code `0` ကိုသာ အတည်ပြုချက်အဖြစ် ယူရမည်။

---

## 1.2 Workspace Integration Checklist

Antigravity App ကို Project တစ်ခုနှင့် စတင်ချိတ်ဆက်သည့်အခါ အောက်ပါအဆင့် ၄ ဆင့်ကို အရင်ဆောင်ရွက်ပါ။

### Step 1: Open the Canonical Project Root
* Sub-folder တစ်ခုတည်းကို မဖွင့်ဘဲ `composer.json` / `package.json` / `.git` ရှိသော **Repository Root Directory** ကို Workspace အဖြစ် ဖွင့်ပါ။
* Local runtime tools (`php`, `composer`, `bun`, `git`) များသည် System `PATH` ထဲတွင် ရှိနေကြောင်း Terminal မှ စစ်ဆေးပါ။

```bash
php -v
composer -V
bun -v
git status
```

### Step 2: Establish a Clean Git Baseline
Agent သည် ဖိုင်အများအပြားကို တစ်ပြိုင်နက် ပြင်ဆင်နိုင်သောကြောင့် Git သည် သင့်အတွက် အရေးကြီးဆုံး Safety Net ဖြစ်သည်။

```bash
# Always verify clean working tree before invoking agent
git status

# Never execute agent feature work directly on main
git checkout -b feat/initial-agent-setup
```

### Step 3: Define Noise Exclusion Boundaries
Agent သည် Generated files နှင့် Third-party dependencies များကို ဖတ်မိပါက Context window ချက်ချင်းပြည့်သွားပြီး Rate limit ထိခြင်းနှင့် မှားယွင်းသော Pattern များ ကူးယူမိခြင်း ဖြစ်တတ်သည်။ အောက်ပါ Path များကို Skip လုပ်ရန် `GEMINI.md` တွင် အတိအလင်း သတ်မှတ်ထားပါ—

| Excluded Glob Pattern | Reason for Exclusion |
| :--- | :--- |
| `vendor/**` | Composer third-party packages (massive token noise) |
| `node_modules/**` | JS/TS dependencies |
| `public/build/**`, `dist/**`, `.next/**` | Compiled production bundles |
| `resources/js/actions/**`, `resources/js/routes/**` | Auto-generated typed route helpers (regenerate via CLI only) |
| `storage/logs/**`, `*.log` | Runtime logs with stale stack traces |
| `.env`, `.env.*`, `storage/framework/.sys_clk.dat` | Secrets and local machine runtime state |

### Step 4: Verify Automated Verification Scripts
Agent ကို Loop-fix ခိုင်းနိုင်ရန် `composer.json` နှင့် `package.json` ထဲတွင် Standardized scripts များ ကြိုတင်ထည့်သွင်းထားပါ။

```json
// Example composer.json scripts
{
  "scripts": {
    "lint:check": "pint --parallel --test",
    "lint:fix": "pint --parallel",
    "types:check": "phpstan analyse --memory-limit=1G"
  }
}
```

```json
// Example package.json scripts (Bun runtime)
{
  "scripts": {
    "check": "tsc --noEmit && biome check .",
    "build": "vite build"
  }
}
```

---

[← Back to README](../README.md) | [Next: Project Brain (`GEMINI.md`) →](./02-project-brain-gemini-md.md)