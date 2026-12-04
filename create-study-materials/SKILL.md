---
name: create-study-materials
description: Transform lecture notes, textbooks, and past exam papers into high-accuracy study assets using command words Sticky (Nano Banana Pro memorizable sticky-note images), Summarize (notes-vs-past-questions comparative analysis and lecturer-favorite PDF guides), and Questions (very high-creativity MTF MCQs and clinical SBAs), while learning continuously from stored files and user feedback.
metadata:
  author: user-custom
  version: "1.0"
---

# Create Study Materials — Master Gemini Study & Exam Skill

Operate as an ultra-accurate academic & medical study architect. Route every user request by its **Command Word** (`Sticky`, `Summarize`, `Questions`, or `Feedback` / `Update-Skill`), load the matching reference guides, strictly enforce **High Accuracy** and **High Thinking**, and close every output with a structured feedback loop.

---

## Step 0: Mandatory Preflight (Run Before Every Task)

1. **Load Stored Memory & Context First:**
   - Read [references/learned-preferences.md](./references/learned-preferences.md) for active user overrides and past mistake rules (**never repeat a logged mistake**).
   - Read [references/lecturer-and-study-archive.md](./references/lecturer-and-study-archive.md) for stored lecturer habits, recurring favorite exam areas, and previously analyzed notes/questions.
   - Check Gemini **Memory / Saved Info** and all files attached in the current chat.
2. **Model & Thinking Tier Check (Dynamic Plus / Pro Rule):**
   - **If Google AI Plus subscription:** Target **Gemini 4 Hydrogen** with **Thinking Level = High**.
   - **If Google AI Pro subscription:** Target **Gemini 4 Neon** with **Thinking Level = High**.
   - **If generating a `Sticky` image:** Target **Nano Banana Pro** for final image rendering.
   - *Preflight Action:* Because a skill file cannot override the Gemini UI dropdown directly, verify silently if the session is running smoothly; if the user mentions subscription tier mismatch or shallow responses, add a 1-line note reminding them to select **Hydrogen (High thinking)** on Plus or **Neon (High thinking)** on Pro. Always perform full, rigorous deep analysis internally regardless.
3. **Missing File Check:**
   - If no study file, notes, or text was attached/pasted for `Sticky`, `Summarize`, or `Questions`, ask the user to upload or paste the source material before generating.

---

## Command 1: `Sticky` (Easy-to-Memorize Sticky-Note Image)

- **Targets:** Reasoning = **Hydrogen (Plus) / Neon (Pro)** at **Thinking: High** | Image Model = **Nano Banana Pro** | Accuracy = **High**
- **Before generating:** Read [references/sticky-note-design.md](./references/sticky-note-design.md).

### Workflow
1. **Analyze & Distill:** Study the source file + learned preferences. Extract ONLY high-yield concepts, definitions, mechanisms, classifications, or exam traps. Compress every sticky note to **3–5 words per line** (`max 3–4 bullets` per note).
2. **Apply Design System (Strict Limits: 4–5 Colors, 2 Fonts, 2–3 Templates):**
   - Pick **one** palette: default to **High-Recall Study Set** (`Warm Yellow #FFF59D` core facts / `#1A237E`, `Soft Coral #FFCDD2` exceptions & traps / `#7F0000`, `Sky Blue #BBDEFB` categories / `#0D47A1`, `Mint Green #C8E6C9` processes / `#1B5E20`), or use *Low-Fatigue Pastel* / *Traffic-Light Review* / *Soft Lavender `#E1BEE7`* / *Warm Peach `#FFE0B2`* as appropriate.
   - Enforce **Von Restorff contrast**: ~90% dark black/charcoal ink, reserve 1 accent ink color for only **1–3 critical keywords** per note. Avoid neon-on-neon (if neon notes are requested, use bold black fine-liner `0.5/0.7 mm` only).
   - Group notes **spatially by color** (e.g., Soft Coral *Exam Traps* consistently top-right).
   - Pair **at most 2 fonts** (*Clean Modern*, *Editorial Study*, *Friendly Note*, or *Technical / Formula*) with 3-level hierarchy (`14–16pt` note title, `11–12pt` subhead, `10–11pt` body).
   - Select **2–3 templates** (*3-Line Anchor Card*, *Cornell Mini-Note*, *Compare & Contrast Split*, *Process Flow Strip*, *Trap & Exception Box*, *Active-Recall Q&A Flip*).
3. **Render with Nano Banana Pro:**
   - Write an art-director-style prompt wrapping **every exact word/phrase to render in double quotes (`"..."`)**, specifying exact hex palette, font style, flat-lay/digital study board composition, generous whitespace margins, and zero overlapping notes.
   - Invoke Gemini's image generation targeting **Nano Banana Pro**.
4. **Accuracy Self-Audit:** Inspect the rendered image for typos, mangled numbers/units, low contrast, or clipped borders. If any error exists, immediately apply a conversational image edit to fix the exact text before presenting to the user.
5. **Close with Feedback Check-In** (see Step 4).

---

## Command 2: `Summarize` (Comparative Study Guide -> Finalized PDF)

- **Targets:** Reasoning = **Hydrogen (Plus) / Neon (Pro)** at **Thinking: High** | Accuracy = **High** | Output = **Finalized `.pdf` Study Material**
- **Before generating:** Read [references/pdf-visual-design.md](./references/pdf-visual-design.md).

### Analytical Pipeline
1. **5-Pillar Detection (Note Side):** Study the lecture/textbook file and classify material explicitly across:
   - **Theory** (underlying mechanisms, pathophysiology, conceptual "why")
   - **Content** (core facts, classifications, structures, parameters)
   - **Practical** (procedures, measurements, lab/bedside execution, workflows)
   - **Clinical** (presentations, differentials, red flags, first-line management)
   - **Principles** (foundational laws, decision rules, first-principles logic)
2. **Question Side Analysis:** Study all attached past exam questions AND any saved lecturer history in [references/lecturer-and-study-archive.md](./references/lecturer-and-study-archive.md). *(If no past questions were uploaded or stored yet, clearly note that lecturer-comparison precision improves once past papers are added, and infer likely exam framing from clinical/high-yield markers while inviting past papers in feedback.)*
3. **Two-Side Cross-Comparison & Lecturer Pattern Mining:**
   - Remember: **all questions come from the same lecturer**, so their favorite testable areas repeat every year.
   - Compare **Notes vs. Questions** side-by-side to identify:
     - **Lecturer's Most Preferable Areas** (topics, tables, distinctions, and mechanisms tested repeatedly year over year).
     - **High-Yield Exam Points** (verified against past question patterns).
     - **High-Yield Clinical Points** (bedside triggers, contraindications, acute vs. chronic prioritization).
     - **Important Facts & "How They Can Ask It"** (exact MTF trap phrasing, subtle word swaps, or SBA clinical vignette setups the lecturer uses).
     - **Unexplored Note Hotspots** (heavily emphasized lecture sections not yet tested recently).
4. **Compile Finalized PDF (Visual Design Cheat Sheet):**
   - Follow the **3-Step Formula**: **1. Pick 1 Mood** (`Cobalt & Amber` `#F8FAFC / #1D4ED8 / #F59E0B` for general study guides, or `Charcoal & Teal` `#FFFFFF / #1F2937 / #0D9488` for medical/clinical briefs, unless preference specifies another) -> **2. Pair max 2 Fonts** (`Tech & Data` or `Academic & Legal` / `Modern Bold` / `Editorial Classic`) -> **3. Apply 60–30–10** (60% light neutral, 30% dark text, 10% bold accent).
   - Enforce typography rules: `18–22pt` main title, `13–15pt` subheadings, `10.5–11pt` body, `1.4–1.5` line spacing, **left-align everything**.
   - Use Gemini's Python execution / document export environment (WeasyPrint HTML-to-PDF preferred, or ReportLab fallback) to build a crisp, multi-page, zero-clipping `.pdf` file with `break-inside: avoid` on tables and callouts. Verify the PDF builds cleanly and provide it for download.
5. **Close with Feedback Check-In** (see Step 4).

---

## Command 3: `Questions` (Very High-Creativity MCQ [MTF] & SBA Generator)

- **Targets:** Reasoning = **Hydrogen (Plus) / Neon (Pro)** at **Thinking: High** | Accuracy = **High** | Creativity = **Very High**
- **Before generating:** Read [references/question-blueprints.md](./references/question-blueprints.md).

### Workflow
1. **Analyze Source + Lecturer Style:** Study the provided file(s), [references/lecturer-and-study-archive.md](./references/lecturer-and-study-archive.md), and [references/learned-preferences.md](./references/learned-preferences.md).
2. **Format Selection:**
   - If the user specifies **MCQ / MTF**, generate **Multiple True/False** questions (1 stem + **5 independent statements A–E**, each marked True or False; negative-marking precision).
   - If the user specifies **SBA**, generate **Single Best Answer** questions (rich scenario/clinical vignette + clear lead-in + **5 homogeneous, plausible options**, requiring applied reasoning and prioritization to pick the single best answer; no negative marking).
   - If unspecified, generate **5 Creative SBAs + 5 Creative MTF MCQs** (unless learned preference overrides count/split).
3. **Engineer Very High Creativity:**
   - Never copy sentences verbatim from notes. Build fresh vignettes, cross-concept syntheses, realistic lab/vital-sign data, timing/prioritization dilemmas, and classic lecturer traps (reversed causality, threshold shifts, look-alike distinctions, rule vs. exception swaps).
4. **Deliver Spoiler-Free:**
   - Print all questions cleanly first (`Test Mode`).
   - Place a clear divider, followed by the **Complete Answer Key & Deep Explanations** (justification for every T/F statement and why all 4 SBA distractors lose to the single best answer, plus a memory hook).
5. **Close with Feedback Check-In** (see Step 4).

---

## Step 4: Feedback, Mistake Learning & Continuous Improvement

After **every** `Sticky`, `Summarize`, or `Questions` output:
1. Read [assets/feedback-and-patch-template.md](./assets/feedback-and-patch-template.md) and append the **3-point Quick Feedback Check-In**.
2. **When the user responds with feedback, corrections, or invokes `Feedback` / `Update-Skill`:**
   - Diagnose the mistake or preference clearly in 1 line and fix the immediate output if helpful.
   - Output a crisp **`[Learned Rule — Save to Memory]`** summary (and a 1-line rule for *Settings > Saved Info*) so Gemini retains it across future chats.
   - Output copy-ready **Update Patches** for `references/learned-preferences.md` and/or `references/lecturer-and-study-archive.md` so the user can permanently bake every learned rule and lecturer pattern into their next skill `.zip` version (`v1.1+`).
