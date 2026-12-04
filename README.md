# Create Study Materials — Gemini Skill Package (`v1.0`)

A unified, self-improving **Google Gemini Skill** (`SKILL.md` + stored references and learning archives) built for **Gemini Web / Mobile Apps** (`gemini.google.com` -> **Customize > Skills**).

---

## Folder Contents

```text
Gemini skill files/
├── README.md                                  # This usage & installation guide
├── create-study-materials.zip                 # Ready-to-upload ZIP (SKILL.md at archive root)
└── create-study-materials/                    # Editable source folder & living archive
    ├── SKILL.md                               # Master instruction file & command router
    ├── references/
    │   ├── sticky-note-design.md              # Sticky-Note & Study Design Reference + Nano Banana Pro guide
    │   ├── pdf-visual-design.md               # Visual Design Cheat Sheet + PDF compilation guide
    │   ├── question-blueprints.md             # MTF MCQ & SBA blueprints + high-creativity rules
    │   ├── lecturer-and-study-archive.md      # Cumulative archive for lecturer favorites & past-paper patterns
    │   └── learned-preferences.md             # Living log of feedback fixes, style overrides & preferences
    └── assets/
        ├── feedback-and-patch-template.md     # Post-output feedback check-in & skill-update patch template
        └── source-specification.md            # Original requirement specification baseline (v1.0)
```

---

## How to Upload to Google Gemini (`gemini.google.com`)

1. Open [gemini.google.com](https://gemini.google.com) (or the Gemini mobile/desktop app).
2. Open the sidebar **Menu** -> **Customize** -> **Skills**.
3. Click **Create / Upload** and upload **`create-study-materials.zip`** (or select the `create-study-materials/` folder directly).
4. Review the parsed name (`create-study-materials`) and description, then click **Save / Create**.

---

## Recommended Model & Thinking Settings

Before running a command in Gemini, verify your model dropdown matches your plan:
- **Google AI Plus:** Select **Gemini 4 Hydrogen** with **Thinking Level: High**
- **Google AI Pro:** Select **Gemini 4 Neon** with **Thinking Level: High**
- **`Sticky` Image Generation:** Uses **Nano Banana Pro** automatically when Gemini generates the visual sticky-note image.

---

## How to Invoke the Commands

Activate the skill by typing `/create-study-materials` (or letting Gemini trigger it automatically) followed by your **Command Word** and attached study file(s):

1. **`Sticky`** — Attach your lecture notes/file and prompt:
   > `/create-study-materials Sticky — Focus on autonomic pharmacology traps and pathways.`
   *Produces a high-contrast, memorizable sticky-note image via Nano Banana Pro following the Sticky-Note & Study Design Reference.*

2. **`Summarize`** — Attach both your lecture notes AND past exam questions (or tell Gemini which lecturer's module it is) and prompt:
   > `/create-study-materials Summarize — Compare these lecture slides with the 2022–2025 past papers.`
   *Detects Theory, Content, Practical, Clinical, and Principles; maps the lecturer's recurring favorite areas; highlights high-yield exam/clinical points & question angles; and compiles a finalized downloadable `.pdf` study guide.*

3. **`Questions`** — Attach your file and optionally specify `MCQ` (MTF), `SBA`, or leave blank for a balanced creative mix:
   > `/create-study-materials Questions — Create 5 SBAs and 5 MTF MCQs with clinical vignettes.`
   *Generates spoiler-free high-creativity questions followed by deep explanations.*

---

## Continuous Learning & Evolving to `v1.1+`

Every generation ends with a **Quick Feedback Check-In**:
- **Automatic Cross-Chat Learning:** Reply with corrections, palette preferences, or new lecturer exam traps. Gemini converts them into `[Learned Rule — Save to Memory]` rules (persisted via Gemini's **Memory / Saved Info** feature).
- **Permanent Skill Upgrades:** Anytime you want to bake accumulated lecturer profiles, past-paper analyses, or feedback rules permanently into your skill ZIP, type **`Update-Skill`**. Paste the generated patches into `create-study-materials/references/learned-preferences.md` or `lecturer-and-study-archive.md`, re-zip the contents of `create-study-materials/`, and re-upload to Gemini!
