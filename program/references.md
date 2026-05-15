# References & Further Reading

> Curated external materials for learners and facilitators. Organized by topic, with a clear "if you have 20 minutes vs 2 hours" recommendation per section.
>
> **Verification policy.** Anything below marked `[VERIFY]` has not been confirmed against a live URL at the time of writing and must be checked before this list is published to learners. Canonical Anthropic URLs (anthropic.com, docs.anthropic.com, claude.ai) are presented without `[VERIFY]` because the domains are stable; the specific paths within them should still be spot-checked at publication time. Do not link to anything you cannot personally open.

---

## How to use this list

- **Learners.** Each section opens with a "20-minute path" and a "2-hour path." Pick one. Don't try to read everything.
- **Facilitators.** Use the items marked `Facilitator` as your depth references; they are above the learner's needed depth and shouldn't be assigned wholesale.
- **Program owner.** Re-sweep this file every 90 days. AI tooling moves fast and links rot faster.

---

## Anthropic primary sources

These are the canonical references. Always prefer the source over a third-party rephrasing.

- **Anthropic documentation home** — https://docs.anthropic.com
  Entry point for product docs, capability descriptions, prompt-engineering guidance, model cards.

- **Anthropic Claude product page** — https://www.anthropic.com/claude
  Marketing-level overview; useful for the very-first-time learner and for the kickoff deck.

- **Anthropic news / blog** — https://www.anthropic.com/news
  Release notes for new features, model launches, and Claude product changes.

- **claude.ai** — https://claude.ai
  The product itself. The single most useful link for learners.

- **Anthropic Academy** `[VERIFY]`
  Anthropic publishes structured learning paths. Check whether an Academy / official course is currently available and link to it directly — preferred over any third-party tutorial.

- **Anthropic model cards** `[VERIFY paths under docs.anthropic.com]`
  For audiences who want depth on what a model can and cannot do, the model card is the most authoritative document. Useful for Legal and Compliance.

**Facilitator-only:**

- **Anthropic prompt-engineering guide** — `https://docs.anthropic.com/...` (verify exact path)
  The canonical reference for the prompting frameworks taught in `F2-prompting-essentials.md`. Learners do not need to read this end-to-end; facilitators should.

- **Anthropic enterprise adoption guidance** `[VERIFY]`
  "Driving Enterprise Adoption of Claude" — the Activation → Acceleration → Expansion model. Useful for program owners and executive sponsors, not for end-user learners.

---

## Prompting craft

The single highest-leverage skill in this program. Learners should be able to write a usable prompt after reading one short thing — not after watching ten videos.

**20-minute path (learner).**

- `F2-prompting-essentials.md` (this program). Then write three prompts on real work today.

**2-hour path (motivated learner).**

- `F2-prompting-essentials.md` + Anthropic's official prompt-engineering guide on `docs.anthropic.com` + one practitioner walkthrough (see below).

**Recommended practitioner videos** `[VERIFY each before publication]`

- *Anthropic — "Prompt engineering for Claude"* (official channel)
- *Anthropic — "Working with system prompts and Projects"* (official channel)
- A short, high-signal practitioner channel — e.g., Every podcast, AI Engineer Summit talks, Latent Space — pick one canonical talk on prompting fundamentals once you have verified URLs.

**Recommended reads.**

- Anthropic, "Long context tips" `[VERIFY exact path]` — relevant for any learner working with Projects, large documents, or the Claude Opus 1M context window.
- Anthropic, "Tool use overview" `[VERIFY]` — for facilitators preparing to discuss Connectors and the agentic features in P2.

---

## Choosing the right model

- `F3-choosing-the-right-model.md` (this program) — the decision tree we teach.

**Source material on each model** `[VERIFY paths]`

- Claude Opus 4.7 model card and announcement
- Claude Sonnet 4.6 model card
- Claude Haiku 4.5 model card
- Anthropic news posts on the 1M-token context window for Opus

Learners only need: "Haiku = fast, Sonnet = workhorse, Opus = hard problems and long inputs." The depth is for facilitators answering "why does this matter?" questions.

---

## Claude on the web (claude.ai)

- `P1-claude-web.md` (this program)
- claude.ai help center `[VERIFY URL]` — official, kept up to date.
- Anthropic's release-notes feed (under `anthropic.com/news`) for new web features.

**Learner shortcut.** Five minutes inside claude.ai is worth thirty minutes of reading about it. Send learners to the product first; come back to this list for the bits that did not make sense.

---

## Claude Desktop & Cowork (agent mode)

- `P2-claude-desktop-cowork.md` (this program)
- Anthropic's Desktop product page `[VERIFY URL]`
- Cowork / agent-mode feature page or release post `[VERIFY URL]` — confirm what is currently published.

**Critical caveat for learners.** Agent-mode actions can read and modify local files. The training material treats this as a power tool with safety rails, not a magic helper. Always review what the agent did before treating it as final.

---

## Claude Design

- `P3-claude-design.md` (this program)
- Anthropic's Design product / feature page `[VERIFY URL]`

This is the area most likely to evolve between drafting and rollout. Plan to refresh the manual and references at Wave 5 once specific tutorials are confirmed.

---

## Claude Office Add-in (Word / PowerPoint / Excel)

The killer surface for this audience. Disproportionate value vs effort.

- `P4-claude-office-addin.md` (this program)
- Anthropic's Office Add-in product page or install guide `[VERIFY URL]`
- Microsoft's documentation on third-party add-ins for managed Office tenants `[VERIFY]` — relevant for IT-side rollout, not for learners.

**Recommended walkthroughs** `[VERIFY each]`

- *Anthropic — "Claude in Word: drafting and editing"*
- *Anthropic — "Claude in PowerPoint: slide drafting"*
- *Anthropic — "Claude in Excel: formula assistance and analysis"*

If the official walkthroughs don't yet exist or aren't yet polished, the in-app onboarding inside the add-in itself is usually the better first step.

---

## Features

### Artifacts

- `products/P5-features/artifacts.md` (this program)
- Anthropic's Artifacts documentation `[VERIFY path]`
- Pattern: long-form documents, structured plans, side-by-side comparison tables, and reusable templates. Learners who only ever chat are leaving most of the value on the table.

### Projects

- `products/P5-features/projects.md` (this program)
- Anthropic's Projects documentation `[VERIFY path]`
- The single feature most likely to compound usefulness over weeks. Every team's playbook recommends at least one Project for ongoing work.

### Skills

- `products/P5-features/skills.md` (this program)
- Anthropic's Skills documentation `[VERIFY path]`
- For this audience, **using** Skills is in scope. **Building** Skills is largely deferred to a Cohort 2 enrichment session.

### Memory

- `products/P5-features/memory.md` (this program)
- Anthropic's Memory documentation `[VERIFY path]`
- High value in repeated workflows; high care needed around client confidentiality. Read the responsible-use chapter alongside.

### Files & Connectors

- `products/P5-features/files-and-connectors.md` (this program)
- Anthropic's documentation on file handling and connectors `[VERIFY paths]`
- Different teams will use different connectors. The manual covers the patterns; the team playbook calls out the specific connectors approved for that team at IM Global Partners (subject to internal policy).

---

## Responsible AI in financial services

Material that gives learners — especially Legal, Compliance, and Research — a working mental model of where the regulatory wind is blowing. Learners do not need to be experts; they need to know the questions exist.

**Regulatory references** `[VERIFY all URLs]`

- **AMF (Autorité des marchés financiers)** — any published statements on AI use in asset management.
- **ESMA** — any published guidance on AI use under MiFID II and related rules.
- **EU AI Act** — text and implementing-act timeline (`europa.eu`); learners need awareness of the *risk-tier* concept, not legal mastery.
- **GDPR** primer for AI use — `europa.eu` and `cnil.fr` (French data-protection regulator) guidance on AI.
- **OECD AI Principles** — useful for tone and framing.

**Anthropic responsible-AI sources**

- Anthropic Acceptable Use Policy — `anthropic.com/legal` `[VERIFY exact path]`
- Anthropic's Trust Center / data-handling page `[VERIFY URL]` — relevant for IT and Compliance, not end-learners.

**Internal**

- IM Global Partners internal AI use policy — `[awaiting from Compliance — to be slotted into F5]`
- IM Global Partners data-classification policy — `[awaiting]`
- IM Global Partners' Compliance pre-clearance workflow for marketing materials — `[awaiting]`

---

## Per-role recommended additions

### Finance / Accounting

- Anthropic documentation on numeric reliability and "do not trust raw numbers" patterns `[VERIFY]`
- A short walkthrough on the Claude Excel Add-in for formula assistance `[VERIFY]`

### Research

- Patterns for prompting Claude with primary documents (10-Ks, transcripts) — likely under Anthropic's documentation on long context and Projects `[VERIFY paths]`
- Source-citation prompting patterns — taught in `F2-prompting-essentials.md`

### Marketing

- Claude Design walkthroughs from Anthropic's channel `[VERIFY]`
- Brand-voice via Projects: an Anthropic blog post or community write-up `[VERIFY]`

### Legal

- The Mata v. Avianca case (US, 2023) — the now-canonical example of fabricated citations from an LLM. A 5-minute summary article is enough; the point is the lesson, not the case law.
- Bar association guidance on AI use in legal practice — varies by jurisdiction; track French and EU updates.

### Client Services

- Patterns for multilingual prompting — taught in `F2-prompting-essentials.md`, with practitioner-level examples in the team playbook.

### Sales

- Pattern: prospect-brief prompting with structured inputs (10-K excerpt + LinkedIn highlights + recent news) — covered in the team playbook.

---

## Curated practitioner channels (background)

A short, deliberately-narrow list. Avoid the everything-AI channels — they are noisy and often inaccurate on specifics.

`[VERIFY each before publication]`

- **Anthropic — official YouTube channel.** First stop for any Claude-specific question.
- **Anthropic Academy / official course material**, if available.
- **Every podcast — AI episodes.** Practitioner perspective on AI workflows at small firms.
- **Latent Space podcast.** Heavier on technical content; useful for facilitators wanting to go deeper.
- **AI Engineer Summit talks (selected).** Filter by talks about Claude or about enterprise AI adoption, not generic AI.

**What to avoid.** Anonymous "AI hustle" YouTube channels promising productivity gains. The advice is often hallucinated by another AI and uncritically published.

---

## Maintenance

This list rots faster than the manuals do.

- **Re-sweep cadence.** Every 90 days, owner: program owner.
- **Replacement rule.** When a `[VERIFY]` item cannot be verified at publication time, do not link it. A missing link is better than a broken or misleading one.
- **Version a tutorial set.** When a tutorial references a specific UI that has since changed, mark it `[stale — UI changed]` rather than silently keeping it.
- **Internal references** (the `[awaiting]` items under Responsible AI) are the highest-priority items to land before Week 1.

---

## Open items for this references list

- [ ] Verify all `[VERIFY]` URLs against live Anthropic content at publication time
- [ ] Replace `[awaiting]` items with IM Global Partners internal policy links once Compliance has shared them
- [ ] Confirm with Anthropic which Academy / official course materials are currently live and link directly
- [ ] Decide whether to publish this list as part of the learner-facing repo or keep facilitator-only
- [ ] Set the 90-day re-sweep on the program calendar
