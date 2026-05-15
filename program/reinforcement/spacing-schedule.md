# Spacing Schedule

> The post-program reinforcement plan — what fires when, who sends it, what it asks. Designed to bend the forgetting curve and to make ongoing use visible. Owner: program owner.

---

## Why this schedule exists

Most corporate training programs lose ~80% of recall within 7 days of the last live session. Spaced reinforcement at well-spaced intervals — 24h / 3d / 7d / 14d / 30d — yields ~150% better retention than massed delivery (industry data 2024–2025).

This file is the operational schedule that turns "we know this matters" into "this fires on Friday at 09:00 from Marcus's account."

---

## The schedule at a glance

| Trigger | When | Who | What | Channel |
|---|---|---|---|---|
| End of session | T+0, within 30 min | Facilitator | L1 form (4 items) | Slack/Teams |
| 24-hour application assignment | T+24h | Auto-reminder (calendar) | "Have you tried the task on real work yet?" | Slack/Teams DM |
| Week N day 3 nudge | T+3d | Champion | One pattern reminder (see nudge bank) | Team channel |
| Week N day 7 nudge | T+7d | Champion | Spot-the-flaw mini drill | Team channel |
| Pre-next-session reminder | T-24h before next session | Facilitator | "See you tomorrow + bring [artifact]" | Slack/Teams DM |
| End of Week 4 (program close) | T+0 | Program owner | Program-close note + post-program cadence | Team channel + email |
| Post-program day 7 | T+7d | Champion | First office-hours invitation | Team channel |
| Post-program day 14 | T+14d | Champion | "What's working / what's stuck" pulse | Team channel |
| Post-program day 30 | T+30d | Program owner | L3 pulse — 60-second free-text | Slack/Teams DM |
| Post-program day 60 | T+60d | Manager (via brief) | 1:1 prompt during regular check-in | In-person / video |
| Post-program day 90 | T+90d | Program owner + team lead | L3 + L4 review meeting | Live |

---

## In-program reinforcement (Weeks 1–4)

### Between Week 1 and Week 2

| Day | Channel | Sender | Content |
|---|---|---|---|
| T+0 (after session) | Slack DM | Facilitator | L1 form link, "see you next week" |
| T+1 | Slack channel | Champion | One Pattern A example from a real (sanitized) task |
| T+3 | Slack DM | Champion | "How did your application task go? One sentence is enough." |
| T+5 | Slack channel | Champion | Spot a common failure mode (one example, 1 paragraph) |
| T+7 (day before Week 2) | Slack DM | Facilitator | Reminder + "bring your prompt from this week" |

### Between Week 2 and Week 3

| Day | Channel | Sender | Content |
|---|---|---|---|
| T+0 | Slack DM | Facilitator | L1 form |
| T+1 | Slack channel | Champion | Office Add-in tip (one specific pattern in Word/PPT/Excel) |
| T+3 | Slack DM | Champion | "Did you use at least 2 patterns on your document?" |
| T+5 | Slack channel | Champion | A 2-line "spot-the-issue" from the F4 manual |
| T+7 (day before Week 3) | Slack DM | Facilitator | Reminder + "bring your edited document" |

### Between Week 3 and Week 4

| Day | Channel | Sender | Content |
|---|---|---|---|
| T+0 | Slack DM | Facilitator | L1 form |
| T+1 | Slack channel | Champion | "Your team playbook in 3 lines" — a tour pointer |
| T+3 | Slack DM | Champion | "Which UC did you try?" |
| T+5 | Slack channel | Champion | One sanitized "spot-the-flaw" output from the team playbook |
| T+7 (day before Week 4) | Slack DM | Facilitator | Reminder for the reinforcement check-in |

---

## Post-program reinforcement (Weeks 5+)

### Day 7

**Channel**: team Slack/Teams channel.
**Sender**: champion.
**Content**: invitation to first weekly office hours.

> "Office hours start tomorrow at [time]. Drop in with a Claude output you tried this week, a problem you ran into, or just to lurk. 30 minutes, recurring slot."

### Day 14

**Channel**: team Slack/Teams channel.
**Sender**: champion.
**Content**: a "what's working / what's stuck" thread.

> "Two-week check: post one thing Claude has helped you with since the program ended, OR one thing you're still stuck on. Reply or DM me — I'll route the stuck items to office hours."

### Day 30 — L3 pulse

**Channel**: Slack/Teams DM to each learner.
**Sender**: program owner.
**Content**: the 60-second pulse from `02-evaluation-plan.md`.

> "60-second prompt: in the last 7 days, tell me about ONE task you used Claude for. What you were trying to do, did it work, what you'd do differently. Reply here, 2–3 sentences."

Owner aggregates anonymized responses by team. Surfaces patterns at the day-60 team-lead 1:1.

### Day 60 — Manager 1:1 prompt

**Channel**: in-person / video, in the existing 1:1 cadence.
**Sender**: line manager.
**Content**: one question, picked from `reinforcement/manager-briefs.md`.

> "Show me one thing you've done with Claude in the last two weeks."

Manager surfaces wins in the team channel within 24 hours. Stuck items route to the champion or program owner.

### Day 90 — L3 + L4 review

**Channel**: 45-minute live meeting.
**Attendees**: program owner + team lead + executive sponsor (optional).
**Content**: per `02-evaluation-plan.md` — qualitative + quantitative read on behavior change and candidate business-metric movement.

Output: a 1-page note per team, narrative-led. Quote-driven, not metric-driven.

---

## Channel split — Slack/Teams DM vs channel

Use **DM** when:
- The message is personal (application assignment check, L1 link, pulse question).
- A non-response is meaningful (engagement signal).
- The content is mildly sensitive (struggling-learner check-in).

Use **channel** when:
- The content is broadly useful (tip, pattern, spot-the-flaw example).
- You want one reply to be visible to the team (win-share, office-hours invitation).
- The cost of replies-as-noise is low.

Default: channel for tips and shared learning; DM for asks and check-ins.

---

## Avoiding nudge fatigue

Three rules:

1. **No more than 2 nudges per week per learner.** One channel post + one DM is the cap during the program. After Week 4, drop to ~1 per week.
2. **Vary the type.** Don't send three "did you do the assignment?" DMs in a row. Mix in tips, spot-the-flaw, wins.
3. **Don't pile on non-responders.** If a learner hasn't responded to two DMs, the third should be a 1:1 offer, not another check.

Anything that feels like "the AI training is harassing me" is counter-productive. The cadence above is at the high end; you can ramp down to once a week per learner after Week 4 if engagement holds.

---

## What dies if you don't run this schedule

The forgetting curve.

Concretely: at Day 30 with no reinforcement, learners typically retain ~30% of what they could demonstrate at Week 4. With this schedule, that number sits closer to ~75–80%.

This file is the difference between L2 (they learned it) and L3 (they're doing it on the job).

---

## How to operate this schedule

**Tool.** Calendar-based reminders for the cadence-fixed items. The recurring office-hours slot in everyone's calendar. The L3 pulse as a 30-day automated DM if your channel supports it.

**Ownership.** Program owner owns the schedule overall. Each champion owns the day-1, day-3, day-5 nudges for their team. Managers own the day-60 1:1 prompt.

**Tracking.** A simple sheet:

| Learner | L1 W1 | L1 W2 | L1 W3 | L1 W4 | App W1 | App W2 | App W3 | Pulse D30 | 1:1 D60 |
|---|---|---|---|---|---|---|---|---|---|
| [name] | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Owner: program owner. Updated weekly. Used to spot disengagement early, not to monitor compliance.

---

## When to adjust the schedule

- **L1 results drop for two consecutive weeks.** Slow down or add 1:1 check-ins.
- **Office hours attendance < 30% for 2 weeks.** Rework format (see office-hours playbook). Maybe move the slot.
- **Pulse-response rate < 50% at Day 30.** Investigate — change channel, change framing, ask team leads.
- **Wins-channel goes quiet.** Champion posts one of their own to restart momentum.

---

## Open items

- [ ] Confirm the channel (Slack vs Teams vs other) and pin the L1 form.
- [ ] Confirm the office-hours slot and recurring calendar invite.
- [ ] Set up the Day-30 pulse — automate if possible.
- [ ] Confirm team-lead awareness of the Day-60 1:1 prompt cadence.
- [ ] Set the Day-90 review meeting on calendars across all six teams.
