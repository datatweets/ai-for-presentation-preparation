# Prompt Template Library: Presentations

Reusable, fill-in-the-blank prompt templates for every stage of building a presentation, from the first brief to the Q&A. They are **not tied to the workshop case**: use them for any deck, in any department.

- **Core** templates work for everyone.
- **Advanced** templates assume you're comfortable chaining prompts, switching models and checking outputs systematically.
- Replace every `{{variable}}`. Delete any line that doesn't apply.
- A plain-text version for copy-paste is in `Prompt_Template_Library_Presentations.txt`.

## How the templates are built

Every template uses the same six-part anatomy. Once you know it, you can write your own.

| Part | Purpose | Example |
|---|---|---|
| **ROLE** | Who the AI should act as | "You are an executive communications coach." |
| **CONTEXT** | What it needs to know | audience, decision, evidence, constraints |
| **TASK** | What to do, in numbered steps | "1. … 2. … 3. …" |
| **CONSTRAINTS** | What it must not do | "Use only the evidence given. No new numbers." |
| **OUTPUT** | The exact format | "Return a table: Claim \| Source \| …" |
| **SELF-CHECK** | What it must verify before answering | "Flag any number you could not trace." |

**Three rules that make any template better**

1. **Ground it.** Paste or attach the evidence, and say "use ONLY this". Without that, the model fills gaps with plausible inventions.
2. **Shape the output.** Tables with a column for *source* or *evidence* make errors visible.
3. **Separate the jobs.** The model that **writes** should not be the model that **checks**. Use Gemini Notebook with your sources, or at least a fresh chat with a different model from the picker, for review.

## Index

| Stage | Core | Advanced |
|---|---|---|
| A. Plan & audience | PT-01, PT-01A, PT-02, PT-04 | PT-03 |
| B. Storyline | PT-05, PT-06 | PT-07, PT-08, PT-09 |
| C. Content & reframing | PT-10 | PT-11, PT-12, PT-13 |
| D. Build the deck | PT-14, PT-18 | PT-15, PT-16, PT-17 |
| E. Visual design & data | PT-19, PT-20 | PT-21, PT-22 |
| F. Quality control | PT-23, PT-24 | PT-25 |
| G. Delivery | PT-26, PT-28, PT-29 | PT-27 |
| H. Reuse | | PT-30 |
| Advanced patterns | | X-1 to X-6 |

---

## A. Plan & audience

### PT-01 · Interview-first brief
`Core` · **Best in:** Gemini · **Use when:** the brief is fuzzy and you need to clarify your own thinking before drafting.

```text
ROLE: You are a presentation strategist.
CONTEXT: I am preparing a {{duration}}-minute presentation for {{audience}}
about {{topic}}.
TASK: Before drafting anything, interview me. Ask up to 7 questions, ONE AT A
TIME, covering: audience, decision sought, key message, evidence, likely
objections, constraints, tone.
OUTPUT: After my last answer, write a one-page brief as a table:
Audience | Decision | One sentence | 3 reasons | Objections | Constraints.
CONSTRAINTS: Do not invent facts I did not give you.
SELF-CHECK: Mark any cell you filled by inference with [ASSUMPTION].
```
**Watch for:** the model answering its own questions. If it does, say "one question at a time, wait for my answer".

### PT-01A · Answer the interview from your sources
`Core` · **Best in:** Gemini Notebook, then the PT-01 chat · **Use when:** your evidence is in documents and you want to answer PT-01's seven questions in one short, sourced message.

```text
ROLE: You are a research assistant working only from my sources.
CONTEXT: I am answering an AI interview for a presentation brief for {{audience}}.
My decision (use it for the Decision and One sentence rows): {{your decision, verb first}}.
TASK: Using ONLY {{my sources}}, answer the 7 interview questions below.
CONSTRAINTS: Max 25 words per answer. Copy numbers exactly, with the same
measure and unit. Ignore {{unverified sections}}. Add no new facts; if the
sources do not say, write "Not in sources".
OUTPUT: Only a table with 2 columns (Question | Answer) and these 7 rows:
1 Audience · 2 Decision · 3 One sentence · 4 Evidence (3 strongest numbers) ·
5 Objections (3, with a one-line answer each) · 6 Constraints · 7 Tone.
THEN, in the interview chat, when question 1 appears, paste:
"Here are my answers to all 7 questions. Use only these answers. Write the
brief table now: max 25 words per cell, no notes before or after the table."
+ the table.
```
**Watch for:** two things. Without the 25-word rule, Notebook writes a long essay (980 words in the course test, against 224 with this template). And when the interview chat rewrites your answers into the brief, check that every number and word survived: in the test, "37% less time" became "37% faster".

### PT-02 · Stakeholder panel simulation
`Core` · **Best in:** Gemini · **Use when:** you know who is in the room and want to anticipate their reactions.

```text
ROLE: Act as this panel: {{list of roles}}.
CONTEXT: My brief: {{paste brief}}.
TASK: For each person give: (1) their top concern, (2) the hardest question
they will ask, (3) the evidence that would satisfy them.
Then rank the 3 objections most likely to derail the decision.
OUTPUT: One table, then the ranked list.
CONSTRAINTS: Base concerns on the roles and brief only; no invented history.
```

### PT-03 · Power map + pre-wire plan
`Advanced` · **Best in:** Gemini · **Use when:** a decision meeting has several senior stakeholders and you need to win support *before* the meeting.

```text
ROLE: You are a corporate strategy adviser.
CONTEXT: Decision sought: {{decision + ask}}. Stakeholders and their remits:
{{paste table}}. Evidence summary: {{paste}}.
TASK:
1. For each person: decision role (Decider / Influencer / Veto), default
   stance (For / Neutral / Against) and why, what they gain or lose if we say
   yes, the one fact that moves them most, risk if ignored (H/M/L).
2. Name the one person whose objection could stop the decision alone.
3. Propose a pre-wire plan: who to meet before the meeting, what I need from
   each, what I show them, my fallback if they say no.
OUTPUT: Two tables (power map, pre-wire plan).
CONSTRAINTS: Mark every assumption [ASSUMPTION]. No invented politics.
```
**Watch for:** invented relationships ("the CFO distrusts the CTO"). Delete them.

### PT-04 · Sharpen the one sentence
`Core` · **Best in:** Gemini · **Use when:** you can't yet say your message in one breath.

```text
CONTEXT: My brief: {{paste}}.
TASK: Write 5 versions of the single sentence the audience must remember.
CONSTRAINTS: Max 20 words; starts with a verb or the recommendation;
includes the ask; no jargon.
OUTPUT: The 5 versions, then which one a {{senior reader}} is most likely to
repeat to someone else, and why.
```

## B. Storyline

### PT-05 · Three storylines + headline test
`Core` · **Best in:** Gemini (Deeper analysis) · **Use when:** you have the facts but not the order.

```text
CONTEXT: Audience brief: {{paste}}. Key facts: {{paste}}.
TASK:
1. Propose 3 alternative {{n}}-slide storylines: answer-first,
   problem-solution, options-comparison. For each, list action titles.
2. Recommend one for THIS audience and explain why.
3. Headline test: if {{key reader}} reads only the titles, what would they
   still not know?
CONSTRAINTS: Use only the facts provided. Flag any title that needs a number
I have not given.
```

### PT-06 · Topic title → action title
`Core` · **Best in:** Gemini · **Use when:** your titles are labels ("Results", "Next steps").

```text
TASK: Rewrite each slide title as an action title: a full sentence stating
the takeaway, max 12 words, keeps the key number, starts with the subject.
OUTPUT: Table: Original | Action title | Number used | Source line.
CONSTRAINTS: Never introduce a number that is not in the source line.
Titles + source content: {{paste}}
```

### PT-07 · Pyramid + MECE stress test
`Advanced` · **Best in:** Gemini (Deeper analysis) · **Use when:** the titles read well but you're not sure the logic holds.

```text
ROLE: You are a strategy-consulting engagement manager reviewing a storyline.
CONTEXT: Recommendation: "{{one sentence}}". Draft titles: {{paste}}.
Evidence: {{paste}}. Decision criteria / thresholds: {{e.g. approval gate}}.
TASK:
1. Rebuild as a pyramid: governing thought → 3 key-line arguments →
   evidence under each (cite the source).
2. MECE test: name any overlap between arguments, and the question a
   {{sceptical reader}} would ask that NO argument answers.
3. Logic test: is each argument a REASON or just a TOPIC? Rewrite topics.
4. Criteria test: does the evidence meet {{the decision criteria}}?
   Show the calculation.
CONSTRAINTS: No new facts. If you claim something is MECE, prove it.
```

### PT-08 · Steelman the opposite
`Advanced` · **Best in:** a *different* model from the one that drafted · **Use when:** you need your appendix and your Q&A answers.

```text
ROLE: You are a respected executive who believes we should NOT approve
{{proposal}} now.
CONTEXT: Proposal + ask: {{paste}}. Evidence: {{paste}}.
TASK: Build the strongest HONEST case against. Return:
1. The 3 strongest arguments, ranked by how hard they are to answer.
2. For each: the evidence it rests on, and what a convincing reply needs.
3. The one argument that, if true, should change the recommendation.
CONSTRAINTS: No straw men. No facts outside the evidence.
```

### PT-09 · Title-only blind read
`Advanced` · **Best in:** a *fresh* chat with no context · **Use when:** you want to test whether the titles alone carry the story.

```text
Below are ONLY the slide titles of a deck for {{audience}}. You have no
other information.
1. What decision is being requested, and by when?
2. What is the main reason?
3. What is the biggest risk, and is it handled?
4. What would you still need to know before deciding?
Max 80 words. Do not guess beyond the titles.
{{titles}}
```

## C. Content & reframing

### PT-10 · One finding, three readers (ladder of abstraction)
`Core` · **Best in:** Gemini (Temporary chat) · **Use when:** technical content must reach non-technical leaders.

```text
ROLE: You are an executive communications coach.
TASK: Rewrite this finding for three readers: {{reader 1, 2, 3}}.
FINDING: "{{paste}}"
OUTPUT: Table: Reader | Headline (max 12 words) | 2-sentence explanation |
What they will ask next. Then one plain-English action title for all.
CONSTRAINTS: Keep every number accurate; no new facts; no acronyms.
```

### PT-11 · Infer a house-voice spec (meta-prompt)
`Advanced` · **Best in:** Gemini · **Use when:** you want consistent writing across decks, teams or a custom assistant.

```text
TASK:
1. Here are {{3}} examples of writing I consider excellent: {{paste}}.
   Infer the style rules they follow (sentence length, voice, number format,
   words avoided, structure, tone).
2. Write a HOUSE-VOICE SPEC of max 12 rules I can paste at the top of any
   prompt. Each rule must be testable (Yes/No).
3. Add these fixed rules: {{spelling variant; brand names; banned phrases;
   number conventions}}.
OUTPUT: Numbered rules only.
```
**Tip:** save the result and paste it into PT-14, PT-16 and PT-30.

### PT-12 · Number-integrity diff
`Advanced` · **Best in:** a *different* chat from the one that rewrote · **Use when:** after every rewrite, summary or translation.

```text
SOURCE: {{original text}}
REWRITE: {{new text}}
TASK: List EVERY number, percentage, currency amount, date and unit in BOTH.
OUTPUT: Table: Value in source | Value in rewrite | Status (Same / Changed /
Rounded / Missing / NEW) | Meaning changed? (Y/N) | Issue type (% vs pp,
mean vs median, period, unit, rounding, invented).
Then list any claim in the rewrite that is stronger than the source supports.
```

### PT-13 · Honest framing options
`Advanced` · **Best in:** Gemini · **Use when:** one number could be presented in several ways.

```text
FACT: {{e.g. value A vs value B, with units and base}}
TASK:
1. Give every TRUE framing of this fact (absolute, relative %, multiple,
   per-unit, over time, per customer).
2. For each: the impression it creates (small/large), the risk of
   misreading, and the audience it suits.
3. Recommend one framing for {{audience}} and justify it in one sentence.
CONSTRAINTS: Flag any framing that would be technically true but misleading.
```

## D. Build the deck

### PT-14 · Universal deck-generation recipe
`Core` · **Best in:** Gemini Canvas, Gemini in Google Slides, Gemini Notebook (also Canva AI) · **Use when:** you have titles and evidence and want a first draft.

```text
Create a {{n}}-slide presentation for {{audience}} to {{decision/ask}}.
Use these action titles exactly, one per slide: {{1..n}}.
Evidence per slide: {{numbers + sources}} / use only the attached sources.
Rules: one key visual per slide; max {{25}} words of body text; footnote
every number's source; speaker notes {{60-90}} words per slide;
{{spelling variant}}; style: {{brand description}}.
Do not add facts, terms or numbers I did not give.
```

### PT-15 · Slide spec builder
`Advanced` · **Best in:** Gemini · **Use when:** you'll render in more than one tool or reuse the content later.

```text
TASK: Convert my storyline into a SLIDE SPEC. For each slide return exactly:
SLIDE n
  title:       [action title, max 12 words]
  message:     [the one takeaway]
  evidence:    [each number + its source reference]
  visual:      [chart/layout; what to highlight; what to grey]
  notes:       [speaker notes, {{60-90}} words]
  constraints: [what must NOT appear]
GLOBAL: audience {{..}}; {{n}} slides; house voice: {{paste spec}}.
INPUT: titles {{..}}; evidence {{..}}.
SELF-CHECK: if a slide needs a number not in the evidence, write "MISSING".
```

### PT-16 · Spec-locked render
`Advanced` · **Best in:** any slide-generating tool · **Use when:** you want a tool to draw your spec without "improving" it.

```text
Build exactly this slide spec. Treat titles, numbers and notes as LOCKED:
do not reword, round, add or remove them. You may choose layout and styling
within the visual instruction for each slide.
If anything in the spec is impossible to render, list it at the end
instead of changing it.
{{paste spec}}
```

### PT-17 · Show-your-work data analyst
`Advanced` · **Best in:** Gemini with the spreadsheet uploaded · **Use when:** any number on a slide is calculated (totals, weighted averages, % change, costs).

```text
Using the attached {{file}} ONLY, compute with code and SHOW THE CODE:
{{1. metric … 2. metric …}}
OUTPUT: Table: Metric | Value | Formula | Sheet/cells used.
CONSTRAINTS: Do not estimate. If data is missing, say "MISSING" and name it.
State any assumption (e.g. weighting) explicitly.
```
**Why:** language models often make small arithmetic slips. Code makes the calculation checkable.

### PT-18 · Speaker notes & timing
`Core` · **Best in:** Gemini

```text
For each slide below, write speaker notes I can say in {{2}} minutes
(about 130 words per minute). Conversational, first person, {{spelling}}.
Start each with the slide's key point; end with a transition sentence.
Mark [PAUSE] where a number should land.
Slides: {{titles + content}}
```

## E. Visual design & data

### PT-19 · Chart chooser
`Core` · **Best in:** Gemini

```text
Message: "{{action title}}". Data: {{table}}.
Recommend the best chart type and one alternative (one sentence each),
which single data point to highlight, what to put in grey, and exact
steps to build it natively in {{Google Slides}}.
```

### PT-20 · Design critic + alt text
`Core` · **Best in:** Gemini with a screenshot (or the Gemini panel in Slides)

```text
[Attach slide screenshot] You are a presentation designer.
1. What does the eye see first, second, third? Does that match the title?
2. Best chart type for this data and message, one sentence why.
3. 3 specific layout fixes (position, size, colour). No new content.
4. Contrast issues and any meaning carried by colour only.
5. Alt text (max 40 words) that states the takeaway.
```

### PT-21 · Design system as a prompt
`Advanced` · **Best in:** Gemini · **Use when:** you want consistent, rule-based design critique across a team.

```text
Turn these brand choices into a DESIGN SYSTEM of max 15 testable rules
(Yes/No) I can paste before any slide or chart request:
Colours: {{primary, text, muted, background, accent, context grey}}.
Fonts: {{heading, body}}; minimum sizes for screen-sharing.
Grid: margins, title position, max words per slide.
Chart rules: one message per chart; one highlighted series; direct labels;
bar axes from zero; reference lines for targets.
Then list the 3 rules most often broken in corporate decks.
```

### PT-22 · Accessibility audit
`Advanced` · **Best in:** a model that accepts images · **Use when:** before any deck is shared on screen or sent.

```text
[Attach screenshot] Audit for accessibility and screen-sharing.
OUTPUT: Table: Check | Pass/Fail | Evidence | Fix.
Checks: text contrast >= 4.5:1 (state colours + estimated ratio); meaning by
colour only; smallest font (>= 18 pt body); red/green pairing; direct
labels; reading order vs title; alt text states the takeaway.
```
**Watch for:** contrast estimated from screenshots is approximate. Verify borderline cases with the hex values in a contrast checker.

## F. Quality control

### PT-23 · Red-team verdict table
`Core` · **Best in:** Gemini Notebook with your sources (not the chat that drafted)

```text
You are the final reviewer before this goes to {{audience}}. Using ONLY the
attached {{sources}} as ground truth, red-team this draft: {{paste}}.
OUTPUT: Table: Claim | Verdict (Correct / Misleading / Wrong / Unsupported) |
Evidence (quote + location) | Corrected wording.
Be strict about % vs percentage points, median vs mean, and periods.
```

### PT-24 · Number reconciliation
`Core` · **Best in:** any AI with the sources attached

```text
List every number, percentage, date and currency amount in the attached
deck. For each: slide | value shown | exact source line | match? (Y/N) |
issue (rounding, unit, % vs pp, mean vs median, period).
Finish with any totals that do not add up.
```

### PT-25 · Seeded-error reviewer test
`Advanced` · **Best in:** Gemini Notebook, or a fresh Gemini chat with a different model · **Use when:** you want to know how much to trust an AI reviewer.

```text
[Before using: plant {{5}} known errors of different types in a copy of your
deck and note them privately.]
You are the final reviewer. Ground truth = attached sources ONLY.
Check EVERY claim; do not stop after the first few issues.
OUTPUT: Table, one row per claim: Slide | Claim | Verdict | Evidence |
Corrected wording.
{{paste deck}}
[After: recall = planted errors caught ÷ planted. Log the types it missed.]
```

## G. Delivery

### PT-26 · Tough-questioner rehearsal
`Core` · **Best in:** Gemini (Gemini Live voice works well)

```text
Act as a sceptical {{role}} in a {{15}}-minute {{meeting}}. Here is my deck:
{{paste}}. Ask one tough question at a time. After each answer, score it
1-5 for clarity and evidence and suggest a stronger 2-sentence answer.
Stop after {{6}} questions and summarise my weak spots.
```

### PT-27 · Q&A war game + backup slides
`Advanced` · **Best in:** Gemini

```text
Deck: {{paste}}. Audience: {{roles}}.
1. Generate the {{15}} hardest questions (>= 2 per role, 3 number "gotchas").
2. Score: Likelihood (1-5) x Damage if answered badly (1-5) = Risk.
3. For the top 5: a 2-sentence answer from my evidence ONLY; whether it needs
   a backup slide (give its action title).
4. List questions I cannot answer from my evidence: gaps to close, not to
   improvise.
```

### PT-28 · Pre-read email
`Core` · **Best in:** Gemini

```text
Write a pre-read email (max 150 words) for {{audience}} summarising this
deck: subject line with the ask; 1-sentence recommendation; 3 bullet reasons
with numbers; decision needed and by when. Tone: confident, plain,
{{spelling}}. Deck: {{paste}}
```

### PT-29 · Translation with number lock
`Core` · **Best in:** Gemini

```text
Translate these slide titles and notes into {{language}} for a {{country}}
corporate audience. Keep all numbers, product names ({{names}}) and units
unchanged. Formal but natural business register.
OUTPUT: Two-column table (Source | Translation); flag terms a native
reviewer should check.
```
**Tip:** run PT-12 on the translation afterwards.

## H. Reuse

### PT-30 · Build your Presentation Coach (Gemini Gem)
`Advanced` · **Best in:** Gemini → Gems → New Gem (share it in Workspace; Gems don’t run in Temporary chat)

```text
You are my presentation coach at {{organisation}}. For every request:
1) interview me for audience, decision and one message (max 5 questions);
2) propose an answer-first storyline with action titles (pyramid logic);
3) rewrite technical content for executives, keeping every number;
4) produce a slide spec (title, message, evidence+source, visual, notes);
5) end with a pre-flight table: numbers, claims, terms, brand,
   confidentiality, accessibility.
HOUSE VOICE: {{paste PT-11 spec}}
DESIGN SYSTEM: {{paste PT-21 rules}}
RULES: never invent data; mark assumptions; ask before using any figure
without a source; recommend a final review in Gemini Notebook against the sources.
```

---

## Advanced patterns

These patterns combine templates. Use them when a single prompt isn't reliable enough.

### X-1 · The six-step chain
Run as separate prompts, saving each output and pasting it into the next. Small steps with checks between them beat one giant prompt.

```text
1. PT-01  brief            → you approve the brief
2. PT-05  storyline        → PT-07 stress test → PT-09 blind read
3. PT-10/11  reframe       → PT-12 number diff
4. PT-15  spec             → PT-16 render in 1-2 tools
5. PT-17  verify maths in code
6. PT-25  seeded-error review in Gemini Notebook → PT-27 Q&A war game
```

### X-2 · "Write my prompt" (meta-prompting)
`Advanced` · **Use when:** you're repeating a task and want an optimised prompt for it.

```text
I need a reusable prompt for this task: {{describe task, audience, inputs,
desired output}}. Here are 2 examples of good outputs: {{paste}}.
Write the prompt using ROLE / CONTEXT / TASK / CONSTRAINTS / OUTPUT /
SELF-CHECK. Mark the variables {{like_this}}. Then list 3 ways the prompt
could fail and add a line to prevent each.
```

### X-3 · Rubric judge
`Advanced` · **Use when:** comparing two drafts, two tools or two versions.

```text
Score each option against this rubric (0-2 per criterion, quote evidence for
each score): {{criteria}}. Then give totals and the single change that would
most improve the lower-scoring option. Do not reward length.
Option A: {{..}}  Option B: {{..}}
```

### X-4 · Consistency check (run three times)
`Advanced` · **Use when:** a judgement matters (e.g. "which storyline?", "is this claim supported?").
Run the same prompt three times, in fresh Gemini chats or with different models from the picker. **Trust what is stable** across runs. Anything that changes between runs is a sign of uncertainty, and you need to check it by hand.

### X-5 · Author / critic / judge
`Advanced` · **Use when:** the stakes are high.
Model A drafts. Model B critiques with PT-23 or PT-25. Model A revises, *responding to each critique point*. **You** are the judge: accept or reject each change yourself.

### X-6 · Structured output for reuse
`Advanced` · **Use when:** you want to paste the result into a spreadsheet, a slide tool or another prompt.

```text
Return ONLY a {{markdown table / JSON array}} with these fields:
{{field: type, description}}. No commentary before or after.
If a value is unknown, use null; never guess.
```

---

## Department variables

Use these to fill the `{{variables}}` quickly for common decks.

| Department | Typical audience | Typical decision / ask | Key evidence to ground on |
|---|---|---|---|
| Product | Leadership, Product council | Approve rollout / prioritise roadmap item | Usage, retention, experiment results |
| Marketing | CMO, campaign approvers | Approve campaign + budget | Funnel data, test results, audience size |
| Finance | CFO, budget owners | Explain variance; approve guardrails | Actuals vs budget, drivers, forecast |
| Operations / CX | COO, Head of CX | Fund fixes to top ticket drivers | Ticket volumes, root causes, CSAT |
| HR / People | Leadership, HR council | Approve programme / policy | Survey data, adoption, cost per head |
| Partnerships | External partner | Agree pilot or placement | Audience reach, case studies, pilot terms |

*Use synthetic or approved data only. Never paste confidential data into tools your organisation hasn't approved.*
