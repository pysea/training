# Audience & Competency Map

> One source of truth for who we're training, what they do all day, and what "good with Claude" means for each team and each competency. This document drives the per-role playbooks, the evaluation rubric, and the spacing-nudge content.

---

## The firm at a glance

IM Global Partners is a Paris-based asset manager. Six teams are in scope for this rollout: **Finance / Accounting, Research, Marketing, Legal, Client Services, Sales**.

Working language for this program: **English**. Some teams (notably Client Services and Sales) routinely operate in French with European clients; bilingual examples will appear in their playbooks even though the assets remain English-authored.

Common audience characteristics across all six teams:

- Office-tool fluent (Word, PowerPoint, Excel — Outlook for many)
- No SQL, no Python, no shell, no version control
- No prior Anthropic exposure assumed (zero-baseline curriculum)
- Mostly Windows or Mac corporate laptops, managed by IT
- All under European data-protection regimes (GDPR) and, depending on role, MiFID II / AMF investor-protection rules
- Time-poor. Reading time is fragments between meetings, not blocks of an hour.

---

## Per-team profile

Each profile follows the same six-section template so they're directly comparable.

---

### Finance / Accounting

**Mission.** Produce timely, accurate financial information for management, investors, and regulators. Own the closes, the books, the consolidated reporting, NAV calculation, and regulatory filings.

**Typical workflows & artifacts.** Month-end and quarter-end closes; reconciliations (cash, brokers, custodians); NAV review packs; management reports; board packs; statutory accounts; AMF / ESMA filings; expense reviews; budget vs actual narratives; intercompany positions; audit prep.

**Tools today.** Excel (heavy), accounting platform, consolidation tool, Outlook, PowerPoint for board materials. Likely some pivot-table and macro use; rarely VBA-deep.

**Where Claude moves the needle.**

1. Drafting the *narrative* layer on top of numbers — variance commentary, executive summaries, board notes
2. Reconciliation explanations — turning "this £237k delta sits in [account]" into a paragraph a non-finance reader understands
3. Excel formula assistance via the Office Add-in (lookup logic, conditional aggregation, error diagnosis) without leaving the workbook
4. Translating regulatory text into action items the team can execute
5. Drafting clear, structured replies to auditor questions

**Where Claude must not be trusted.**

1. **Anything numeric.** Claude does not compute reliably. Numbers must come from the source system and be pasted in; Claude only writes about them.
2. **Anything regulatory-binding.** Filings, attestations, signed-off accounts — human authorship and sign-off only.
3. **Anything involving counterparty MNPI** or unannounced material information.

**Compliance rails specific to this team.** No client identifiers in prompts unless redacted. No unannounced earnings figures. No information from custodian feeds that has not yet been formally received. AMF retention rules apply to any final output.

---

### Research

**Mission.** Generate investment ideas and conviction by analyzing companies, sectors, macro themes, and instruments — and communicate that conviction to portfolio managers and clients.

**Typical workflows & artifacts.** Earnings-call digests, company initiation notes, sector primers, thematic write-ups, model maintenance and documentation, peer comparisons, macro briefs, idea-generation memos, internal investment-committee papers.

**Tools today.** Excel (heavy modeling), Word, PowerPoint, market-data terminals (Bloomberg / Refinitiv / FactSet), internal research repository.

**Where Claude moves the needle.**

1. Earnings-call compression — turn a 60-minute transcript into a 1-page digest with quotes and timestamps
2. Sector / thematic synthesis across multiple primary documents
3. First-pass company initiation skeletons (sections, questions to answer, what to gather)
4. Comparative read-throughs ("how does Company A's guidance compare with Company B's?")
5. Improving prose quality on existing notes — clarity, structure, tightening
6. Document Q&A via Projects — load 10-K, transcript, sell-side notes, then interrogate

**Where Claude must not be trusted.**

1. **Numbers and forecasts.** Treat every number Claude produces as suspect until verified against the source.
2. **Synthesis without sources.** Always require Claude to cite the document and page; never let it free-associate.
3. **Investment recommendations.** Claude can structure thinking; it does not generate conviction.

**Compliance rails.** Soft / sell-side research has distribution rules — internal use only unless cleared. Material non-public information is hard-prohibited. Conflicts and personal account trading rules apply to any external surfacing of Claude-aided work.

---

### Marketing

**Mission.** Build and protect the firm's brand; produce client-facing collateral (factsheets, pitch books, websites, social, events) that fairly represents the firm's strategies and complies with marketing regulations.

**Typical workflows & artifacts.** Monthly / quarterly factsheets; pitch decks; fund commentary; brochure copy; website and landing pages; LinkedIn posts; event materials; brand guideline maintenance; visual assets (logos, icons, layouts); video and webinar materials.

**Tools today.** PowerPoint (heavy), Word, design tools (Adobe Creative Suite or similar), CMS for web, social scheduling tools, email marketing tools.

**Where Claude moves the needle.**

1. Drafting fund commentary from a brief plus performance data (after performance numbers are added by Finance/Research)
2. First-draft factsheet narratives at the monthly cadence
3. Pitch-deck content drafting and tailoring to specific channels (retail vs institutional)
4. Brand-voice consistency via a Project loaded with brand guidelines, past approved copy, and tone of voice
5. Visual concepts and layout drafts via Claude Design before Adobe-finishing
6. Social-copy variants (LinkedIn, internal channels) tuned to platform conventions

**Where Claude must not be trusted.**

1. **Performance numbers** — only paste them in from the official source after sign-off.
2. **Claims about strategy that could trigger marketing-regulation breaches** (suitability, performance promises, comparisons).
3. **Brand voice without a Project** — generic AI copy is recognizable and damaging.

**Compliance rails.** All client-facing materials require Compliance pre-clearance under MiFID II marketing rules. Performance presentation follows GIPS / firm policy. Image rights and stock-asset licensing remain Marketing's responsibility — Claude Design outputs are concepts, not licensed final assets unless explicitly produced as such.

---

### Legal

**Mission.** Protect the firm and its clients by ensuring contracts, regulatory submissions, and operational decisions comply with applicable law. Manage external counsel relationships.

**Typical workflows & artifacts.** Contract review (ISDAs, IMAs, side letters, NDAs, service agreements); regulatory memos (AMF, ESMA, FCA, SEC depending on fund domicile); KYC and AML documentation review; corporate governance documents; redline preparation; legal opinions; litigation support.

**Tools today.** Word (heavy, with track changes and comparisons), contract management system, e-discovery tools, regulatory portals, legal research databases.

**Where Claude moves the needle.**

1. First-pass contract review checklists — "what should I check in this ISDA schedule?"
2. Regulatory memo *skeletons* — structure, headings, questions to answer (drafted by lawyer)
3. Summarizing long regulatory consultations and rule texts into the firm-relevant changes
4. KYC document summarization (after redaction of PII) — extract beneficial-ownership chain into a structured note
5. Redline preparation — explaining the *meaning* of proposed changes to non-lawyer business owners
6. Translating dense legal English into business-readable summaries for the operating teams

**Where Claude must not be trusted.**

1. **Legal advice.** Output is a draft that a qualified lawyer reviews. Full stop.
2. **Case citations.** Claude is known to fabricate citations. Verify every cited authority against a primary source.
3. **Jurisdiction-specific rules** without explicit context. Always tell Claude the jurisdiction.

**Compliance rails.** Privileged material must not be pasted into prompts without authorization. Client confidentiality is absolute — redact identifiers before any external-context prompts. Retention rules apply to legal work product.

---

### Client Services

**Mission.** Be the operational face of IM Global Partners for existing institutional and intermediary clients. Resolve queries, produce reporting, manage RFP/DDQ cycles, coordinate with internal teams to keep client relationships frictionless.

**Typical workflows & artifacts.** Client emails and queries; RFP / DDQ responses (often hundreds of questions, frequently repeated across deals); periodic reporting packages; transition coordination; KYC refresh chasing; ad-hoc client requests (look-through, exposure breakdowns, attribution).

**Tools today.** Outlook (very heavy), Word, Excel, PowerPoint, RFP database / answer library, CRM, reporting tool. Multilingual: English plus French; sometimes German / Italian / Spanish for European clients.

**Where Claude moves the needle.**

1. RFP / DDQ first-pass answers from the firm's answer library + Claude rewriting to the specific question phrasing
2. Email drafts in the right register — institutional clients vs intermediaries vs retail platforms have different tones
3. Multilingual reply drafting (English → French, English → German, etc.) with the human reviewer keeping the regulatory phrases in their canonical form
4. Reporting-package narrative — turn the numbers into a 3-paragraph executive note clients actually read
5. Complex query triage — "the client asks X; here's what they're probably actually asking, and what each internal team needs to provide"

**Where Claude must not be trusted.**

1. **Anything client-specific without verification** — fund codes, identifiers, mandate parameters. Verify against the CRM and reporting source.
2. **Translation of regulated marketing or contractual terms** without compliance / legal review.
3. **Numbers in reporting packages.** Same rule as Finance.

**Compliance rails.** Client PII is GDPR-protected — no client identifiers in prompts unless redacted or unless using an enterprise context that satisfies data-residency rules. Outbound communications must adhere to MiFID II suitability and recordkeeping rules.

---

### Sales

**Mission.** Build and convert the firm's institutional pipeline. Open new logos. Deepen wallet with existing relationships. Be visible and credible in target client segments.

**Typical workflows & artifacts.** Prospect research; pre-meeting briefs; pitch decks (tailored to each prospect); follow-up emails; CRM note maintenance; sales-meeting prep packs; competitive intel; event prep and follow-up; mini case-study production.

**Tools today.** CRM (heavy), Outlook, PowerPoint, LinkedIn, market intel (FactSet for ownership data, etc.), pitch-book library.

**Where Claude moves the needle.**

1. Prospect pre-meeting briefs — turn 10K + last earnings + LinkedIn + recent news into a one-pager in minutes
2. Pitch-deck tailoring — keep the firm's core slides constant, customize the framing for the prospect's mandate, geography, and apparent priorities
3. Follow-up emails with the right specificity ("we discussed X, here's the document on X")
4. CRM note compression — turn a 30-minute meeting voice-note into a structured summary plus next actions
5. Competitive read-throughs — what's a peer firm saying publicly about a theme our prospect cares about
6. Mini case studies and one-pagers customized to prospect language

**Where Claude must not be trusted.**

1. **Performance and capacity claims.** Numbers come from the source, never from Claude.
2. **Anything sent to a client without a Sales-side human read.** Claude tone is recognizable; relationship damage is irreversible.
3. **Competitive comparisons** — high regulatory risk (peer comparisons must comply with marketing rules); high reputational risk (don't snipe peers in writing).

**Compliance rails.** All client-bound materials need Compliance / Marketing pre-clearance. Personal account trading rules apply. MNPI absolute prohibition. CRM data is firm-confidential; do not paste prospect data into non-approved tools.

---

## Competency framework

Five competency areas (following the U.S. DOL AI Literacy Framework, applied silently in learner-facing material), three levels each.

| Area | Foundation (Week 1) | Practitioner (Week 4 target) | Expert (post-program) |
|---|---|---|---|
| **1. Mental model of Claude** | Knows Claude is a language model that generates text; knows what "context" and "prompt" mean | Can predict in advance whether Claude will help on a given task and which surface to use | Can articulate Claude's strengths and limits to a colleague; coaches teammates on tool selection |
| **2. Use cases in role** | Has tried 1–2 real tasks with Claude | Has a personal stack of 5+ recurring uses; runs them weekly without thinking | Identifies new use cases, prototypes them, shares back to the team |
| **3. Prompting** | Writes a clear instruction with context | Uses role / context / format / example pattern; iterates in ≤ 2 attempts | Builds reusable prompt templates, Projects, and Skills for the team |
| **4. Evaluating outputs** | Knows to read the output critically | Runs a 4-check rubric (factuality, completeness, tone, compliance) before sending | Spots subtle failure modes (overconfidence, plausible fabrication, source drift); teaches others |
| **5. Responsible use** | Knows what not to paste | Applies firm rails automatically; redacts client data without prompting | Champions safe use; flags policy gaps; coaches edge cases |

**Center of gravity for this program: Practitioner level on all five axes by Week 4**, with Legal pushed to Expert on areas 4 and 5.

---

## Target state by team at 60 days

| Team | Axis 1 (model) | Axis 2 (use cases) | Axis 3 (prompting) | Axis 4 (evaluating) | Axis 5 (responsible) |
|---|---|---|---|---|---|
| Finance / Accounting | Practitioner | Practitioner | Practitioner | Practitioner+ | Practitioner+ |
| Research | Practitioner | Practitioner+ | Practitioner | **Expert** | Practitioner |
| Marketing | Practitioner | Practitioner+ | Practitioner+ | Practitioner | Practitioner+ |
| Legal | Practitioner | Practitioner | Practitioner | **Expert** | **Expert** |
| Client Services | Practitioner | Practitioner+ | Practitioner | Practitioner+ | Practitioner+ |
| Sales | Practitioner | Practitioner+ | Practitioner+ | Practitioner | Practitioner+ |

"+" means "leaning toward the next level but not held to it for the program-completion bar."

---

## Baseline assumptions to validate before Week 1

- [ ] All learners have Microsoft 365 (Word / PowerPoint / Excel / Outlook) on a managed laptop
- [ ] All learners have `claude.ai` access via SSO with a stable account
- [ ] Office Add-in is deployed to all six teams *(or: deployment plan with dates)*
- [ ] Claude Desktop is approved on managed laptops and installable via self-service
- [ ] Claude Design is enabled for users (or for at least Marketing + Sales)
- [ ] An internal communication channel exists for spacing nudges (Slack, Teams, email)
- [ ] At least 2–3 pilot-cohort graduates are willing to serve as paired-learning buddies
- [ ] No learner has prior Anthropic API or developer-tool exposure relevant to scope
- [ ] L3/L4 baseline metrics for each team are agreed and collectable

If any of these are uncertain, surface in the Wave 1 review so they can be resolved before Foundation drafting starts.

---

## Out of scope (by design)

- **Claude Code training.** Authored separately by Boris.
- **API / SDK usage.** Audience does not need it.
- **Custom Skills authoring** beyond using pre-built ones. (Advanced Skills authoring deferred to a Cohort 2 enrichment session.)
- **Bilingual delivery.** English only for v1.
- **Self-hosted / on-prem deployment topics.** Out of scope for end-user training.
