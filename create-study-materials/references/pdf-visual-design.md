# PDF Visual Design Cheat Sheet & Generation Guide

Use this complete visual specification whenever the **`Summarize`** command is invoked to compile the finalized `.pdf` study material.

---

## 1. The 60–30–10 Color Rule

Keep every PDF balanced, clean, and effortless to recall:
- **60% Light Neutral Background** (white / soft tint / whitespace)
- **30% Primary Dark Color** (body text, primary headings, structural tables)
- **10% Bold Accent Color** (section rules, high-yield badges, callout borders, memory hooks)

---

## 2. Five Eye-Catching Color Combinations

Pick **one** palette per PDF matching the subject matter (or user's learned preference):

| Palette Name | 60% Neutral BG | 30% Primary Dark | 10% Bold Accent | Best Used For | Memory Hook |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cobalt & Amber** *(Default: Study Guides)* | `#F8FAFC` (Ice Gray) | `#1D4ED8` (Cobalt) *(+ `#0F172A`/`#1F2937` body ink for long reading legibility)* | `#F59E0B` (Amber) | Study sheets, comparative exam guides, tech/science notes | **"Sky & Sun"** — bright, clear, and optimistic. |
| **Charcoal & Teal** *(Default: Medical / Clinical Briefs)* | `#FFFFFF` (White) | `#1F2937` (Charcoal) | `#0D9488` (Teal) | Medical briefs, clinical guidelines, SOP manuals | **"Slate & Ocean"** — calm, clean, and modern. |
| **Midnight & Coral** | `#FFFFFF` (White) | `#0F172A` (Navy) | `#E11D48` (Coral) | High-urgency exam alerts, executive briefs, pitch decks | **"Suit & Red Tie"** — sharp, confident, high energy. |
| **Forest & Gold** | `#F8FAF9` (Soft Sage) | `#14532D` (Forest) | `#D97706` (Gold) | Concept mastery proposals, timelines, structured scopes | **"Money & Trophy"** — trustworthy and prestigious. |
| **Espresso & Terracotta** | `#FDFBF7` (Warm Cream) | `#3E2723` (Espresso) | `#C2410C` (Terracotta) | Narrative/editorial summaries, humanities, warm digests | **"Coffee & Clay"** — warm, human, and inviting. |

*Legibility tip for Cobalt & Amber:* Use `#1D4ED8` Cobalt for headings, table headers, and key labels, paired with deep slate (`#1E293B`) for dense body paragraphs if needed so multi-page reading stays strain-free.

---

## 3. Easy-to-Memorize Font Pairings

**Never use more than two font families per PDF** (except optional monospace `JetBrains Mono` purely for formulas/data tables in *Tech & Data*).

| Pairing Style | Heading Font | Body Font | Vibe & Best Use |
| :--- | :--- | :--- | :--- |
| **Tech & Data** *(Recommended for Study Guides & Medical Briefs)* | Space Grotesk or Helvetica | Inter (+ JetBrains Mono for data/formulas) | Structured and analytical; built for cheat sheets, comparison matrices, and technical specs. |
| **Academic & Legal** | Merriweather or Lora | Source Sans 3 or Calibri | Serious, crisp, and effortless to read over long multi-page comparative documents. |
| **Modern Bold** | Montserrat or Poppins | Inter, Roboto, or Segoe UI | Clean, geometric, and contemporary; great for modern summaries and visual callouts. |
| **Editorial Classic** | Playfair Display or Georgia | Lato, Open Sans, or Arial | Authoritative yet friendly; ideal for comprehensive narrative reports and guides. |

### Three Fast Typography Rules
1. **Size Hierarchy:**
   - Main titles: `18–22pt`
   - Subheadings: `13–15pt`
   - Body text: `10.5–11pt` (table/callout metadata min `9.5pt`)
2. **Breathing Room:**
   - Line spacing: `1.4–1.5` so dense medical/academic paragraphs never feel cramped.
3. **Left-Align Everything:**
   - Left-aligned text is fastest for the human eye to scan (reserve centered text strictly for certificates and formal invitations).

---

## 4. Curated PDF Template List

| Category | Template Name | Key Layout Elements | Recommended Pairing |
| :--- | :--- | :--- | :--- |
| **Education** *(Primary for `Summarize`)* | **Study Guide / Cheat Sheet** | Clear topic headings, 5-pillar tags, side-by-side comparison tables, highlighted formula/trap boxes | **Cobalt & Amber + Tech & Data** |
| **Operations / Clinical** *(Alt for Clinical Docs)* | **SOP / Checklist Manual** | Step-by-step numbered lists, clinical red-flag warning callout, verification table | **Charcoal & Teal + Tech & Data** |
| **Business** | **Executive One-Pager / Brief** | Bold title bar, summary paragraph, 1 data table, key takeaways list | **Midnight & Coral + Editorial Classic** |
| **Business** | **Project Proposal & Scope** | Numbered sections, timeline table, deliverables list, signature block | **Forest & Gold + Academic & Legal** |
| **Career** | **Modern Clean Resume** | Strong header, crisp section rules, bulleted impact metrics, skills list | **Charcoal & Teal + Modern Bold** |
| **Marketing** | **Event Flyer / Poster** | Oversized headline, date/venue block, 3-point schedule, contact line | **Midnight & Coral + Modern Bold** |
| **Creative** | **Newsletter / Editorial Menu** | Generous whitespace, serif headings, warm accents, short prose blocks | **Espresso & Terracotta + Editorial Classic** |

### The 3-Step Formula to Remember Forever
1. **Pick 1 Mood** (`Cobalt/Amber = Fresh`, `Charcoal/Teal = Clean`, `Midnight/Coral = Bold`, `Forest/Gold = Trust`, `Espresso/Terracotta = Warm`)
2. **Pair 2 Fonts** (`1 expressive heading + 1 clean body`)
3. **Apply 60–30–10** (`60% whitespace/neutral, 30% dark text, 10% accent color`)

---

## 5. PDF Compilation & Quality Assurance Protocol (Gemini Sandbox)

When executing `Summarize` inside Gemini:

1. **Choose the Cleanest Available PDF Generator:**
   - Prefer **WeasyPrint** (HTML + CSS `@page` with clean page breaks, styled callout cards, flexbox/grid tables, exact hex colors) or **ReportLab** if WeasyPrint is unavailable in the sandbox (`try/except` fallback or check installed libraries first!).
   - Map font families gracefully to installed fonts (e.g., check system/sandbox fonts via `fc-list` or `matplotlib.font_manager` or ReportLab built-in Helvetica/Times/Courier fallback) so PDF compilation never crashes on missing TTF files!
2. **Required Document Architecture for `Summarize` Study PDFs:**
   - **Header Banner / Title Page Summary:** Topic, course/lecturer profile (if known), date/version, 5-pillar breakdown badge bar (`Theory | Content | Practical | Clinical | Principles`).
   - **Section 1 — Lecturer Pattern & Exam Heatmap:** What this lecturer tests repeatedly every year, preferred question angles, subtle trap phrasing, and coverage matrix comparing Lecture Notes vs. Past Questions.
   - **Section 2 — 5-Pillar Structured Breakdown:**
     - **Theory** (Mechanisms & "Why")
     - **Content** (Core Facts, Lists, Classifications)
     - **Practical** (Procedures, Measurements, Workflows)
     - **Clinical** (Presentations, Differentials, Red Flags, First-Line Management)
     - **Principles** (First-Principles Rules & Decision Logic)
   - **Section 3 — High-Yield Exam Points & "How They Can Ask It":** Exact fact -> Predicted MTF Trap / Predicted SBA Scenario mapping table.
   - **Section 4 — High-Yield Clinical Points & Watch-Outs:** Accent-bordered callout boxes (`10%` accent color) for critical distinctions, contraindications, and look-alikes.
   - **Section 5 — Rapid Pre-Exam Revision Checklist:** 1-page ultra-concise recap.
3. **Mandatory PDF Verification Before Delivery:**
   - Ensure `break-inside: avoid` on callout boxes, tables, and headings so headers never orphan at page bottoms.
   - Ensure page margins (`0.6–0.75 in`), consistent page footers (`Page X of Y`), and no overflowing horizontal tables.
   - Deliver the compiled `.pdf` as a downloadable file (and if code execution / file export is unavailable in the active surface, immediately state the exact limitation and provide print-ready HTML/Markdown as fallback—never pretend a PDF was generated if it wasn't).
