# Original Skill Specification Baseline (v1.0)

This archived specification preserves the complete design requirements used to create `create-study-materials` (`SKILL.md` and its `references/`).

---

## Core Architecture Goals
- **Platform:** Google Gemini Apps (`gemini.google.com` Customize -> Skills `.zip` package)
- **Structure:** Single unified skill driven by explicit **Command Words** (`Sticky`, `Summarize`, `Questions`), backed by shared design cheat sheets, lecturer archives, and feedback-driven learning.
- **Model & Thinking Policy (Dynamic Tier Selection):**
  - **Google AI Plus Subscription:** Use **Gemini 4 Hydrogen**, Thinking Level **High**
  - **Google AI Pro Subscription:** Use **Gemini 4 Neon**, Thinking Level **High**
  - **Accuracy Target (All Tasks):** **High**

---

## Task Summaries

### Task 1 — `Sticky`
- **Target Image Model:** Nano Banana Pro
- **Output:** High-contrast, easy-to-memorize sticky-note study **image**
- **Design Rules:** High-contrast note+ink hex pairings (`Warm Yellow #FFF59D/#1A237E`, `Soft Coral #FFCDD2/#7F0000`, `Sky Blue #BBDEFB/#0D47A1`, `Mint Green #C8E6C9/#1B5E20`, `Soft Lavender #E1BEE7/#4A148C`, `Warm Peach #FFE0B2/#3E2723`), 3 ready-to-use palettes (*High-Recall Study Set*, *Low-Fatigue Pastel Set*, *Traffic-Light Review Set*), max 4–5 colors, no neon-on-neon (bold black 0.5/0.7mm if neon), Von Restorff 90/10 keyword accent, spatial grouping, 4 font pairs (max 2 per board), 3-level size hierarchy, 3–5 words per sticky-note line, 6 layout templates (max 2–3 per image).

### Task 2 — `Summarize`
- **Output:** Finalized downloadable **PDF** study guide
- **Analytical Pipeline:**
  1. Study the source file and classify into **Theory, Content, Practical, Clinical, and Principles**.
  2. Study past exam question file(s).
  3. Compare both sides (notes vs. questions) to extract:
     - **High-yield exam points**
     - **High-yield clinical points**
     - **Important facts & how they can be asked in exam questions**
     - **Most preferable areas of the lecturer** (assuming the same lecturer writes questions every year with recurring favorite areas).
- **Design Rules:** 60–30–10 color rule, 5 palettes (*Midnight & Coral*, *Forest & Gold*, *Cobalt & Amber*, *Espresso & Terracotta*, *Charcoal & Teal*), 4 font pairs (max 2 per PDF), typography rules (10.5–11pt body, 13–15pt subheadings, 18–22pt titles, 1.4–1.5 line spacing, left-align everything), 7 curated PDF templates, 3-step formula (*Mood -> 2 Fonts -> 60-30-10*).

### Task 3 — `Questions`
- **Creativity:** Very High
- **Output:** Exam-grade **MCQ (MTF: 1 stem + 5 independent True/False statements, negative-marking compatible)** and/or **SBA (clinical/applied vignette + lead-in + 5 plausible options, 1 single best answer, no negative marking)** with spoiler-free layout followed by deep explanations.

### Additional Continuous Improvement Requirements
- Preserve every reference file used to build the skill inside the skill package.
- Reuse stored files, past lecturer patterns, and logged feedback to customize future generations.
- Ask for user feedback after outputs, log mistakes, and deliver improved future iterations.
