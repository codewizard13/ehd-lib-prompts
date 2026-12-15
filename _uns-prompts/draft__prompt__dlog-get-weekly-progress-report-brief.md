<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Additionally, the prompt should:

- Add a section for sensitive information (e.g., any passwords, login details, PGP keys, software license numbers, etc.). All sensitive information tasks/notes should appear there

```
Create a 1-page executive-style weekly progress report from 1+ daily journal/log entries using this EXACT format:

# 🧾 My End‑of‑Week Briefing (Jan 1–2, 2026)

> 💡 Simplified for rapid review: Compressed detailed logs into scannable executive briefing format.

## 🧠 Overview (2-3 bullets max)
- High-level "so what" outcomes (impact > process)
- Key momentum restored/restarted  
- Major areas advanced

## 🌟 Highlights

### 🟢 Completed  
- [Done] Specific task/outcome (tight, 1 line)  
- [Done] Specific repo renamed: `old` → `new`  
- [Done] Milestone/feature shipped + shared

### 🚀 Started  
- [In‑Progress] New system/process planning  
- [In‑Progress] Portfolio section design

### 📈 Made Progress  
- [In‑Progress] Job hunt pipeline expansion  
- [In‑Progress] Ongoing hygiene/maintenance

### ⏸️ Temporarily Paused  
- [Paused] Client outreach pending reply

### 🚫 Blocked / Risks  
- [Blocked] Action pending external dependency

## 🔐 Sensitive Information
- [SECURE] Passwords, login details, PGP keys, license numbers, API tokens
- [SECURE] Any credentials or sensitive notes from logs → here only

## 🔜 Next Steps (4 bullets max)
- Finish X, continue Y  
- Launch Z, document W  
- Re-engage client A  
- Monitor dependency B

## 📂 References (Files/Folders Touched)
**Renamed:** `old/` → `new/`  
**Modified:** `repo/` – README, structure  
**Deleted:** `_sb/` junk files

CONSTRAINTS:
- Extract ONLY from provided journal timestamps/notes  
- Use [Done/In‑Progress/Paused/Blocked] status tags  
- ALL sensitive info (passwords, logins, PGP keys, licenses, tokens) → 🔐 Sensitive Information section ONLY
- 1-line bullets only (no paragraphs)  
- Preserve technical specificity (repo names, PRs, file paths)  
- NO tools, NO external info, scan logs chronologically  
- Dates from logs only (week range in title)  
```

**Usage:** Paste your daily logs after this prompt. All sensitive data auto-routes to the 🔐 section.

