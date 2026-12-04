# High-Creativity Question Generation Blueprints (MCQ / MTF & SBA)

Use this specification whenever the **`Questions`** command is invoked.

---

## 1. Format Definitions & Structural Standards

### Format A: MCQ — Multiple True/False (MTF)
*Broadly used in medical and university exams to test breadth of factual recall, precision, and edge-case discrimination.*
- **Structure:**
  - **1 Concise Stem** (e.g., *"Regarding the pathophysiology and pharmacological management of acute hyperkalemia:"*)
  - **5 Independent Statements (A, B, C, D, E)** — each judged separately as **True** or **False**.
- **Scoring & Anti-Guessing Design:**
  - Compatible with **negative marking per incorrect response (floored at zero per question)**.
  - Do NOT make all 5 True or all 5 False unless specifically crafting a deliberate challenge; vary true/false distributions organically (`2T/3F`, `3T/2F`, `4T/1F`, `1T/4F`).
- **Precision Rules:**
  - Every statement must be **unambiguously True or unambiguously False** based on established facts / the provided notes—never rely on vague adjectives like *"often"* or *"significant"* without clinical/factual grounding.
  - Avoid double negatives (`"It is not uncommon not to..."`).

### Format B: SBA — Single Best Answer
*Evaluates applied reasoning, data interpretation, prioritization, and diagnostic/management synthesis.*
- **Structure:**
  - **Rich Scenario / Vignette:** Realistic clinical case, lab/imaging report, experimental setup, or applied problem with relevant age, timeline, vitals, investigations, and subtle contextual clues.
  - **Clear Lead-In Question:** e.g., *"What is the single most appropriate next step in management?"*, *"Which mechanism best explains this patient's presentation?"*, *"Which factor carries the highest risk of recurrence?"*
  - **5 Options (A, B, C, D, E):** **Multiple options may be plausible or partially correct**, and the examinee must select the **one most appropriate or likely** answer. Usually **no negative marking**.
- **Quality Tests:**
  - **Cover-the-Options Test:** A strong student should be able to anticipate the answer from the vignette + lead-in before seeing A–E.
  - **Homogeneity Test:** All 5 options must belong to the same category (all drugs, all investigations, all diagnoses, or all next management steps) and have similar length/grammatical structure so the right answer doesn't stand out by formatting alone.

---

## 2. Very High Creativity Engine (Beyond Surface Recall)

Never generate lazy copy-paste questions that simply swap one word from a bullet point in the lecture notes. Apply **Very High Creativity** using these 6 scenario engineering techniques:

1. **Cross-Concept Synthesis:** Combine 2+ concepts from the notes (e.g., anatomy + pathology + drug side effect, or principle + practical measurement error) into a single realistic case.
2. **Second-Order & Third-Order Reasoning:** Don't ask *"What is Drug X's mechanism?"* Instead, describe a patient taking Drug X who develops a predictable complication, and ask what electrolyte/enzyme/receptor change explains it or what antidote rescues it!
3. **Subtle Lecturer-Style Traps (especially for MTF statements):**
   - **Cause vs. Effect Reversal**
   - **Absolute Quantifier Trap** (*"only"*, *"always"*, *"exclusively"* applied to a rule with a famous exception)
   - **Threshold / Unit / Timing Shift** (e.g., acute vs. chronic phase cutoff, first-line vs. second-line timing, mg vs. mcg)
   - **Look-Alike Confusion** (pairing two closely named syndromes, enzymes, nerves, or drugs where the lecturer loves testing the distinction)
   - **True Fact, Wrong Context** (an accurate statement about Condition B slipped into a stem about Condition A)
4. **Realistic Data Interpretation:** Embed mini lab panels, ABGs, ECG/vitals trends, dose-response curves, or experimental observations directly in SBA stems rather than naming the condition outright.
5. **Prioritization Under Constraints:** Force the examinee to choose between *two reasonable actions* (e.g., *stabilize airway vs. order confirmatory CT*, *stop offending drug vs. start antidote*), where timing or clinical status makes one distinctly **best**.
6. **Novel Real-World / Non-Textbook Framing:** Avoid cliché textbook buzzwords when possible—describe the clinical or physiological phenomenon in fresh, vivid language so students must understand the underlying principle rather than pattern-matching a single keyword.

---

## 3. Output Presentation Standard

1. **Test Mode First (No Spoilers):**
   - Present all Questions cleanly numbered first (`Part 1: SBAs` / `Part 2: MTF MCQs`, or per user's requested format).
   - Default when format/count isn't specified: **5 Creative SBAs + 5 Creative MTF MCQs (25 independent T/F statements)**—or follow user's learned preference in `references/learned-preferences.md`.
2. **Separated Answer Key & Deep Learning Explanations (Below Divider):**
   - **For each MTF Question:** Give `A: T/F | B: T/F | C: T/F | D: T/F | E: T/F`, followed by a crisp 1–2 line justification for *each* statement highlighting the exact trap or rule.
   - **For each SBA Question:** State the **Single Best Answer**, explain **why it is superior**, explain **why each of the other 4 plausible distractors is wrong or suboptimal here**, and add a **1-line Memory Hook / Lecturer Exam Note**.
