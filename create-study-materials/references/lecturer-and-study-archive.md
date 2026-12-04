# Lecturer & Study Archive

This file stores cumulative context about the user's courses, lecturers, past exam papers, and study materials so every future `Sticky`, `Summarize`, or `Questions` generation becomes sharper and better tailored to the **exact examiner**.

> **How Gemini uses this archive:**
> 1. Always read this file alongside `references/learned-preferences.md` at the start of any task.
> 2. When a user provides new lecture notes or past exam questions, compare them against existing lecturer patterns below.
> 3. After identifying recurring lecturer favorites, question styles, or new subject profiles, output a concise updated entry (and `Update-Skill` patch block if requested) so the user can permanently store it here or in Gemini Memory / Saved Info.

---

## 1. Lecturer Profile Registry

*(Empty at initialization — populate automatically as past papers and lecture notes are analyzed!)*

### Template for Each Lecturer / Module
```markdown
### [Subject / Module Name] — [Lecturer Name or Identifier]
- **Last Updated:** YYYY-MM-DD
- **Source Files Analyzed:**
  - Notes: [filename / topic list]
  - Past Questions: [years / paper count]
- **Exam Format Habits:**
  - Preferred question types (e.g., MTF heavy on exceptions, SBAs heavy on initial management)
  - Recurring phrasing/trap patterns (e.g., swaps first-line vs. definitive test, tests negative-marking edge cases)
- **Lecturer's Favourite / Annually Tested Areas:**
  1. [Topic / Mechanism / Table — frequency & how asked]
  2. [Topic / Clinical Distinction — frequency & how asked]
- **Unexplored Note Areas (Predicted High-Risk Upcoming Questions):**
  - [Important note concepts not yet tested in reviewed papers]
```

---

## 2. Stored Reference Library Index

| File / Artifact | Purpose | Status |
| :--- | :--- | :--- |
| `SKILL.md` | Master skill router, model/thinking preflight, command workflows | Active (v1.0) |
| `references/sticky-note-design.md` | Complete Sticky-Note & Study Design Reference + Nano Banana Pro prompting guide | Active |
| `references/pdf-visual-design.md` | Complete Visual Design Cheat Sheet (60-30-10, 5 palettes, 4 font pairs, 7 templates) | Active |
| `references/question-blueprints.md` | MTF MCQ & SBA structural specs + high-creativity question engineering | Active |
| `references/learned-preferences.md` | User feedback history, mistake log, and active personalization overrides | Active |
| `references/lecturer-and-study-archive.md` | Cumulative course, lecture, and past-question lecturer pattern registry | Active |
| `assets/feedback-and-patch-template.md` | Standardized post-output feedback questions & skill-evolution patch format | Active |
| `assets/source-specification.md` | Original full prompt requirements & design baseline used to create this skill | Active |
