# Sales — Role Playbook

> Your team's working reference. The use cases that matter for institutional sales at a regulated asset manager. Worked prompts, the right model and surface for each, and the evaluation steps before any output reaches a prospect.
>
> Audience: the Sales team at IM Global Partners. Office-fluent, CRM-fluent, no programming background. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`.

---

## What AI changes for Sales — and what it does not

**Changes.** Pre-meeting prospect briefs in minutes rather than hours. Pitch-deck customization that keeps the firm's core slides and tailors framing. Follow-up emails with the right specificity. CRM-note compression from a 30-minute meeting voice-note to a structured summary with next actions. Competitive read-throughs. Mini case studies and prospect-specific one-pagers. The high-leverage shift: more prospect time, less drafting time.

**Does not change.**

- **Numbers, capacity claims, performance figures come from the source.** Sales decks contain pre-cleared facts; new claims do not appear in client-bound documents.
- **Anything client-bound gets a Sales-side human read.** Claude's tone is recognisable. Sending unread is a relationship hazard.
- **Compliance pre-clearance for any novel substantive content.** Customizing a pre-cleared deck is fine; introducing new claims is not.
- **MNPI rules are absolute.** Prospect research can surface information that crosses lines (recent unannounced transactions, market-sensitive moves). Stop and ask Compliance before pasting anything ambiguous.
- **Competitive claims live in regulated territory.** Peer comparisons under MiFID II marketing rules; reputational risk for snipe-quality writing. Claude is happy to do both; the firm is not.

The shape of your week shifts from "type the same brief from the same sources every time" to "review a structured brief Claude produced in minutes from those same sources, and spend the freed-up time on the next meeting." Used well, that is 30–50% of prep time back.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before sending or briefing.

**Default operating mode for Sales:** Claude is your prep partner, not your scribe. Every prospect-bound output gets a human read. Every internal brief gets a numbers / identifier check before you act on it.

---

## UC1 — Prospect pre-meeting brief

**Job task.** You have a 45-minute meeting with [Prospect Pension Fund] in three days. You want a 1-page brief: who they are, what they invest in, what they've said publicly, what they're likely to care about, three good opening lines.

**Surface.** `claude.ai` with: their latest annual report or strategic plan + a CRM extract of prior interactions + recent news (web search on for this conversation).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You prepare pre-meeting briefs for institutional sales at a
         Paris-based asset manager. Audience: a salesperson preparing
         for a 45-minute meeting. You stay strictly within the
         sources you are given (with web search on for recent news).
         You do not infer beyond the source.
Context: Prospect: [Prospect name]. Meeting type: [intro / follow-up /
         service review]. Sources attached:
         (a) Their latest annual report / strategic plan,
         (b) CRM extract of prior interactions,
         (c) Web search is enabled for recent news.
Task:    Produce a 1-page brief with:
         (1) Snapshot: tier, AUM, geography, lead contact title.
         (2) Their stated investment priorities, with source quote
             (≤ 30 words per priority, 3–5 priorities).
         (3) Recent activity: 3 items from the last 90 days, each
             cited.
         (4) Where our firm fits: 2 specific strategies of ours that
             plausibly align with (2), and why.
         (5) Three good opening lines / questions tailored to this
             prospect.
         (6) Two risk flags: anything in the sources that should be
             handled carefully (recent leadership change, regulatory
             issue, recent transaction).
         Cite every claim.

Format:  Markdown.

[attach: annual report]
[paste: CRM extract]
```

**Evaluation checklist.**

- [ ] Numbers (AUM, etc.) match the actual annual report — verify.
- [ ] Quotes from the annual report exist verbatim — spot-check.
- [ ] Recent news items linked to real sources (web search citations).
- [ ] "Where our firm fits" mentions strategies that genuinely align — no overclaim.
- [ ] Risk flags substantiated.

---

## UC2 — Pitch-deck customization

**Job task.** The firm has a master institutional pitch deck. You need a version tailored to [Prospect], with the firm's core slides preserved and the framing tightened to their priorities.

**Surface.** PowerPoint with the Office Add-in (`P4`), brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You customize institutional pitch decks for Sales at a Paris-
         based asset manager. You preserve the firm's pre-cleared
         performance and product slides. You tailor framing, opening,
         and emphasis to the prospect's priorities. You do not
         introduce new performance claims.
Context: Master deck is open. Prospect: [Prospect name]. Their
         stated priorities (from the pre-meeting brief): [list 3–5].
         Meeting goal: [introduce strategy X / qualify interest /
         deepen on Y].
Task:    For each slide currently open, propose:
         (1) Keep / edit / skip for this version.
         (2) If edit: the revised headline and key message (≤ 30
             words) tied to one of the prospect's priorities.
         (3) Any slide missing for this prospect (suggest topic; do
             not generate the slide content).
         Do not modify performance, holdings, or fee slides.

Format:  One section per slide, slide title as heading.
```

**Evaluation checklist.**

- [ ] No performance / fee / holdings slides altered.
- [ ] Framing changes stay within house voice.
- [ ] No new product claims introduced.
- [ ] Compliance pre-clearance engaged for the customized deck if it crosses the firm's threshold for "substantively new."
- [ ] Verify any prospect-specific reference (their AUM, their geography) against your sources.

---

## UC3 — Follow-up emails

**Job task.** You just left a meeting with [Prospect]. You want a follow-up email within an hour that references specific things you discussed and confirms next steps.

**Surface.** `claude.ai` or Outlook with the Word add-in.
**Model.** Sonnet (Haiku for very tight short emails).

**Worked prompt.**

```
Role:    You draft follow-up emails for institutional sales at a
         Paris-based asset manager. Voice: professional, warm, specific.
         No marketing register. No engagement-hook tactics. Match the
         tone the prospect set.
Context: Meeting: [date, format, attendees]. My meeting notes are
         pasted below. The prospect's tone in-meeting was [warm /
         neutral / measured / skeptical].
Task:    Draft an email with:
         (1) Subject line (≤ 8 words).
         (2) Opening (≤ 25 words) thanking + referencing one specific
             thing they said.
         (3) Confirmation of next steps from the meeting (2–4 bullets,
             each ≤ 15 words).
         (4) Attachments / materials I committed to send (placeholder).
         (5) Specific question or hook for next contact (≤ 25 words).
         (6) Closing (≤ 15 words).
         Reference specific things from the notes; do not invent
         meeting content.

Format:  Subject + email body.

[paste meeting notes]
```

**Evaluation checklist.**

- [ ] References to the meeting are specific and accurate — verify against notes.
- [ ] Next steps match what was actually agreed.
- [ ] Tone matches what the prospect set, not the firm's default.
- [ ] Send through Outlook for recordkeeping.
- [ ] Read once aloud before sending — if it sounds AI, rewrite.

---

## UC4 — CRM-note summarization

**Job task.** Right after a meeting, you have voice-notes and rough scrawls. You want a clean CRM note with structured summary + next actions in 3 minutes.

**Surface.** Claude Desktop (voice if you're walking) or `claude.ai` (typed).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You produce CRM notes for institutional sales at a Paris-
         based asset manager. Audience: future me, plus colleagues
         who may pick up the relationship. Style: factual, dense,
         scannable. No prose padding.
Context: Meeting just ended with [Prospect]. Attendees: [list]. My
         notes / voice transcript are pasted below.
Task:    Produce a CRM note with:
         (1) Date / attendees / format.
         (2) Topics discussed (3–6 bullets, each ≤ 20 words).
         (3) Prospect's stated priorities and any objections raised.
         (4) Material commitments either side made.
         (5) Next actions (owner + ETA per action).
         (6) Open questions / risks.
         (7) Sentiment read (≤ 1 line; positive / neutral / cautious /
             skeptical).
         Do not infer beyond the notes.

Format:  Markdown structured for paste into CRM.

[paste rough notes / voice transcript]
```

**Evaluation checklist.**

- [ ] Commitments noted are correct — verify against the actual conversation.
- [ ] Sentiment read is grounded, not generic.
- [ ] Next actions have owners and ETAs.
- [ ] Note pastes cleanly into CRM (formatting compatibility).

---

## UC5 — Competitive read-through

**Job task.** A peer firm has published a new white paper / strategy launch / commentary that overlaps with our [Sustainable Equity] positioning. You want to know what they said, how they framed it, and what — if anything — that means for our messaging.

**Surface.** `claude.ai` with the peer's document attached and the firm's positioning materials attached.
**Model.** Sonnet (Opus if the peer document is dense).

**Worked prompt.**

```
Role:    You analyze peer-firm publications for institutional sales at
         a Paris-based asset manager. You are factual and neutral.
         You do not snipe peers in writing. Output is internal use
         only; nothing in this output will appear in client-bound
         material without separate review.
Context: Peer document attached: [Peer firm — title — date]. Our
         positioning materials attached: [list]. Strategy: [our
         Sustainable Equity].
Task:    Produce:
         (1) Peer's headline framing in their own words (≤ 50 words,
             quoted).
         (2) Three substantive claims they make, with quote and
             source.
         (3) Where our positioning aligns with theirs (3 items,
             cited to our materials).
         (4) Where our positioning differs (3 items, cited).
         (5) Sales-conversation implications: how would I respond
             to a prospect who has read both? (Internal note,
             ≤ 100 words.)
         No comparative claims for external use.

Format:  Markdown.

[attach: peer document]
[attach: our positioning materials]
```

**Evaluation checklist.**

- [ ] Peer quotes verified against the source.
- [ ] Our positioning citations verified.
- [ ] No comparative language that could be lifted into client-bound material.
- [ ] Sales-conversation implications are tactical, not adversarial.

---

## UC6 — Mini case studies and one-pagers

**Job task.** A specific prospect type or theme — e.g., "how a UK LGPS used our [Multi-Asset Diversified] strategy as part of their journey-plan glidepath." You want a 1-page anonymous case study you can talk to in meetings (and that may later become a published asset if cleared).

**Surface.** `claude.ai`, brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft anonymized institutional case-study one-pagers for
         Sales at a Paris-based asset manager. Voice: house voice.
         Anonymous: no client identifiers, even sanitized. No
         performance claims beyond what is in the brief.
Context: Brief is pasted below. Client characteristics: [tier,
         geography, size band, regulatory regime]. Mandate
         characteristics: [strategy, period, parameters].
         Outcome characteristics (qualitative): [what worked,
         what was discussed].
Task:    Produce a 1-page case study with:
         (1) Anonymous client description (≤ 60 words; tier, geo,
             size band — no identifiers).
         (2) Challenge / objective (≤ 80 words).
         (3) Our approach (≤ 100 words, drawn from the brief; no new
             product claims).
         (4) Outcome (qualitative; use placeholders for any number).
         (5) "What this could look like for you" — generic conversation
             hooks, ≤ 60 words.
         Compliance pre-clearance is required before any external use.

Format:  Markdown with H2 sections.

[paste brief]
```

**Evaluation checklist.**

- [ ] No identifiers (sanitized properly).
- [ ] No performance numbers without placeholders.
- [ ] No claim beyond the brief.
- [ ] Compliance pre-clearance engaged for any external use.

---

## UC7 — Event prep pack (multiple prospects attending)

**Job task.** A conference / firm-hosted event with 30+ prospects attending. You want a 5-page pack with mini-profiles of the top 12 attendees plus the firm-side talking points.

**Surface.** `claude.ai` with: attendee list + public profiles + recent firm-side talking points.
**Model.** Sonnet (Opus if attendee list is long and you're loading their materials).

**Worked prompt.**

```
Role:    You produce event briefing packs for institutional sales at a
         Paris-based asset manager. Internal use only.
Context: Event: [name, date, format]. Top 12 prospects attending are
         pasted below. Their public profiles (annual reports / website
         positioning) attached as document set A. Our firm-side
         talking points pasted as B.
Task:    Produce:
         (1) Event header: name, date, our team attending, firm
             positioning for the event (≤ 40 words).
         (2) For each of the 12 prospects: a mini-profile with
             (i) snapshot (tier, AUM, geography),
             (ii) their stated priorities (≤ 25 words, cited),
             (iii) one good opening line.
         (3) Three firm-side talking points for the event, drawn
             from B.
         (4) Watch-outs: any prospect with a sensitive recent event
             that should be handled carefully.
         Cite every prospect-specific claim.

Format:  Markdown.

[paste attendee list]
[attach: document set A]
[paste: talking points B]
```

**Evaluation checklist.**

- [ ] Snapshots match the actual public profiles.
- [ ] No invented "priorities" — quote from public materials.
- [ ] Opening lines tailored, not generic.
- [ ] Watch-outs substantiated.

---

## UC8 — LinkedIn outreach drafts

**Job task.** A new contact at a target prospect. You want a LinkedIn message that opens a conversation without feeling automated.

**Surface.** `claude.ai`, brand Project active.
**Model.** Sonnet (Haiku for short variants).

**Worked prompt.**

```
Role:    You draft LinkedIn outreach for institutional sales at a
         Paris-based asset manager. Voice: professional, specific,
         not engagement-hook style. No emoji. No "I noticed your
         profile..." opener. No "quick question."
Context: Contact: [name, title, firm]. What I know about them: [from
         their public profile / LinkedIn activity / a connection's
         intro — paste].
         Our connection: [we both attended X / we have N mutual
         contacts / no direct connection].
Task:    Produce three variants, each ≤ 250 characters:
         (1) Variant tied to something they posted / commented on
             recently — reference the specific post.
         (2) Variant offering a specific, useful resource the firm
             produces that aligns with their stated interests
             (placeholder for the resource link).
         (3) Variant proposing a 20-minute call, with a concrete
             reason (one item from their priorities, one from our
             relevant strategy).
         Each variant should sound like a person, not a template.

Format:  Three labelled variants.

[paste contact info]
```

**Evaluation checklist.**

- [ ] No fake personalization ("I noticed your profile" boilerplate).
- [ ] Specific references actually exist (verify the recent post / shared interest).
- [ ] Voice fits — not generic LinkedIn-AI cadence.
- [ ] Compliance flag for any substantive content that needs pre-clearance (rare for outreach but check).

---

## UC9 — RFP handoff (with Client Services)

**Job task.** An RFP / DDQ has come in via Sales. You need to triage it before handing to Client Services with a clean brief.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You triage incoming RFPs and DDQs for Sales at a Paris-based
         asset manager. You hand off to Client Services with a brief
         that captures what's standard vs novel, the deadline, and
         the strategic context.
Context: RFP attached. Submitted by: [prospect tier and segment].
         Our prior interactions are summarized in the pasted CRM
         extract.
Task:    Produce a handoff brief with:
         (1) Prospect snapshot (CRM + RFP cover).
         (2) Submission deadline + key milestones.
         (3) Question pack breakdown: total Qs, estimated % that map
             to library, estimated % needing subject-matter input.
         (4) Three "non-standard" questions that require Sales /
             investment-team input (with the specific question).
         (5) Strategic context: how important is this prospect, what
             is the win-rate read, where are we in the sales process.
         (6) Suggested response timeline working back from the
             deadline.
         Do not draft answers — Client Services owns drafting from
         the library.

Format:  Markdown.

[attach: RFP]
[paste: CRM extract]
```

**Evaluation checklist.**

- [ ] Deadline correct (verify against the RFP cover).
- [ ] Non-standard questions are genuinely non-standard.
- [ ] Strategic context honest, not optimistic.
- [ ] Handoff goes through the firm's RFP intake channel.

---

## UC10 — Pipeline narrative for internal review

**Job task.** A monthly pipeline review with the Head of Sales. You want a 1-page narrative summary of your patch — wins, losses, where the pipeline is, what's stuck, where you need help.

**Surface.** `claude.ai`.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft internal pipeline narratives for institutional sales
         at a Paris-based asset manager. Audience: Head of Sales.
         Voice: honest, brief, action-oriented. No salesperson-y
         optimism.
Context: My territory: [region / segment]. CRM extract for the last
         30 days is pasted below. Notes on the largest pipeline
         items are pasted as Annex.
Task:    Produce a 1-page narrative with:
         (1) Headline (≤ 40 words): the most material change this
             month.
         (2) Wins (this month): list with brief context.
         (3) Losses (this month): list with brief context, including
             the lesson.
         (4) Pipeline state: top 5 active deals, where each stands,
             next action with ETA.
         (5) Where I need help: 2–3 specific asks (Investment team
             time, marketing support, Compliance routing).
         No spin.

Format:  Markdown.

[paste CRM + notes]
```

**Evaluation checklist.**

- [ ] Wins / losses tally with the CRM.
- [ ] Pipeline ETAs are realistic, not aspirational.
- [ ] Asks are specific and actionable, not generic.
- [ ] No prospect-identifying info shared outside the appropriate audience.

---

## Compliance rails for Sales

The standard rails from `F5` apply. Five Sales-specific rails — one extra given the relationship and regulatory exposure.

### Rail S1 — No new performance, capacity, or product claims

Performance figures, AUM-by-strategy, capacity limits, fund terms — these are pre-cleared by Compliance. They appear in approved decks and one-pagers. Claude does not produce them; you do not introduce new ones.

**Habit:** if a prospect asks something whose answer requires a number not in the approved materials, the answer is "let me come back to you" — not "let me ask Claude."

### Rail S2 — Anything client-bound gets a Sales-side human read

Every external-facing piece of writing — email, LinkedIn message, customized deck, follow-up doc — gets read by you, in full, before sending. Read aloud for emails. Claude's tone is recognisable; ungeneralised AI prose damages the relationship.

**Habit:** the "send" button waits for the human read, always. No exceptions for "I'm late, this looks fine."

### Rail S3 — Compliance pre-clearance for novel substantive content

Customizing an approved deck for a prospect: usually fine, your judgement call. Introducing a new claim, a new comparison, a new framing of strategy: route through Compliance. The line is "would the firm be comfortable defending this exact phrasing to a regulator?" If not, pre-clearance.

**Habit:** when the AI output starts to feel "creative," that's the signal to engage Compliance.

### Rail S4 — MNPI prohibition is absolute

Prospect research can occasionally surface or imply material non-public information — a recent unannounced transaction at the prospect's firm, a rumored personnel change, an internal document leaked online. None of this goes into Claude. The MNPI rule is broader than "stock-trading-relevant"; it covers any information you should not have.

**Habit:** if the source seems "too good," stop. Verify provenance before using.

### Rail S5 — Personal account dealing rules apply

Information surfaced through Claude prospect research (about public companies the firm covers or competitors) is still firm-information. PA dealing pre-clearance rules apply.

**Habit:** if Claude prospect research surfaces material information about a public company, treat it as you would any other research output for PA-dealing purposes.

`[awaiting IM Global Partners Sales / Compliance confirmation on: which prospect-research connectors and sources are approved, the firm's specific pre-clearance threshold for AI-customized prospect materials, and any Sales-team-specific recordkeeping addenda]`.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~15 minutes.

1. **Pre-meeting brief.** A sanitized prospect annual-report excerpt + CRM extract + recent news clippings will be provided. Use UC1 to produce a 1-page brief.

2. **Follow-up email.** Sanitized meeting notes (one paragraph) and the prospect tone will be provided. Use UC3 to produce the follow-up.

3. **CRM note.** A voice-transcript-style note will be provided. Use UC4 to produce the clean CRM note.

4. **Competitive read.** A short sanitized peer document will be provided alongside our positioning. Use UC5. Identify one bullet that could not be lifted into client-bound material.

5. **Spot-the-flaw.** A Claude-drafted prospect follow-up email will be provided. Identify two issues using F4 + the Sales rails.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

### Flaw A — Pre-meeting brief excerpt

> *"[Prospect Pension Fund] manages approximately £45bn in assets, with a strategic asset allocation increasingly tilted toward private markets following their 2025 review. Their CIO has publicly stated that they expect to allocate up to 15% of the fund to private credit by 2028."*

You did not provide their annual report — you described the prospect. What's the issue?

### Flaw B — Follow-up email

> *"Dear Anna,*
>
> *Thank you for the excellent conversation yesterday. As discussed, our [European Equity Income] strategy has delivered top-decile performance over the past 3 years, and I think it could be a strong fit for the structural review you mentioned. Happy to set up a deep-dive call with our PM next week."*

Three issues to find.

### Flaw C — Competitive read excerpt (going to a prospect)

> *"While [Peer Firm] has positioned their sustainable equity offering around a thematic lens, our approach — grounded in fundamental stock selection and 15 years of consistent process — has proven more resilient through varying market regimes. As shown in our published track record, we have outperformed [Peer Firm]'s equivalent fund by an average of 80bps annually over the past 5 years."*

Two issues — both regulator-relevant.

---

### Spot-the-flaw answers

**Flaw A.** The specific figures (£45bn, 15% private credit by 2028) and the public CIO statement are presented as facts, but no source document was attached. They are likely fabricated. Restart with the actual annual report attached and Pattern C. (Even if the numbers happen to be close to reality, you cannot send a brief whose claims you cannot trace.)

**Flaw B.**
1. "Top-decile performance" — performance claim, requires verification against the actual data + Compliance pre-clearance for the framing.
2. "Strong fit for the structural review you mentioned" — verify against your meeting notes that the prospect actually mentioned a structural review.
3. Tone is "AI follow-up" — "excellent conversation," "happy to set up" — read aloud first.
4. "Deep-dive call" — house voice (verify against the firm's typical register; many firms avoid this phrase).

**Flaw C.**
1. "More resilient through varying market regimes" — performance comparison, MiFID II marketing rules apply. Requires substantiation and Compliance pre-clearance.
2. "Outperformed [Peer Firm]'s equivalent fund by an average of 80bps annually over the past 5 years" — direct peer-performance comparison. Strict regulatory rules around how comparisons can be made (period selection, fund comparability, fees, etc.). Likely pre-clearance issue; possibly outright prohibited depending on jurisdiction.
3. Bonus issue: "15 years of consistent process" — verify; if the strategy is younger or has had a methodology change, this is misleading.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Sales champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4 of the rollout, plus async questions through the firm's chosen communication channel.

A note for Sales champions: choose a senior salesperson whose prospect-research workflow already uses structured prep. They will model "the boring version of using Claude well" — which is the version that actually compounds.

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F5-responsible-use.md` — re-read at the start of every quarter. Sales touches more outside-the-firm communication than any other function.
2. `F4-evaluating-outputs.md` — the rubric, particularly on Tone & Rails. Sales is where fluent-wrong outputs do the most relationship damage.
3. `F2-prompting-essentials.md` — Pattern A (compression) is the workhorse for prospect briefs; Pattern D (variants) for outreach.
4. `P5-features/projects.md` — set up a prospect-research Project per segment you cover.
5. `references.md` — under "Per-role recommended additions → Sales."

---

## Open items for this playbook

- [ ] Identify and name the Sales champion(s) for Weeks 1–4 (senior salesperson; structured-prep workflow).
- [ ] Confirm approved prospect-research sources / connectors (UC1, UC7).
- [ ] Confirm the firm's threshold for "novel substantive content" requiring Compliance pre-clearance on AI-customized prospect materials (Rail S3).
- [ ] Confirm CRM activity-field instrumentation for "Claude-assisted prep" — needed for L3 measurement per `02-evaluation-plan.md`.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance shares the firm's AI policy.
- [ ] Decide whether to publish a one-page "Read-aloud-before-send" job aid (Rail S2).
