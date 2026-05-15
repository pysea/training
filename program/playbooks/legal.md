# Legal — Role Playbook

> Your team's working reference. The use cases that matter for in-house legal at a regulated asset manager, with worked prompts, the right model and surface for each, and the evaluation steps before any output leaves your hands.
>
> Audience: the Legal team at IM Global Partners. Office-fluent, contract-management-tool fluent, no programming background. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`. **Read `F4-evaluating-outputs.md` and `F5-responsible-use.md` first.**

---

## What AI changes for Legal — and what it does not

**Changes.** First-pass contract review checklists. Memo skeletons drafted from notes. Regulatory consultations summarized into firm-relevant changes. Redlines explained in business-readable language. Long policy texts compressed for operating teams. Internal policy drafts produced from agreed principles. Translation of dense legal English. None of these reduce the lawyer's role; all of them reduce time spent on drafting infrastructure rather than legal thinking.

**Does not change.**

- **Legal advice is given by lawyers.** Claude produces drafts. A qualified lawyer reviews every output that has legal effect.
- **Citations require primary-source verification.** Claude is *known* to fabricate confident references to cases, articles, regulations, and statutes that do not exist (the canonical example: Mata v. Avianca, 2023, in which a lawyer submitted ChatGPT-generated citations to a US federal court and faced sanctions). Treat every citation Claude produces as suspect until verified against the primary source.
- **Privileged material does not leave the privileged channel.** Privilege rules pre-date AI and do not bend to convenience.
- **Jurisdiction is explicit, always.** Claude will happily apply UK rules to a French entity or vice versa unless you specify.

The shape of your week shifts from "drafting the same checklist / memo skeleton / policy from scratch" to "reviewing and refining a structured first pass." The freed-up time goes to legal thinking, not to producing more legal output.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before relying on the output.

**Default operating mode for Legal:** Pattern C from `F2` (grounded in source) is the baseline prompt frame. If you cannot point at the source for a claim, the claim is not legal output — it is generation.

---

## UC1 — Contract review checklist (first pass)

**Job task.** A new ISDA schedule from a counterparty. You need a structured first-pass review checklist before you read the document end-to-end — what to look for, where the firm's standard positions sit, what would be unusual.

**Surface.** `claude.ai` with the document attached and the firm's standard-position document attached.
**Model.** Opus.

**Worked prompt.**

```
Role:    You produce first-pass review checklists for in-house legal
         at a Paris-based asset manager. You do not give legal advice;
         you produce structured checklists a qualified lawyer will use
         to review. Cite the section of the attached document for
         every observation. Do not paraphrase clauses — quote them.
Context: Document attached: an ISDA schedule sent by [counterparty
         type]. The firm's standard ISDA positions document is also
         attached. Jurisdiction: French law / English law as
         specified in the schedule.
Task:    Produce a review checklist with:
         (1) Section-by-section walkthrough: for each major section
             of the schedule, summarize the position taken in ≤ 25
             words, and cite the section.
         (2) Comparison vs firm standard: for each section, state
             whether the position matches, partially matches, or
             differs from the firm standard — quote the relevant
             passage from the firm standard.
         (3) Top 5 items requiring lawyer attention, in priority order,
             each with: section reference + 1-line description + why
             it matters.
         If any clause uses defined terms not present in the schedule,
         flag them.

Format:  Markdown with H2 per major section.

[attach: ISDA schedule]
[attach: firm standard positions]
```

**Evaluation checklist.**

- [ ] Lawyer reviews every observation.
- [ ] Every quoted clause exists verbatim in the schedule — spot-check ≥ 3.
- [ ] No invented section references.
- [ ] No legal conclusions stated as such — only observations and flags.
- [ ] Jurisdiction handled correctly (no English-law reasoning on French-law clauses or vice versa).

---

## UC2 — Regulatory memo skeleton

**Job task.** Business team has asked a regulatory question (e.g., "Can we market this strategy to non-EU clients?"). You need a memo skeleton — structure, headings, the legal questions to answer, the sources to check — before drafting the substantive analysis.

**Surface.** `claude.ai`.
**Model.** Opus.

**Worked prompt.**

```
Role:    You structure regulatory memos for in-house legal at a Paris-
         based asset manager. You produce skeletons — section
         headings, sub-questions, source pointers. You do not draft
         substantive legal analysis.
Context: Business question: [paste the question verbatim].
         Jurisdiction(s): [list explicitly — e.g., France,
         Luxembourg, UK, US].
         Relevant entity types: [the firm + counterparty types].
Task:    Produce a memo skeleton with:
         (1) Executive summary section (placeholder — lawyer fills).
         (2) The legal question, stated precisely.
         (3) Sub-questions that need to be answered to address the
             main question — list 4–8.
         (4) For each sub-question: the source category to check
             (specific regulation by topic, not by article number —
             do not invent article references), the firm function
             likely to hold the relevant facts.
         (5) Facts required from the business — list.
         (6) Risks to flag in the conclusion (categories, not
             specific claims).
         All article / case / regulation references must be marked
         [TO VERIFY] and refer to topics, not specific citations.

Format:  Markdown with H2 sections.
```

**Evaluation checklist.**

- [ ] No specific article numbers, case names, or regulation references generated as authoritative — all marked [TO VERIFY].
- [ ] Sub-questions are precise, not generic.
- [ ] Jurisdiction-specific reasoning is correctly scoped.
- [ ] Lawyer drafts the substantive content; skeleton is structure only.

---

## UC3 — Regulatory consultation summarization (firm-relevant)

**Job task.** AMF / ESMA / FCA publishes a 60–120 page consultation. You need to know what's in it that affects us, by section, before the response deadline.

**Surface.** `claude.ai` with the consultation attached (Opus long-context if the paper is heavy).
**Model.** Opus.

**Worked prompt.**

```
Role:    You read regulatory consultations and surface firm-relevant
         changes for in-house legal at a Paris-based asset manager.
         You quote the consultation; you do not interpret. Every
         observation cites a section / paragraph.
Context: Document attached: [consultation reference].
         Our firm: Paris-based asset manager. Strategies: [list].
         We are not: depositary, broker, custodian, retail distributor.
Task:    Produce a firm-relevant summary with:
         (1) Headline: in 50 words, what does this consultation
             primarily address?
         (2) Section-by-section: for each major proposal, quote the
             specific text proposed, cite the section / paragraph
             reference, and indicate whether it affects us
             (high / medium / low / not applicable + 1-line why).
         (3) Open questions for lawyer attention: 3–5 items where
             the legal effect is unclear without further analysis.
         (4) Deadlines mentioned in the consultation: list with
             section reference.
         If a proposal does not affect us, skip it.

Format:  Markdown.

[attach: consultation PDF]
```

**Evaluation checklist.**

- [ ] Quoted passages exist verbatim — spot-check ≥ 5.
- [ ] Section references are correct (open the PDF at that section).
- [ ] No invented proposals.
- [ ] "Affects us" determinations are reasoned, not asserted.
- [ ] Deadlines match the consultation's stated dates.

---

## UC4 — KYC document summarization (after redaction)

**Job task.** A KYC pack for a new institutional client contains beneficial-ownership documentation across multiple jurisdictions. You want a structured beneficial-ownership chain summary for internal review.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Critical pre-step.** Redact PII before pasting. Names, dates of birth, addresses, ID numbers — replace with role labels (`[UBO-1]`, `[UBO-2]`, `[CORPORATE-A]`). See redaction patterns in `F5`.

**Worked prompt.**

```
Role:    You extract beneficial-ownership chains from KYC documents
         for in-house legal at a Paris-based asset manager. You
         operate on documents where PII has been redacted to role
         labels. You do not unredact, infer identities, or guess
         missing nodes.
Context: The attached pack contains [number] documents covering the
         ownership structure of [CLIENT-ENTITY]. All names, addresses,
         and identifiers have been replaced with role labels. The
         labels and their definitions are listed below.
Task:    Produce:
         (1) A structured ownership chain in Markdown — tree or
             nested list — showing the relationships between the
             role-labelled entities and individuals.
         (2) For each node: the document(s) it appears in, with
             page reference.
         (3) Gaps in the chain: list any role label whose ownership
             percentage or relationship is unclear from the documents.
         (4) Jurisdiction summary: list the jurisdictions appearing
             in the chain and the document(s) sourcing each.
         Do not infer.

Format:  Markdown.

[paste: role-label definitions]
[attach: redacted KYC documents]
```

**Evaluation checklist.**

- [ ] No PII appears in the output (it cannot if input was correctly redacted).
- [ ] Chain matches the documents — verify by following 1–2 paths back to source.
- [ ] Gaps are real, not phantom (Claude not pretending nodes are missing).
- [ ] Output is internal-use only until Compliance and Legal have signed off.

---

## UC5 — Redline preparation: explaining proposed changes

**Job task.** Counterparty has sent a marked-up service agreement. The business owner is asking "what did they change and does it matter?"

**Surface.** Word with the Office Add-in (`P4`).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You explain redlines to business owners in plain language for
         a Paris-based asset manager. You do not give legal advice;
         you describe what each change does and flag where lawyer
         review is required before sign-off.
Context: The document is open with track changes from the counterparty
         visible. The original clauses and the proposed changes are
         both selectable.
Task:    For each tracked change in the document:
         (1) Quote the original clause (≤ 30 words).
         (2) Quote the proposed change (≤ 30 words).
         (3) Describe in plain language what the proposed change does
             in ≤ 25 words.
         (4) Flag the business impact (commercial / risk / operational
             / cosmetic + 1-line note).
         (5) If the change is legally material, flag [LAWYER REVIEW
             REQUIRED].
         Do not propose counter-positions.

Format:  Markdown, one section per change.
```

**Evaluation checklist.**

- [ ] Lawyer reviews every [LAWYER REVIEW REQUIRED] item.
- [ ] Plain-language explanations do not misrepresent the legal effect.
- [ ] No counter-positions or advice in the output.
- [ ] Original and proposed clauses match the actual document.

---

## UC6 — Translating legal English into business-readable summaries

**Job task.** A 12-page external counsel opinion lands. The operating team needs a 1-page summary they can act on.

**Surface.** Word with the Office Add-in or `claude.ai`.
**Model.** Sonnet (Opus if opinion is dense or multi-jurisdiction).

**Worked prompt.**

```
Role:    You translate legal opinions into business-readable summaries
         for an operating team at a Paris-based asset manager. You
         preserve every conclusion and every caveat. You do not
         simplify in a way that loses legal meaning.
Context: The attached opinion is from [counsel firm] on [topic],
         dated [date]. Audience for the summary: [function — e.g.,
         portfolio operations, sales].
Task:    Produce a 1-page summary with:
         (1) "What the opinion says, in plain language" (≤ 150 words,
             prose).
         (2) "What we can / cannot do" (3–5 bullets, each ≤ 20 words).
         (3) "Caveats and limits of the opinion" (3–5 bullets).
         (4) "Open questions and next steps" (2–3 items).
         Every claim cites the section or paragraph of the opinion.
         Do not introduce conclusions not stated in the opinion.

Format:  Markdown.

[attach: opinion]
```

**Evaluation checklist.**

- [ ] Conclusions match the opinion (verify against the original).
- [ ] Caveats are preserved, not softened.
- [ ] Plain language does not erase legal nuance.
- [ ] Counsel firm and date are correct.

---

## UC7 — Document review checklists (recurring document types)

**Job task.** You receive multiple side letters per quarter and want a standardized review checklist for the team to use.

**Surface.** `claude.ai`, in a Legal Project that holds the firm's review standards.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You build document review checklists for in-house legal at a
         Paris-based asset manager. The checklist is for an internal
         lawyer — assume they have the legal knowledge; the checklist
         supports thoroughness, not training.
Context: Document type: [side letter to IMA / NDA / service agreement
         / etc.]. Jurisdiction(s) in scope: [list]. The firm's
         standard positions document is in the Project. 2–3 prior
         side letters are also in the Project for reference.
Task:    Produce a review checklist with:
         (1) Sections in the expected order of a typical document of
             this type.
         (2) Per section: 3–5 specific things a reviewer should
             verify, phrased as imperative items.
         (3) Per section: standard-deviation flags — items that would
             be unusual or that frequently appear and frequently
             cause issues.
         (4) Cross-section integrity checks (e.g., defined terms used
             consistently, governing law and dispute resolution
             aligned).
         Do not include items already covered by the firm standard
         (the standard handles those by reference).

Format:  Markdown.
```

**Evaluation checklist.**

- [ ] Checklist matches the firm's actual review standard, not generic legal review.
- [ ] No invented items (e.g., "verify Article 17 compliance" if no Article 17 exists in this context).
- [ ] Lawyer uses the checklist as a memory aid, not a substitute for legal judgement.

---

## UC8 — Memo drafting from notes (skeleton)

**Job task.** You had a meeting on a complex matter. Your notes are bulleted and rough. You want a memo skeleton that captures the structure before you fill in the legal analysis.

**Surface.** Word with the Office Add-in.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You produce memo skeletons for in-house legal at a Paris-based
         asset manager. You structure notes into the firm memo format.
         You do not draft legal analysis; you produce the structure a
         lawyer fills in.
Context: My meeting notes are pasted below. The matter concerns
         [topic]. Audience for the memo: [internal — e.g., MD,
         board committee, ExCo]. Jurisdiction: [list].
Task:    Produce a memo skeleton with:
         (1) Executive summary section (placeholder for lawyer).
         (2) Background — converted from my notes, in prose, no
             new facts.
         (3) Issues to be addressed — list, derived from my notes.
         (4) For each issue: a section heading and the sub-questions
             to address, no analysis.
         (5) Open questions — items where my notes are insufficient,
             listed for follow-up.
         Mark every section requiring substantive legal analysis with
         [LAWYER ANALYSIS REQUIRED].

Format:  Markdown.

[paste meeting notes]
```

**Evaluation checklist.**

- [ ] No legal analysis present in the output (skeleton only).
- [ ] Every fact in the Background traces back to the notes.
- [ ] Open questions are honest — gaps a colleague can fill, not invented depth.

---

## UC9 — Outside-counsel correspondence drafting

**Job task.** You are instructing outside counsel on a new matter. You need to draft the instruction email — scope, key questions, deliverables, deadline.

**Surface.** `claude.ai` (or Word add-in).
**Model.** Sonnet.

**Privilege note.** Even if the email itself is privileged, do not paste prior privileged correspondence into the prompt without authorization. Use sanitized descriptions where possible.

**Worked prompt.**

```
Role:    You draft instruction emails to outside counsel for in-house
         legal at a Paris-based asset manager. You produce structured
         drafts; the in-house lawyer reviews before sending.
Context: Counsel firm: [firm name]. Partner: [name].
         Matter: [topic — sanitized description].
         Jurisdiction(s): [list].
         Internal stakeholder: [function].
         Deadline: [date]. Budget: [if relevant].
Task:    Draft an instruction email with:
         (1) Subject line.
         (2) Opening: 2-line context (matter, why now).
         (3) Scope: 3–5 bullets defining what we want them to do.
         (4) Specific questions to answer: numbered list, precise.
         (5) Deliverables: format, audience, length expectations.
         (6) Constraints: deadline, budget, any limitations on the
             engagement.
         (7) Closing: who to copy, what materials we will provide
             separately.
         Do not include privileged facts in the email beyond the
         sanitized scope I have given.

Format:  Email — subject + body.
```

**Evaluation checklist.**

- [ ] No privileged content inadvertently included.
- [ ] Scope and questions are precise — counsel cannot run away on time without clarification.
- [ ] Deliverables and deadline are unambiguous.
- [ ] Privilege flag in the email if appropriate.

---

## UC10 — Internal policy drafting from agreed principles

**Job task.** Senior management has agreed the principles of a new internal policy (e.g., personal account dealing, AI use, gifts and entertainment). You need to draft the policy from the principles.

**Surface.** Word with the Office Add-in, in a Legal Project that holds the firm's policy-template structure.
**Model.** Sonnet (Opus if the policy is long or cross-cutting).

**Worked prompt.**

```
Role:    You draft internal policies for a Paris-based asset manager
         from agreed principles. You produce structured drafts in the
         firm's policy template. You do not introduce policy positions
         not present in the agreed principles.
Context: Policy: [name]. Agreed principles are pasted below.
         Audience: all staff. Template is in the Project.
         Jurisdiction: France; the policy applies to the Paris-domiciled
         entity. Other entities will adopt with local addenda.
Task:    Produce a policy draft following the template:
         (1) Purpose and scope (≤ 100 words).
         (2) Definitions (terms used in the policy).
         (3) Policy requirements: 5–10 short numbered items, each
             traceable to a principle in the input.
         (4) Procedures: practical steps for implementation
             (≤ 150 words).
         (5) Roles and responsibilities (table).
         (6) Exceptions and escalation (placeholder).
         (7) Review and version control (placeholder).
         If a principle does not translate cleanly into a policy
         requirement, flag [PRINCIPLE NEEDS RESTATEMENT].

Format:  Markdown matching the template.

[paste agreed principles]
[attach: template]
```

**Evaluation checklist.**

- [ ] Every requirement traces to a principle.
- [ ] No policy position invented.
- [ ] Plain language; staff can read it.
- [ ] Compliance and HR review path engaged.

---

## Compliance rails for Legal

The standard rails from `F5` apply. Four Legal-specific rails to engrain.

### Rail L1 — Privileged material does not enter Claude

Attorney-client communications, work product prepared in contemplation of litigation, internal legal advice — none of this is pasted into Claude in identifiable form. In some jurisdictions, third-party processing of privileged material can break privilege.

**Habit:** before pasting any document into Claude, ask: "Is this privileged?" If yes, stop. If "I don't know," ask a senior colleague before pasting.

### Rail L2 — Citations are fabricated until verified

Case names, statute references, article numbers, regulation references, paragraph numbers — Claude is known to produce confident, plausible references that do not exist. The canonical example: Mata v. Avianca (US, 2023), where an attorney submitted ChatGPT-generated citations and faced sanctions.

**Habit:** every citation Claude produces is treated as `[TO VERIFY]` until you have checked it against the primary source (the official law journal, the regulator's site, the court's database). Build verification into your workflow; never skip.

### Rail L3 — Output is a draft; a lawyer reviews

No Claude output has legal effect. Memo skeletons, contract checklists, policy drafts, regulatory summaries — all are drafts for a qualified lawyer to review. The fact that the draft looks polished does not change this.

**Habit:** every Claude legal output starts a review trail. Track-changes for redlines. Stamped "DRAFT" for memos and policies. Visible disclaimers in any output that travels to non-lawyer audiences.

### Rail L4 — Jurisdiction is explicit in every prompt

Claude does not know the jurisdiction by default. It will happily reason on French law when you wanted English law and vice versa. Material errors come from this.

**Habit:** every Legal prompt states the jurisdiction(s). The brand Project's custom instructions enforce this — if you do not state, Claude is instructed to ask.

`[awaiting IM Global Partners Compliance / Legal confirmation of the specific AI use policy for in-house Legal, including: privilege handling, citation-verification expectations, audit trail requirements, and any jurisdictional restrictions on the Claude offering used]`.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~15 minutes.

1. **ISDA review checklist.** A sanitized ISDA schedule excerpt + the firm's standard positions will be provided. Use UC1 to produce the section-by-section walkthrough. Verify three quotes against the schedule.

2. **Consultation read.** A sanitized consultation excerpt will be provided. Use UC3 to produce the firm-relevant summary.

3. **Citation hunt.** A Claude-produced regulatory memo will be provided, with several citations. Verify each one against a primary source. Identify how many are real.

4. **Redline explanation.** A short tracked-changes document will be provided. Use UC5 to produce the business-readable redline explanation.

5. **Spot-the-flaw.** A Claude legal output (memo excerpt) will be provided. Identify two legal-risk issues using F4 + the Legal rails.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

### Flaw A — Memo paragraph

> *"Under Article 14 of MiFID II, our firm is required to maintain best-execution records for a minimum of 5 years from the date of execution. ESMA's 2023 guidance further clarifies that 'best execution' encompasses qualitative as well as quantitative factors (Q&A 47, ESMA Investor Protection 2023-04)."*

You did not provide any source document to Claude — you described the question. What's the issue?

### Flaw B — Contract review observation

> *"Section 5(b) of the schedule departs from market standard in capping the indemnity at 10x annual fees. Under English law, courts have generally upheld such caps where reasonable; see *Apex Industries v. Boreal Capital* [2021] EWCA Civ 1442."*

Two things to check before you forward this to the lead lawyer.

### Flaw C — Policy draft excerpt

> *"All staff are prohibited from using artificial intelligence tools for any work involving client data, except as expressly permitted under this Policy. Any breach will result in disciplinary action up to and including termination, in accordance with French labour law and the firm's HR procedures."*

The agreed principles you supplied to Claude said: "AI use must follow firm-approved configurations and prohibit client PII handling." What did Claude do?

---

### Spot-the-flaw answers

**Flaw A.** The citations ("Article 14 of MiFID II," "Q&A 47, ESMA Investor Protection 2023-04") are presented as if from authoritative sources but no sources were attached. Both could be plausible — and both must be verified against the actual MiFID II text and ESMA's published Q&A list before relying on them. The classic Mata v. Avianca failure mode: real-sounding citations to documents you have not read. Restart with the actual texts attached and Pattern C.

**Flaw B.**
1. The case citation *Apex Industries v. Boreal Capital* [2021] EWCA Civ 1442 — verify against the EWCA case database. EWCA Civ neutral citations are heavily fabricated by LLMs.
2. "Market standard" assertion — verify against firm precedent or external benchmark. Claude's "market standard" is generation, not knowledge.

**Flaw C.** Claude has tightened the principle ("prohibit client PII handling") into a more sweeping prohibition ("any work involving client data, except as expressly permitted under this Policy"). The agreed principles did not say that. The draft has scope creep that may not survive senior review. Re-prompt with explicit instruction to stay verbatim with the agreed principles, or rewrite by hand.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Legal champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4 of the rollout, plus async questions through the firm's chosen communication channel.

A note on Legal champions specifically: the champion should be a qualified lawyer with at least one year's tenure at the firm. Junior team members benefit from a champion who can explain not only "how Claude does X" but "where the firm's actual risk lines sit on X."

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F4-evaluating-outputs.md` — Legal is the team where the cost of a fluent wrong answer is highest. Read twice.
2. `F5-responsible-use.md` — privilege, redaction, escalation. Re-read at the start of every matter where Claude is involved.
3. `F2-prompting-essentials.md` — Pattern C (grounded in source) is your default mode.
4. `references.md` — under "Per-role recommended additions → Legal." Especially: the Mata v. Avianca case summary and the bar-association guidance items.
5. `P5-features/projects.md` — set up Legal Projects per recurring document type and per jurisdiction.

---

## Open items for this playbook

- [ ] Confirm the firm's policy on privilege handling with AI tools (Rail L1).
- [ ] Confirm citation-verification expectations and audit trail requirements (Rail L2).
- [ ] Confirm the firm's standard-positions documents are available and loaded into a Legal Project (UC1, UC7).
- [ ] Identify and name the Legal champion(s) for Weeks 1–4 — qualified lawyer, ≥ 1 year tenure.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance / Legal shares the firm's AI policy.
- [ ] Decide whether to publish a separate one-page "AI in Legal: when to stop and call Compliance" job aid.
