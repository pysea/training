# Research — Role Playbook

> Your team's working reference. The use cases that matter for an investment-research analyst, with worked prompts, the right model and surface for each, and the evaluation steps before you trust the output.
>
> Audience: the Research team at IM Global Partners. Office-fluent, market-data fluent (Bloomberg / Refinitiv / FactSet), no programming or SQL background. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`.

---

## What AI changes for Research — and what it does not

**Changes.** The compression and synthesis layer of research work. Earnings calls, 10-Ks, sell-side notes, regulatory filings, internal notes — all become navigable in minutes. Sector primer skeletons, peer comparisons, and thematic syntheses go from "blank page Friday afternoon" to "edit the structure Claude proposed" in a single conversation. Prose polish on existing notes is a one-pane keystroke.

**Does not change.**

- Conviction. Claude can structure thinking; it does not generate investment views.
- Numbers. Claude does not compute. Forecast figures, price targets, sensitivities — verify against the source or the model, every time.
- Source citations. Claude can fabricate confident references to sections that do not exist. Pattern C (grounded in source) is your default.
- Your name on the note. The output is a draft. You are the analyst.

The shape of your week shifts from "consume primary documents → draft from scratch" to "consume primary documents → review and refine a Claude-drafted skeleton." Used well, the freed-up time goes to thinking, not to producing more notes.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before treating the output as part of your note.

---

## UC1 — Earnings call digest

**Job task.** A 60-minute call. The PM needs a 1-page digest within 24 hours: headline takeaways, any change to forward guidance with the exact quote, and three questions a sceptical PM would ask.

**Surface.** `claude.ai` with the transcript uploaded, inside a sector Project.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You are a sell-side-style research analyst compressing
         earnings calls for an institutional PM. Register: precise,
         skeptical, no opinion injection.
Context: The attached transcript is [Company]'s Q[n] earnings call,
         held on [date]. Our Project already contains the prior-
         quarter digest and the firm's digest template.
Task:    Produce a 1-page digest with:
         (1) Headline takeaways (3 bullets, ≤ 25 words each).
         (2) Guidance change — quote the exact line and give the
             approximate timestamp. If there is no change, say "No
             change to prior guidance."
         (3) Three questions a skeptical PM would ask, each tied to
             a specific passage of the call.
         (4) Two-line "what's different vs last quarter," referencing
             the prior digest in the Project.
         For every claim, cite the section of the call (intro, Q&A,
         CFO commentary, etc.) and the approximate timestamp.

Format:  Markdown, one section per item. Total ≤ 600 words.

[attach: Q-X earnings call transcript]
```

**Evaluation checklist.**

- [ ] Every quoted passage exists in the transcript verbatim.
- [ ] Timestamps are plausible — spot-check at least one.
- [ ] Guidance change is correctly identified as a change or no-change.
- [ ] No new numbers introduced beyond what the transcript states.
- [ ] PM questions are tied to specific call passages, not generic.

---

## UC2 — Sector primer skeleton

**Job task.** You are building a primer on the [European utilities] sector. You have 4 hours. You need the skeleton — sections, questions to answer per section, what to gather — in the first 20 minutes.

**Surface.** `claude.ai` with the firm primer template attached, in a sector Project.
**Model.** Sonnet (or Opus if you are loading prior internal primers as references).

**Worked prompt.**

```
Role:    You structure investment-research primers for an institutional
         asset manager. Register: tight, framework-driven, no
         "investment recommendation" tone.
Context: I am writing a primer on [sector]. The firm's primer template
         is attached. Two of our prior primers on adjacent sectors are
         in the Project for reference.
Task:    Produce a primer skeleton with:
         (1) 6–8 section headings appropriate for [sector].
         (2) For each section: 3 questions the primer must answer.
         (3) For each section: the minimum source set required (e.g.,
             "regulatory framework — most recent EU directive; firm
             10-Ks for top 5 players; one trade-association overview").
         (4) A "what is genuinely uncertain" section listing 3
             open questions where consensus is divided.
Format:  Markdown with H2 per section, H3 per question.

[attach: firm primer template]
```

**Evaluation checklist.**

- [ ] Sections cover the structural elements that matter for this sector (regulation, demand, supply, structure, competitive dynamics, etc.).
- [ ] No fabricated regulation names, EU directive numbers, or sector statistics.
- [ ] Source list is concrete and achievable in the time you have.
- [ ] "Genuinely uncertain" section reflects real divergence, not hedging.

---

## UC3 — Thematic synthesis across multiple sources

**Job task.** You are writing a thematic note on [data centre power demand]. You have 8 sell-side notes, 3 industry reports, and 2 internal memos. You want a synthesis with where consensus lies, where it doesn't, and what the bear case looks like.

**Surface.** `claude.ai` with all sources attached (use Opus long context if total is heavy).
**Model.** Opus.

**Worked prompt.**

```
Role:    You synthesize positioning across multiple research sources
         for an institutional PM. Register: balanced, skeptical, names
         disagreements rather than hiding them.
Context: Theme: [data centre power demand]. The attached documents are
         labelled A through M; please reference them by label when
         citing.
Task:    Produce a synthesis covering:
         (1) Consensus view — where do most sources agree? Cite at
             least 2 sources per claim.
         (2) Material disagreements — where do sources diverge, and
             on what specific question?
         (3) The strongest bear case — which source argues it, and on
             what evidence?
         (4) Three questions whose answer would shift the
             consensus / bear balance materially.
         For every claim, cite the document label and section.

Format:  Markdown, sectioned. Total ≤ 1,200 words.

[attach: documents A–M]
```

**Evaluation checklist.**

- [ ] Spot-check 3–5 citations against the source documents.
- [ ] Disagreements are real, not Claude flattening sources into a forced contrast.
- [ ] No fabricated source positions.
- [ ] Bear case is substantive — not "things might go wrong."

---

## UC4 — Initiation note skeleton

**Job task.** You're initiating on [Helios Industries]. You have 2 days. You need a skeleton with the firm-standard sections, the questions to answer in each, and the minimum source set — in 30 minutes.

**Surface.** `claude.ai` with the firm's initiation-note template, in a sector Project.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You structure equity initiation notes for an institutional
         asset manager. Register: framework-driven, evidence-led.
Context: Company: [Helios Industries], a [sector] company listed on
         [exchange]. The firm's initiation-note template is attached.
         The Project contains two recent initiation notes in adjacent
         sectors for reference.
Task:    Produce an initiation-note skeleton with:
         (1) Sections per firm template, in order.
         (2) For each section: 3 specific questions to answer about
             [Helios Industries].
         (3) For each section: the minimum source set
             (filings / sell-side / industry / management).
         (4) A "framework choice" note — which valuation framework
             you would default to for this company, and why.
         (5) Three risks that would meaningfully change the thesis.
Format:  Markdown with H2 per section.

[attach: firm initiation-note template]
```

**Evaluation checklist.**

- [ ] No fabricated facts about the company (founding year, ticker, segment names) — verify against the filings.
- [ ] Framework choice is reasoned, not generic ("DCF + comps" is not a framework choice).
- [ ] Risks are concrete, not boilerplate ("macro headwinds" is not a risk).

---

## UC5 — Peer comparison read

**Job task.** [Helios Industries] reported earlier this week. [Mira Energy] reports tomorrow. You want to know what to expect — same drivers, different drivers, where the read-through is reliable.

**Surface.** `claude.ai` with both companies' last call transcripts and most recent filings.
**Model.** Sonnet (Opus if 4+ documents).

**Worked prompt.**

```
Role:    You produce peer read-throughs for an institutional PM.
         Skeptical, evidence-led, careful about what generalizes
         and what doesn't.
Context: Company A: [Helios Industries], reported [date], transcript
         attached. Company B: [Mira Energy], reporting [date].
         Both operate in [sector] but differ in [key dimensions].
Task:    Produce a peer read-through with:
         (1) Shared drivers — what's true for both companies, with
             the specific quote from A's call.
         (2) Divergent drivers — what's specific to A and unlikely to
             read across; why.
         (3) Three things to listen for on B's call that would confirm
             or break the read-through.
         (4) One thing where consensus may be wrong because of A's
             call — what it is and why.

Format:  Markdown, sectioned. ≤ 600 words.

[attach: A's latest transcript, A's most recent 10-K, B's most recent 10-K]
```

**Evaluation checklist.**

- [ ] Quotes from A's call exist verbatim in the transcript.
- [ ] The "divergent drivers" reasoning is specific, not generic.
- [ ] "Things to listen for" are observable in B's prepared remarks or Q&A.

---

## UC6 — Document Q&A (grounded in source)

**Job task.** You have a 200-page 10-K. The PM wants to know: what does the company say about working capital trends, currency hedging, and the new product roadmap. You have 15 minutes.

**Surface.** `claude.ai` with the 10-K attached (Opus long-context if needed).
**Model.** Sonnet (Opus if document is genuinely long or multiple files).

**Worked prompt.**

```
Role:    You answer questions strictly from the attached documents.
         If the answer is not in the documents, say "Not in source"
         and stop. Do not bring in outside knowledge.
Context: The attached 10-K is for [Company], fiscal year [year].
Task:    Answer the following questions. For each:
         (1) The answer in ≤ 80 words.
         (2) An exact quote from the 10-K (in italics).
         (3) The page or section reference where the quote appears.
         If a question is not addressed in the 10-K, say "Not in
         source" and list any related discussion.

Questions:
1. What does the company say about working capital trends YTD?
2. What is the company's currency-hedging policy?
3. What does the company say about its new product roadmap and the
   expected timing?

Format:  One section per question.

[attach: 10-K]
```

**Evaluation checklist.**

- [ ] Verify each quoted passage in the 10-K. Search the exact words.
- [ ] Page / section references should be accurate (if vague, ask Claude to refine).
- [ ] "Not in source" answers are honest — confirm by searching the 10-K yourself.

---

## UC7 — Sell-side note compression

**Job task.** You have 8 sell-side notes from this morning on the same company. You want a 1-page synthesis of where they agree, disagree, and what the consensus distribution looks like on the key numbers.

**Surface.** `claude.ai` with all 8 notes attached.
**Model.** Sonnet (Opus if total length is heavy).

**Worked prompt.**

```
Role:    You compress sell-side coverage for an institutional PM.
         Neutral, fact-led, names disagreement explicitly.
Context: 8 sell-side notes on [Company], dated [date]. Each is
         labelled by broker shortname. Do not infer views beyond what
         each note states.
Task:    Produce a synthesis with:
         (1) Consensus on price target (range, median, dispersion).
         (2) Consensus on next-quarter EPS (range, median, dispersion).
         (3) Three things ≥ 5 of 8 notes agree on (with citations).
         (4) Three things where notes materially disagree (with the
             specific divergence and which brokers hold which view).
         (5) One broker view that is materially different from
             consensus — what it is and what evidence backs it.
         Cite each claim by broker shortname.

Format:  Markdown. ≤ 600 words.

[attach: 8 sell-side notes]
```

**Evaluation checklist.**

- [ ] Numbers in the consensus distribution are read from the notes, not invented.
- [ ] Broker attributions are correct (test one or two).
- [ ] The "materially different" view is genuinely different, not just rephrased.

---

## UC8 — Macro brief drafting

**Job task.** You are drafting the monthly macro brief for the team. You have ECB minutes, the latest US BLS release, and three macro pieces. You want the brief in two hours.

**Surface.** `claude.ai` with all sources attached.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft monthly macro briefs for an institutional asset
         manager. Audience: portfolio managers across equity, fixed
         income, and multi-asset. Register: tight, framework-led,
         no forecasting prose.
Context: The attached documents include [list]. Our internal style is
         to organize macro briefs by region (US / EU / EM) and within
         each by inflation, growth, and policy.
Task:    Produce a 2-page brief with:
         (1) Headline (≤ 60 words, leading with the most material
             change this month).
         (2) US section: inflation / growth / policy, ≤ 100 words each.
         (3) EU section: same structure.
         (4) EM section: same structure, focus on [regions].
         (5) Three watch-items for next month, each tied to a specific
             release date.
         For every claim cite the source document.

Format:  Markdown.

[attach: ECB minutes, BLS release, macro pieces]
```

**Evaluation checklist.**

- [ ] Numbers (CPI, growth, rate paths) match the source releases — verify.
- [ ] Citations are real (the document said what Claude says it said).
- [ ] No forecasting beyond what the sources state.

---

## UC9 — Internal investment-committee paper drafting

**Job task.** You're presenting an idea to the investment committee in 48 hours. You have your raw thesis notes; you need a structured paper that follows the firm's IC paper format.

**Surface.** `claude.ai` with the firm's IC paper template, in your sector Project.
**Model.** Sonnet (Opus if the supporting evidence is heavy).

**Worked prompt.**

```
Role:    You structure investment-committee papers for an institutional
         asset manager. Register: precise, framework-led, evidence-
         backed. You are not writing the thesis; you are structuring
         my notes into the firm format.
Context: Idea: [long / short / overweight / etc., one-line summary].
         The firm's IC paper template is attached. My raw notes are
         pasted below.
Task:    Produce a paper that:
         (1) Follows every section of the template, in order.
         (2) For each section: convert my raw notes into prose in
             the firm register.
         (3) Where my notes are thin in a section, flag with
             [DEVELOP: what is missing].
         (4) End with a list of the 3 strongest counterarguments to
             my thesis — drawn from my notes, not invented.
Format:  Markdown matching the template.

[attach: IC paper template]
[paste: raw thesis notes]
```

**Evaluation checklist.**

- [ ] Every section of the template is present.
- [ ] No thesis claim Claude invented beyond your raw notes.
- [ ] [DEVELOP] markers honest — these are real gaps to close.
- [ ] Counterarguments are strong; if they feel weak, prompt Claude to push harder.

---

## UC10 — Note polish / prose improvement

**Job task.** Your draft note is ready in substance but the prose is heavy. You want it tighter and in the firm register before it goes to the editor.

**Surface.** Word with the Office Add-in.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You edit institutional investment-research prose. House voice:
         tight, evidence-led, no superlatives, no "we believe" filler.
         You do not change content; you sharpen language.
Context: The selected passage is from a research note on [topic].
         Audience: institutional PMs.
Task:    Rewrite the selection to:
         (1) Tighten ≥ 25% in word count.
         (2) Strengthen verbs; cut hedging adverbs ("largely,"
             "broadly," "to some extent") unless they carry meaning.
         (3) Preserve every factual claim, every citation, every
             number.
         (4) Flag in [FLAG] any sentence whose meaning you altered or
             where you are unsure of intent.

Format:  Output the rewritten passage only. After it, list any [FLAG]s.
```

**Evaluation checklist.**

- [ ] Read the rewrite against the original. Every factual claim still present.
- [ ] [FLAG]s reviewed — restore originals where Claude shifted meaning.
- [ ] Tone matches the firm register; rewrite anything that doesn't.

---

## Compliance rails for Research

The standard rails from `F5` apply. Three Research-specific patterns to engrain:

### Rail R1 — MNPI is absolute

If you have material non-public information from any source — a call with management under NDA, an industry source's pre-release data, a counterparty document received in confidence — none of it goes into Claude. Including for "just summarizing." Including for "I'll delete the chat after." MNPI rules pre-date AI and do not bend to AI's convenience.

**Habit:** before pasting from any folder or email marked "private," "draft," "embargoed," "under NDA," or similar — stop. Re-read `F5`'s decision tree.

### Rail R2 — Source-grounding is the default

Research outputs that travel internally or to clients need traceable sources. Pattern C ("answer strictly from the documents") in `F2` should be your default prompt frame for any factual claim.

**Habit:** if you cannot point at the document and section a claim came from, do not include the claim. Treat Claude as a colleague who reads fast but can fabricate; behave accordingly.

### Rail R3 — Numbers and forecasts

Claude does not compute and does not forecast. Any number in a Claude output is suspect unless it appears verbatim in the source. Forecasts ("we expect 8% growth") are *generation*, not analysis, unless explicitly tied to a source.

**Habit:** for any number you intend to keep, locate the source and confirm before publication.

### Rail R4 — Information barriers

If your firm operates Chinese walls between Research, Sales, and PM functions, Claude is not a shortcut around them. Information passed through Claude is logged. Behave as if it is auditable, because it is.

`[awaiting IM Global Partners Compliance confirmation of the specific information-barrier policy and any AI-specific addenda]`.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~15 minutes.

1. **Earnings call digest.** A sanitized 12-page transcript will be provided. Use UC1 to produce a 1-page digest. Verify three quotes against the transcript.

2. **Document Q&A.** A sanitized 10-K excerpt will be provided. Three questions will be provided. Use UC6 to answer with grounded quotes.

3. **Sell-side compression.** Four sanitized sell-side notes on the same fictional company. Use UC7 to produce the synthesis.

4. **Note polish.** A draft paragraph from a research note will be provided. Use UC10 to produce a tighter version. Verify nothing is lost.

5. **Spot-the-fabrication.** A Claude-produced "summary" will be provided. Identify two fabricated claims using the F4 rubric.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

### Flaw A — Earnings call quote

> *"During the Q1 2026 call, CEO Anna Berg stated that the company expects '12% organic revenue growth for the full year, driven primarily by the European industrial recovery and a doubling of the data centre order book.' This is the first time the company has quantified the data centre opportunity."*

You did not upload the call transcript — you described the call in your prompt. What is the issue?

### Flaw B — Sector primer skeleton excerpt

> *"Section 4 — Regulatory framework. The EU Critical Raw Materials Act 2024/856 mandates a 10% domestic mining quota for Tier-1 strategic materials by 2030, with reporting obligations under Article 17 commencing Q3 2026."*

Three things to check before relying on any of this.

### Flaw C — Macro brief paragraph

> *"The ECB minutes confirmed a hawkish pivot, with three governing council members favouring a 25bp hike at the next meeting. Markets are now pricing 38bps of cumulative tightening by year-end, up from 22bps a week ago."*

You attached the minutes but not market pricing data. What is the issue?

---

### Spot-the-flaw answers

**Flaw A.** The output contains a specific quote, a specific number (12%), specific drivers, and a specific characterization ("first time the company has quantified..."). None of these can be trusted without the transcript — Claude has confabulated a plausible-sounding earnings narrative. Restart with the transcript attached and Pattern C.

**Flaw B.** Three checks:
1. Does "EU Critical Raw Materials Act 2024/856" exist as written? Verify against the official EU Journal or EUR-Lex. Article numbers and dossier references are common fabrication targets.
2. The 10% quota figure — is it in the actual regulation? Verify.
3. The Q3 2026 reporting date — verify against the regulation's implementing acts and timeline.
The pattern: confident specific claims about regulation, with no source attached. Treat as fabricated until proven otherwise.

**Flaw C.** The market-pricing figures (38bp, 22bp, "up from a week ago") were not in any source you supplied. Claude has invented them. The minutes themselves may or may not be correctly characterized — verify the "three council members" claim against the actual minutes too. For market-pricing claims, use a verified data source, not Claude's recall.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Research champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4, plus async questions through the firm's chosen communication channel.

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F4-evaluating-outputs.md` — re-read it twice. Fabrication is the failure mode you will see most often.
2. `F2-prompting-essentials.md` — Pattern C (grounded in source) is your default; internalize it.
3. `P5-features/projects.md` — set up a Project per sector you cover; the multiplier is real.
4. `F3-choosing-the-right-model.md` — long-document tasks are where Opus earns its place.
5. `references.md` — external bibliography; the Research and Responsible-AI sections in particular.

External references specifically useful for Research are flagged under "Per-role recommended additions → Research" in `references.md`. Anything marked `[VERIFY]` there should be checked before being recommended.

---

## Open items for this playbook

- [ ] Confirm the firm's note-style guide and IC-paper template (referenced in UC4, UC9).
- [ ] Confirm the firm's information-barrier policy and any AI-specific addenda (Rail R4).
- [ ] Identify and name the Research champion(s) for Weeks 1–4.
- [ ] Tag the sanitized practice-set materials and store them with the playbook.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance shares the firm's AI policy.
