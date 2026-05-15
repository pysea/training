# F2 — Prompting Essentials

> Foundation module 2 of 5. Read time: ~15 minutes. Practice time: ~30 minutes the same day. The highest-leverage chapter in this program.

---

## What you'll be able to do after this

- Write a first prompt that gets a useful output in ≤ 2 attempts on most tasks.
- Diagnose a bad output in under a minute and fix it on the next attempt.
- Use four reusable prompt patterns covering ~80% of your work.
- Decide when to keep iterating in a single chat vs start over fresh.

---

## The task this chapter sets you up for

It is Tuesday. Three things on your desk:

1. A 12-page consultation paper you need to summarize for the team by tomorrow.
2. A draft client email that reads stilted and you want to fix.
3. A list of 40 questions for a DDQ where you have 32 prior answers in the firm library.

For each one, you have 90 seconds to write a prompt that returns something usable. This chapter is how.

---

## The single most useful thing to know about prompting

A boring, well-structured prompt beats a clever, vague one every time.

You do not need clever phrasing. You do not need magic words. You need to give Claude the same things you would give a smart but unfamiliar colleague: *who you are, what's going on, what you want, and what good looks like.*

That is the entire framework. The rest of this chapter unpacks it.

---

## The four levers — Role, Context, Task, Format

Every prompt that works has these four parts, in some order. Most prompts that fail are missing one or more. Use them as a checklist before sending.

### 1. Role — who Claude should be when answering

State the perspective you want Claude to take. Not "you are a brilliant AI" — that does nothing. Useful role-setting is concrete and constraining.

| Weak | Strong |
|---|---|
| "Act as an expert." | "Act as an experienced asset-management compliance officer reviewing this marketing draft." |
| "You're a writer." | "You're an internal communications writer at a French asset manager. Audience: institutional clients in English." |

The role shapes vocabulary, register, and what Claude pays attention to. It is the cheapest way to move output quality.

### 2. Context — what Claude needs to know to do the job

Three sub-questions:

- **What is the situation?** ("This is the monthly factsheet for our European Equities strategy.")
- **What is the source material?** Attach or paste it. Do not paraphrase it.
- **What is the goal of the wider task?** ("This goes to professional clients; brand voice is sober, fact-led.")

Context is the most common missing lever and the one with the biggest payoff when you add it.

### 3. Task — what to do, concretely

Imperative. Specific. One main action plus the conditions on it.

| Weak | Strong |
|---|---|
| "Summarize this." | "Produce a 1-page digest with three sections: headline takeaways, any forward-guidance change with the exact quote, and three questions a sceptical PM would ask." |
| "Help me with this email." | "Rewrite this draft to keep the same content but tighten it to under 150 words and shift the register from corporate to direct. Keep the closing line as is." |

Two tests for a good task statement: a colleague reading it would know exactly what to produce, and there is a clear "done" signal.

### 4. Format — what the output should look like

State the shape. Bullet points, a table, paragraphs, a slide outline, a numbered list. State the length. State any sections.

Output format is the lever that makes outputs reusable. A 1-page table you can paste into Word is more useful than a wall of prose, even if the prose is technically better.

---

## A useful 5th lever — Examples

When the task is unusual, or the style matters, **show, don't tell**. One example of a good output is worth a paragraph of description.

```
Here are two previous monthly commentaries we sent. Match the
register, structure, and rhythm:

[paste commentary 1]
[paste commentary 2]

Now write the commentary for this month from the data below.
```

Use one example for simple style transfer. Use two or three when there is variation Claude needs to learn. More than five examples is almost never necessary.

---

## Putting it together — a worked example

**Task at hand.** Compress a 12-page consultation paper into 5 bullets for the team Slack.

**Prompt v1 (the bad version).**

```
summarize this paper
```

What happens: a generic 6-bullet executive summary that could describe any consultation paper. Half the bullets are about how the paper is structured rather than what it says.

**Diagnose.** Missing Role, missing Context, vague Task, no Format. All four levers.

**Prompt v2 (the fixed version).**

```
You are an asset-management compliance officer scanning regulatory
consultations to surface what matters for our firm.

The attached paper is an AMF consultation on [topic]. We are a Paris-
based asset manager running European equity and multi-asset
strategies; we are not a custodian and not a broker.

Read the paper and produce 5 bullets in this format:

- [Proposed change in plain English — 1 line]
  Impact for us: [1 line, "high / medium / low / not applicable" plus
  why]

If a proposed change does not apply to us, do not include it.
End with: "Open questions for legal — 2 items max."
```

Same model, same paper, two extra minutes spent on the prompt. Output is now 5 specifically relevant bullets plus 2 sharp questions. The team reads it in 90 seconds.

The skill is not writing the v2 prompt from scratch. The skill is writing v1, looking at the output, and seeing in 30 seconds which levers are missing.

---

## The 30-second diagnosis loop

When the output is not what you want, scan in this order:

1. **Is anything materially wrong?** Wrong numbers, wrong fund, wrong jurisdiction, factual error. → Fix Context. Give Claude the source.
2. **Is it answering the right question?** → Fix Task. Be more specific about what you want.
3. **Is it the right shape?** Right length, right structure, right format. → Fix Format.
4. **Is the voice off?** Too generic, too breezy, too corporate. → Fix Role.
5. **Is it lacking style examples?** → Add Examples.

Make one change per attempt. If you change three things at once and the output improves, you don't know which change helped.

---

## Four reusable prompt patterns

These four cover ~80% of recurring work in this audience. Save them as Skills (see `products/P5-features/skills.md`) or as starter messages inside a Project. Reuse, don't reinvent.

### Pattern A — Document compression / digest

```
Role:    You are [audience-appropriate role].
Context: [source description and where it comes from]
Task:    Read the attached document. Produce a [length] digest
         covering [N specific sections]. For each section, give
         [requirement: one quote, one impact assessment, etc.].
Format:  Markdown with H2 section headings. Total length [N words].
```

When to use: earnings call digests (Research), regulatory consultation summaries (Legal / Compliance), client-meeting recaps (Client Services / Sales).

### Pattern B — Draft-and-tighten

```
Role:    You are an internal writer at a Paris-based asset manager.
         Brand voice: sober, precise, fact-led, no marketing puffery.
Context: This draft goes to [audience]. The goal is to [purpose].
Task:    Rewrite the draft below. Keep all content correct. Improve
         clarity, tighten to [target length], and shift the register
         from [current] to [target]. Flag in [TAG] any claim you are
         unsure about.
Format:  Output the rewritten draft only. After the draft, list any
         [TAG] claims you flagged.

[paste draft]
```

When to use: factsheets and pitch copy (Marketing), client emails (Client Services / Sales), board notes (Finance).

### Pattern C — Q&A against source

```
Role:    You answer questions strictly from the attached documents.
         If the answer is not in the documents, say "Not in source"
         and stop.
Context: [What the documents are.]
Task:    Answer the questions below. For each answer, include the
         exact quote you based it on, in italics, and the section
         or page where it appears.

Questions:
1. ...
2. ...
3. ...
```

When to use: DDQ / RFP answers grounded in the firm library (Client Services), legal questions against contract text (Legal), research questions against 10-K + transcript (Research).

This pattern is the single best defense against fabrication. **It forces Claude to quote rather than invent.**

### Pattern D — Variants / brainstorm

```
Role:    You generate options, not opinions.
Context: [Situation.]
Task:    Produce [N] distinct options for [thing]. Each option should
         take a different angle — [specify the dimensions of variation].
         Do not rank them. Do not editorialize. After the list, in one
         sentence each, name the strongest objection to each option.
Format:  Numbered list. Each option ≤ 25 words.
```

When to use: LinkedIn copy variants (Marketing), subject lines and follow-up angles (Sales), question lists for prospect meetings (Sales / Research).

---

## Multilingual prompting — for Client Services and Sales

Two things to know:

1. **Tell Claude both languages and both registers.** "Translate to French, in the formal register appropriate for an institutional fund selector, preserving the technical fund terminology in its standard French form." This beats "translate to French."
2. **Verify regulated phrases.** Some marketing phrases have canonical French equivalents under MiFID II. Don't let Claude paraphrase them. Provide the canonical phrase or have Compliance check.

Worked example:

```
Translate the attached client email to French.
Audience: a fund selector at a French private bank.
Register: vouvoiement, formal but warm, no anglicisms.
Preserve in their canonical French form: "investisseur professionnel,"
"document d'information clé," "PRIIPs."
If a phrase is in English that you suspect has a regulated French
form, leave the English in [BRACKETS] and flag it at the end.
```

---

## When to keep iterating vs start over

Three signs you should **start a new conversation**:

1. The conversation has gone for 20+ turns and Claude is drifting from the original task.
2. You have changed the goal mid-conversation and Claude is still anchored on the old goal.
3. You attached the wrong document earlier and want a clean run.

Three signs you should **keep iterating in the same chat**:

1. You are building something stepwise (research note → polish → translate → check).
2. The conversation has useful state Claude needs (a definition you settled on, a redlined draft).
3. You are converging — each turn is producing better output than the last.

Rule of thumb: if the next instruction is "and now do X with what you produced," stay in the chat. If the next instruction is "forget that — instead do Y," start a new one.

---

## Common failure modes and quick fixes

| What you see | Most likely cause | Quick fix |
|---|---|---|
| Generic, could-be-about-anything output | Missing Context | Attach the source. Name the audience. |
| Right shape, wrong content | Missing or vague Task | Be specific about what each section must contain. |
| Right content, wrong shape | Missing Format | State length, structure, headings. |
| Voice is off, too "AI" sounding | Missing Role and Examples | Set a concrete role; paste 1–2 examples in your house voice. |
| Fabricated numbers, dates, or quotes | No source attached, or weak grounding | Attach the source; switch to Pattern C ("answer strictly from the documents"). |
| Refuses or hedges excessively | Unclear that this is your own work / internal use | Add context: "this is for an internal team document at my own firm, all data is internal." Still verify before sending. |
| Output is correct but boring | Missing Role + Examples | Set a sharper role; paste an example of a piece of writing whose voice you want. |

---

## Try this today — the rewrite drill

Take a bad prompt you have actually sent (one of yours, from earlier today, that gave you mediocre output). Rewrite it using all four levers — Role, Context, Task, Format. Send both to Claude in the same model, in separate chats. Compare.

The point is not that v2 is better. The point is that you can feel which lever did the work.

---

## Recall — test yourself without scrolling up

1. Name the four levers.
2. When the output is bad and you do not know what to change, which lever do you try first?
3. Which of the four reusable patterns forces Claude to quote source material rather than invent?
4. What is the one rule about how many changes to make per attempt — and why?
5. When should you start a fresh conversation vs keep iterating?

---

## Application assignment (within 48 hours)

Pick one recurring weekly task in your job — something you do every Monday, every month-end, every Friday morning. Build a Pattern A / B / C / D prompt for it. Use it once on a real piece of work. Save the prompt (in a notes app, a Project starter, or a Skill — whichever you can find again).

Bring the prompt to your next session. We will review three of them live.

---

## Where to go next

- `F3-choosing-the-right-model.md` — which model for which job.
- `F4-evaluating-outputs.md` — the 4-check rubric before you trust an output.
- `F5-responsible-use.md` — what never to paste, and why.
- Your role playbook — patterns applied to your actual work.
