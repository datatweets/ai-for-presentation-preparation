
# Module 5 (Advanced): design system, annotated chart, accessibility audit

**Runs alongside:** Core Exercise 5 (12 min, Gemini side panel in Google Slides) · **Uses:** your draft deck, P3 · **Output:** design-system prompt + one rebuilt chart slide + audit table

## The technique

Core participants ask an AI to critique one slide. Advanced participants give the AI **rules to critique against**, and make the chart itself carry the argument:

1. **Design system as a prompt.** Colours, fonts, sizes, grid and chart rules, written as tokens. A critique against explicit rules is consistent and repeatable. A critique against "make it look good" depends on the model's taste.
2. **Annotated chart.** Executives don't read charts; they read **annotations**. The best chart slide has one highlighted data point, a reference line (e.g. the 92% gate) and a short label that states the takeaway on the chart itself.
3. **Accessibility audit.** Contrast ratio, meaning carried by colour alone, font sizes for screen-sharing on Google Meet, and alt text. These are checks with right answers, so they suit AI well, as long as you verify the ratios.

## The challenge (12 min)

**Step 1: Write the design system (2 min).**

```text
PA-10  DESIGN SYSTEM AS A PROMPT                                     (Gemini)
Turn these brand choices into a DESIGN SYSTEM of tokens and rules that I can
paste before any slide or chart request:
- Colours: primary [#0D807D teal], text [#1B2B34], muted [#5B6B73],
  background [#FFFFFF], highlight [one accent colour], grey for context.
- Fonts: [heading font, body font]; minimum sizes for screen-sharing.
- Grid: margins, title position, max words per slide.
- Chart rules: one message per chart; highlight one series; grey the rest;
  direct labels instead of legends; start bar axes at zero; reference lines
  for targets.
Return max 15 rules, each testable (Yes/No). Then list the 3 rules most often
broken in corporate decks.
```

**Step 2: Rebuild the language-accuracy chart (4 min).**

```text
PA-11  ANNOTATED CHART SPEC                                          (Gemini)
Design system: [paste PA-10 output]
Message (action title): "[e.g. Accuracy meets our 92% bar for three
languages — Tamil needs the fix]"
Data (P3, Language sheet): English 96.1, Bahasa Melayu 94.8, Mandarin 92.3,
Tamil 88.7 (first-attempt recognition %, share of sessions 52/31/11/6%).

1. Recommend the chart type, and say why it beats the alternatives.
2. Specify: sort order, which bar to highlight, reference line (value + label),
   axis range, and data labels.
3. Write the on-chart annotation (max 12 words).
4. Give exact build steps for [Google Slides] using a NATIVE
   chart (not an image).
5. Write alt text (max 40 words) that states the takeaway.
```

Build it natively. The **92% gate line** and the **highlighted Tamil bar** should make the action title visible at a glance.

**Step 3: Accessibility audit (2 min).** Screenshot the slide and attach it:

```text
PA-12  ACCESSIBILITY AUDIT                                 (Gemini with a
                                                            screenshot attached)
Audit this slide for accessibility and screen-sharing. Return a table:
Check | Pass/Fail | Evidence | Fix
Checks: (1) text contrast >= 4.5:1 (state the colours you see and the
estimated ratio); (2) any meaning carried by colour only; (3) smallest font
readable on a shared laptop screen (>= 18 pt body); (4) red/green used
together; (5) chart has direct labels; (6) reading order matches the title;
(7) alt text present and states the takeaway.
```

AI estimates contrast from screenshots, and those estimates are **approximate**. For any borderline result, check the hex values in a contrast checker (e.g. WebAIM).

**Step 4: Apply the system to the whole deck (4 min).** Core participants run a whole-deck edit (P-21) in the **✦ Gemini side panel** in Google Slides. You run yours from your design system instead. Paste your PA-10 spec into the panel with:

```text
PA-15  DESIGN-SYSTEM WHOLE-DECK EDIT          (Gemini side panel in Google Slides)
Apply this design system to every slide: [paste your PA-10 spec].
Keep every number, label and action title exactly as written. Do not add
content. Then list what you changed, slide by slide, and any slide where
the system could not be applied.
```

Open the change summary and check three things: did any number or title move; is the highlight colour used only for the element that proves each title; does any chart still mix categories (e.g. noisy stations on a language axis)? If anything broke, undo with File → Version history.

## Success criteria

- [ ] The design system has 15 rules or fewer, all testable.
- [ ] The chart is **native** (editable), sorted, with one highlighted bar, a labelled 92% line and an annotation.
- [ ] The audit passes on contrast, colour-only meaning and font size.
- [ ] The alt text states the takeaway, not just "a bar chart".

## Stretch

- **One-slide dashboard.** Design a slide-1 "decision dashboard" with four KPI tiles (time to pump, CSAT, Phase 1 accuracy, cost at scale) plus the ask. Ask the AI to critique it against your design system.
- **Two-dimension story.** Language *and* noise both drive accuracy. Ask for the best way to show both without a cluttered chart (e.g. small multiples, or a separate callout for highway R&R at 85.2%).
- **Colour-blind check.** Ask the model which pairs of your palette become hard to tell apart for deuteranopia, then adjust.

## Traps seen in testing

- AI critics **suggest adding things** (icons, extra charts). The Core rule still applies: *no new content*. Fix, don't add.
- Models often **recommend a pie chart** for share of sessions by language. Four slices is acceptable, but a sorted bar is clearer and matches the accuracy chart.
- In a chart of language accuracy, mixing in the noisy-station figure (85.2%) **confuses two different dimensions**. Gemini Canvas and Gemini in Google Slides both did exactly this in our demos.
