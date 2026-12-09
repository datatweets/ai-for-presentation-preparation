
# Module 4 (Advanced): spec once, render twice, verify in code

**Runs alongside:** Core Exercise 4 (12 min) · **Uses:** your ghost deck, P3 workbook, your house-voice spec · **Output:** slide spec + 2 drafts + scorecard + verified numbers

## The technique

Core participants generate a deck in one tool. Advanced participants separate **what the deck says** from **which tool draws it**:

1. **Slide spec.** A structured description of every slide: title, message, evidence with source, visual, notes and constraints. The spec, not the tool output, is your **single source of truth**. If you change tool, change template or translate, you start again from the spec.
2. **Render in two tools, then score.** The same spec goes into two tools (e.g. Gemini Canvas and Gemini in Google Slides, or Gemini Notebook and Canvas). You score both against the same rubric, so you are choosing on evidence rather than on first impression.
3. **Verify the maths in code.** Never trust a language model's arithmetic. Upload P3 to Gemini (or open it in Google Sheets and use Gemini in Sheets) and ask it to compute the derived numbers *and show the code or formulas*.

## The challenge (12 min)

**Step 1: Build the spec (3 min).**

```text
PA-08  SLIDE SPEC BUILDER                                            (Gemini)
Convert my ghost deck into a SLIDE SPEC. For each slide return exactly:

SLIDE n
  title:      [action title, max 12 words]
  message:    [the one thing the reader must take away]
  evidence:   [each number + its source: P3 sheet name or P2 section]
  visual:     [chart type or layout; what to highlight; what to grey out]
  notes:      [speaker notes, 60-90 words]
  constraints:[anything that must NOT appear on this slide]

Global: audience [..]; [6] slides; house voice: [paste your spec from PA-06];
label all figures "Synthetic training data".
Ghost deck: [paste titles]   Evidence: [paste P2 sections 1-4]
If a slide needs a number that is not in the evidence, write "MISSING".
```

**Step 2: Render twice (5 min).** Paste the **same** spec into two tools, adding: *"Build exactly this spec. Do not add facts, terms or numbers."* Use, for example:

- **Gemini → Tools → Canvas**, then export to Slides
- **Google Slides → Presentation** (Gemini in Slides), pasting the spec as the prompt
- **Gemini Notebook → Studio → Slide Deck**, with the spec as the description and *Review slide outline* on

**Step 3: Score (1 min).**

| Criterion (0–2 each) | Tool A | Tool B |
|---|---|---|
| Titles used exactly as specified | | |
| No added facts, terms or numbers | | |
| Visual matches the spec (chart type, highlight) | | |
| Speaker notes present and usable | | |
| Editable output (native charts, real text, not images) | | |
| **Total /10** | | |

**Step 4: Verify in code (3 min).** Upload **P3_Beta_Metrics_SYNTHETIC.xlsx**:

```text
PA-09  SHOW-YOUR-WORK DATA ANALYST              (Gemini with file upload, or
                                                  Gemini in Google Sheets)
Using the attached workbook ONLY, compute with code and show the code:
1. Weighted overall first-attempt recognition (Language sheet).
2. Weighted recognition for English + Bahasa Melayu only (re-weighted to 100%).
3. Does (1) and does (2) pass the gate ">= 95% overall AND >= 92% per language"?
4. Time saved: absolute (s) and relative (%) from the Customer outcomes sheet.
5. Monthly and annual speech cost at GA (Cost sheet).
6. Total beta sessions (Weekly sessions sheet) and share of tickets that are
   microphone-permission tickets.
Return a table: Metric | Value | Formula used | Sheet/cells.
```

Expected results to check against: **94.8%**, **95.6%**, overall fails / Phase 1 passes, **5.3 s / 37%**, **RM12,000 / month, RM144,000 / year**, **412,600 sessions**, **38%** (471 of 1,240).

## Success criteria

- [ ] Your spec has an evidence source next to every number, and no "MISSING" left unresolved.
- [ ] Both tool outputs are scored against the rubric, and you can say which tool you'd use for *this* deck and why.
- [ ] All six derived numbers are verified in code and match your slides.

## Stretch

- **Revise one slide only.** In Gemini Notebook, use the single-slide revise option. In Canvas, ask for "change slide 3 only and keep everything else identical". Check that nothing else changed.
- **Native chart.** Ask the code-capable tool to produce the language-accuracy chart as an image *and* give you the exact steps to rebuild it natively in Google Slides (Sheets → Insert → Chart → link), so the numbers stay editable.
- **Spec → pre-read.** Use the same spec to generate the 150-word pre-read email (P-20). Same source, different format.

## Traps seen in testing

- **Gemini Canvas** called a **median** an "average", and put noisy-station figures into a per-language chart.
- **Gemini Notebook** invented the term "CapEx" for the fix budget, and fell back to topic titles despite instructions. Use *Review slide outline* and correct the titles **before** generation.
- **Gemini in Google Slides** kept the exact titles but plotted noisy stations as a language, started the axis at 75%, and skipped the speaker notes it was asked for (while saying they were ready).
- **Canva AI** (trainer demo) wrote "Fueling" (US spelling), and got the logic of the Mandarin phase wrong.
- Tools that draw charts as **images** make later number fixes painful. Score "editable output" seriously.
