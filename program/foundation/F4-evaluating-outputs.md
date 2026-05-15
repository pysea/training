# F4 — Evaluating Outputs

> Foundation module 4 of 5. Read time: ~12 minutes. Practice time: ~20 minutes. The differentiator: most AI training programs skim this chapter. Don't.

---

## What you'll be able to do after this

- Run a 4-check rubric on any Claude output in under 60 seconds.
- Name the four ways Claude most commonly fails — and recognize them in the wild.
- Spot a fabricated number, a drifted source, a plausible-but-wrong claim, or an overconfident hedge.
- Decide, in three seconds, whether an output is "ready to send" or "needs another pass."

---

## Why this chapter is the differentiator

The cost of using Claude badly at an asset manager is not "you waste 10 minutes." The cost is a number that should have been £42m turned into £43m in a board pack. A fabricated regulatory citation in a legal memo. A peer comparison that breaches MiFID II marketing rules in a pitch deck.

Most of those failures are catchable in 60 seconds — if you have the habit. This chapter installs the habit.

The skill is not "trust Claude" or "distrust Claude." The skill is **knowing what to check, in what order, every time**.

---

## The 4-check rubric

Run these on every output, in this order, before you trust it, send it, or paste a number into a deck.

### Check 1 — Factuality

> Is each factual claim verifiable in the source — or, if there is no source, would you stake your name on it?

Factual claims are: numbers, dates, names, prices, performance figures, citations, quotes, regulatory references, percentages.

For each factual claim:

- If you gave Claude a source, the claim should be **in the source**. Search for it.
- If Claude introduced a fact you did not give it, treat it as **unverified** until you have checked an authoritative source.
- If Claude is *summarizing* (no specific number, no quote), factuality matters less — but completeness matters more.

**Failure mode this catches: fabrication.** Claude produces plausible-sounding facts that do not exist. The cure is reading slowly with a copy of the source open.

### Check 2 — Completeness

> Did Claude answer the question you actually asked, or did it answer an adjacent easier question?

This is a different failure than fabrication. Claude can give you a factually accurate response that does not do the job.

Ask:

- Were all parts of my prompt addressed? (If you asked for "three sections," there should be three.)
- Did Claude *omit* something important — a guidance change, a counter-argument, an edge case?
- Did Claude add caveats so heavy that the actual answer disappeared?

**Failure mode this catches: evasion and partial answers.** Easy to miss because the output reads fine. Reading the prompt and the response side by side once is enough to catch it.

### Check 3 — Tone & Compliance

> Is this in the right voice, register, and within firm and regulatory rails?

For internal use, "right voice" is usually enough. For client-bound material it is non-negotiable.

Check for:

- **Register** — is it institutional, retail, internal, or somewhere uncomfortable in between?
- **Marketing-rule risk** — performance promises, peer comparisons, "best-in-class" claims, anything that could be challenged as misleading.
- **Brand voice** — does it sound like your firm, or like generic AI?
- **Cultural fit** — is it French-appropriate where it should be, English-appropriate where it should be?

**Failure mode this catches: subtle compliance drift and brand voice slippage.** Both are reputational; both are recoverable only by *catching them before sending*.

### Check 4 — Provenance

> Can I trace each meaningful claim back to a source — either an attached document, a Project knowledge file, or a piece of conversation context?

If you cannot answer "where did this come from?" for a claim, the claim is unsourced. Unsourced is not necessarily wrong — but it is not yet trusted.

Two practical moves:

- Use Pattern C from `F2-prompting-essentials.md` for anything where source matters: *"For each answer, include the exact quote you based it on, in italics, and the section or page where it appears."*
- If Claude gave you a claim without quoting source, ask it: *"Where did the claim about [X] come from? Quote the exact source."* If Claude cannot, you should not.

**Failure mode this catches: source drift.** The longer a conversation runs, the further Claude can drift from the documents you originally attached. Provenance is the lever that brings it back.

---

## The four common failure modes — recognize them on sight

### Failure mode 1 — Fabrication

What it looks like: a specific, plausible, professional-sounding fact that **is not real**.

```
"The fund outperformed its benchmark by 87 basis points over the
quarter, driven by overweight positioning in industrials."
```

The number 87 may have been invented out of thin air. The "driven by industrials" may have nothing to do with the actual attribution. Both *sound* like the kind of sentence a fund commentary contains. Both could be wrong.

**Where it happens most.** When you ask for specifics ("what was the return") without attaching the data. When Claude is summarizing across many sources at once. Legal citations and regulatory references are especially prone.

**Cure.** Pattern C ("answer strictly from the documents"). Or: don't ask Claude for numbers. Paste them in and ask Claude to write *about* them.

### Failure mode 2 — Source drift

What it looks like: the answer was right at turn 3, but by turn 12 Claude is paraphrasing a paraphrase of a paraphrase, and the original document has receded into the haze.

```
You: "Read the 10-K. What were revenue and growth?"
Claude: [accurate quote from the 10-K]

(10 turns of Q&A later)

You: "What was the segment breakdown?"
Claude: [a plausible breakdown that doesn't actually appear in the
document anymore — Claude is filling in based on industry priors]
```

**Where it happens most.** Long single conversations. Multi-document Q&A. When you've added information that overrides the original source.

**Cure.** Periodically re-anchor: *"From the attached 10-K, quote the exact line about [topic]."* Start a fresh chat if drift has set in. Use Projects to keep the source loaded.

### Failure mode 3 — Plausible-but-wrong

What it looks like: surface-level correct, subtly off. Same shape as a right answer; details that don't quite fit.

```
"Under MiFID II, professional clients are defined as institutional
investors meeting certain criteria such as AUM above €500,000."
```

The threshold is wrong. Most readers will not notice. The reader's lawyer will.

**Where it happens most.** Anything regulatory or numeric, especially when the prompt has no source. Translations of technical phrases. Cited cases and rules. Recent events Claude was not trained on.

**Cure.** Treat any specific regulatory threshold, named case, or "X must do Y" claim as a hypothesis until you check an authoritative source. For regulatory content, never let Claude be the source — Claude is the drafter, not the authority.

### Failure mode 4 — Overconfidence

What it looks like: Claude states an uncertain thing with the same calm authority as a certain thing. Hedges, if present, are buried.

```
"The Fed will cut rates 75 basis points in 2026, which will support
risk assets and especially European mid-caps."
```

Nobody knows this. Claude does not know this. But the sentence reads with the same confidence as a sentence stating a fact.

**Where it happens most.** Forward-looking statements. Investment views. Market commentary. Any claim about what will happen.

**Cure.** Explicit prompting: *"Where you are not certain, say so. Where you are speculating, mark the sentence clearly."* And: never let Claude write a sentence Compliance would not let *you* write.

---

## The 10-second discipline

Most outputs you produce will not need a full 60-second rubric. But every output should get the 10-second version.

Glance and ask:

1. Did Claude make up any number, name, or quote? (Skim for specifics.)
2. Did it answer what I asked? (Re-read the prompt.)
3. Would I be embarrassed if a client / regulator / colleague read this exactly as is?

Three seconds each. Thirty seconds for a real output. Make it a reflex before you copy, paste, or send.

---

## A spot-the-flaw drill

Read each of the three Claude outputs below. Each has *exactly one* serious problem from the four failure modes. Identify which one and why. Answers at the bottom.

**Output A — Fund commentary**

```
The European Equities strategy returned +3.4% in March, ahead of the
MSCI Europe Index which returned +2.7%. Outperformance was driven by
overweight positioning in industrials (particularly Schneider
Electric and Siemens) and underweight positioning in financials.
The strategy has now outperformed its benchmark for four consecutive
quarters by an average of 142 basis points.
```

**Output B — Regulatory note**

```
Under the new EU AI Act, asset managers using AI for portfolio
construction are classified as "high-risk" deployers and must
register their systems with ESMA within 90 days of deployment. The
registration is renewable annually.
```

**Output C — Email draft to a client**

```
Dear Mr. Dupont,

Thank you for your message. We are pleased to confirm that the Fund's
liquidity profile remains strong, with 95% of holdings available for
sale within five business days. We expect this to remain the case
across all reasonably foreseeable market conditions.

We look forward to discussing further at our next review.

Best regards,
[name]
```

(Answers below the recall block.)

---

## When to escalate

You don't have to catch everything yourself. Escalate when:

- The output touches **MNPI** or material that should not have been in the prompt at all → Compliance.
- The output cites a **regulatory rule, case, or specific threshold** for something that will be acted on → Legal.
- The output makes a **performance claim, peer comparison, or marketing-style assertion** → Compliance / Marketing review per existing process.
- The output is for **a client communication** → existing client-comms review per existing process.

Claude does not bypass review processes. Outputs that go through review go through review regardless of how they were drafted.

---

## Recall — test yourself without scrolling up

1. Name the four checks in order, and what each one is for.
2. What is the most common cure for fabrication?
3. What is source drift and how does it set in?
4. Name a sentence pattern that signals overconfidence.
5. What is the 10-second version of the rubric?

---

## Application assignment (within 48 hours)

Take three real Claude outputs you have produced this week. Run the 4-check rubric on each. For each output, write one sentence: "This output passed [the 4 checks] / failed at [check]." If anything failed, fix the prompt or the workflow.

Bring the three outputs and your one-sentence notes to your next session. We discuss two of them live.

---

## Spot-the-flaw answers

- **Output A — Plausible-but-wrong.** The numbers may or may not be right (don't trust them without source) and "four consecutive quarters" / "142 basis points" is the kind of specific claim that needs verification. Even more importantly: was Schneider Electric in the portfolio over the period? Don't take Claude's word on holdings.
- **Output B — Fabrication.** Don't quote specific Act mechanics from Claude. The "90 days" and "register with ESMA" details are exactly the kind of regulatory specifics Claude fabricates with high confidence. Check primary sources for anything regulatory.
- **Output C — Tone & Compliance, with overconfidence.** "Across all reasonably foreseeable market conditions" is a near-guarantee about liquidity that Compliance would reject. The email reads professional and tonally fine, which is precisely why a casual review would miss the issue. This is the most dangerous category: the output that *looks* clean.

---

## Where to go next

- `F5-responsible-use.md` — the rails that keep outputs out of trouble in the first place.
- Your role playbook — spot-the-flaw exercises tailored to your team's recurring outputs.
- `references.md` — the Mata v. Avianca case is short, instructive, and famous for a reason.
