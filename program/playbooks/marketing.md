# Marketing — Role Playbook

> Your team's working reference. The use cases that matter for marketing at a regulated asset manager, with worked prompts, the right model and surface for each, and the evaluation steps before you trust the output.
>
> Audience: the Marketing team at IM Global Partners. Office-fluent, design-tool-fluent, no programming background. Reads alongside `foundation/F1`–`F5` and `products/P1`–`P5`.

---

## What AI changes for Marketing — and what it does not

**Changes.** First-draft factsheets, fund commentaries, pitch-deck content, social copy variants, visual concepts, landing-page text, brochure copy. The drafting bottleneck shrinks from hours to minutes. Brand-voice consistency becomes systematic — once a brand Project is built — rather than personality-dependent. Visual concepting and layout iteration are one pane away in Claude Design.

**Does not change.**

- **Compliance pre-clearance.** Every client-facing piece still routes through Compliance. Claude-drafted does not mean Compliance-bypassed.
- **Performance numbers.** Numbers come from the official source. Claude does not invent figures — and when it does, you catch it.
- **Image rights and licensing.** Claude Design output is concept-grade. Final assets need to be licensed and sourced through the firm's normal channels.
- **Brand judgement.** Voice consistency from AI requires a brand Project and human review. Generic AI tone is recognizable and brand-damaging.

The shape of your week shifts from "drafting the same factsheet narrative every month" to "reviewing and tightening drafts that a well-prompted Claude produced in minutes." That shift is worth ~30–50% of monthly drafting time once a brand Project is dialed in.

---

## How to read this playbook

- Find the use case that matches your task.
- Use the **Surface** and **Model** to pick where and how.
- Copy the **Worked prompt**, fill in the bracketed bits, and run.
- Run the **Evaluation checklist** before you send the output to Compliance or to a client.

---

## UC1 — Monthly factsheet narrative draft

**Job task.** Month-end. The monthly factsheet for [European Equity Income] needs a 200-word narrative covering the period's drivers, attribution highlights, and outlook. Performance data is owned by Performance / Finance; you write the prose.

**Surface.** Word with the Office Add-in (`P4`), inside the brand Project (`P5/projects.md`).
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft monthly factsheet narratives for a Paris-based
         asset manager. Audience: institutional clients. Register:
         sober, fact-led, no superlatives. Never use: "best in class,"
         "top-quartile," "delivered alpha," "outperformed peers."
         Performance numbers are placeholders; do not invent figures.
Context: Fund: [European Equity Income]. Period: [Month YYYY].
         The brand Project includes brand guidelines, last 3 months'
         factsheet narratives, and the firm's banned-phrases list.
         I will paste the portfolio manager's notes below.
Task:    Draft a 200-word narrative organized as:
         (1) Headline paragraph (≤ 50 words): period framing + most
             material driver.
         (2) Drivers (3 short sentences): what worked, what didn't.
         (3) Attribution highlight (≤ 30 words): one sector or
             holding worth naming.
         (4) Outlook (≤ 40 words): forward-looking, factual.
         Use [PCT], [BPS], [CCY] as placeholders for any number. Do
         not invent numbers.

Format:  Plain prose, no headings, no bullets.

[paste PM notes]
```

**Evaluation checklist.**

- [ ] No banned marketing phrases.
- [ ] Every number is a placeholder; you will fill from the source.
- [ ] Fund name and period are correct.
- [ ] No performance promise or forward-looking statement that needs a disclaimer the factsheet doesn't carry.
- [ ] Compliance pre-clearance route engaged.

---

## UC2 — Pitch-deck content drafting and customization

**Job task.** The firm has a master institutional pitch deck. You need a version tailored for a [French private bank fund-selector] meeting next week — same core slides, customized framing.

**Surface.** PowerPoint with the Office Add-in (`P4`), brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You customize institutional pitch decks for a Paris-based
         asset manager. Voice: sober, fact-led, no marketing puffery.
         Pre-clearance is required for all client-facing material —
         you produce drafts, not approved versions.
Context: Master deck is open. Audience for this version: a fund
         selector at a French private bank, evaluating our European
         Equity Income strategy for inclusion on their platform.
         Their stated priorities (from the meeting brief): consistency
         of process, drawdown behaviour, ESG integration.
Task:    For each slide currently open, propose:
         (1) Whether to keep, edit, or skip for this audience.
         (2) If edit: the revised headline and the revised key
             message in ≤ 30 words.
         (3) Any slide we are missing for this audience.
         Do not add performance claims beyond the official approved
         figures already in the deck.

Format:  One section per slide, slide title as heading.
```

**Evaluation checklist.**

- [ ] No new performance claims introduced.
- [ ] Edits stay within the brand voice.
- [ ] Compliance pre-clearance path engaged for the customized version.
- [ ] No competitive comparisons or peer claims unless they are already cleared.

---

## UC3 — Fund commentary first draft

**Job task.** Quarterly fund commentary for a fund-of-funds report. Portfolio manager has provided a structured brief plus performance data; Marketing produces the draft for PM review then Compliance pre-clearance.

**Surface.** Word with the Office Add-in, inside the brand Project.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft quarterly fund commentaries for a Paris-based asset
         manager. Audience: institutional clients (pension funds, fund-
         of-funds). Voice: sober, structured, evidence-led.
Context: Fund: [Multi-Asset Diversified]. Period: [Q YYYY].
         PM brief is pasted below. Brand Project contains prior
         commentaries for voice reference. Performance numbers are
         placeholders.
Task:    Draft a 350-word commentary structured as:
         (1) Headline (≤ 60 words).
         (2) Performance overview (2 short paragraphs).
         (3) Asset-class contribution (1 paragraph).
         (4) Notable decisions and rationale (1 paragraph).
         (5) Outlook and positioning (1 paragraph).
         Use [PCT], [BPS], [CCY] as number placeholders. Do not
         invent figures.

Format:  Prose, no headings.

[paste PM brief]
```

**Evaluation checklist.**

- [ ] PM signs off on factual content before Compliance review.
- [ ] No claim beyond PM brief.
- [ ] Numbers filled from official source.
- [ ] Voice and structure align with prior commentaries.

---

## UC4 — Building and using the brand Project

**Job task.** Set up the firm's brand Project so every Marketing conversation inherits brand voice, banned phrases, and approved examples.

**Surface.** `claude.ai` (Project setup) → all surfaces inherit it.
**Model.** N/A — this is configuration.

**Worked setup.**

```
PROJECT NAME
"IM Global Partners — Marketing brand"

KNOWLEDGE FILES (load these)
- Brand guidelines (logo, type, colour, tone of voice)
- 3–5 recent approved factsheet narratives in the house voice
- 3–5 recent approved pitch-deck slide examples
- Banned-phrases list (Compliance-maintained)
- Approved disclaimer / regulatory phrase library
- Optional: 1–2 examples of OFF-brand drafts (annotated with what
  is wrong) — useful negative examples

CUSTOM INSTRUCTIONS (paste, edit as needed)
"You draft marketing materials for IM Global Partners, a Paris-based
asset manager. Audience is institutional unless otherwise stated.

House voice: sober, fact-led, structured. Sentences ≤ 25 words on
average. No marketing puffery. Never use: 'best in class,' 'top-
quartile,' 'delivered alpha,' 'outperformed peers,' 'unique edge,'
'proprietary insight.' See the banned-phrases list for the full set.

Numbers: never invent. Use [PCT], [BPS], [CCY], [DATE] as placeholders
where the user has not provided a figure. The user fills numbers from
the official source after drafting.

Compliance: every client-facing output requires Compliance pre-
clearance before sending. State this expectation at the top of any
client-facing draft you produce.

When asked for a regulated phrase (PRIIPs, MiFID terms, GIPS terms),
do not paraphrase — use the canonical form from the approved phrase
library or flag [VERIFY WITH COMPLIANCE]."

USAGE
Start every Marketing conversation inside this Project. Every UC in
this playbook assumes the brand Project is active.
```

**Evaluation checklist.**

- [ ] Outputs from inside the Project are recognizably on-brand.
- [ ] Banned phrases do not appear.
- [ ] Placeholders are used consistently for numbers.
- [ ] Knowledge files refreshed at least quarterly.

---

## UC5 — Social copy variants

**Job task.** A LinkedIn post for thought-leadership on [the energy transition theme]. You want three variants tuned to different angles.

**Surface.** `claude.ai`, brand Project active.
**Model.** Sonnet (Haiku for very short copy iteration).

**Worked prompt.**

```
Role:    You write LinkedIn copy for a Paris-based asset manager's
         official account. House voice. No emoji. No engagement
         hooks ("Thoughts? 👇" etc.).
Context: Theme: [the energy transition — investment implications].
         Audience: institutional asset allocators. Tone: thought
         partner, not salesperson.
Task:    Produce three distinct variants, each ≤ 220 characters:
         (1) Frame the post as a question that reframes the debate.
         (2) Frame the post as a counter-consensus observation,
             backed by one data point I supply below.
         (3) Frame the post as a "two things we are watching" list.
         For each variant, propose a visual concept in [BRACKETS]
         (chart, photo, quote graphic).
         No performance claims. No fund mentions.

Format:  Three labelled variants.

[paste 1–2 data points]
```

**Evaluation checklist.**

- [ ] No performance or product claim.
- [ ] No regulated terms used loosely.
- [ ] Voice fits the firm — not generic LinkedIn voice.
- [ ] Visual concepts are concept-grade — final art via design tool of choice.
- [ ] Internal sign-off path engaged.

---

## UC6 — Visual concepts via Claude Design

**Job task.** A campaign one-pager — institutional client landing piece on the firm's [Sustainable Equity] strategy. Three layout variants for internal review.

**Surface.** Claude Design (`P3`), brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You generate visual concepts for an asset manager's
         institutional marketing. Output is concept-grade — final
         artwork is finished in design software.
Context: Brand Project active (brand guidelines, approved past one-
         pagers, banned imagery patterns).
         Asset: an institutional one-pager on [Sustainable Equity].
         Audience: institutional fund selectors.
         Format: A4 portrait, two-column layout.
Task:    Produce three layout variants:
         (1) Chart-led: dominant data visualization centred.
         (2) Quote-led: a pull-quote from the portfolio manager
             (placeholder text) leading the page.
         (3) Framework-led: a 3-step "how we approach it" graphic.
         For each variant, indicate where copy goes (Headline / 3
         body sections / footer disclaimers placeholder).
         No stock-photo style imagery for institutional materials.

Format:  Three concepts, each with a brief description.
```

**Evaluation checklist.**

- [ ] Output is treated as concept, not final.
- [ ] Brand guidelines respected (colour, type, layout principles).
- [ ] No imagery that implies licensing the firm hasn't obtained.
- [ ] Compliance pre-clearance route engaged for any final version.

---

## UC7 — Email marketing campaign drafting

**Job task.** A three-email nurture sequence for a webinar invite. Audience: institutional prospects who opted in for thematic content.

**Surface.** `claude.ai`, brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft institutional email sequences for a Paris-based
         asset manager. Voice: thought partner. No "Hi [First Name]"
         personalisation tricks. No fake urgency.
Context: Sequence purpose: invite to a webinar on [theme].
         Audience: institutional asset allocators who opted in for
         thematic content via our website. Webinar date: [date].
         Speaker: [speaker name + title placeholder].
Task:    Produce three emails:
         (1) Email 1 (sent T-10 days): the invite — why this topic
             matters now, who the speaker is, the link [LINK
             PLACEHOLDER]. ≤ 120 words.
         (2) Email 2 (sent T-3 days): nudge — one substantive point
             from what will be discussed; not a hard sell. ≤ 80 words.
         (3) Email 3 (sent T+1 day, post-webinar to non-attendees):
             recap link + one takeaway. ≤ 80 words.
         For each: subject line + body. Include placeholder for the
         standard email-footer disclaimer.

Format:  Three labelled emails. No header / signature line — those
         come from the email platform.
```

**Evaluation checklist.**

- [ ] No regulated performance claim or product recommendation.
- [ ] Unsubscribe / preferences placeholder noted — the email platform handles the rest, but Marketing confirms the path.
- [ ] Consent rules verified for this audience (GDPR + firm preference centre).
- [ ] Compliance pre-clearance engaged for the substantive content.

---

## UC8 — Website / landing-page copy

**Job task.** A new product page for [Sustainable Equity] on the firm's institutional site.

**Surface.** `claude.ai`, brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You write institutional asset-management web copy. Voice:
         clear, evidence-led, no marketing puffery. SEO is a
         consideration but never at the cost of compliance.
Context: Page: [Sustainable Equity] product page. Audience:
         institutional asset allocators and consultants.
         Brand Project active.
Task:    Produce copy for the following sections, each within the
         word count:
         (1) Hero headline + 25-word sub-headline.
         (2) "Why this strategy" — 3 short paragraphs (≤ 60 words
             each), each tied to a specific institutional concern
             (process consistency, drawdown behaviour, ESG integration).
         (3) "How it works" — 3 steps, ≤ 30 words each.
         (4) "Who it is for" — 60 words.
         (5) Placeholder line for: performance, holdings, fees,
             disclaimers (do not generate these).
         No claims beyond officially approved and disclosed positions.

Format:  Markdown.
```

**Evaluation checklist.**

- [ ] All factual claims pre-clearable by Compliance.
- [ ] SEO temptations did not override accuracy.
- [ ] Page placeholders match the site template the dev team uses.
- [ ] Accessibility implications reviewed (alt-text plan).

---

## UC9 — Brochure copy / brand collateral

**Job task.** A 2-page roadshow brochure for an institutional event in [Frankfurt].

**Surface.** `claude.ai` (copy) + Claude Design (visual concept), brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft institutional brochure copy for a Paris-based
         asset manager. Voice: house style. Brief, fact-led, no
         marketing language.
Context: 2-page A4 brochure for a [Frankfurt] institutional event,
         [date]. Audience: German institutional allocators.
         Focus: firm overview + one-page on our [Sustainable Equity]
         strategy.
Task:    Produce:
         (1) Page 1 — firm overview: headline (≤ 12 words),
             3 short sections of 50 words each (heritage, approach,
             team), 3 metric placeholders [AUM / TEAM SIZE / YEARS].
         (2) Page 2 — strategy: headline (≤ 12 words),
             2 short sections of 60 words each (philosophy, process),
             3 bullet "what differentiates us" items (≤ 20 words each),
             placeholder for performance disclosures.
         No performance figures or claims.

Format:  Markdown with H1/H2.
```

**Evaluation checklist.**

- [ ] Metric placeholders filled from official source post-draft.
- [ ] No performance numbers in body copy — separate disclosure section.
- [ ] German-translation pass scheduled (if needed for the event audience).
- [ ] Compliance pre-clearance engaged.

---

## UC10 — Event materials

**Job task.** An event you are running next month — invite copy, attendee briefing pack, post-event summary email.

**Surface.** `claude.ai` (drafting), Word add-in (refining), brand Project active.
**Model.** Sonnet.

**Worked prompt.**

```
Role:    You draft event materials for an institutional asset
         manager. Voice: house style.
Context: Event: [event name, format, date, location]. Audience:
         [institutional client tier]. The agenda and speakers are
         confirmed and pasted below.
Task:    Produce:
         (1) Invite copy: 100 words for an email + 60 words for a
             LinkedIn / web version.
         (2) Attendee briefing one-pager: "what to expect" in 150
             words, organized as 3 bullet sections.
         (3) Post-event summary email (assume successful event):
             120 words covering thanks, 3 key takeaways
             (placeholder), and 1 next-step CTA.
         No performance claims. No product recommendations.

Format:  Three labelled sections.

[paste agenda + speaker list]
```

**Evaluation checklist.**

- [ ] No regulated marketing claim in any piece.
- [ ] Speaker names and titles verified.
- [ ] Post-event content does not paraphrase regulated views without sign-off from the speaker.
- [ ] Compliance pre-clearance engaged for the substantive content of any piece going to clients.

---

## Compliance rails for Marketing

The standard rails from `F5` apply. Four Marketing-specific patterns to engrain:

### Rail M1 — Compliance pre-clearance is non-negotiable

Every client-facing material — factsheet, pitch, social post, email, webpage, brochure, event piece — routes through Compliance pre-clearance. AI-drafting does not bypass it. AI-drafting does not abbreviate it.

**Habit:** at the top of every Claude conversation that produces client-facing material, the brand Project's custom instruction reminds Claude (and you) that this output requires pre-clearance. Make peace with the lag.

### Rail M2 — Numbers come from the official source

Performance figures, AUM, team-size, vintage years, fund inception dates, dispersion metrics — Claude does not produce these reliably. Use placeholders. Fill from the official feed post-draft. Verify before pre-clearance.

**Habit:** never let a number appear in a Claude-drafted Marketing piece without a verified source. The pattern is so common it deserves a paragraph: a fabricated 87bp figure in a factsheet is a regulator-facing problem.

### Rail M3 — Brand voice via Project; generic AI tone is recognizable

If a recipient can spot that your copy was AI-drafted, the brand has lost. The brand Project is the single biggest defence — it is also the difference between Marketing using Claude well and Marketing using Claude badly.

**Habit:** every Marketing Claude conversation starts inside the brand Project. Solo conversations outside the Project produce generic output, even when prompts look identical.

### Rail M4 — Image rights and final-asset licensing

Claude Design outputs are *concepts*, not licensed final assets. Licensed imagery comes through the firm's normal channels — stock library, agency, in-house design. Treating Design output as final imagery is a licensing risk and a brand risk.

**Habit:** every Claude Design output gets a "concept" stamp in the file name. Final assets are produced separately.

---

## Practice set — five scenarios on real-like work

For your Week 3 role-playbook session. Each ~15 minutes.

1. **Factsheet narrative.** A sanitized PM brief will be provided. Using UC1 inside the brand Project, produce a 200-word factsheet narrative. Verify zero banned phrases and all numbers as placeholders.

2. **LinkedIn variants.** A sanitized theme + 1 data point will be provided. Use UC5 to produce 3 variants. Choose the one you would post.

3. **Web copy.** A sanitized product brief will be provided. Use UC8 to produce the page sections. Identify two places where Compliance pre-clearance would push back.

4. **Brand Project setup.** Build a draft brand Project per UC4. Load three approved past assets and a banned-phrases list. Run one factsheet draft inside the Project. Compare to a same-prompt run outside the Project.

5. **Spot-the-flaw.** A Claude-produced factsheet narrative will be provided. Identify two regulated-marketing issues using `F4` rubric and the Marketing rails.

Bring all five outputs to the session.

---

## Spot-the-flaw exercises — three planted-issue outputs

### Flaw A — Factsheet narrative

> *"In Q1 2026, our European Equity Income strategy continued to deliver best-in-class performance, outperforming its benchmark for the fifth consecutive quarter. The fund's overweight to industrials proved particularly rewarding."*

Find at least three issues.

### Flaw B — LinkedIn post

> *"Few asset managers have called the energy transition right. Our team has — and our [Sustainable Equity] strategy has tripled assets in 18 months. Talk to us. 👇"*

What's wrong from a regulated-marketing standpoint? Find at least three issues.

### Flaw C — Webpage section

> *"Our investment process is designed to deliver consistent outperformance across market cycles. Backed by a 15-year track record and one of the deepest sustainable-equity teams in Europe, [Sustainable Equity] is built for long-term capital appreciation."*

What needs Compliance review and what is potentially fabricated?

---

### Spot-the-flaw answers

**Flaw A.**
1. "Best-in-class" is on the banned-phrases list.
2. "Outperformed its benchmark for the fifth consecutive quarter" — verify against the official return data; if true, also verify that this framing is acceptable under MiFID II marketing rules (consistency-of-outperformance language can imply persistence-of-skill, which is regulator-sensitive).
3. "Particularly rewarding" — subjective and unverifiable; replace with the attribution number from the source.
4. No placeholder for the performance number — Claude either invented one or none was provided; in either case, redraft with placeholders.

**Flaw B.**
1. "Few asset managers have called the energy transition right. Our team has." — comparative claim, regulator-sensitive; impossible to substantiate cleanly.
2. "Tripled assets in 18 months" — verify against official AUM data; if accurate, MiFID II marketing rules around emphasising asset growth may still apply.
3. "Talk to us. 👇" + emoji — not house voice; engagement-hook style for B2C, not institutional B2B.
4. No disclaimer placeholder for the implied performance / capability claim.

**Flaw C.**
1. "Designed to deliver consistent outperformance" — performance promise, regulated-marketing issue. Strip.
2. "15-year track record" — verify exactly; if the strategy is younger or has a methodology change, the framing may be misleading.
3. "One of the deepest sustainable-equity teams in Europe" — superlative-adjacent comparative claim; verify against any substantiation file or remove.
4. "Built for long-term capital appreciation" — implied suitability claim without disclosure context. Compliance pre-clearance needed.

---

## Office hours and champion

`[awaiting IM Global Partners pilot-cohort confirmation]` — your Marketing champion's name and Slack handle will live here. Default expectation: 30-minute drop-in every Thursday during Weeks 1–4 of the rollout, plus async questions through the firm's chosen communication channel.

---

## Further reading (curated; not exhaustive)

For more depth, in priority order:

1. `F5-responsible-use.md` — re-read at the start of every campaign. Marketing is the team where compliance breaches travel fastest.
2. `P5-features/projects.md` — the brand Project is your single highest-leverage setup.
3. `P3-claude-design.md` — concept-vs-final framing.
4. `F2-prompting-essentials.md` — Pattern B (draft-and-tighten) and Pattern D (variants) are your bread and butter.
5. `references.md` — external bibliography; Marketing-specific items under "Per-role recommended additions → Marketing."

---

## Open items for this playbook

- [ ] Compile and maintain the banned-phrases list (referenced in UC1, UC4, Rail M3).
- [ ] Identify and name the Marketing champion(s) for Weeks 1–4.
- [ ] Confirm the firm's approved disclaimer / regulated-phrase library and load into brand Project.
- [ ] Decide whether to publish a one-page "Compliance pre-clearance flow with AI drafts" job aid alongside.
- [ ] Replace `[awaiting IM Global Partners policy]` markers as Compliance shares the firm's AI policy.
