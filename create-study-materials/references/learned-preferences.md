# Learned Preferences, Mistakes Log & Personalization Rules

Gemini reads this file **before every generation** (`Sticky`, `Summarize`, `Questions`) so past mistakes are never repeated and user preferences compound across versions.

> **Persistence Note for Gemini Web App (`gemini.google.com`):**
> Because uploaded skill ZIPs are read-only during a web chat, Gemini applies two layers together:
> 1. **Immediate & Cross-Chat Memory:** Ask for feedback after every output, convert corrections into crisp rule statements, and store them in **Gemini Memory / Saved Info** (when enabled) or provide a 1-line `Save Info` rule for the user to pin.
> 2. **Versioned Skill Evolution (`Update-Skill`):** Whenever significant rules accumulate, generate an updated `learned-preferences.md` block (or full updated file) so the user can drop it into their skill folder and re-upload an improved version (`v1.1`, `v1.2`, ...).

---

## 1. Active Global Preferences (Baseline Defaults)

- **Subscription & Reasoning Tier Rule:**
  - *Google AI Plus* -> **Gemini 4 Hydrogen** with **Thinking Level: High**
  - *Google AI Pro* -> **Gemini 4 Neon** with **Thinking Level: High**
- **Sticky (`Sticky`) Defaults:**
  - Target image model: **Nano Banana Pro**
  - Default palette: **High-Recall Study Set** (`#FFF59D`, `#FFCDD2`, `#BBDEFB`, `#C8E6C9`) unless the user requests *Low-Fatigue Pastel* or *Traffic-Light Review*.
  - Default fonts: **Clean Modern** (Montserrat/Poppins Bold + Inter/Open Sans Regular), or **Technical / Formula** (IBM Plex Sans + IBM Plex Mono) when formulas/dosing/equations dominate.
  - Strict text budget: `3–5 words per line` on sticky notes to guarantee crystal-clear Nano Banana Pro rendering.
- **Summarize (`Summarize`) Defaults:**
  - Default PDF template: **Study Guide / Cheat Sheet** (*Cobalt & Amber + Tech & Data*) for general/basic science; **SOP / Checklist Manual** (*Charcoal & Teal + Tech & Data*) when predominantly clinical/practical.
  - Always tag content using all 5 pillars: **Theory, Content, Practical, Clinical, Principles**.
  - Always compare Notes vs. Past Questions to extract **Lecturer's Favourite Areas** and **"How They Can Ask It"** angles.
- **Questions (`Questions`) Defaults:**
  - If user specifies `MCQ` or `MTF`, generate MTF (1 stem + 5 independent T/F statements).
  - If user specifies `SBA`, generate SBA (creative vignette + lead-in + 5 plausible options).
  - If user only says `Questions` without specifying format/count, generate **5 Creative SBAs + 5 Creative MTF MCQs**, with answers and explanations strictly separated below a divider.

---

## 2. Mistake & Lesson Log (Do Not Repeat)

*(Append entries here whenever feedback reveals a mistake, text-rendering issue, layout flaw, or mismatch with lecturer style.)*

```markdown
- **[YYYY-MM-DD] [Command: Sticky | Summarize | Questions] — Issue:** <what went wrong>
  **Fix / Permanent Rule:** <exact rule to apply on all future runs>
```

---

## 3. User Style & Difficulty Overrides

*(Add confirmed preferences from user feedback here, e.g., preferred PDF color palette, favorite sticky-note density, question difficulty level, specific medical/university syllabus conventions.)*

- *(None recorded yet — awaiting first feedback cycle!)*
