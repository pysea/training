# IM Global Partners — Claude Training Program

> A 4-week, role-anchored rollout of Claude across six teams at IM Global Partners (Paris). For Office-fluent, non-technical staff.
>
> Owner: Boris Marchand · Version: 0.1 (Wave 1 scaffolding) · Last updated: 2026-05-14

---

## What this program does

It moves six teams of Office-fluent, non-technical staff from *"I've heard of Claude"* to **confident, compliant daily use on real work** within 30 days of starting.

It is not a tour of Claude features. It is a curriculum built backwards from the on-the-job behaviors each team should be exhibiting at 30 / 60 / 90 days.

---

## Who it's for

| Team | Approx. headcount | Primary work | What "good with Claude" looks like at 60 days |
|---|---|---|---|
| Finance / Accounting | *[TBD — fill in]* | Closes, reconciliations, reporting, NAV calcs, regulatory packs | Drafts month-end commentary, reconciliation narratives, and board-pack summaries with Claude; redacts client data before pasting |
| Research | *[TBD]* | Sector primers, earnings synthesis, thematic notes, model documentation | Compresses earnings calls and synthesizes sector reads via Claude; verifies every number against source before circulating |
| Marketing | *[TBD]* | Factsheets, pitch decks, social, web copy, brand visuals | Drafts first-pass factsheets and visuals in Claude Design; preserves brand voice via a Project; flags every AI-touched asset for review |
| Legal | *[TBD]* | Contract review, regulatory memos, KYC docs, redlines | Drafts memo skeletons and contract-review checklists; lawyer reviews every output; never pastes privileged material without redaction |
| Client Services | *[TBD]* | RFP/DDQ responses, client emails, reporting packages, queries | Drafts RFP answers and email replies; handles multilingual responses; cites source materials in every claim |
| Sales | *[TBD]* | Prospect research, meeting prep, follow-ups, pitch customization | Briefs meetings in minutes; tailors pitch decks to prospect context; never sends unverified numbers to a client |

All six teams are Excel / PowerPoint / Word-native. None have SQL or programming background. The curriculum assumes zero prior Claude usage and zero developer mental model.

---

## What every learner will be able to do

By the end of Week 4, every learner — regardless of team — can:

1. **Decide whether Claude is the right tool** for a given task on their desk that morning, in under 10 seconds.
2. **Choose the right model** (Haiku, Sonnet, Opus) for that task, and explain why.
3. **Write a prompt that gets useful output in ≤ 2 attempts**, using a small set of repeatable patterns.
4. **Evaluate the output** against a 4-check rubric before they trust it, send it, or paste a number into a deck.
5. **Apply the IM Global Partners responsible-use rails** — MNPI, client data, GDPR, MiFID II — without having to ask.

Role-specific abilities are layered on top in the per-team playbooks.

---

## Shape of the rollout — 4 weeks, ~3h sync per team

| Week | Live time | What happens | Format |
|---|---|---|---|
| **0 — Pre-work** | ~20 min async | Self-assessment + 5-min leader-led launch video + cohort intro thread | Async |
| **1 — Foundation** | 90 min | Claude 101 → Prompting Essentials → Responsible Use at IM Global Partners | Live workshop |
| **2 — Product surface** | 60 min | Hands-on Claude on the Web + Office Add-in (+ Desktop, + Design for Marketing/Sales) | Live workshop |
| **3 — Role playbook** | 60 min | Worked examples + practice on real-like work for your team | Live workshop |
| **4 — Reinforcement** | 30 min | Spot-the-flaw + real-work share-back + office-hours kickoff | Live check-in |
| **4+** | async | Slack/Teams nudges at 7 / 14 / 30 days post-Week-4; ongoing office hours; champion drop-ins | Async + drop-in |

Between sync sessions, every learner does:

- **2–3 micro-modules** (5–15 min each) from `foundation/` or `products/`
- **One application assignment on real work** within 48 hours of each session
- **One paired-learning touchpoint** with a buddy from the pilot cohort

This cadence is engineered, not arbitrary: foundation → product → role → reinforcement matches the Anthropic enterprise adoption sequence (Activation → Acceleration → Expansion), and the spaced touches use the standard 24h / 3d / 7d / 14d / 30d retention interval.

---

## What's in this folder

```
program/
├── index.md                          ← you are here (renders as Home)
├── 01-audience-and-competency-map.md ← who we're training and the rubric for "good"
├── 02-evaluation-plan.md             ← Kirkpatrick L1–L4 instruments
├── 03-facilitator-playbook.md        ← [Wave 5] for the internal champions
│
├── foundation/                       ← [Wave 2] taken by every learner
│   ├── F1-claude-101.md
│   ├── F2-prompting-essentials.md
│   ├── F3-choosing-the-right-model.md
│   ├── F4-evaluating-outputs.md
│   └── F5-responsible-use.md
│
├── products/                         ← [Wave 3] product-surface manuals
│   ├── P1-claude-web.md
│   ├── P2-claude-desktop-cowork.md
│   ├── P3-claude-design.md
│   ├── P4-claude-office-addin.md
│   └── P5-features/
│       ├── artifacts.md
│       ├── projects.md
│       ├── skills.md
│       ├── memory.md
│       └── files-and-connectors.md
│
├── playbooks/                        ← [Wave 4] one per team
│   ├── finance-accounting.md
│   ├── research.md
│   ├── marketing.md
│   ├── legal.md
│   ├── client-services.md
│   └── sales.md
│
├── decks/                            ← [Wave 5] Markdown deck outlines (Marp-ready)
│   ├── kickoff-all-hands.md
│   ├── prompting-workshop.md
│   ├── office-addin-workshop.md
│   └── per-team-launch.md
│
├── reinforcement/                    ← [Wave 5] post-training spacing assets
│   ├── spacing-schedule.md
│   ├── slack-nudge-bank.md
│   ├── office-hours-playbook.md
│   └── manager-briefs.md
│
└── references.md                     ← curated external reading & video list
```

**Claude Code** has its own deck and is **not** in this folder — Boris is authoring it separately.

---

## How to use this if you are…

**A learner.** Start with `01-audience-and-competency-map.md` → find your team → read the role playbook in `playbooks/`. Pair every reading with one task on real work the same day. The 4-week schedule is published by your team lead.

**A facilitator.** Read `index.md` (this page) and `03-facilitator-playbook.md` (Wave 5). For each session, the deck outline in `decks/` is your run-sheet; the matching `foundation/` or `products/` manual is the depth reference; the role playbook in `playbooks/` carries the worked examples.

**A manager.** Read `reinforcement/manager-briefs.md` (Wave 5) and `02-evaluation-plan.md`. Your job is the 30-second post-session check-in with each report ("show me one thing you tried this week") and surfacing wins in the team channel.

**A champion (pilot-cohort graduate).** You're paired with two Week-1 learners. Your week-by-week prompts are in `reinforcement/office-hours-playbook.md` (Wave 5). Your superpower is showing real artifacts, not theory.

**A program owner (you, Boris).** Use `02-evaluation-plan.md` to wire the L3 measurement into your existing reporting cadence from Day 1. The 30/60/90 metrics are only collectable if you set the baseline before Week 1.

---

## Build status

| Wave | Contents | Status |
|---|---|---|
| 1 | Program overview, audience map, evaluation plan, references skeleton | **In review** |
| 2 | Foundation manuals F1–F5 | Not started |
| 3 | Product manuals P1–P4 + P5 feature deep-dives | Not started |
| 4 | Six role playbooks | Not started |
| 5 | Decks, reinforcement assets, facilitator playbook | Not started |

---

## Operating principles (visible so they can be challenged)

1. **Backwards design.** Every page exists to drive an on-the-job behavior, not to "cover" a feature. If a section doesn't, it gets cut.
2. **Role-first, tool-second.** Each team's playbook leads with their work, then introduces the Claude surface that fits.
3. **Practice ≥ 40% of live time.** If a session has less, it's a webinar, not training.
4. **Evaluating outputs gets equal weight to prompting.** This is the differentiator and where most AI training programs are thin.
5. **One spaced touchpoint at minimum.** No "one-and-done" — the forgetting curve erases ~80% within a week.
6. **English first.** Bilingual delivery is not in scope for v1; localization is a later decision.
7. **Compliance rails default to European AM standards.** Every compliance section is explicitly flagged so IM Global Partners' own policy can be slotted in once it's shared.

---

## Open items for IM Global Partners to confirm

- **Headcount per team** (placeholders in the table above)
- **Office Add-in deployment status** — is it live for all six teams or only some?
- **Claude Desktop approval** on managed laptops (Mac vs Windows split?)
- **Internal AI use policy** — to be slotted into `foundation/F5-responsible-use.md` once shared
- **Champions / pilot cohort** — who has been through Claude already and can buddy Week-1 learners
- **Internal communication channel** — Slack, Teams, or other — for spacing nudges
- **L4 business-metric baselines** — what does each team lead already track that we can hook into?

---

## Changelog

- **0.1 — 2026-05-14** — Wave 1 scaffolding (this file + audience map + evaluation plan + references skeleton). Authored against `instructions/training-delivery-master-prompt.md` v1.0.
