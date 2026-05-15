# Evaluation Plan

> How we will know this training worked. Four Kirkpatrick levels, with concrete instruments and ownership. Designed for L3 (behavior change on the job) from Day 1 — not just L2 (in-session demonstration).

---

## Why this matters

Industry data (Deloitte 2025): 95% of corporate L&D programs cannot connect training to business outcomes. The default failure mode is to stop at smile-sheets. We are not going to do that.

For each level we specify: what we measure, the instrument, when it fires, who collects it, and what we'll do with the result. If you cannot answer "what would I do with this data if I had it," the metric is decoration — cut it.

---

## L1 — Reaction (did learners find it useful?)

The weakest signal, but the cheapest. Worth collecting if and only if it's used to fix the next session.

**What we measure.** Perceived usefulness, perceived relevance to the learner's actual work, perceived likelihood of using it in the next week. Open-text on "what got in the way."

**Instrument.** 4-item post-session survey, in-channel (Slack/Teams) or 1-question-per-screen.

```
1. The Week N session was useful for my actual work.   1–5
2. I can imagine using something from this within 7 days. 1–5
3. The pace was: [too slow / about right / too fast]
4. What got in the way of you applying this? (1–2 sentences)
```

**When.** Within 30 minutes of session end while it's still fresh.

**Owner.** Facilitator collects, program owner reviews weekly.

**Trigger to act.** If item 1 or 2 drops below 4.0 average for a team, schedule a 15-min debrief with two learners and adjust the next session.

**What we will NOT do.** Treat L1 ≥ 4.0 as proof of training success. It correlates poorly with L3.

---

## L2 — Learning (can they demonstrate it in a controlled exercise?)

In-session and end-of-foundation evidence that the learner has acquired the skill. Scenario-based, not multiple-choice trivia.

**What we measure.** Performance on objective-aligned exercises during and at the end of Foundation (Weeks 1–2) and during the role playbook session (Week 3).

**Instruments.** Three classes, mapped to objective Bloom level.

### L2.1 — In-flow knowledge checks

Inside each foundation module (F1–F5), 3–5 questions, low-stakes, immediate feedback with explanation. Frame as practice, not test. Retake permitted.

Item types:

- **Apply level**: "Here is a real-looking analyst note draft and a goal. Choose the prompt that will improve it the most." (Multi-choice, plausible distractors.)
- **Evaluate level**: "Here is a Claude output. What is the first thing you would check before sending? Why?" (Short answer with rubric.)
- **Recognize the failure mode**: "This Claude response contains one fabricated number. Find it." (Scenario.)

Pass threshold: ≥ 70%, single retake permitted. Failure flag triggers a champion-pair check-in, not a remediation course.

### L2.2 — End-of-Foundation practical task

A 20-minute practical exercise on a sanitized real-looking task, done in Claude with no facilitator help.

Examples by team:

- **Research**: "Here is a 3,000-word earnings transcript and a 1-page firm template. Produce a digest. Be ready to cite where each claim came from."
- **Client Services**: "Here are five DDQ questions, an answer-library excerpt, and a brief style guide. Produce 5 first-draft answers."
- **Marketing**: "Given this strategy brief and brand-voice excerpts, produce three social-post variants in our voice."

Assessed by a champion or facilitator against a 4-point rubric: prompted appropriately, output is on-task, learner caught at least one quality issue in the output, no compliance-rail breach.

### L2.3 — Spot-the-flaw exercise

A set of 3 Claude outputs with planted flaws (fabrication, source drift, tone slip, compliance-rail near-miss). Learner identifies and explains. Done individually before Week-4 reinforcement, discussed live.

Pass = ≥ 2 of 3 caught, with correct reasoning.

---

## L3 — Behavior (are they using it on the job 30/60/90 days later?)

The level that actually matters and the level most programs skip. Plan it now, set baselines before Week 1, and assume you have one shot to capture it.

**What we measure.** Whether each team's *target use cases* (defined in their playbook) are being executed via Claude on a recurring basis, by the people we trained, in the wild.

### Per-team behavior indicators

These are illustrative until each team lead confirms what's collectable; the program owner finalizes the list before Week 0.

| Team | Indicator (60-day target) | Source | Owner of the data |
|---|---|---|---|
| Finance / Accounting | ≥ 50% of month-end commentary drafts started in Claude (self-reported) | Monthly team check-in | Finance team lead |
| Research | ≥ 1 Claude-assisted earnings digest per analyst per week | Research-note metadata or self-report | Head of Research |
| Marketing | ≥ 3 brand-Project uses per week per marketer; ≥ 1 Claude Design concept per campaign | Marketing ops log | Head of Marketing |
| Legal | ≥ 1 contract-review checklist or memo skeleton per week per associate | Legal ops log or self-report | Head of Legal |
| Client Services | ≥ 30% of DDQ first-drafts done via Claude; ≥ 5 Claude-aided email drafts per CSM per week | RFP tool + self-report | Head of Client Services |
| Sales | ≥ 1 Claude-assisted pre-meeting brief per external meeting | CRM activity field "Claude-assisted prep" added | Head of Sales |

**Critical instrumentation work, to do before Week 1:**

1. Add a single optional field where it costs nothing — e.g., a `Claude-assisted` checkbox in CRM activities, a tag in RFP responses, a self-report column in the Research note log.
2. Define "active user" with the program owner. Suggested: ≥ 3 distinct Claude sessions per week, ≥ 8 of 12 weeks post-training, with ≥ 1 in-role use case logged per week.
3. Capture the baseline before Week 0. If you measure post-only, you cannot demonstrate change.

### How we collect L3

- **30-day pulse (single question to the learner)**: "In the last 7 days, list one task you did with Claude and how it went." Free text, ~60-second response, sent via the chosen comms channel.
- **60-day team-lead 1:1 prompt**: managers ask each direct report one of three questions in their existing 1:1, surfacing wins and friction. Templates in `reinforcement/manager-briefs.md` (Wave 5).
- **90-day usage review** with team lead + program owner: review the indicator above plus the self-report stream.

### L3 reporting cadence

- Week 4 (end of program): baseline + L1/L2 summary to the executive sponsor.
- Day 60: first L3 read with qualitative annotations from team leads.
- Day 90: full L3 report, including which use cases stuck and which didn't.

---

## L4 — Results (has a business metric moved?)

The hardest level. In asset management, attribution to a training program is rarely clean. We will not over-claim. We will look for *signals*, not proofs.

**Approach.** For each team, identify one or two metrics already tracked that the use cases could plausibly influence, and watch them. We are looking for direction, not statistical significance.

### Candidate L4 metrics by team (to validate with team leads)

| Team | Candidate metric | Why plausibly linked | Caveat |
|---|---|---|---|
| Finance / Accounting | Time-to-close (days); time spent on month-end commentary | Drafting narratives in Claude shifts a constrained activity | Many drivers; isolate by asking the team lead pre / post |
| Research | Notes produced per analyst per month; earnings digests circulated within 24h of call | Compression of low-value text-work | Output volume ≠ insight quality; pair with PM feedback |
| Marketing | Time to first draft of factsheets; volume of social variants produced per campaign | Drafting is the bottleneck | Watch for brand-voice degradation as a counter-signal |
| Legal | Turnaround time on contract first-reviews | Checklist generation is a real time-shifter | Quality stays a lawyer's call |
| Client Services | DDQ turnaround; volume of RFP answers produced per CSM per quarter | Answer-drafting is the time sink | Win rate is influenced by many other factors |
| Sales | Number of tailored prospect briefs produced; pipeline velocity from first meeting to second | Brief quality and speed matter | Pipeline causality is murky |

**Reporting.** A single 1-page note at Day 90 with each team lead, narrating what they observed. Quote-driven, not metric-driven.

---

## Evaluation cadence and ownership at a glance

| When | Level | What | Owner |
|---|---|---|---|
| Pre-Week 0 | L3 baseline | Snapshot of current use of target indicators | Program owner + each team lead |
| Each session | L1 | 4-item post-session survey | Facilitator |
| Each module | L2.1 | In-flow knowledge checks | Self-graded, log to program owner |
| End of Foundation | L2.2 | Practical task scored by champion | Champion |
| Pre-Week 4 | L2.3 | Spot-the-flaw exercise | Facilitator |
| Day 30 | L3 pulse | 1-question free-text via comms channel | Program owner |
| Day 60 | L3 1:1 prompt | Manager-led, in existing 1:1 | Team leads |
| Day 90 | L3 + L4 | Full review with each team lead | Program owner + team leads + sponsor |

---

## What we explicitly will NOT measure

- **Hours of training completed.** Inputs are not outcomes.
- **Login-frequency-as-a-proxy-for-learning.** Active Claude use is the signal, not engagement metrics.
- **Quiz scores on terminology.** No one needs to recite definitions. Skill ≠ vocabulary.
- **Self-reported "confidence."** Weakly correlated with ability; can mask the fluency trap.

---

## Sample instruments

### L1 — 4-item smile sheet (Markdown / form-ready)

```
1. This session was useful for my actual work this week.
   [1 Strongly disagree] [2] [3] [4] [5 Strongly agree]

2. I can imagine using something from this session within 7 days.
   [1] [2] [3] [4] [5]

3. The pace was:
   [Too slow] [About right] [Too fast]

4. What got in the way of you applying this? (optional, 1–2 sentences)
   [_____________________________________________]
```

### L2.1 — Example knowledge-check items

```
ITEM 1 (Apply)
A research analyst loads a 3,000-word earnings call transcript into a
new Claude conversation and asks: "summarize the call." The output is
generic and misses the guidance change the company made. Which is the
single most useful change to make next?

  A) Switch from Sonnet to Opus.
  B) Ask: "extract guidance changes, with the exact quote and timestamp."
  C) Paste in a second transcript for comparison.
  D) Start over with a fresh chat.

  Correct: B. The prompt was too generic; Claude defaulted to a generic
  summary because nothing in the prompt told it what to look for.
  Switching model (A) is rarely the right first move. Adding a second
  transcript (C) increases load without solving the framing problem.
  A fresh chat (D) discards useful context.
```

```
ITEM 2 (Evaluate)
You ask Claude to draft a 2-paragraph fund commentary for an internal
pack. The output reads cleanly and includes the line "the fund
outperformed its benchmark by 87 basis points." What is the first thing
you check, and why?

  Rubric (full credit if both):
  - The 87 bp figure — Claude does not compute reliably; the number
    must come from the source and may have been fabricated.
  - The benchmark name — Claude may have plausibly named the wrong
    benchmark for this strategy.
```

### L2.2 — Example end-of-Foundation practical (Client Services)

```
TIME: 20 minutes. Use Claude on the web. No facilitator help.

You receive five questions from a prospect DDQ. The firm's answer
library has 200+ pre-cleared paragraphs. Brand-voice guidance is in
the attached 1-page document.

TASK
1. Draft answers to all 5 questions using Claude, grounded in the
   answer library.
2. For each answer, paste the source paragraph(s) you used.
3. Flag any question where the answer library did not contain a clear
   answer.

RUBRIC (4 points; pass at 3)
[ ] All 5 questions have a first-draft answer.
[ ] Each answer is grounded in cited library text.
[ ] At least one quality issue was caught (gap, drift, tone) and noted.
[ ] No client identifier appears in any prompt (compliance rail held).
```

### L3 — 30-day pulse message (sample)

```
Subject: 60-second prompt — your Claude usage this week

Hi [name],

Quick one: in the last 7 days, tell me about ONE task you used Claude
for. What were you trying to do, did it work, and what would you do
differently?

Reply to this thread. 2–3 sentences is plenty. No wrong answers.

Thanks,
Boris
```

### L3 — Manager 1:1 prompt set (sample)

```
Pick one of these in your next 1:1 with each direct report:

1. Show me one thing you've done with Claude in the last two weeks.
2. Where has Claude been most useful? Where has it been a waste of time?
3. What's the thing you're not yet doing with Claude that you think you
   should be?

Listen for: real-work examples, not "I tried it." Surface wins in the
team channel within 24 hours.
```

---

## Open items for evaluation design

- [ ] Baseline data for each team's L3 indicator collected before Week 0
- [ ] CRM / RFP-tool / Research-note instrumentation agreed (one optional field per system, no friction added)
- [ ] L4 metric per team confirmed with each team lead — what they already track that we can co-watch
- [ ] Comms channel for L1 + L3 pulse confirmed (Slack vs Teams vs email)
- [ ] L1 results review cadence agreed (weekly during program; monthly after)
- [ ] Executive sponsor's reporting cadence agreed (Week 4 / Day 60 / Day 90)
