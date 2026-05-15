# Slack / Teams Nudge Bank

> A library of ready-to-use nudges for the post-session spacing schedule. Categorized by purpose. Each nudge is ≤ 80 words. Owner: program owner; maintained by champions.
>
> Drop any nudge into the team channel or as a DM per `spacing-schedule.md`. Replace `[bracketed]` placeholders before sending. Edit the voice to your own — these are starting points, not scripts.

---

## How to use this file

- Browse by section. Pick the nudge that fits the moment.
- Always personalize: name a specific UC, paste a specific output, link a specific file.
- Don't use the same nudge twice in a 30-day window.
- Track which nudges land. Promote the high-engagement ones; rotate the low-engagement ones out.

---

## Section 1 — Pattern reminders (foundation reinforcement)

### N1.1 — The four levers refresher

> Quick reminder: when your prompt isn't producing what you want, scan the four levers — **Role, Context, Task, Format**. Most of the time, the missing piece is **Context** (Claude didn't have what it needed). Try adding the source as an attachment, or naming the audience. One change per attempt, then rerun.

### N1.2 — Pattern A (compression)

> If you have a long doc and want a digest, use this skeleton: tell Claude *who you are*, *what the doc is*, *what to extract* (with format), and *what to cite*. The whole prompt fits in 10 lines. Try it today on something in your inbox. The first time saves you 20 minutes; the tenth time it's a 30-second move.

### N1.3 — Pattern B (draft-and-tighten)

> Got a draft that reads stilted? Open the Word add-in. Select the paragraph. Ask Claude: "Same content, tighter, ≤ 30% shorter. Keep [closing line]." Read both side by side. You'll keep ~80% of what Claude proposes and push back on the rest — and that's the right mix.

### N1.4 — Pattern C (grounded in source)

> The single best defense against fabricated facts: tell Claude "answer strictly from the attached document. If the answer isn't there, say 'Not in source.'" Use this for any task where factuality matters — DDQs, document Q&A, regulatory analysis. The Q+quote requirement forces Claude to cite, not invent.

### N1.5 — Pattern D (variants)

> Stuck on a subject line or an opener? Don't iterate from one. Ask Claude for 5 distinct options across different angles (question, observation, data point, framing-shift, quote). Pick the one you'd never have generated yourself. Variants are cheaper than refinement.

### N1.6 — The 30-second diagnosis loop

> Output not what you wanted? Scan in order:
> 1. Wrong facts → fix Context
> 2. Wrong question answered → fix Task
> 3. Wrong shape → fix Format
> 4. Voice off → fix Role + Examples
>
> One change per attempt. Then rerun.

### N1.7 — When in doubt, Sonnet

> Spending more than 10 seconds picking between Sonnet and Opus? Pick Sonnet. Try it. Switch to Opus only if the output misses something material. Iterating with Sonnet is faster than first-trying Opus.

### N1.8 — Fresh chat vs keep iterating

> Three signs you should start a new chat: the conversation has gone 20+ turns and drifted; you changed the goal mid-conversation; you attached the wrong document earlier. Three signs you should stay: you're building stepwise; the conversation holds useful state; each turn is getting better.

---

## Section 2 — Office Add-in tips

### N2.1 — Word: restructure before rewrite

> When a document feels wrong, don't ask Claude to rewrite it yet. Ask: "Suggest a clearer structure for this. Audience: X. Goal: Y. Propose new section headings + a 1-line summary per section. Don't rewrite the prose yet." Iterate on structure first. Rewrite is a smaller second step.

### N2.2 — PowerPoint: speaker notes

> Have a deck for a meeting tomorrow? Click into each slide and ask Claude in the pane: "Write speaker notes for this slide. ~60 seconds of speech. Conversational. End with the transition into the next slide." Faster than thinking from scratch — and the transitions become deliberate.

### N2.3 — Excel: explain a formula

> Inherited a workbook with formulas you don't trust? Click the cell. Ask the pane: "Explain this formula in plain language. What edge cases would break it?" Then test the cell against the explanation on a couple of sample rows. Faster than reading the formula bar.

### N2.4 — Excel: the rule, said three times

> Reminder: Claude **writes about** numbers. Claude does **not compute** numbers. Excel computes; Claude narrates. Any number Claude produces is a placeholder until verified against the source.

### N2.5 — Track changes on for in-place rewrites

> Before asking Claude to rewrite a paragraph in Word: turn on track changes. Now you can see exactly what changed, accept the parts that work, reject the parts that don't. 5 seconds of setup; minutes of saved confusion later.

---

## Section 3 — Project setup nudges

### N3.1 — The two-uses rule

> Quick rule: the second time you reuse the same prompt structure, the next instance should live in a Project. Setup is 3 minutes. Payoff is weeks of consistent, faster output. If you've drafted the same kind of email or factsheet twice this week, that's your signal.

### N3.2 — One Project per workflow, not one per team

> Common mistake: thinking "Marketing has one Project." More useful: one Project per recurring workflow. A marketer might have three or four — brand voice + monthly factsheets + pitch decks + social copy. Each gets the knowledge files that workflow needs, no more.

### N3.3 — The 15-minute Project audit

> Quarterly reminder: open your Projects. For each, check:
> - Knowledge files still current?
> - Custom instructions match how the workflow has evolved?
> - Anything stale to remove?
>
> Stale context is worse than no context. 15 minutes per quarter keeps a Projects library trustworthy.

---

## Section 4 — Spot-the-flaw drills (mini)

### N4.1 — Spot the issue (Finance/Marketing tone)

> Spot the issue in this output:
>
> *"The European Equity Income Fund delivered alpha of 87 basis points in March 2026, outperforming peer averages..."*
>
> Three things to check before this goes anywhere. Reply with what you'd flag. (Hint: F4's 4-check rubric covers all three.)

### N4.2 — Spot the issue (research fabrication)

> Spot the issue:
>
> *"During the Q1 call, the CEO stated that the company expects 12% organic revenue growth for the full year..."*
>
> The transcript wasn't attached to the prompt. What's the failure mode, and what's the fix?

### N4.3 — Spot the issue (legal citation)

> Spot the issue:
>
> *"Under MiFID II Article 24(4) and ESMA Q&A 2024/189, asset managers must disclose..."*
>
> Two of those references may not exist. What's the discipline that catches this every time?

### N4.4 — Spot the issue (translation drop)

> Spot the issue. The English source:
>
> *"Subject to the firm's local distribution being conducted by an authorized intermediary..."*
>
> The translation:
>
> *"L'opération peut être effectuée."*
>
> What went wrong? Why does this matter?

### N4.5 — Spot the issue (sales overreach)

> Spot the issue in this email closer:
>
> *"Our 5-year track record places us in the top quartile of European Equity Income peers..."*
>
> Two regulated-marketing red flags. What are they, and what would Compliance say?

---

## Section 5 — Wins / share-back prompts

### N5.1 — Friday wins thread

> One win from the week — paste a Claude output that saved you time. One paragraph max. No marketing of yourself; just the use case. I'll surface the best ones to the firm-wide digest at month-end.

### N5.2 — The one-thing-different prompt

> 60-second prompt: what's one thing you're doing differently in your week now compared to before this program? Reply in 1–2 sentences. Anonymized aggregations help us track what's actually shifting.

### N5.3 — Sharing a Project

> Anyone got a Project they've built that's worth sharing? Reply with the Project name + a 1-line description of what it does. We'll compile the best ones into a per-team starter pack.

### N5.4 — The annual report of one prompt

> If you had to keep one prompt you wrote this month — the one that's saved you the most time — what would it be? Paste it. We're building a starter library.

---

## Section 6 — Office-hours invitations

### N6.1 — First office hours

> Office hours start tomorrow at [time], [location/link]. Drop in with a Claude output you tried this week, a problem you're stuck on, or just to lurk. 30 minutes, recurring slot, no agenda by default.

### N6.2 — Themed office hours

> Office hours this week is themed: **Projects setup**. If you've been meaning to build your first Project, this is the slot. [time, link]. Bring the workflow you'd Project-ify.

### N6.3 — Low-attendance restart

> Office hours has been quiet the last two weeks. This week I'll bring a real problem I'm working on — happy to think through it with anyone who shows up. [time, link]. Even one of you is enough.

---

## Section 7 — Compliance and responsible-use reminders

### N7.1 — The two hard rules

> Reminder, periodically: **(1)** No MNPI into Claude. Ever. **(2)** No client PII without redaction. Most of the daily-decisions texture is in `F5`; the two hard rules cover ~90% of it. When in doubt, run the decision tree.

### N7.2 — The redaction pattern

> When you need to use Claude on client work, the simplest redaction: replace client names with `[CLIENT-A]`, individuals with `[IND-1]`, accounts with `[ACCOUNT-1]`. Claude doesn't need the identity to write a good draft — it needs the audience type and the question.

### N7.3 — "Compliance pre-clearance" reminder

> AI-drafted material follows the same review path as hand-drafted. A Claude-drafted factsheet, pitch, email, or memo still routes through Compliance. The speed of drafting does not compress the review.

### N7.4 — If you think you pasted something you shouldn't have

> Reminder: if you ever think you pasted something you shouldn't have — stop, tell Compliance immediately, don't clean it up alone. Self-reporting fast is the move that keeps you safe and keeps the firm safe.

---

## Section 8 — Model selection nudges

### N8.1 — When to switch to Opus

> Reminder: Opus is for hard reasoning (legal logic, regulatory interpretation, intricate financial structure) and long inputs (≥ 80 pages). For drafting, summarizing, restructuring, brainstorming — Sonnet is still the answer. Don't reach for Opus by default. Iteration with Sonnet is usually faster.

### N8.2 — Haiku for the small stuff

> Underused: Haiku for short, well-defined tasks — subject lines, quick rewrites, one-line classifications. Faster, lighter. You won't notice on a single task; you'll notice on the tenth Claude reach of a morning.

### N8.3 — Extended thinking — sometimes

> "Extended thinking" mode is worth it when reasoning order matters (multi-step legal, layered regulation). It's a tax on speed for tasks that are mostly generation — drafting, summarizing, restructuring don't benefit. Default: off. Turn on for the specific situations.

---

## Section 9 — Cross-functional nudges (anyone)

### N9.1 — Tab-switching audit

> Quick experiment: count how many times today you switched tabs to claude.ai for a task you were doing in Word/PPT/Excel. Each one is a moment the Office Add-in could have removed. If the count is > 3, your highest-leverage move this week is getting fluent in the add-in.

### N9.2 — The one-task pilot

> Lightweight commitment: pick ONE task in your week and commit to using Claude on it every time it appears for the next 4 weeks. By week 4, the prompt is muscle memory. Then move to the next task. One at a time beats trying everything at once.

### N9.3 — The "what would I have done without Claude" reflection

> 30-second reflection at end of week: pick one task you used Claude for. Estimate: how would you have done it without Claude, and how long would it have taken? The honest comparison is the L4 measure of this program for you, personally.

---

## Section 10 — Stuck / unresponsive — gentle 1:1 follow-ups

### N10.1 — Soft check-in (after one missed DM)

> Hey — no pressure, but circling back on the application task from last week. If it didn't land, that's useful info — it usually means the task didn't fit, the prompt didn't work, or the surface was wrong. Want to walk through it for 15 minutes? Helps me improve the program too.

### N10.2 — Offering a pair-up

> If you've been heads-down and haven't found a moment for the Claude experiments, no judgment. Want me to pair you with someone on your team who's already running it? 15-minute side-by-side is often faster than reading.

### N10.3 — Returning after silence

> Welcome back to the channel — saw your reply this morning, glad to hear it. If there's a task this week where I can help you find the right prompt, send it over.

---

## Maintenance

- **Quarterly review.** Owner: program owner. Drop nudges that no one engaged with. Add new ones from real wins.
- **A/B test.** When two nudges target the same purpose, alternate between teams and watch which gets engagement. Promote the winner.
- **Voice consistency.** Even though there are many nudges, they should sound like the same program — direct, useful, non-marketing. Tighten anything that drifts.

---

## Open items

- [ ] Translate top 5 nudges per section into French if any teams operate FR-primary (not in v1 scope — flagged here for future).
- [ ] Decide which nudges go via DM vs channel by default — annotate this file accordingly.
- [ ] Set up a thread for champions to suggest new nudges they've found land well.
