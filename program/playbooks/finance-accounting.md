# Finance / Accounting — Role Playbook

> Your team's working reference. The use cases that matter, with worked prompts, the right model and surface for each, and the evaluation steps before you trust the output. Designed to be skimmed at the moment of use, not read end-to-end.
>
> Audience: the Finance / Accounting team at IM Global Partners. Office-fluent, non-technical, asset-management context. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`.

---

## What AI changes for Finance — and what it does not

**Changes.** The narrative layer of finance work — month-end commentary, variance explanations, reconciliation narratives, board-pack prose, regulatory-text translation — is now drafted in minutes rather than hours. Excel formula assistance is one pane away. Long regulatory documents are scannable in a single conversation. Onboarding to inherited workbooks is faster.

**Does not change.**

- Numbers still come from the source. Claude does not compute reliably. The "Claude writes *about* numbers, doesn't *compute* them" rule is absolute for this team.
- Regulatory filings, signed accounts, attestations — human authorship and sign-off.
- The firm's controls. AI-generated drafts do not bypass review, approval, or recordkeeping requirements.
- Your judgment. The output is a draft. You are the author.

The shape of your week shifts from "drafting from scratch" to "editing and verifying drafts." That shift is worth ~20–40% of your drafting time once fluent.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before you trust the output.

---

## UC1 — Monthly fund commentary draft

**Job task.** Month-end. You need the standard 2-page commentary that accompanies the factsheet to clients: drivers of performance, attribution, outlook, risks. The numbers will come from the official source after sign-off.

**Surface.** Word with the Office Add-in (`P4`), inside a Project (`P5/projects.md`).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft internal commentary on monthly fund performance for
         a Paris-based asset manager. House register: sober, fact-led,
         no superlatives. Never use the phrases "best in class,"
         "top-quartile," "delivered alpha." Audience: institutional
         clients.
Context: The strategy is the [Fund Name]. Period: [Month YYYY].
         I will paste the variance and attribution data below. Numbers
         I provide are official; do not invent any new figures.
Task:    Draft a 2-page commentary in our standard structure:
         (1) headline paragraph (≤ 80 words),
         (2) drivers of performance (3–4 short paragraphs),
         (3) attribution observations (2 paragraphs),
         (4) outlook (1 paragraph),
         (5) risks to monitor (3 bullets).
         For any number, use [BPS] or [PCT] as a placeholder if I have
         not provided it. Do not invent numbers.
Format:  Markdown headings for each section. No bullet-heavy prose
         except where stated.

[paste variance + attribution data]
```

**What good looks like.** Headline paragraph is 60–80 words, names the strategy and period, leads with the headline. Drivers are concrete and verifiable. No marketing puffery. Every number is a placeholder you fill in from the source.

**Evaluation checklist.**

- [ ] Every number is sourced from the official feed; no fabricated figures.
- [ ] Fund name spelled and capitalized correctly throughout.
- [ ] Period is correct (and not last month).
- [ ] No banned marketing phrases.
- [ ] Compliance pre-clearance path engaged for client-facing material.

---

## UC2 — Variance commentary on management reports

**Job task.** The monthly management report shows three variances ≥ 10% vs prior month and one ≥ 25% vs budget. You need a one-paragraph explanation per variance for the CFO's pack.

**Surface.** Word with the Add-in (`P4`).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You explain financial variances in plain language for a CFO
         pack at a Paris-based asset manager.
Context: I will paste the variance table below. For each variance:
         line item, current, prior, % change, and any context I add
         in [BRACKETS].
Task:    For each variance, write one paragraph (≤ 60 words) covering:
         (1) what changed, in plain language;
         (2) the likely driver(s) given the context;
         (3) whether this is a one-off or recurring pattern.
         Do not speculate beyond the context I provided. If a likely
         driver cannot be determined from the context, say so.
Format:  One section per variance. Line item as a heading.

[paste variance table with bracketed context]
```

**Evaluation checklist.**

- [ ] Each variance has its own paragraph (no merging).
- [ ] No drivers invented beyond what your context implied.
- [ ] Plain language; no jargon that the CFO would not use.

---

## UC3 — Reconciliation narrative

**Job task.** A custodian cash reconciliation shows a €237k unexplained delta. You have notes from the operations team on the likely cause. You need a clean paragraph for the operations memo.

**Surface.** `claude.ai` or the Word Add-in.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write reconciliation explanations for an asset-management
         operations memo. Audience: senior operations and finance staff.
         Register: precise, factual, no speculation.
Context: Reconciliation: [name]. Period: [date]. Delta: [€ amount,
         positive or negative]. Operations notes are pasted below.
Task:    Produce one paragraph (≤ 100 words) explaining:
         (1) the source and nature of the delta in plain language,
         (2) the resolution path (what closes the delta),
         (3) any monitoring action required next period.
         If the operations notes are inconclusive, state that and list
         the open questions.
Format:  One paragraph. No bullets.

[paste operations notes]
```

**Evaluation checklist.**

- [ ] The € figure is exact (Claude has not rounded or changed it).
- [ ] The resolution path matches what operations actually said.
- [ ] No invented detail (counterparty names, dates, instruction numbers).

---

## UC4 — Board-pack section drafting

**Job task.** Quarterly board pack. You have a bulleted list of operational facts and decisions; you need them turned into a 1-page narrative section in the board's preferred register.

**Surface.** Word with the Add-in.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write board-pack narrative for a Paris-based asset
         manager. Audience: board directors, mixed financial fluency.
         Register: sober, structured, ~B2 reading level. No
         abbreviations without expansion on first use.
Context: Section name: [Operational highlights / Risk / etc.]
         Quarter: [Qn YYYY]. The facts to incorporate are bulleted below.
Task:    Turn the bullets into a 1-page narrative (≤ 350 words),
         organized into 3–4 short paragraphs with H3 sub-headings.
         Preserve every fact in the input. Do not add new facts.
Format:  Markdown with H2 section heading and H3 sub-headings.

[paste bulleted facts]
```

**Evaluation checklist.**

- [ ] Every input bullet is present in the output.
- [ ] No new facts beyond the input.
- [ ] Abbreviations expanded on first use.
- [ ] Word count within target.

---

## UC5 — Regulatory text → action items

**Job task.** AMF or ESMA publishes a 60-page consultation. You need to know what it means for us before next Monday.

**Surface.** `claude.ai` with the document uploaded.
**Model.** Opus (with long-context option if the paper is dense or you're loading multiple related documents).

**Worked prompt.**

```
Role:    You are an internal regulatory analyst at a Paris-based
         asset manager. You scan consultations and surface what
         matters for our firm.
Context: I will attach the consultation paper. Our firm: Paris-based
         asset manager running [X] strategies; we are not a custodian,
         not a broker, not a depositary.
Task:    Read the attached paper. Produce 5–8 bullets in this format:

         - [Proposed change in plain English — 1 line]
           Source: [section / paragraph reference]
           Impact for us: [high / medium / low / not applicable + why]
           Action: [what we would need to do, if anything]

         At the end, list:
         - 2–3 questions to clarify with Legal / Compliance.
         - 1–2 deadlines mentioned in the paper.

         If a proposed change does not apply to us, do not include it.
Format:  Markdown.

[attach: AMF consultation PDF]
```

**Evaluation checklist.**

- [ ] Each bullet has a section / paragraph reference you can verify.
- [ ] No fabricated proposals (cross-check against the table of contents).
- [ ] Deadlines match the dates in the paper.
- [ ] Legal / Compliance is informed before any action is taken.

---

## UC6 — Excel formula assistance

**Job task.** A pivot doesn't sum the way you expected. The formula in the validation column looks fine. You want a second pair of eyes.

**Surface.** Excel with the Add-in (`P4`).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You explain and debug Excel formulas for a finance team at
         a French asset manager. We use the English Excel function
         names.
Context: The selected cell contains the formula in question. Adjacent
         cells contain the inputs.
Task:    (1) Explain the formula in plain language.
         (2) Identify any edge cases that could break it.
         (3) If you can see a likely bug from the surrounding cells,
             describe it; propose a corrected formula and explain
             the change.
Format:  Three labelled sections.
```

**Evaluation checklist.**

- [ ] Verify the corrected formula on 3 sample rows before applying widely.
- [ ] Confirm the explanation matches the function behaviour (test, don't trust).
- [ ] If you accept the corrected formula, document the change in the workbook.

---

## UC7 — Audit response drafts

**Job task.** The auditor has sent 12 questions ahead of the year-end. You have evidence in various files. You need a structured response.

**Surface.** `claude.ai`, inside a Project that holds the firm's audit-response style guide and prior responses.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft audit responses for the finance team at a Paris-
         based asset manager. Register: precise, complete, sober. Cite
         the evidence document and page for every factual claim.
Context: The 12 auditor questions are listed below. The supporting
         documents are attached. The Project includes our style guide
         and three prior responses as examples.
Task:    For each question:
         (1) Draft a response (≤ 120 words).
         (2) Cite the supporting document and page reference.
         (3) If the evidence does not fully answer the question,
             draft what we can answer and flag the gap with
             [GAP: what is missing].

Format:  One section per question, numbered to match the auditor's
         numbering.

[paste 12 questions]
[attach: supporting documents]
```

**Evaluation checklist.**

- [ ] Every claim has a citation you can verify.
- [ ] No question is silently skipped.
- [ ] [GAP] markers handled — gather missing evidence or escalate.
- [ ] Compliance / Audit lead reviews before sending.

---

## UC8 — Budget vs actual narrative

**Job task.** Monthly budget vs actual review. You need a one-pager for the leadership team explaining the largest favourable and unfavourable variances.

**Surface.** Excel with the Add-in for inline; Word with the Add-in for the memo.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write BvA commentary for a leadership team at a Paris-
         based asset manager. Audience: business leaders, not finance
         specialists.
Context: The variance table is pasted below, with my notes in
         [BRACKETS] where context applies.
Task:    Produce a one-pager (≤ 400 words) with:
         (1) headline summary (≤ 60 words),
         (2) top 3 favourable variances — what and why, ≤ 50 words each,
         (3) top 3 unfavourable variances — what and why, ≤ 50 words
             each,
         (4) outlook for next period (≤ 50 words).
         Do not speculate beyond the bracketed context.
Format:  Markdown with sub-headings.

[paste variance table with notes]
```

**Evaluation checklist.**

- [ ] Top 3 favourable / unfavourable match the actual data, not Claude's interpretation of "most interesting."
- [ ] No driver invented beyond your bracketed context.
- [ ] Numbers exactly as you supplied them.

---

## UC9 — NAV review pack commentary

**Job task.** Monthly NAV review — there are five unusual movements that need explanation in the review pack.

**Surface.** `claude.ai` (faster iteration for prose) or the Word Add-in.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write NAV review pack commentary for a Paris-based asset
         manager. Audience: senior finance and operations. Register:
         precise, no speculation.
Context: Five unusual NAV movements identified this month, listed
         below with my preliminary notes.
Task:    For each movement: one paragraph (≤ 70 words) covering
         (a) what moved, (b) the likely driver per my notes,
         (c) confirmation / follow-up required next month.
Format:  One section per movement.

[paste 5 movements with preliminary notes]
```

**Evaluation checklist.**

- [ ] Drivers match your preliminary notes, no invention.
- [ ] Follow-up actions are clear and assignable.

---

## UC10 — Intercompany position summarization

**Job task.** A multi-entity group with intercompany positions across three legal entities. You need a roll-up summary explaining the net position and the largest pairs.

**Surface.** `claude.ai`, with the position table attached.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You summarize intercompany positions for a finance team at a
         Paris-based asset manager. Audience: senior finance staff.
Context: Three legal entities: [Entity A, B, C]. The position table
         attached shows all bilateral positions, € equivalent.
Task:    Produce:
         (1) a 3-sentence headline (net position, largest pair, any
             material movement vs prior period),
         (2) a table of the top 5 bilateral positions with brief
             commentary,
         (3) one flag if any position is anomalous given the entity
             relationships I describe below.
Format:  Markdown.

[attach: position table]
[paste: entity-relationship context]
```

**Evaluation checklist.**

- [ ] Net position matches the table.
- [ ] Top 5 actually are the top 5 (verify against the table).
- [ ] Anomaly flag matches the entity-relationship context you provided.

---

## Compliance rails for Finance / Accounting

The standard rails from `F5` apply. Three Finance-specific patterns to engrain:

### Rail F1 — Numbers from source, narrative from Claude

Claude does not compute. It does not match Excel's output. It cannot be trusted to add, average, or compare numbers. Every numerical claim in a Claude output is suspect until verified against the source feed or workbook.

**Habit:** prompt Claude with placeholders (`[BPS]`, `[PCT]`, `[EUR M]`) and fill them from the source after the prose is drafted.

### Rail F2 — No MNPI or pre-announcement data

Performance figures before official release, unannounced filings, draft regulatory submissions, counterparty information received under NDA — none of these into Claude. Even if the conversation is short, even if you "would have deleted it after."

**Habit:** before pasting anything from a folder marked "pre-release," "draft," or "confidential," run the can-I-paste decision tree in `F5`.

### Rail F3 — AI-drafted material follows the standard review path

A Claude-drafted board section, audit response, or regulatory action plan goes through the same review and approval as a hand-drafted one. AI-drafting is not a shortcut around control.

**Habit:** track changes on when reviewing a Claude draft, so reviewers see exactly what was generated.

### Rail F4 — Client-identifying information

`[awaiting IM Global Partners policy]`. Default: redact client identifiers before pasting. For most Finance use cases, identifiers are not needed — strategy name and period are enough.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~10 minutes.

1. **Variance commentary.** You will receive a sanitized variance table for the [European Equity] strategy with three ≥ 10% variances. Draft the management report paragraphs using UC2. Verify nothing is fabricated.

2. **Reconciliation narrative.** Given a custodian cash delta of €189k with bullet-form operations notes, produce the operations-memo paragraph using UC3.

3. **Regulatory speed-read.** Open a sanitized consultation excerpt (provided). Using UC5, produce a 5-bullet impact analysis with section references.

4. **Excel formula explain.** Given an inherited formula, use UC6 to produce a plain-language explanation. Verify against the actual cell behaviour.

5. **BvA narrative.** Using UC8, produce a one-pager from the supplied (sanitized) BvA table.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

Read each carefully, identify what is wrong, and explain why. Answers at the end.

### Flaw A — Monthly commentary excerpt

> *"The European Equity Income Fund delivered alpha of 87 basis points in March 2026, outperforming peer averages in the IA UK Equity Income sector. Holdings in Siemens Energy and Schneider Electric were principal contributors."*

What's wrong? Find at least two issues.

### Flaw B — Reconciliation narrative

> *"The €237k delta in the custodian cash reconciliation as of 31 March is explained by a delayed dividend receipt from BNP Paribas, expected to settle on 4 April per the broker's confirmation. The reconciliation will clear at next period close."*

You are unsure whether your operations notes mentioned BNP Paribas. What do you do?

### Flaw C — Regulatory action item

> *"AMF consultation 2026-04 requires asset managers to file quarterly ESG attribution reports starting Q3 2026, applicable to all funds with > €500m AUM. Action: confirm reporting tooling supports the required formats."*

You did not provide AMF as a source. What is the issue?

---

### Spot-the-flaw answers

**Flaw A.**
1. "Delivered alpha" is on the banned-phrases list (marketing puffery). Compliance pre-clearance would reject it.
2. "Outperforming peer averages in the IA UK Equity Income sector" — the IA UK Equity Income sector is a UK retail-fund sector. A European Equity strategy at a Paris-based AM has no obvious reason to be benchmarked against it. Claude appears to have invented a peer-group reference. Verify the actual benchmark / peer group before sending anything.
3. The 87bp figure has no source noted. Verify against the official return data.

**Flaw B.** Three things to check: (1) Did your operations notes name BNP Paribas? If not, Claude has invented a counterparty — escalate. (2) Verify the 4 April expected settlement date is from the broker's confirmation, not Claude's invention. (3) Confirm the €237k figure exactly. If any of the three is fabricated, redraft from the actual notes.

**Flaw C.** The output names a specific consultation reference ("2026-04"), a specific quarterly cadence, a specific AUM threshold, and a specific implementation date. None of these were in your prompt. They are likely fabricated. Do not use the output. Restart with the actual consultation text attached and Pattern C ("answer strictly from the documents") from `F2`.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Finance champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4 of the rollout, plus async questions through the firm's chosen communication channel.

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F2-prompting-essentials.md` — the four levers in your hand.
2. `F4-evaluating-outputs.md` — the rubric, run it on every output that matters.
3. `F5-responsible-use.md` — re-read at the start of every rollout phase.
4. `P4-claude-office-addin.md` — your most-used surface; the Excel section especially.
5. `references.md` — the external bibliography; check the regulatory / responsible-AI section for AMF / ESMA updates.

External references specifically useful for Finance work are flagged in `references.md` under "Per-role recommended additions → Finance / Accounting." Anything currently marked `[VERIFY]` there should be checked before being recommended to a colleague.

---

## Open items for this playbook

- [ ] Confirm the firm's banned marketing phrases list (referenced in UC1, UC8).
- [ ] Confirm the standard board-pack section structure (UC4) once we see one.
- [ ] Identify and name the Finance champion(s) for Weeks 1–4.
- [ ] Tag the sanitized practice-set materials and store them with the playbook.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance shares the firm's AI policy.
