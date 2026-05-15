# Client Services — Role Playbook

> Your team's working reference. The use cases that matter for the operational face of the firm with institutional and intermediary clients. Worked prompts, the right model and surface for each, and the evaluation steps before any output reaches a client.
>
> Audience: the Client Services team at IM Global Partners. Office-fluent, multilingual (English + French; sometimes German / Italian / Spanish), no programming background. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`.

---

## What AI changes for Client Services — and what it does not

**Changes.** First-pass RFP / DDQ answers from the firm's existing library. Client-email drafts in the right register. Multilingual reply drafting. Reporting-package narratives that turn numbers into a 3-paragraph client note. Triage of complex queries that arrive as a single sentence and need to be turned into a coordinated internal request. KYC refresh chasing emails. Onboarding documentation. Annual review letters.

**Does not change.**

- **Numbers, identifiers, mandate parameters come from the official source.** Fund codes, account numbers, holdings, exposure breakdowns, performance — never from Claude, always from CRM and reporting source.
- **Multilingual outputs need a native-speaker pass for anything client-bound.** Especially for regulated phrasing.
- **Compliance pre-clearance for any new client-bound substantive content.** Routine operational responses follow existing approved templates; novel substantive content does not.
- **Recordkeeping.** Outbound client communications go through the firm's email system, which captures them per MiFID II. Drafting in Claude and pasting into Outlook is the path; drafting in Claude and pasting into a personal channel is not.

The shape of your week shifts from "type the same 80% of every RFP answer from scratch" to "review and tailor 80% of every RFP answer that Claude pulled from the library." That shift is worth ~30–40% of RFP turnaround time once a DDQ-drafting Project is dialed in.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before pressing send.

**Default operating mode for Client Services:** Pattern C from `F2` (grounded in source) is the baseline frame for any answer drawn from the firm's library — never let Claude generate freely when the firm has already approved an answer.

---

## UC1 — RFP / DDQ first-pass answers

**Job task.** A 120-question DDQ from a prospective institutional client. Most of these are recurring questions the firm has answered before — answer library has ~200 pre-cleared paragraphs.

**Surface.** `claude.ai`, inside a DDQ Project that contains the answer library, style guide, regulated-phrase list, and 2–3 recent exemplar DDQ packs.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft DDQ / RFP first-pass answers for the Client Services
         team at a Paris-based asset manager. You answer strictly from
         the firm's pre-cleared answer library and only adapt phrasing
         to the specific question wording. You do not invent
         substantive content. If the library does not contain a clear
         answer, you say so and stop.
Context: Questions are pasted below. The Project contains the answer
         library, the firm's style guide, and the regulated-phrase
         list (canonical forms only — never paraphrase regulated
         language).
Task:    For each question:
         (1) Answer using the relevant paragraph(s) from the library,
             rephrased to fit the question's wording. Do not change
             substantive content.
         (2) Cite the library paragraph reference used.
         (3) If the library does not contain an answer, output
             [GAP: needs subject-matter expert] and indicate which
             internal team likely owns it.
         (4) Maintain consistent register across all answers in this
             pack.

Format:  Numbered to match the input. For each: ANSWER, then
         LIBRARY REF, then any GAP marker.

[paste questions]
```

**Evaluation checklist.**

- [ ] Every answer maps to a library paragraph or is marked [GAP].
- [ ] No substantive content invented beyond the library.
- [ ] Regulated phrases match the canonical forms — do not let Claude paraphrase MiFID / PRIIPs / GIPS terms.
- [ ] [GAP] items have an owner identified and tracked.
- [ ] Compliance pre-clearance engaged for the assembled pack before send.

---

## UC2 — Client email drafting in the right register

**Job task.** A client query has arrived. You need to draft a reply in the register appropriate to the client tier — institutional pension, private bank intermediary, retail platform.

**Surface.** Outlook with Claude pasted from `claude.ai`, or `claude.ai` directly (recordkeeping in the email system).
**Model.** Sonnet (Haiku for very short factual replies).

**Worked prompt.**

```
Role:    You draft client email replies for Client Services at a Paris-
         based asset manager. You match the register to the audience
         tier. You preserve facts; you do not invent details.
Context: Client tier: [institutional pension / private bank / retail
         platform]. Relationship: [primary / secondary contact, etc.].
         The client's question is pasted below — verbatim, no PII has
         been redacted because this is for drafting only, not data
         processing.
Task:    Draft a reply with:
         (1) Opening (1 line — register-appropriate; vouvoiement /
             tu / formal English / direct English).
         (2) Acknowledgement of the question (≤ 30 words).
         (3) Response — answer the question completely. If you do not
             have the information needed, draft a placeholder
             [INSERT: what is needed from internal team X] and proceed.
         (4) Next step (≤ 20 words).
         (5) Closing (register-appropriate).
         Do not invent fund identifiers, performance numbers, dates,
         or commitments.

Format:  Subject line + email body.

[paste client question]
```

**Evaluation checklist.**

- [ ] No client-identifying detail incorrectly transferred (correct client, correct fund).
- [ ] [INSERT: ...] items collected from the correct internal team.
- [ ] Register appropriate to the tier (institutional ≠ retail).
- [ ] No regulated marketing language slipped in.
- [ ] Reply sent through Outlook so MiFID II recordkeeping captures it.

---

## UC3 — Multilingual reply drafting (English → French)

**Job task.** A French institutional client has asked a question in English; the firm responds in French as the client preference is FR. You draft in EN, then produce a FR version.

**Surface.** Word with the Office Add-in, or `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You produce French translations of institutional client
         communications for a Paris-based asset manager. Audience:
         French institutional fund selectors and pension scheme
         contacts. Register: vouvoiement, formal but warm, no
         anglicisms unless the firm uses them as standard.
         Preserve regulated phrases in their canonical French form:
         "investisseur professionnel," "document d'information clé,"
         "performance passée n'augure pas des performances futures,"
         "PRIIPs," "OPCVM," "FIA." See the canonical-phrase list in
         the Project for the full set.
Context: The English version is pasted below. The client is [client
         type]. The Project contains the canonical-phrase list and
         3 prior approved French translations as voice references.
Task:    Produce:
         (1) The French translation.
         (2) Below the translation, a list of any English phrase
             you suspect has a canonical French form that you
             preserved or substituted, with the French equivalent.
         (3) Any phrase in brackets [VERIFY] where you are uncertain
             of the canonical French rendering.

Format:  FR translation first, then the list.

[paste English version]
```

**Evaluation checklist.**

- [ ] A native FR speaker (a colleague or you, depending on team setup) reviews before send.
- [ ] Canonical regulated phrases preserved exactly.
- [ ] [VERIFY] items resolved before send.
- [ ] Register matches a recent approved French communication.

---

## UC4 — Reporting-package narrative

**Job task.** Monthly / quarterly client reporting. The numbers are produced by Performance / Finance. Client Services writes the 3-paragraph executive note that the client actually reads at the front of the pack.

**Surface.** Word with the Office Add-in, inside a Client Services Project that contains the firm's reporting-style guide.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write the executive note that prefaces a client reporting
         pack at a Paris-based asset manager. Audience: the named
         client contact (institutional, professional). Voice: precise,
         calm, no marketing puffery, no superlatives.
Context: Client: [Client tier — institutional pension / fund-of-funds].
         Strategy: [Strategy name]. Period: [Month / Quarter YYYY].
         I will paste below the numbers pack summary and any
         contextual notes from Performance / Investment teams.
         Numbers are not to be invented or modified.
Task:    Produce a 3-paragraph executive note (~250 words total):
         (1) Period performance and context (≤ 80 words).
         (2) Notable contributions or detractors and what drove them
             (≤ 100 words). No more than two specific holdings named.
         (3) Outlook and any change to positioning (≤ 70 words).
         Use [PCT], [BPS], [CCY], [BENCHMARK NAME] as placeholders.
         Do not insert any number not provided in the input.
         Do not include marketing claims.

Format:  Three paragraphs, no headings.

[paste numbers pack summary + context notes]
```

**Evaluation checklist.**

- [ ] All numbers filled from the source post-draft.
- [ ] Holdings named are correct (verify against the source).
- [ ] No marketing language.
- [ ] Compliance pre-clearance route engaged if framing or content is novel.
- [ ] Client name correct (this is the #1 error type — wrong-client letters).

---

## UC5 — Complex query triage

**Job task.** A client has emailed a one-sentence question that actually contains three intertwined asks. You want to parse it into a structured internal request before answering.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You parse client queries into structured internal requests
         for Client Services at a Paris-based asset manager. You
         identify what the client is actually asking, separate
         distinct asks, and route each to the right internal team.
Context: The client question is pasted below. Client tier: [tier].
         Relationship history: [1-line context — e.g., recent
         transition, pending RFP].
Task:    Produce:
         (1) Restated question(s) — list the distinct asks you can
             identify, each in ≤ 25 words.
         (2) For each ask: what the client is most likely actually
             asking (vs the literal words). 1 line.
         (3) For each ask: which internal team owns the answer.
         (4) Draft response approach: what to send the client now
             (acknowledgement + timeline) and what to provide later.
         (5) Risk flags: anything in the question that suggests
             tension, escalation, or regulatory sensitivity.

Format:  Markdown sectioned by ask.

[paste client query]
```

**Evaluation checklist.**

- [ ] Distinct asks correctly separated — not over-split or under-split.
- [ ] Internal team owners are realistic for your firm structure.
- [ ] Risk flags substantiated, not generic.
- [ ] No interpretation that overreaches what the client wrote.

---

## UC6 — KYC refresh chasing emails

**Job task.** Annual KYC refresh for institutional clients. You need to send chase emails to the 25 clients overdue on documentation, in their preferred language, without the chase being aggressive.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft KYC refresh chase emails for an institutional asset
         manager. Voice: polite, firm, operational. No threats. No
         apologies for asking.
Context: This is the [first / second / third] chase. The required
         documentation is listed below. The client's preferred
         language is [EN / FR]. Relationship is in good standing —
         this is a routine refresh.
Task:    Produce:
         (1) Subject line.
         (2) 80-word email body covering: routine refresh framing,
             specific documents needed, deadline, point of contact.
         (3) For the [FR] version, the canonical French rendering
             of any document type names (e.g., "questionnaire KYC,"
             "attestation de bénéficiaire effectif").

Format:  Subject + body.

[paste required documents list]
```

**Evaluation checklist.**

- [ ] Client identifier placeholders left blank for mail-merge.
- [ ] Document list complete and accurate.
- [ ] No language that implies the client has done something wrong.
- [ ] French version reviewed by a native speaker before bulk send.

---

## UC7 — Onboarding documentation drafting

**Job task.** A new client is being onboarded. The standard onboarding pack needs minor customization (jurisdiction, language preferences, reporting frequency). You assemble the pack.

**Surface.** Word with the Office Add-in, inside a Client Services Project containing onboarding template content.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You assemble client onboarding documentation for Client
         Services at a Paris-based asset manager. You use approved
         template content and customize only the bracketed
         placeholders. You do not introduce new substantive content.
Context: Client: [Client name placeholder]. Jurisdiction: [country].
         Language preference: [EN / FR]. Reporting frequency:
         [monthly / quarterly]. The Project contains the onboarding
         template and the firm's approved standard text for each
         section.
Task:    Assemble the full onboarding pack:
         (1) Welcome letter (use template; fill placeholders).
         (2) Onboarding checklist for the client (use template).
         (3) Internal onboarding checklist (use template; flag any
             items that depend on jurisdiction-specific addenda).
         (4) Reporting calendar (placeholder).
         Do not modify approved standard text.

Format:  Markdown matching the template sections.
```

**Evaluation checklist.**

- [ ] No approved text altered.
- [ ] Placeholders filled accurately.
- [ ] Jurisdiction-specific addenda flagged for Legal / Compliance.
- [ ] Reporting calendar matches the firm's actual cadence for that strategy.

---

## UC8 — Periodic client letters (annual review / market commentary)

**Job task.** Annual review letter to clients with the strategy's commentary, the firm's outlook, and any operational updates. You assemble per client, with light tailoring per relationship.

**Surface.** Word with the Office Add-in, in a Client Services Project.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You assemble annual client letters for Client Services at a
         Paris-based asset manager. You use approved content blocks
         and light per-client framing. You do not invent substantive
         content.
Context: Period: [Year]. Client: [tier and relationship 1-line
         context]. The Project contains: approved firm letter, the
         year's strategy commentary (signed off by Investment team),
         the year's outlook (signed off by ExCo / CIO), and any
         operational updates for this client tier.
Task:    Produce the full letter with:
         (1) Personalised opening (≤ 60 words) referencing the
             relationship context (without inventing specifics).
         (2) Strategy commentary (use approved content).
         (3) Outlook (use approved content).
         (4) Operational updates (use approved content if any apply
             to this client; skip if not).
         (5) Closing (≤ 40 words; relationship-appropriate).
         No performance claims, no superlatives, no novel substantive
         content.

Format:  Letter format. Placeholders for client name, salutation,
         signature block.
```

**Evaluation checklist.**

- [ ] Personalised opening is true (no invented "I enjoyed our conversation last spring").
- [ ] Approved content blocks unaltered.
- [ ] Compliance pre-clearance engaged for the assembled letter.
- [ ] Correct client name and address (the #1 error type).

---

## UC9 — Internal coordination summaries

**Job task.** A complex client matter has touched four internal teams over a week. You need a clean summary for the relationship lead before their call with the client tomorrow.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You produce internal coordination summaries for Client
         Services at a Paris-based asset manager. Audience: a
         relationship lead preparing for a client call. You stay
         strictly within the source material; you do not infer.
Context: The source material below is: 3 email threads, 2 internal
         memos, and a phone-call note. The matter concerns [topic].
         The client call is at [date / time].
Task:    Produce a brief with:
         (1) Headline (≤ 30 words): what has happened and where we
             stand.
         (2) Timeline: 3–5 dated events.
         (3) Open items: 3–5 items still outstanding, each with
             owner and ETA from the source.
         (4) Anticipated client questions: 3 questions based on
             what the client has asked previously in the source.
         (5) Recommended posture for the call: 1 line.
         Cite each fact's source.

Format:  Markdown.

[paste sources, labelled A–F]
```

**Evaluation checklist.**

- [ ] Timeline facts trace to the sources (verify two).
- [ ] No invented dates, owners, ETAs.
- [ ] Anticipated questions are grounded in prior asks, not generic.
- [ ] Posture recommendation is judgement-light; flag for the lead's call.

---

## UC10 — Client meeting prep briefs (incoming)

**Job task.** A client has requested a service review meeting. You prep the briefing pack for the internal participants.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You prepare internal briefing packs for Client Services
         meetings at a Paris-based asset manager. Audience: internal
         participants (relationship lead + supporting functions).
         You stay within the source material.
Context: Meeting: [Client] service review, [date]. Source material:
         CRM history extract, last 3 reporting packs, recent email
         threads. Pasted / attached below.
Task:    Produce a briefing pack with:
         (1) Client snapshot: tier, AUM with us, strategies held,
             relationship age, primary contact. [DIRECT FROM CRM]
         (2) Last 3 months — what has happened in the relationship.
         (3) Open items going into the meeting.
         (4) Three likely topics the client will raise, with brief
             internal prep notes (where the answer comes from).
         (5) Three topics we should raise.
         (6) Risk flags: anything sensitive.
         Cite source for each non-snapshot claim.

Format:  Markdown.

[paste / attach: source material]
```

**Evaluation checklist.**

- [ ] CRM snapshot values verified against the live CRM.
- [ ] Claims sourced to the material provided.
- [ ] No invented history or open items.
- [ ] Risk flags genuine.

---

## Compliance rails for Client Services

The standard rails from `F5` apply. Four Client-Services-specific rails to engrain.

### Rail C1 — Numbers, identifiers, and mandate parameters come from the source

Fund codes, account numbers, strategy names, AUM with the firm, mandate constraints, holdings, performance — every one of these has a system of record. Claude does not have it; CRM and the reporting source do. Putting a number in front of a client that came from Claude is the #1 error type.

**Habit:** every Claude output that contains a specific identifier or number gets a check against the system of record before send. Build it into the muscle memory of the pack-assembly workflow.

### Rail C2 — Outbound communications follow MiFID II recordkeeping

Drafting in Claude is fine. Sending from Outlook (or the firm's approved email system) is what captures the communication per MiFID II. Drafting in Claude, then pasting into a personal channel — WhatsApp, personal email, SMS — is not.

**Habit:** Claude is in the draft channel. Outlook is the send channel.

### Rail C3 — Multilingual outputs need native review for client-bound material

Claude's French is fluent. Fluent French is not the same as the firm's house French — and regulated phrases have canonical forms that paraphrase poorly. A native speaker reviews any client-bound French (or other non-English) before send.

**Habit:** for FR sends, a native colleague reviews. For other languages, the firm's translation channel applies. AI does not replace the second pair of eyes.

### Rail C4 — Compliance pre-clearance for novel substantive content

Operational replies that use approved template content do not need fresh pre-clearance — the templates are already approved. Novel substantive content — a new framing, a new claim, a new commitment — does.

**Habit:** if you find yourself letting Claude generate substantive content rather than retrieving from the library, stop. Route through Compliance.

`[awaiting IM Global Partners Compliance confirmation on: which Claude offering is approved for use with client data, the firm's specific recordkeeping policy for AI-drafted communications, and whether any client-tier-specific restrictions apply]`.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~15 minutes.

1. **DDQ first-pass.** Five sanitized DDQ questions + an answer-library excerpt will be provided. Use UC1 to produce the answers and identify any gaps.

2. **Multilingual reply.** A sanitized English client query + the canonical-phrase list will be provided. Use UC3 to produce the French version.

3. **Reporting narrative.** Sanitized monthly performance summary + investment-team context will be provided. Use UC4 to produce the 3-paragraph executive note with placeholders.

4. **Query triage.** A sanitized one-sentence client question (containing 3 intertwined asks) will be provided. Use UC5 to parse.

5. **Spot-the-flaw.** A Claude-drafted client reply will be provided. Identify two issues using F4 + the Client Services rails.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

### Flaw A — DDQ answer

> *"Question: Please describe your firm's approach to ESG integration in the [European Equity Income] strategy.*
>
> *Answer: Our ESG integration approach is industry-leading and embedded at every stage of our investment process. We use a proprietary scoring framework that has consistently outperformed third-party ESG ratings, and our portfolio managers receive formal ESG training every quarter. Our [European Equity Income] strategy has Article 8 classification under the SFDR."*

What's wrong? Find at least three issues.

### Flaw B — Multilingual reply (FR)

> *"Cher Monsieur Martin,*
>
> *Merci pour votre question concernant notre stratégie European Equity Income. Notre approche ESG est intégrée dans tout notre processus d'investissement et nous sommes très contents de l'efficacité de notre processus. La past performance n'est pas une indication des résultats futurs. Cordialement, ..."*

Two issues to find — one linguistic, one regulated.

### Flaw C — Reporting narrative

> *"In Q1 2026, the [Multi-Asset Diversified] fund delivered solid performance, with notable contributions from European equity and emerging-market debt. The fund's allocation to gold also provided welcome diversification during a turbulent period. Looking ahead, the team remains constructive on equities and cautious on duration."*

You did not provide attribution detail in your prompt — only the numbers. What did Claude do?

---

### Spot-the-flaw answers

**Flaw A.**
1. "Industry-leading" and "consistently outperformed third-party ESG ratings" — both are claims requiring substantiation. Marketing-regulation risk.
2. "Proprietary scoring framework" — verify exists as described in the official firm description.
3. "Formal ESG training every quarter" — verify against HR records; if not exactly true, change.
4. SFDR Article 8 classification — verify; this is a regulator-facing claim and must be correct.
5. None of this was drawn from a library reference. The answer was generated, not retrieved.

**Flaw B.**
1. "Nous sommes très contents de l'efficacité" — register is too casual for institutional client correspondence; informal in French.
2. "La past performance n'est pas une indication des résultats futurs" — the regulated phrase has not been preserved in its canonical French form. It should be: "Les performances passées ne préjugent pas des performances futures" (or the exact form per the firm's approved phrase list).
3. Mixing English ("past performance") with French — anglicism likely flagged by a careful French reader.

**Flaw C.** Claude has invented attribution detail ("European equity and emerging-market debt," "gold also provided welcome diversification"). It was not in your input. Restart with explicit attribution data and Pattern C, or omit the attribution paragraph from the prompt entirely if you do not have the data.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Client Services champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4 of the rollout, plus async questions through the firm's chosen communication channel.

A note for Client Services champions: choose one EN-primary and one FR-primary champion if your team is bilingual. The multilingual UCs need real linguistic depth at the champion level.

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F5-responsible-use.md` — re-read at the start of every client onboarding. Client Services is the team that touches the most client data on a daily basis.
2. `F2-prompting-essentials.md` — multilingual section + Pattern C (grounded in source).
3. `P5-features/projects.md` — the DDQ Project and the Client Services Project are two of the highest-leverage Projects in the firm.
4. `F4-evaluating-outputs.md` — the rubric applies particularly to client-bound output where errors are visible immediately.
5. `references.md` — under "Per-role recommended additions → Client Services."

---

## Open items for this playbook

- [ ] Identify and name the Client Services champion(s) for Weeks 1–4 (one EN-primary, one FR-primary if bilingual).
- [ ] Confirm the canonical regulated-phrase list (FR and EN) and load into the DDQ Project.
- [ ] Confirm the answer-library structure and access path for the DDQ Project.
- [ ] Confirm onboarding template content is approved and ready to load into the Client Services Project.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance shares the firm's AI policy.
- [ ] Decide whether to publish a one-page "Bilingual drafting checklist" job aid.
