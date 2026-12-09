
# Module 1 (Advanced): power map and blind rehearsal

**Runs alongside:** Core Exercise 1 (8 min) · **Uses:** P1 case brief, P2 notes · **Output:** brief + pre-wire table

## The technique

The Core track writes a brief for "the audience". Real decision meetings are not one audience. They are six people with **different power, different stakes and different hidden agendas**. A presentation is often won or lost *before* the meeting, in the one-to-one conversations (the "pre-wire").

Three moves:

1. **Power map.** For each person, decide their **decision role** (decider, influencer or veto holder), their **default stance** and **what they personally gain or lose**.
2. **Blind rehearsal.** In the Core track, *you* tell the AI what each executive worries about, so it can only repeat your own assumptions back to you. In the Advanced track, the AI gives each executive a **secret concern you have not seen**, and you have to discover it through rehearsal. This is closer to a real meeting.
3. **Pre-wire plan.** Decide who you meet *before* the committee meets, and what you need from each of them.

## The challenge (8 min)

**Step 1: Power map (3 min).** In a private chat, run PA-01.

```text
PA-01  POWER MAP                                                 (Gemini)
You are a corporate strategy adviser. I am presenting to this committee:
[paste the stakeholder table from P1].
Decision sought: [approve phased rollout of Voice Fuelling + RM180k fix budget].

For each person, return a table:
Person | Decision role (Decider / Influencer / Veto) | Default stance (For /
Neutral / Against) and why | What they personally gain or lose if we say yes |
The one fact from my evidence that moves them most | Risk if ignored (H/M/L)

Rules:
- Base stances ONLY on the role descriptions given. Mark every assumption
  with [ASSUMPTION].
- Name exactly one person whose objection could stop the decision on its own,
  and explain why.
- Do not invent numbers.
```

**Check:** Did the AI identify the Head of Legal/DPO as a possible veto (PDPA, voice-data retention)? Did it notice that the CTO *owns* the September GA gate, and that the overall recognition rate (94.8%) is below that gate's 95% threshold? If it missed either, add them yourself.

**Step 2: Blind rehearsal (3 min).** Open a **new** Gemini chat, with a different model from the picker if you can. Run PA-02 and do **not** ask to see the hidden agendas until the end.

```text
PA-02  BLIND REHEARSAL WITH HIDDEN AGENDAS                       (Gemini)
Simulate this committee: [list the 6 roles]. Context: [paste my brief].

Before we start, privately assign each member ONE hidden concern that a real
executive in that role might plausibly have but would not say openly at first
(e.g. budget pressure, a past failure, a turf issue, personal reputation).
Do NOT reveal them.

Then run the meeting: one executive asks me one question at a time. Ask
surface questions first, and let the hidden concern show only if my answer is
weak. After 6 questions, STOP and reveal:
1. each hidden concern;
2. whether I uncovered it (Yes / Partly / No);
3. the single sentence I should have said to address it.
```

**Step 3: Pre-wire table (2 min).** Turn what you learned into a plan. Add this table to your brief:

| Who | Meet before the committee? | What I need from them | What I will show them | Fallback if they say no |
|---|---|---|---|---|
| e.g. DPO | Yes, 15 min | Confirm DPIA-VF-03 covers GA | Retention wording (30 days, opt-in only, 41% opted in) | Launch with voice-clip retention off |

## Success criteria

- [ ] Every stakeholder has a decision role, and **at least one** is marked as a veto.
- [ ] You uncovered at least **3 of 6** hidden concerns in the blind rehearsal.
- [ ] Your pre-wire table has **at least 2 meetings** before the committee, each with a concrete "what I need".
- [ ] No number appears in your brief that is not in P2 or P3.

## Stretch

- **Pre-read or live deck?** Ask the AI to argue both sides: should this be a 1-page pre-read sent 48 hours earlier plus a 3-slide live deck, or a 6-slide live deck only? Decide, and write one sentence on why.
- **Weight the room.** Ask the AI which **two** members' support is enough to carry the decision, and how your slide 1 should change if you design it for those two.

## Traps seen in testing

- AI power maps **invent internal politics** ("the CFO and CTO have a history of conflict"). These are fiction. Delete anything not grounded in the P1 role descriptions.
- Simulated executives are **too polite by default**. If the rehearsal feels easy, add: *"Be as sceptical as a real executive whose budget is being cut."*
- The AI may say "we never store voice data". That is **false**. Clips are kept for 30 days for users who opt in. Legal explicitly asked us never to say this.
