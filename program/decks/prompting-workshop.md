---
marp: true
theme: default
paginate: true
header: "Foundation workshop — Week 1"
footer: "Internal · IM Global Partners"
---

<!--
FOUNDATION WORKSHOP DECK — WEEK 1
==================================
Format: Marp Markdown.

Audience: one team at a time (or cross-team cohort up to ~15).
Duration: 90 minutes — 35 min input, 40 min practice (2 rounds), 15 min recall + responsible use + close.
Facilitator: champion + program owner.

Materials referenced:
- foundation/F1-claude-101.md
- foundation/F2-prompting-essentials.md
- foundation/F3-choosing-the-right-model.md
- foundation/F5-responsible-use.md

Run sheet is in `03-facilitator-playbook.md` under "Session 1 — Foundation workshop."

Practice is ≥ 40% of the time. If you compress this deck, compress lecture slides, never practice.
-->

# Claude — the foundation

90 minutes · Week 1

By the end of today: a prompt you wrote, on real work, that produced something you'd use.

<!-- SPEAKER: 60 seconds. Don't read the slide. Frame the goal. -->

---

## Three things you'll be able to do by the end

1. Predict, in 10 seconds, whether Claude will help with the task on your screen.
2. Write a prompt using a 4-lever framework that gets useful output in ≤ 2 attempts.
3. Know the two hard rules of what never to paste.

<!-- SPEAKER: 30 seconds. These are the outcomes. Refer back at the end. -->

---

## What is Claude, in one sentence?

A language model: it reads what is in front of it and produces text that should plausibly follow.

<!-- SPEAKER: Pause. This is the entire foundation. Everything else explains it. 30 seconds. -->

---

## What Claude reads — exactly

- The chat history of **this conversation**
- Any **files / images / text** you attached
- Any **Project knowledge** if you're in a Project
- Any **Memory items** if Memory is on
- Any **search results** if web search is on

It does NOT see your previous chats, your inbox, your laptop, or the live internet — unless you've connected them.

<!-- SPEAKER: 90 seconds. Privacy matters because Claude can't leak what it never saw. Quality matters because most "Claude got it wrong" traces back to "I didn't give it what it needed." -->

---

## What Claude is good at — what it is not

**Good at.** Summarizing. Drafting. Restructuring. Translating. Brainstorming. Reading documents.

**Not reliable at.** Arithmetic. Specific numbers, names, dates. Citations. Knowing today's news. Your firm's policies until you load them.

<!-- SPEAKER: Two short lists. Don't elaborate. The point is the framing: fluent generalist, poor arithmetic, sometimes invents plausible details. -->

---

## The four knobs you control

1. **Surface** — am I in the right place?
2. **Model** — Haiku, Sonnet, or Opus?
3. **Context** — did Claude have what it needed?
4. **Prompt** — was the instruction clear?

When output is bad, try **Context first**. It's the cheapest fix and the most common cause.

<!-- SPEAKER: 60 seconds. The four knobs are the diagnosis framework. -->

---

## A live demo — version 1

Real-like task on screen. Prompt v1: "summarize this earnings call."

Watch the output. Three issues. Find them with me.

<!-- SPEAKER: Use a sanitized 1-page transcript on screen. Type the prompt live. Read the bad output aloud. Highlight: too generic; missed the guidance change; no specifics. ~3 minutes. -->

---

## What was missing?

| Lever | Missing? |
|---|---|
| Role | Yes — no perspective set |
| Context | Yes — Claude doesn't know what matters to us |
| Task | Vague — "summarize" |
| Format | None — output is whatever Claude chose |

All four. Now we fix one at a time.

<!-- SPEAKER: 90 seconds. This is the diagnosis muscle. Show it visibly. -->

---

## A live demo — version 2

Same source, new prompt with all four levers.

```
Role:    You are an experienced sell-side analyst...
Context: This is the Q1 transcript for [Company]...
Task:    Produce a 1-page digest with: headline takeaways,
         any guidance change with the exact quote, three
         questions a skeptical PM would ask.
Format:  Markdown with H2 headings.
```

<!-- SPEAKER: Type the v2 prompt live. Run it. Show the output side by side with v1. ~4 minutes. -->

---

## The four levers

Memorize these. They are the entire prompting framework.

1. **Role** — who Claude is when answering.
2. **Context** — what Claude needs to know.
3. **Task** — what to do, concretely.
4. **Format** — what the output should look like.

Plus a 5th when style matters: **Examples**.

<!-- SPEAKER: 60 seconds. This is the slide they will come back to. -->

---

## Practice round 1 — 20 minutes

Right now, on your own laptop:

1. Pick one real task from your inbox or week.
2. Write a prompt using all four levers.
3. Run it on claude.ai.
4. Read the output.
5. Note: what worked, what would you change.

I'll circulate. Champion will too.

<!-- SPEAKER: This is THE moment. 20 minutes. Do not let it shrink. Walk the room. Ask "which lever was hardest?" -->

---

## Debrief — practice round 1

Three of you share, briefly. The task, the prompt, the output.

For each share:
- One thing that worked.
- One thing to change.

<!-- SPEAKER: 8 minutes. Don't let any one share run over 2 minutes. Pull in quieter people deliberately. -->

---

## Choosing the right model — Haiku / Sonnet / Opus

| Model | Use when |
|---|---|
| **Haiku** | Short, well-defined tasks. Quick rewrites. Subject lines. |
| **Sonnet** | Default. ~80% of your work. |
| **Opus** | Hard reasoning. Long inputs (≥ 80 pages). Sonnet missed something material. |

When in doubt: Sonnet. Iterate from there.

<!-- SPEAKER: 90 seconds. Don't go deep — they have the F3 manual for that. -->

---

## The 30-second diagnosis loop

Output not what you wanted? Scan in order:

1. Wrong facts → fix **Context**.
2. Wrong question answered → fix **Task**.
3. Wrong shape → fix **Format**.
4. Voice off → fix **Role**, add **Examples**.

One change per attempt. Then rerun.

<!-- SPEAKER: 60 seconds. Drive home: ONE change per attempt. -->

---

## Practice round 2 — 15 minutes

Same prompt. Either:

- Switch the model and rerun, OR
- Apply the 30-second diagnosis and improve one lever.

Read both outputs. Note which felt better and why.

<!-- SPEAKER: 15 minutes. Walk the room. The point: the "which lever did the work" intuition. -->

---

## Quick share — practice round 2

Two of you share: which lever did you change, and what did it do?

<!-- SPEAKER: 5 minutes. Compact. Move to responsible use. -->

---

## The two hard rules

> **Rule 1.** No MNPI into Claude. Ever.
>
> **Rule 2.** No client PII without redaction.

These cover ~90% of daily decisions. The rest is texture.

<!-- SPEAKER: Speak them out loud. Pause. -->

---

## The five "never paste" categories

1. Material non-public information.
2. Client personal data (without redaction).
3. Privileged legal material.
4. Pre-announcement firm-confidential material.
5. Data from systems whose terms don't permit AI processing.

<!-- SPEAKER: 60 seconds. Don't elaborate — they have F5 for the decision tree. -->

---

## If you think you just pasted something you shouldn't have

1. Stop. Don't continue the conversation.
2. Tell Compliance, immediately.
3. Don't clean it up alone.
4. Treat it as a learning event, not a punishment.

Self-reporting fast is the move that keeps you safe.

<!-- SPEAKER: 60 seconds. This is the message that gets reported back to Compliance — make it clear. -->

---

## Recall — without scrolling notes

1. The four levers?
2. The first lever to try when output is bad?
3. The default model?
4. The two hard rules?
5. The single rule on how many changes per attempt?

<!-- SPEAKER: 90 seconds. Ask aloud. If silence, call on someone you've seen engage. -->

---

## Your application assignment

Pick one recurring task you do this week.

Use any prompt pattern from `F2-prompting-essentials.md` on it.

Save the prompt somewhere you'll find it.

Bring it to next week.

<!-- SPEAKER: 60 seconds. Make it concrete. Two of those prompts will be shared at the start of the Week 2 session. -->

---

## Next week — Claude inside Office

Word. PowerPoint. Excel. 60 minutes. Hands-on.

The single highest-leverage surface for this work — because your week already lives there.

<!-- SPEAKER: 30 seconds. Tease only. -->

---

## Your champion + office hours

Champion: [name + Slack].

Office hours: [day, time, location/link]. Drop in. Bring a problem. Leave with an answer.

DM me anytime: [program owner name].

<!-- SPEAKER: 30 seconds. Names, times, links. -->

---

## L1 form — 60 seconds before you go

Slack/Teams link will appear. Four questions. Honest answers.

<!-- SPEAKER: Pin the L1 link in chat NOW. Wait for completion. -->

---

## Thank you

See you next week.

<!-- SPEAKER: Don't draw it out. -->
