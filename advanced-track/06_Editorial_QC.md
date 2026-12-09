
# Module 6 (Advanced): test your reviewer, then war-game the Q&A

**Runs alongside:** Core Exercise 6 (10 min in class, finish after class) · **Uses:** your draft deck, P2, P3 · **Output:** reviewer scorecard + Q&A war-game table + backup slide list

## The technique

Core participants red-team their deck in Gemini Notebook against the sources. That's good, but **how do you know the reviewer is any good?** Advanced QC measures it.

1. **Seeded-error test.** Before review, *you* plant a known number of errors in a copy of your deck. Then you count how many the reviewer catches (its **recall**) and how many false alarms it raises. Professional editors and software testers use this method. It tells you how far to trust the reviewer, and which error types you must always check yourself.
2. **Claim trace.** Every claim maps to an exact source line. Every claim without one is either cut or marked as an assumption.
3. **Q&A war game.** List the hardest questions, rank them by **likelihood × damage**, and prepare a backup slide or a two-sentence answer for the top ones.

## The challenge (10 min in class, about 15 min after class)

**Step 1: Seed the errors (in class, 2 min).** Copy your draft. Plant exactly **5** errors and write them down privately, **one of each type**:

| # | Error type | Example |
|---|---|---|
| 1 | % vs percentage points | "Tamil accuracy up 5%" |
| 2 | Mean vs median | "average time to pump 8.9 s" |
| 3 | Wrong period / wrong base | "95.4% accuracy in the beta" (that is week 8 only) |
| 4 | Unsupported claim | "Voice will make Setel the #1 app" |
| 5 | Compliance error | "We never store customers' voices" |

**Step 2: Blind review (in class, 4 min).** In a **fresh** context from the one that drafted the deck — Gemini Notebook with your sources, or a new Gemini chat with a different model from the picker:

```text
PA-13  BLIND REVIEW (SEEDED-ERROR TEST)                         (Notebook / fresh chat)
You are the final reviewer before this deck goes to [Management Committee].
Ground truth = the attached notes and workbook ONLY [attach P2 + P3].
Review the deck below. Return a table:
Slide | Claim | Verdict (Correct / Misleading / Wrong / Unsupported) |
Evidence (quote + location) | Corrected wording
Be strict on: % vs pp; median vs mean; period and base; superlatives;
privacy / legal statements. Do not stop at the first few issues — check
every claim.
[paste deck text]
```

**Step 3: Score the reviewer (in class, 4 min to start; finish after class).**

| | Count |
|---|---|
| Seeded errors caught (out of 5) | |
| **Recall** = caught ÷ 5 | |
| False alarms (correct claims flagged as wrong) | |
| Real errors found that you did **not** plant | |
| Error types missed (these you must always check by hand) | |

**Step 4: Q&A war game (after class).**

```text
PA-14  Q&A WAR GAME + BACKUP SLIDES                                  (Gemini)
Here is my final deck: [paste]. Audience: [6 MC roles from P1].
1. Generate the 15 hardest questions this committee could ask. Include at
   least 2 per role and 3 "gotcha" questions about numbers.
2. Score each: Likelihood (1-5) x Damage if answered badly (1-5) = Risk.
3. For the top 5 by risk: a 2-sentence answer using ONLY my evidence, and
   say whether it needs a backup slide (if yes, give its action title).
4. List any question I cannot answer from my evidence — that is a gap to
   close before the meeting, not something to improvise.
```

Then rehearse the top 5 aloud with P-18 (the CFO rehearsal), ideally in voice mode.

## Success criteria

- [ ] You know your reviewer's recall, and the error types it missed.
- [ ] After review, every claim in the deck traces to P2/P3 or is labelled as an assumption.
- [ ] You have a risk-ranked list of 15 questions, with answers and backup-slide titles for the top 5.
- [ ] Any question you cannot answer from the evidence is on a "close before the meeting" list.

## Stretch

- **Second reviewer.** Run PA-13 a second way (if you used Notebook, now try a fresh chat with the other model — or vice versa). Did two reviewers together reach 5/5? Was there an error type that no model caught?
- **Personal QC checklist.** Turn the error types your reviewers missed into a 5-line checklist that you run by hand on every deck from now on.
- **Number reconciliation.** Run P-16 on the final deck as the last step before sending.

## Traps seen in testing

- In our demos (5 Dec 2026), the chat that had drafted content, asked “is this accurate?” **without sources**, flagged all 5 claims as doubtful but corrected none of the numbers. **Gemini Notebook with the sources** got all 5 right with quoted evidence — yet its own corrected wording still said “37% faster”. Ground the reviewer in sources, then check the reviewer.
- Reviewers **stop early**. They find three issues and declare the deck reviewed. "Check every claim" in the prompt helps, and so does a table that requires one row per claim.
- Reviewers raise **false alarms on correct framings** (e.g. flagging "37% less time" as wrong because they calculate 14.2 ÷ 8.9). Check the reviewer before you change a correct claim.
