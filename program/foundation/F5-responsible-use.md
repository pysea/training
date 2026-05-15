# F5 — Responsible Use at IM Global Partners

> Foundation module 5 of 5. Read time: ~12 minutes. Compliance content is currently set to **European asset-management defaults**; sections marked `[awaiting IM Global Partners policy]` will be replaced once the firm's internal AI use policy is shared.

---

## What you'll be able to do after this

- Decide in 10 seconds whether something can be pasted into Claude, redacted-then-pasted, or never pasted.
- Apply the two hard rules — no MNPI, no client PII without authorization — without thinking about it.
- Recognize when a workflow is drifting toward a compliance risk and escalate cleanly.
- Know what to do if you think you have just made a mistake.

---

## The two hard rules

These are not "best practices." They are not "consider." They are the rails.

1. **No material non-public information (MNPI) in any prompt, ever.** That means: nothing that, if it were known to the market, could move a price. Pre-announcement earnings. Unannounced deals. Insider colour from a private conversation. Even paraphrased.
2. **No client personal data or client-identifying information in any prompt — unless** (a) the data has been redacted to remove identifiers, or (b) you are using an approved firm context (Project, account, surface) explicitly cleared for that data category, *and* the use is consistent with the data-handling agreement under which IM Global Partners holds that data.

Everything else in this chapter is in service of these two rules.

---

## The five "never paste" categories

Memorize this list. It is the inverse of "things you can paste freely."

| Category | Why never | What to do instead |
|---|---|---|
| **1. MNPI** | Insider-dealing rules; reputational risk; firm exposure | Don't draft about it in Claude at all. Use offline workflow. |
| **2. Client PII** (names, account numbers, KYC docs unmodified) | GDPR; firm client-confidentiality obligations | Redact identifiers; replace with `[CLIENT A]`, `[ACCOUNT 1]`. Then paste the redacted version. |
| **3. Privileged legal material** | Attorney-client privilege risk; waiver concerns | Legal-team-approved workflow only. Default: do not paste outside of Legal-approved surfaces. |
| **4. Pre-announcement firm-confidential information** (unreleased strategies, hiring plans, M&A discussions) | Firm-confidential by policy; market-sensitive if leaked | Don't draft about it in Claude until released. Same rule as MNPI for some categories. |
| **5. Data from a system whose data-handling agreement does not permit AI use** | Contractual; data-licensing terms with the original provider may prohibit AI processing | Check with IT / Compliance before pasting anything from third-party data feeds (Bloomberg, FactSet, research platforms). |

If a piece of information falls into any of these five categories, **stop and either redact, ask, or use a different workflow.**

---

## The "can I paste this?" decision tree

```
Is the content MNPI or pre-announcement firm-confidential?
    yes → do NOT use Claude for this task at all.
    no  ↓

Does the content contain identifiable client information?
    yes → can you redact identifiers without losing the meaning?
           yes → redact, then paste the redacted version.
           no  → use an approved firm context only (Project / account
                 cleared for this data), and confirm with your team
                 lead first if unsure.
    no  ↓

Does the content come from a third-party data feed
(Bloomberg / FactSet / sell-side / vendor research)?
    yes → check whether your firm's agreement with that provider
           permits AI processing. If unsure, paraphrase the
           underlying fact rather than pasting verbatim, or
           ask IT / Compliance.
    no  ↓

Is the content privileged legal material?
    yes → Legal-approved surfaces only.
    no  → safe to paste.
```

Carry this in your head until it's a reflex. It will not take long.

---

## Redaction in practice

Most "I can't paste this" situations are actually "I need to redact this." Two patterns that work:

### Pattern 1 — Replace identifiers with tokens

```
Original:
"Acme Pension Fund (account #4471-22, contact: jane.smith@acme.fr)
has requested attribution analysis for their Q1 European Equities
exposure of €420m."

Redacted:
"[CLIENT A] (account [ACCOUNT 1], contact [CONTACT 1]) has requested
attribution analysis for their Q1 European Equities exposure of
€420m."
```

Claude can still produce useful output. You drop the tokens back in afterwards.

### Pattern 2 — Paraphrase the fact, omit the source

When a third-party feed item is what you'd otherwise paste:

```
Original (paste-restricted vendor research):
[the original report's exact text]

What you give Claude instead:
"A sell-side broker reported that European industrials saw their
sharpest order-book improvement in 18 months, driven primarily by
defence spending. Help me write a 1-paragraph internal commentary
that contextualizes this for our European Equities readers."
```

You retain the underlying *fact*; you do not republish the source's words.

**Watch out.** Redaction works for client identifiers and PII. It does not work for MNPI — a redacted MNPI is still MNPI. If the *thing being said* is the problem, redaction is not the solution. Don't paste at all.

---

## What you can paste freely

A short list, for balance. The list above is what you *don't* paste; here is what you can:

- Public documents — annual reports, prospectuses, regulatory filings, public news, public earnings transcripts.
- Your own drafts, internal memos, internal notes that contain no MNPI and no client-identifying data.
- Public market data (closing prices, public index returns, public ratings).
- Your firm's published marketing material — factsheets, brochures, fund pages.
- Sample / fictional examples you have constructed for training or practice.
- Anything where the source clearly says "publicly available" and you have the right to use it.

This list covers a large fraction of daily work. The "can I paste this" reflex should default to *yes* for these.

---

## GDPR — the short version

You operate under GDPR. The core principle relevant to AI use: personal data must be processed lawfully, for a defined purpose, and only by parties whose data-handling terms cover that processing.

In practice at IM Global Partners:

- **Client personal data goes through approved firm surfaces only.** Pasting client PII into a personal claude.ai account is not appropriate even if the *output* is fine. The issue is the data flow, not the output.
- **Redaction is a strong defence.** A `[CLIENT A]` token cannot identify a data subject. The redacted text is no longer personal data.
- **Right of erasure, right of access, etc.** apply to firm systems. They do not require Claude conversations to retain personal data — which is one reason you don't put it there.

`[awaiting IM Global Partners policy]` — the specific surfaces and accounts approved for processing of client personal data, and the data-residency settings in force, will be filled in here once Compliance confirms.

---

## MiFID II — the short version

You operate under MiFID II for investment services. Three points relevant to AI:

- **Marketing rules.** Any client-bound communication that touches strategy, performance, or comparisons must meet MiFID II marketing-communication rules — fair, clear, not misleading. Claude does not exempt you. Claude drafts; humans review and Compliance signs off.
- **Suitability.** Advice and personalized communications go through existing suitability checks. Claude does not change the regulatory pathway.
- **Recordkeeping.** Communications with clients are subject to recordkeeping rules. Where Claude drafts an outgoing communication, the *outgoing communication* is the record — not the prompt.

`[awaiting IM Global Partners policy]` — the specific MiFID II marketing-review workflow, the role of Compliance pre-clearance, and any AI-specific note Compliance has issued will be filled in here.

---

## AMF expectations

The Autorité des marchés financiers has expressed views on AI use in asset management. The firm-level position and any specific AMF guidance to follow internally will be stated here once Compliance confirms.

`[awaiting IM Global Partners policy]`

Until then, default behaviour: treat AMF-supervised activities (collective management, marketing of UCITS / AIFs to French investors, certain MIF activities) as having the highest scrutiny tier, and route any AI-aided output bound for those activities through Compliance pre-clearance.

---

## The escalation playbook

Three situations, three responses. Memorize.

### Situation A — "I am about to paste something and I'm not sure"

Stop. Three options:

1. **Reframe to avoid pasting.** Can you describe the situation in general terms without the sensitive content?
2. **Redact.** Use the token-replacement pattern.
3. **Ask.** Slack your team lead or Compliance. A 30-second message is cheaper than an incident.

The wrong response is "paste it and see what happens."

### Situation B — "Claude produced something that worries me"

The output is on the edge — too forward-looking, too specific about a regulated topic, contains a number you can't verify, makes a comparison that feels marketing-rule risky.

Three options:

1. **Don't send it.** Easy answer.
2. **Edit it out of the danger zone**, then re-evaluate against the F4 rubric.
3. **Route through normal review.** If the output is for client communication, Compliance pre-clearance is already part of the workflow. Don't bypass it because Claude produced the draft.

### Situation C — "I think I just made a mistake"

You realize after the fact that you pasted something you shouldn't have, or you sent something that wasn't right.

This is where you do the *right* thing, not the panicked thing:

1. **Tell your team lead immediately.** The faster the firm knows, the more options exist.
2. **Document what happened.** Time, content category, what you pasted, what Claude returned, where it went.
3. **Don't try to "delete" your way out of it.** Conversation history matters; pretending it didn't happen is worse than the original mistake.
4. **Let Compliance / Legal lead the response.**

The firm's tolerance for honest, fast-reported mistakes is much higher than for hidden ones. The objective of this whole chapter is to make those mistakes rare; the objective of this section is to make them recoverable when they happen.

---

## What Claude itself will do — and what it won't

Claude has built-in safety behaviour. It will:

- Refuse to help with clearly harmful or illegal requests.
- Push back when asked to produce content that violates its safety policies.
- Often add caveats and uncertainty markers without being asked.

Claude will **not**:

- Catch firm-specific compliance breaches. It does not know IM Global Partners' policies until you load them.
- Catch MNPI you have pasted. It does not know what is "public" vs "non-public" for a given security at a given time.
- Decide for you whether a piece of content is appropriate to send to a client.

The firm rails are *your* job. Claude is a careful generalist; you are the specialist.

---

## Recall — test yourself without scrolling up

1. Name the two hard rules.
2. Name the five "never paste" categories.
3. What is the redaction-with-tokens pattern? When does it fail?
4. What is the right first move if you realize after the fact that you pasted something you shouldn't have?
5. What kinds of mistakes will Claude *not* catch for you?

---

## Application assignment (within 48 hours)

Look at three real prompts you have written this week (or are about to write). For each one, run the decision tree. Note: did the prompt contain anything from the five "never paste" categories? Did you handle it correctly? If not, what would you change?

Bring the three notes — anonymized, of course — to your next session. We will discuss patterns without names.

---

## Open items for IM Global Partners Compliance to confirm

- [ ] Approved Claude surfaces and accounts for processing of client personal data (web, Desktop, Office add-in, Design — by data category)
- [ ] Data residency settings in force (EU / on-shore processing requirement?)
- [ ] AMF-specific guidance the firm follows for AI use in collective management and AIF / UCITS marketing
- [ ] MiFID II marketing-review workflow as applied to AI-assisted drafts
- [ ] List of third-party data feeds whose agreements **permit** or **prohibit** AI processing of their data
- [ ] Internal AI use policy v1 — to be slotted into this chapter as a standalone section
- [ ] Incident-reporting channel and SLA for accidental data exposure
- [ ] Boundary clarification: which Claude features (e.g., Memory, Connectors) are enabled by default vs require approval

---

## Where to go next

- `references.md` — for the regulatory and Anthropic responsible-AI sources behind this chapter.
- Your role playbook — the team-specific rails (Legal's are the strictest; Sales's marketing rules deserve particular attention).
- Office hours — anything in this chapter that felt uncertain. Don't carry uncertainty into your inbox.
