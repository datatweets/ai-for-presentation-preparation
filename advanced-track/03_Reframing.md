
# Module 3 (Advanced): house voice and number integrity

**Runs alongside:** Core Exercise 3 (8 min) · **Uses:** P4 slides 5–7, P3 · **Output:** reusable house-voice spec + verified rewrites

## The technique

Core participants rewrite three bullets for one reader. Advanced participants build something they can **reuse on every future deck**:

1. **A house-voice spec.** A compact style guide written *as a prompt*. You don't describe your style from memory. Instead you give the AI a few examples you like and ask it to **infer the rules** (a technique called *meta-prompting*). Then you edit the rules. The spec goes into every future rewrite and into your Gemini Gem.
2. **A number-integrity diff.** Every rewrite is a chance for a number to change silently: rounding, a wrong unit, "average" instead of "median", "%" instead of "pp". So after each rewrite you ask a model to **diff every number** between the source and the output.
3. **Honest framing choice.** The same fact can be framed in several *true* ways that leave very different impressions. Choosing between them is an ethical decision as well as a stylistic one.

## The challenge (8 min)

**Step 1: Infer the house voice (3 min).**

```text
PA-06  INFER A HOUSE-VOICE SPEC (META-PROMPT)                        (Gemini)
Below are 3 examples of executive writing I consider excellent:
[paste 3 short examples — e.g. 3 action titles + notes from the P6 model
answer, or from your own best past work]

1. Infer the style rules these examples follow: sentence length, voice,
   how numbers are written, words avoided, structure, tone.
2. Write them as a HOUSE-VOICE SPEC of max 12 rules that I can paste at the
   top of any future prompt. Each rule: one line, testable (a reviewer could
   say Yes/No to whether a text follows it).
3. Add these fixed rules: British spelling; "Setel", "Fuelling"; "median" not
   "average" for time-to-pump; "pp" for differences between percentages;
   never "we never store voice".
```

Edit the spec. Delete any rule you can't test, and keep it to 12 lines or fewer. **Save it.** You'll reuse it in Modules 4 and 6.

**Step 2: Rewrite, then diff (4 min).** Rewrite P4 slides 5–7 for the **CFO**, with your spec pasted at the top. Then, in a **different** chat:

```text
PA-07  NUMBER-INTEGRITY DIFF                                          (Gemini)
SOURCE text: [paste original P4 slide 5-7 bullets]
REWRITE: [paste your rewrite]

List EVERY number, percentage, currency amount, date and unit in BOTH texts.
Return a table:
Value in source | Value in rewrite | Status (Same / Changed / Rounded /
Missing / NEW — not in source) | Meaning changed? (Y/N) | Issue type
(% vs pp, mean vs median, period, unit, rounding, invented)
Then list any claim in the rewrite that is stronger than the source supports.
```

Any row marked **NEW** or **Meaning changed = Y** must be fixed before you move on.

**Step 3: Choose the honest framing (1 min).** For "voice median 8.9 s vs one-tap 14.2 s", the true framings include:

| Framing | Impression | When it is the right choice |
|---|---|---|
| "5.3 seconds faster" | Small, concrete | Operations, CTO |
| "37% less time" | Large, relative | CEO headline, when the base is on the same slide |
| "1.6× as fast" | Very large | Rarely. It invites over-reading. |

Pick one framing for the CFO and write one sentence explaining why it's honest for that reader.

## Success criteria

- [ ] Your house-voice spec has 12 rules or fewer, and each is testable.
- [ ] The number diff shows **zero** NEW numbers and **zero** meaning changes after your fixes.
- [ ] The CFO rewrite has no acronyms (FAR, WER, ASR, VAD, p95) and no lost numbers.
- [ ] You can defend your framing choice in one sentence.

## Stretch

- **Build it in.** Paste your house-voice spec into a Gemini Gem’s instructions, and test it with a new bullet.
- **Reading level.** Ask the model to estimate the reading level of the original and of your rewrite, then aim the CEO version at a reader with no technical background (no unexplained terms, sentences under 20 words).
- **Bahasa Melayu check.** Translate the CFO version into BM with P-19, then run PA-07 on the translation. Numbers often change format (e.g. "RM180k" becomes "RM180,000" or "RM 180 ribu").

## Traps seen in testing

- In our demo (Gemini, 5 Dec 2026), Gemini **read “FAR” as “acceptance”** and **kept jargon** (“word error rate”, “75 decibels”) for the Head of CX even though we asked for no acronyms — and promised the fix “will bring users up to standard”. Always check rewrites against your spec.
- "Accuracy went up 5% for Tamil" (P2 section 5) is wrong. 83.7% to 88.7% is **+5 percentage points**, which is about a **6% relative** increase. Models often repeat the source's error.
- P4 slide 5 says recognition "improved every week (92.6% → 95.4%)". Those are **weekly** figures. They are not the 8-week overall (94.8%), and the rewrite must not merge them.
