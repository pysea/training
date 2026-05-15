# Projects

> Feature deep-dive. The single highest-leverage feature in Claude for recurring work. Read time: ~7 minutes.

---

## What a Project is

A Project is a named, persistent workspace inside Claude. Every conversation started inside a Project automatically inherits the Project's:

1. **Knowledge files** — documents you've loaded (brand guide, answer library, style examples, source materials).
2. **Custom instructions** — standing rules for how Claude should behave in this Project ("write in our institutional register," "always cite the page when answering," "never name a specific fund without verification").
3. **Name and context** — a clear label so you find it later.

Think of a Project as "Claude with your context preloaded." Without a Project, every new chat starts cold; with one, Claude already knows the rules of the game.

---

## When to make a Project vs stay in chat

| Promote to a Project when… | Stay in chat when… |
|---|---|
| You've used the same prompt structure twice | The task is genuinely one-off |
| The same reference documents apply repeatedly | You're exploring open-endedly |
| You want consistent voice / tone across outputs | A throwaway answer is fine |
| Multiple people will do the same task | You're early in figuring out the task |

Rule of thumb: **the second time you use a prompt, the next instance should be in a Project.** Setup costs three minutes. Payoff: faster, more consistent outputs for the rest of the year.

---

## Setting one up — three steps

1. **From `claude.ai` or Desktop, create a new Project.** Give it a clear name (`Monthly factsheet — European Equity`, `DDQ answer drafting`, `Earnings call digests`).
2. **Add knowledge files.** Drag in the documents the Project will reference every time. Examples: brand guidelines for Marketing; the firm's answer library for Client Services; a style guide for Research; a contract checklist for Legal.
3. **Write custom instructions.** A short paragraph stating the standing rules. Plain language. Example: "*You help draft monthly fund commentary for our European Equity strategy. Audience: institutional clients. Register: sober, fact-led, no superlatives. Always preserve the structure: headline → drivers → outlook → risks. Numbers must come from the source; never invent figures.*"

That's it. Open a new chat inside the Project and start working.

---

## Recommended Projects per role — starter menu

These are starter ideas. Each role playbook will go deeper.

| Team | Project name (suggested) | Knowledge files | Custom instruction theme |
|---|---|---|---|
| Finance / Accounting | "Month-end commentary — [strategy]" | Last 3 months' commentary; numbers-pack template | Structure + sober register + numbers-from-source rule |
| Research | "Earnings digests — [sector]" | Firm digest template; 2 exemplar past digests | Format + grounded-in-source rule + skeptical-PM framing |
| Marketing | "Brand voice — IM Global Partners" | Brand guidelines; 3–5 approved copy examples | Voice + register + banned phrase list |
| Legal | "Contract review — first-pass checklist" | Firm contract-review checklist; 2 exemplar reviews | Checklist-first rule + "lawyer reviews everything" disclaimer in output |
| Client Services | "DDQ drafting — [region]" | Answer library; style guide; regulated phrase list | Answer-from-library rule + flag unknowns + cite source paragraph |
| Sales | "Prospect briefs — [segment]" | Brief template; 2 exemplar briefs; firm pitch deck | Format + verify-numbers rule + tone for segment |

**Pattern**: one Project per recurring workflow. Not one Project per team. A Marketing professional may have three or four active Projects.

---

## Maintenance — keeping a Project useful

Projects rot if you don't tend them.

- **Refresh knowledge files when they change.** When the brand guide updates, update the file in the Project. Same for answer libraries, style guides, templates.
- **Prune outdated context.** If a knowledge file is from last year and rules have changed, replace or remove it. Stale context is worse than no context.
- **Review custom instructions every 90 days.** Workflows evolve; instructions should evolve with them.
- **Archive Projects you no longer use.** Sidebar clutter is real.

A 15-minute quarterly tidying session keeps a Projects library trustworthy.

---

## Privacy and data-handling notes

Projects are persistent. The data you load is sitting there, ready for any conversation in that Project.

- **What you load is visible to Claude every time** you open a conversation in the Project. Treat knowledge files with the same classification as their source.
- **Do not load client-identifying material** into a Project unless the firm's Claude offering and data-handling agreement support it. `[awaiting IM Global Partners policy]`.
- **Project sharing** (if enabled in your plan) means colleagues can see the knowledge files. Confirm with the data owner before sharing a Project that contains internal context.

When in doubt, build the Project with sanitized templates and load specific source material per conversation.

---

## Gotchas

- **Projects do not compute.** Loading a workbook into a Project does not make Claude better at arithmetic. The numbers-from-source rule still applies.
- **Too much knowledge dilutes context.** Five short, focused files beat fifty long unrelated ones. If Claude is producing off-target output, your Project knowledge may be too broad.
- **Instructions must be specific to be useful.** "Be helpful" is not an instruction. "Use the firm's institutional register; never use 'best-in-class' or 'top-quartile'; cite the source paragraph for every claim" is an instruction.
- **A Project does not bypass the rails.** `F4` rubric still applies. `F5` compliance still applies.

---

## Try it

Pick one task you've done twice in the last month. Spend ten minutes setting up a Project for it: name + 2–3 knowledge files + a 4-sentence custom instruction. Run the task once inside the Project. Note how much faster it was.

---

## Where to go next

- `artifacts.md` — Artifacts produced inside a Project conversation behave the same way; the Project context just makes them better.
- `skills.md` — for the next layer of automation when a Project's "do this every time" rule wants to become a reusable trigger.
- `memory.md` — Projects are *workspace* state; Memory is *preference* state. Different layers.
- Your role playbook — concrete Project recommendations for your team.
