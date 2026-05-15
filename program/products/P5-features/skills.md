# Skills

> Feature deep-dive. Reusable, named capabilities that Claude can invoke on your behalf. Read time: ~5 minutes.
>
> **Scope note.** This program covers **using** Skills. **Building** Skills is out of scope for v1 and deferred to a Cohort 2 enrichment session for users who become heavy adopters.

---

## What a Skill is

A Skill is a reusable, packaged capability that Claude can pick up and apply when relevant. Compared to a Project (which is a workspace with knowledge and standing instructions) or an Artifact (which is the output of one conversation), a Skill is closer to **a named tool or workflow** — "draft a DDQ answer in the firm style," "compress an earnings call into the team digest format," "review a contract against the firm checklist."

In practice: your firm sets up Skills for the patterns the firm uses. You invoke them. Claude does the work.

---

## Using vs building — what's in scope

**In scope for everyone:** discovering which Skills the firm has set up; invoking them on real tasks; recognizing when a task fits a Skill vs needs a fresh approach.

**Deferred (Cohort 2):** authoring new Skills, packaging them with reference files, sharing them across the firm.

If you find yourself wanting a Skill that doesn't exist yet, that's a great signal — bring it to office hours. Your champions will help package it.

---

## Finding the Skills your firm has set up

`[awaiting IM Global Partners IT/champion confirmation of Skill availability and naming convention]`

Typical pattern: in `claude.ai` or Desktop, a Skills menu lists the Skills available to your account. Each Skill has a name and a short description of what it does. You may also see them suggested in-context — if you start a task that matches a Skill, Claude offers to use it.

If you don't see a Skills menu, the feature may not yet be enabled for your plan, or the firm may not yet have published any. Check with your team champion.

---

## Invoking a Skill in chat

Two ways to use a Skill:

### Explicit invocation

Type the Skill name (often prefixed) or pick it from the menu. Example: `/draft-ddq-answer` or "Use the *DDQ Answer Drafting* skill on this question." Claude then runs the workflow embedded in the Skill — usually with a follow-up to gather any specific inputs.

### Implicit invocation

You describe the task in plain language. If it fits a Skill, Claude proposes the Skill ("This looks like a job for *DDQ Answer Drafting*. Should I use that?"). You accept or refine.

Explicit is faster when you know which Skill to use. Implicit is friendlier when you're discovering what's available.

---

## When a task fits a Skill — and when it doesn't

| Skill fits | Skill doesn't fit |
|---|---|
| Task recurs in a predictable shape | Task is genuinely new |
| There's an obvious "right way" the firm wants | The framing is unsettled |
| Inputs and outputs are well-defined | You're exploring an open question |
| Output format is standard | You need a one-off custom shape |

If you're not sure a Skill applies, ask Claude. If it doesn't, write the prompt by hand (using the patterns in `F2`) and add it to the pile of "candidates to package as a Skill later."

---

## What Skills are not

- **Not a substitute for understanding the task.** A Skill that produces a DDQ answer still needs you to evaluate the output against the rubric in `F4`. The Skill doesn't make the output safer to send.
- **Not a way around compliance rails.** A Skill that drafts client communications still routes through Compliance pre-clearance for client-bound material.
- **Not magic.** A Skill that produces a 1-page brief from a folder of source documents still depends on the quality of the source. Garbage in, garbage out is also true of Skills.

---

## Per-role suggested Skills

A wish list — Skills the firm should consider building based on what each team does often. Subject to champion / IT prioritization.

| Team | Skill candidate |
|---|---|
| Finance / Accounting | "Monthly commentary draft"; "Reconciliation narrative"; "Board-pack section" |
| Research | "Earnings digest"; "Sector primer skeleton"; "Initiation-note structure" |
| Marketing | "Factsheet first draft"; "Pitch-deck variant"; "Social-post variants" |
| Legal | "Contract review checklist (first pass)"; "Regulatory memo skeleton" |
| Client Services | "DDQ answer (from library)"; "Multilingual client email" |
| Sales | "Prospect pre-meeting brief"; "Follow-up email"; "Pitch tailoring" |

These map cleanly onto the patterns in `F2-prompting-essentials.md`. The first ones to build are the ones already showing up as recurring Projects.

---

## Try it

Find your firm's Skills menu in `claude.ai` (or ask a champion which Skills exist). Pick one. Read its description. Invoke it on a real task this week. Note whether the Skill saved you time and where the output still needed editing.

If no Skills exist yet: write down the three Skills you would want to exist, in priority order, and bring the list to office hours.

---

## Where to go next

- `projects.md` — Projects are where most of you should start; Skills layer on top once a Project workflow has stabilized.
- `artifacts.md` — Skill output often appears as an Artifact.
- Cohort 2 (later) — for building Skills, not using them.
