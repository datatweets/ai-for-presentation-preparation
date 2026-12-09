
# Module 2 (Advanced): pyramid stress test and the case for "no"

**Runs alongside:** Core Exercise 2 (10 min) · **Uses:** P1, P2, P3, P5 ghost deck · **Output:** tested ghost deck + appendix plan

## The technique

A ghost deck of good action titles can still be **logically weak**. The titles can overlap, leave gaps, or support a different recommendation from the one on slide 1. Advanced storylining tests the logic in three ways:

1. **Pyramid / MECE check.** One governing thought (the recommendation), supported by 3 reasons that are **Mutually Exclusive** (no overlap) and **Collectively Exhaustive** (no gap the decision-maker would notice).
2. **Steelman the "no".** Build the *strongest* honest case for **rejecting** your proposal. If you can't answer it, your deck isn't ready. The answers become your appendix.
3. **Title-only blind read.** Give **only your slide titles** to a model that has seen nothing else. If it can't say what decision you want, your titles aren't doing their job.

## The challenge (10 min)

**Step 1: Pyramid (4 min).**

```text
PA-03  PYRAMID + MECE STRESS TEST                       (Gemini, Deeper analysis)  
Here is my recommendation: "[one sentence]".
Here are my draft action titles: [paste 6 titles].
Here is my evidence: [paste P2 sections 1-4, or the P3 summary].

1. Rewrite this as a pyramid: governing thought, then 3 key-line arguments,
   then the evidence under each (cite the P2 section or P3 sheet).
2. MECE test: where do two arguments overlap? What question would a CFO
   ask that NONE of the arguments answer?
3. Logic test: is each argument a REASON for the recommendation, or just a
   topic? Rewrite any topic as a reason.
4. Gate test: our GA gate is ">= 95% overall AND >= 92% per language".
   Does the evidence support the recommendation as written? Show the maths.
Do not add facts. Flag any argument that needs a number I have not given.
```

**Check the gate maths yourself.** The overall rate across all four languages is 94.8%, which fails the 95% overall gate. English + Bahasa Melayu together: (0.52 × 96.1 + 0.31 × 94.8) ÷ 0.83 = **95.6%**, which passes. Did the AI find that a *phased* recommendation is what makes the gate work?

**Step 2: Steelman the "no" (3 min).** Use a **different** model from step 1: open a fresh Gemini chat and switch the model picker (e.g. Everyday help ↔ Deeper analysis).

```text
PA-04  STEELMAN THE OPPOSITE                                (Fresh Gemini chat, other model)
You are a respected executive who believes we should NOT approve this
proposal now. Using ONLY the evidence below, build the strongest honest case
for waiting or rejecting. No straw men, and no facts that are not in the evidence.

Proposal: [paste recommendation + ask]
Evidence: [paste]

Return:
1. The 3 strongest arguments against, ranked by how hard they are to answer.
2. For each: the evidence it rests on, and what a convincing reply would need.
3. The one argument that, if true, should change the recommendation.
```

Turn each of the top 3 arguments into an **appendix slide title** (an action title that answers it). Example: *"Tamil users keep tap-to-fuel and get voice in March once accuracy reaches 92%."*

**Step 3: Title-only blind read (3 min).** In a **fresh** chat with no other context:

```text
PA-05  TITLE-ONLY BLIND READ                                     (Fresh chat)
Below are only the slide titles of a deck for a management committee.
You have no other information.
1. What decision is being requested, and by when?
2. What is the main reason given?
3. What is the biggest risk, and is it handled?
4. What would you still need to know before you could decide?
Answer in max 80 words. Do not guess beyond the titles.
[paste titles only]
```

If the blind reader can't answer questions 1–3, rewrite your titles until it can.

## Success criteria

- [ ] Your 3 key-line arguments pass the MECE test: no overlap, and no obvious CFO gap.
- [ ] Your recommendation is consistent with the GA gate, and you can show the maths.
- [ ] You have **3 appendix titles**, each answering one "no" argument.
- [ ] The title-only blind reader correctly states the decision, the main reason and the risk.

## Stretch

- **Two decks from one pyramid.** Ask the AI to re-cut the same pyramid for (a) the Management Committee (answer first) and (b) the vendor delivering the fix (problem first). Compare the two orders and explain why they differ.
- **Kill a slide.** Your committee slot is 15 minutes. Which slide could go entirely without weakening the decision? Make the case in one sentence.

## Traps seen in testing

- Models often **"fix" the gate problem by quoting the latest week** (95.4% in week 8) as if it were the beta result. You can use it, but label it as "latest week", next to the 8-week figure.
- MECE checks by AI are **generous**. A model will say "these are MECE" about arguments that clearly overlap ("customers love it" and "customers are faster"). Push back: *"Name the overlap. If there is none, prove it."*
- A steelman built in the **same** chat that wrote your deck tends to be weak. Use a fresh chat and a different model from the Gemini picker.
