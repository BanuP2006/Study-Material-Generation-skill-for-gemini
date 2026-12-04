# Post-Output Feedback & Skill Evolution Template

Append the concise **Feedback Check-In** at the end of EVERY `Sticky`, `Summarize`, or `Questions` response, and use the **Evolution Patch Format** whenever the user gives corrections, new lecturer insights, or invokes `Feedback` / `Update-Skill`.

---

## 1. Mandatory Micro-Feedback Check-In (End of Every Output)

Keep it brief (3 bullet points max) so it never clutters the deliverable:

```markdown
---
### Quick Feedback Check-In (Helps Improve Your Next Output)
1. **Accuracy & Clarity:** Any factual error, illegible text/layout issue (for Sticky/PDF), or ambiguous distractor?
2. **Design & Depth:** Want a different color palette, denser/lighter detail, or more clinical vs. theory focus?
3. **Lecturer Alignment:** Did this match how your lecturer actually tests this topic? *(Reply with any past exam traps or tweaks and I'll lock them in for future runs!)*
```

---

## 2. When User Gives Feedback (Learning & Persistence Protocol)

Whenever the user reports a mistake, preference, or lecturer pattern:

1. **Diagnose Root Cause (1 line):** Explicitly state what missed the mark so the same mistake is never repeated.
2. **Apply Immediately (if requested or fixable):** Regenerate/refine the image, PDF, or question set right away with the fix applied.
3. **Lock Into Gemini Memory / Saved Info:**
   - Summarize the rule in 1–2 crisp sentences prefixed with **`[Learned Rule — Save to Memory]`** so Gemini remembers it automatically in future chats (when Gemini Personal Context / Memory is active).
   - Provide a copy-ready 1-liner the user can paste into *Settings > Saved Info* if Memory isn't enabled.
4. **Emit an `Update-Skill` Patch Block (on request or after major insights):**
   Provide an exact copy-ready Markdown update block for:
   - `references/learned-preferences.md` (new Mistake Log or Style Override entry)
   - `references/lecturer-and-study-archive.md` (new Lecturer Favorite / Exam Pattern entry)
   So the user can update their local skill folder and re-upload an upgraded `.zip` (`v1.1`, `v1.2`, etc.).

---

## 3. Ready-to-Use Update Patch Format

```markdown
### Skill Update Patch (Paste into `references/learned-preferences.md`)
- **[YYYY-MM-DD] [Command] — Issue:** <concise description of mistake or gap>
  **Fix / Permanent Rule:** <exact instruction for future generations>
```

```markdown
### Lecturer Pattern Patch (Paste into `references/lecturer-and-study-archive.md`)
- **[Module / Subject] — [Topic]:**
  - **Lecturer Habit:** <how this lecturer phrases or frames questions on this topic>
  - **Favourite Trap:** <specific exception, threshold, or contrast they test repeatedly>
```
