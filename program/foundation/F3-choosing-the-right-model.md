# F3 — Choosing the Right Model

> Foundation module 3 of 5. Read time: ~7 minutes. This chapter is mostly a job aid; keep it open the first few weeks.

---

## What you'll be able to do after this

- Pick between Haiku, Sonnet, and Opus in under 5 seconds for any task in front of you.
- Recognize the small set of jobs that genuinely need Opus, and the smaller set that genuinely need Haiku.
- Decide when to turn on extended thinking and when not to.
- Know when the very-long-context (1M) version of Opus is worth the extra weight.

---

## The three models, in plain English

You have three options. They share the same family ("Claude 4.x") and the same training approach, but they trade off speed, cost, and how hard a problem they can chew on.

| Model | What it's for | When it shines | When it's overkill |
|---|---|---|---|
| **Claude Haiku 4.5** | Fast, light tasks. Bulk work where you'd rather have 10 quick answers than 1 slow one. | Short rewrites, classification, simple Q&A, bulk drafting, tight latency budgets. | Anything that requires careful reasoning across a long document. |
| **Claude Sonnet 4.6** | The workhorse. Your default. | ~80% of daily work: drafting, summarization, document Q&A, restructuring, brainstorming. | When the task is trivial — Haiku is faster — or genuinely hard — Opus reasons further. |
| **Claude Opus 4.7** | The hard-problem model. Slow, deliberate, longer chain of reasoning. | Multi-step analysis, weighing trade-offs, long and dense source material, anything where you would ask "let me think about that." Also: the 1M context window when you have a very large input. | A 2-line subject line. Light Q&A. Bulk work. |

If you remember nothing else: **default to Sonnet, move down to Haiku for speed, move up to Opus for hard problems.**

---

## The 5-second decision tree

```
Is the task trivial and you want it in 2 seconds?
   yes → Haiku
   no  ↓

Does the task involve careful reasoning, weighing trade-offs,
multi-step analysis, or a very long / dense source?
   yes → Opus
   no  → Sonnet (the default)
```

That is the whole thing. If you stop here and never read the rest, you will choose well 95% of the time.

---

## When to reach for Haiku

- You want to classify 100 emails by topic.
- You want to draft 20 social-post variants and pick the best three.
- You want a single quick reformatting ("turn this list into a table").
- You're inside the Office Add-in and the task is small — speed matters more than depth.
- You're prototyping a prompt and want the iteration loop to be fast; you'll re-run final on Sonnet or Opus.

**Watch out.** Haiku is fluent and can sound confident on hard problems where it isn't actually reasoning. If the task is short but conceptually tricky, that's an Opus job, not a Haiku job.

---

## When to reach for Opus

- You're working with a very long input — a 200-page consultation paper, a full 10-K, a large set of contracts.
- The task requires holding multiple constraints at once ("rewrite this contract clause to preserve X, comply with Y, and avoid implying Z").
- You're asking Claude to *reason its way through* something, not just produce text — a what-if analysis, a comparison across many dimensions, a careful critique.
- You're drafting something where stakes are high enough that the extra wait is cheap.

If you have time to think about whether Opus is the right answer, the answer is probably yes.

**Watch out.** Opus is slower and more expensive. Don't reach for it for a 1-sentence rewrite. And remember: a better model never compensates for a missing-context prompt. If your prompt is bad, switching from Sonnet to Opus will not save you. Fix the prompt first (see `F2-prompting-essentials.md`).

---

## The Opus 1M-token context window

Opus has a long-context option (referred to as the 1M context window) for inputs that would not fit in a normal session. "1M tokens" is roughly 700,000–750,000 words of English — about a thousand printed pages.

Reach for it when:

- You're loading an entire annual report (10-K + 10-Qs) plus several quarters of transcripts for one company.
- You're feeding in a stack of regulatory consultations to read together.
- You're loading a multi-fund DDQ library and asking Claude to map a new RFP across all of it.

For most weekly tasks at IM Global Partners — drafting, single-document Q&A, email rewrites — the standard context window is plenty. Use the long version when you have *deliberately* large input. It is slower and more expensive; don't use it by reflex.

---

## Extended thinking — when to turn it on

Some surfaces let you turn on "extended thinking" (sometimes shown as a thinking budget or "think harder" setting). When on, Claude reasons silently for longer before responding.

Turn it **on** when:

- The task is non-trivial and getting the answer right matters more than getting it fast.
- You're doing comparative analysis ("which of these three options best meets the constraints?").
- You're checking your own logic and want a careful second opinion.
- You're working with Opus on a hard problem.

Leave it **off** when:

- The task is fast and obvious.
- You're iterating quickly and want each round in 5 seconds.
- You're doing bulk work where each item is light.

For most of this audience, extended thinking should be the *occasional* tool, not the default. Sonnet without extended thinking handles most days well.

---

## Common choices by role

These are guides, not rules. Override when the specific task tells you to.

| Team | Most common daily choice | Reach for Opus when… |
|---|---|---|
| Finance / Accounting | Sonnet | Drafting nuanced board narrative; reconciliation explanation across many accounts. |
| Research | Sonnet (default) — Opus often for primary documents | Earnings-call digest where you want depth; loading 10-K + transcript + sell-side; comparative analysis across multiple companies. |
| Marketing | Sonnet for drafts; Haiku for variants | Long-form pitch decks or strategic positioning work. |
| Legal | Sonnet for everyday drafts; Opus often | Contract review, regulatory memo skeletons against long source, comparing two contract versions. |
| Client Services | Sonnet | Complex DDQs where you need careful grounding across the library; multilingual technical content. |
| Sales | Sonnet for briefs; Haiku for variants | Prospect briefs that synthesize 10-K + recent news + LinkedIn — multi-source reasoning. |

---

## The "when in doubt" rule

If you cannot tell whether the task is hard:

1. **Try Sonnet first.** Most of the time you will be done.
2. If the output disappoints in a way that looks like missing reasoning (it picked the obvious answer; it didn't notice the trade-off; it stopped halfway), **rerun on Opus** with the same prompt.
3. If the output was fine on Sonnet, **keep Sonnet**. There is no prize for using a bigger model unnecessarily.

The fluency trap: a Sonnet answer that *reads* great can still be missing the careful thinking only Opus would do. Develop a habit of asking "would I trust this if a colleague produced it in 30 seconds?" If no, escalate the model — or, more often, fix the prompt.

---

## What about web search, vision, voice?

These are *capabilities* across models, not separate models.

- **Web search** is an option you turn on per conversation when you need current information. Off by default.
- **Vision** (image input) works on Sonnet and Opus. Useful for screenshots, slide drafts, charts, scanned documents.
- **Voice** (in Desktop) is an input mode, not a model. It still runs through Sonnet or Opus underneath.

Don't conflate capabilities with models. You can have Sonnet with web search on, or Opus with vision on; you do not need a different "model" for those.

---

## Recall — test yourself without scrolling up

1. What is the default model for ~80% of daily work?
2. Name two situations where Opus is the right choice.
3. When would you turn on extended thinking? When would you leave it off?
4. What is the rough size of input that justifies reaching for the 1M context window?
5. If a Sonnet answer disappoints in a way that looks like "missed the trade-off," what do you do?

---

## Application assignment (within 48 hours)

Pick three real tasks from this week — one tiny, one normal, one hard. Do each on the model the decision tree says. Spend 30 seconds afterwards noting: did the model feel right, or would you reroute next time?

This calibrates your intuition faster than any reading will.

---

## Where to go next

- `F4-evaluating-outputs.md` — the 4-check rubric you run on every output before trusting it.
- `F5-responsible-use.md` — the firm rails.
- Your role playbook — model choice baked into the recurring patterns.
