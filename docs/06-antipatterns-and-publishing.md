# Chapter 06: Common Anti-Patterns & GitHub Pages Deployment

[← Previous: Quality Gates & Git Strategy](./05-quality-gates-and-git-strategy.md) | [Back to README](../README.md)

---

## 6.1 Top 6 Agentic Engineering Anti-Patterns & Fixes

| # | Anti-Pattern | Failure Mode | Production Fix |
| :--- | :--- | :--- | :--- |
| **1** | **Mega-Prompting** (Backend + Frontend + Docs တစ်ခါတည်းခိုင်းခြင်း) | Context exhaustion, skipped edge cases, half-finished tests | Split into 2–3 focused Phases with `/clear` and commits in between |
| **2** | **Blind Approval** (`/plan` မဖတ်ဘဲ တန်း Approve ပေးခြင်း) | Hidden race conditions, legacy fallbacks opening security holes | Always review locking order, fail-closed defaults, and role scoping before approval |
| **3** | **Silencing Errors with Fallbacks** (Test မကျအောင် permissive fallback ထည့်ခြင်း) | Malformed/legacy tokens silently granted admin/enterprise access | Enforce strict fail-closed validation and update test helpers/seeders cleanly |
| **4** | **Stale `GEMINI.md`** | Agent writes deprecated patterns or wrong file paths | Update `GEMINI.md` as part of every feature's final phase |
| **5** | **Skipping Browser Smoke Tests** | Unit tests pass with mocked Vite, but real modal focus-trap or Echo event breaks | Always run a 2-minute real browser multi-role smoke test before merging to `main` |
| **6** | **Dirty Git Working Tree** | Impossible to distinguish human edits from agent regressions | Commit or stash before starting any new agent task |

---

## 6.2 Publishing This Guide on GitHub Pages

ဤ Repository ကို **GitHub Pages** ပေါ်တွင် Professional Documentation Website တစ်ခုအဖြစ် ၅ မိနစ်အတွင်း Live တင်ရန် အောက်ပါအဆင့်များအတိုင်း လုပ်ဆောင်ပါ။

### Option A: Zero-Build GitHub Pages (Jekyll — Fastest & Native)

1. Repository Root တွင် `_config.yml` ဖိုင်ဖန်တီးပါ (အောက်ပါ Chapter 8 တွင် ပေးထားသည်)။
2. ဖိုင်အားလုံးကို GitHub Repository အသစ်တစ်ခုဆီ Push တင်ပါ-
   ```bash
   git init
   git add -A
   git commit -m "docs: publish antigravity agentic engineering developer guide"
   git branch -M main
   git remote add origin [https://github.com/](https://github.com/)<your-username>/antigravity-agentic-engineering-guide.git
   git push -u origin main
   ```
3. GitHub Repository ၏ **Settings → Pages** သို့ သွားပါ-
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` / `/ (root)` → **Save** နှိပ်ပါ။
4. ၁–၂ မိနစ်အကြာတွင် `https://<your-username>.github.io/antigravity-agentic-engineering-guide/` ၌ Live ကြည့်ရှုနိုင်ပါပြီ။

---

### Option B: Modern Interactive Docs Site with Docsify (Sidebar + Search + Mermaid Support)

Jekyll ထက်ပိုလှပြီး Left Sidebar, Instant Search နှင့် Mermaid diagram များ ချက်ချင်းပေါ်စေချင်ပါက Root တွင် `index.html`, `_sidebar.md`, `.nojekyll` ၃ ဖိုင် ထည့်ရုံဖြင့် Build step လုံးဝမလိုဘဲ GitHub Pages ပေါ် Live တင်နိုင်ပါသည်။

*(လိုအပ်သော ဖိုင်များကို အောက်တွင် တစ်ခါတည်း ထည့်ပေးထားပါသည်။)*

---

[← Previous: Quality Gates & Git Strategy](./05-quality-gates-and-git-strategy.md) | [Back to README](../README.md)