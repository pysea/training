# Files & Connectors

> Feature deep-dive. How Claude reads documents and reaches into other systems. Read time: ~7 minutes.

---

## Two ways data gets to Claude

There are two paths for outside data to enter a Claude conversation.

1. **File uploads** — you attach a file from your computer (or paste content directly). Claude reads it once for this conversation.
2. **Connectors** — you grant Claude access to another system (a document store, a workspace tool, a data source) and Claude can read from it on demand within the conversation.

Files are simple, one-shot, and bounded. Connectors are powerful, persistent, and require thought about what they expose.

---

## File uploads — what to know

### What you can upload

- **PDFs** — read in full, including text in image-based pages (depending on configuration).
- **Word documents** (.docx) — read as structured text.
- **Spreadsheets** (.xlsx, .csv) — read structurally. Claude sees cells and values; it does *not* execute formulas.
- **Plain text and Markdown** — straight-through reading.
- **Images** — read with vision: text on the image, the visual content itself.
- **PowerPoint** (.pptx) — read slide by slide; text and structure.

### Size and limit notes

Each Claude offering has limits on file size and on how much total content fits in a single conversation. If you hit a limit, two options: split the file into parts, or switch to Opus with the long-context option (`F3`).

### Practical patterns

- **Attach the source before writing the prompt.** Claude needs the document to be there when it reads your instruction.
- **One source per task is usually best.** Multiple long sources increase drift risk; if you must, name them clearly in the prompt ("In Document A: ..., in Document B: ...").
- **For PDFs you'll cite, ask Claude to quote and reference the section or page.** Pattern C in `F2`.
- **Spreadsheet uploads are for *reading about* the data.** Don't ask Claude to "recompute" or "add up" — the values it reports may not match what Excel would calculate.

---

## Connectors — what they are

Connectors let Claude pull data from a system you authorize, on demand. Examples of the kinds of systems connectors exist for:

- Document stores (cloud drives, knowledge bases, wikis).
- Workspace tools (project management, ticketing, communication platforms).
- Calendars and email (with strict scoping).
- Data sources (market data feeds, internal data warehouses) — typically API-based.

When a connector is enabled, Claude can answer questions like "what did the team agree in last Wednesday's planning doc?" or "summarize the last five tickets in our investor-reporting queue" without you needing to copy-paste anything.

This is genuinely powerful and genuinely needs care.

---

## The firm's approved connectors

`[awaiting IM Global Partners IT/Compliance confirmation of the approved-connector list]`

Pattern: the firm publishes a list of connectors that have been reviewed and approved for use, with notes on:

- What data each connector exposes.
- Which roles are allowed to enable it.
- Any data-classification restrictions ("this connector reads documents from store X, which contains client PII — usage subject to firm policy").

**Do not enable a connector that is not on the firm's approved list.** If a connector you want isn't listed, raise it through the standard request channel — don't side-step.

Until the official list is shared, default position: use file uploads only, and consult IT before turning on any connector.

---

## Per-role use patterns

Starter ideas; refined in role playbooks.

| Team | Likely files | Likely connectors (subject to approval) |
|---|---|---|
| Finance / Accounting | Numbers packs, prior commentaries, regulatory documents | Internal reporting store, document management |
| Research | 10-Ks, transcripts, sell-side notes, internal research repository | Internal research store, market-data sources (read-only) |
| Marketing | Brand guidelines, past campaigns, factsheet templates | Internal DAM (digital asset management), CMS read-only |
| Legal | Contract templates, regulatory texts, prior memos | Contract management system (read-only) |
| Client Services | Answer library, reporting templates, prior responses | RFP database, CRM read-only |
| Sales | Pitch templates, prospect dossiers, CRM exports | CRM read-only |

---

## Privacy and data-handling notes

Files and connectors are the two places where firm data most meaningfully enters Claude. Three rules to memorize.

### 1. The classification of the source is the classification of the output

If you upload a confidential document, Claude's response is confidential. If you connect to a system that contains client PII, the conversation now sits in the "contains client data" classification — whether or not Claude surfaced any PII in its response.

### 2. Just because a connector *can* read it doesn't mean you *should* read it through Claude

The right question is not "can the connector access this data?" — it's "does the firm's data-handling policy support this data going through Claude?" When in doubt, ask Compliance.

### 3. Audit trail exists

File uploads and connector accesses are logged. Behave as if every action is reviewable — because it is.

---

## Gotchas

- **Connectors don't refresh in real time** unless you explicitly ask Claude to re-fetch. If the source data changed five minutes ago, Claude may still be working from what was loaded earlier in the conversation.
- **Connector results can be partial.** Claude may surface the top three matches when there are thirty. Ask "how many results did you consider?" or "are there others?" when completeness matters.
- **A spreadsheet upload is not a calculation engine.** Said three times because it matters.
- **PDFs scanned as images vary in OCR quality.** If Claude is misreading text, the underlying scan may be poor. Try re-OCRing the source.

---

## Try it

Pick one source document you reference at least weekly (a template, a guide, a regulation). Upload it as a file in a new chat. Ask Claude one question grounded in the document, requiring quotation. Note whether the answer is accurate and well-sourced.

If a connector to that document store is approved at IM Global Partners and you have access, repeat the same question with the connector instead of an upload. Compare which is faster and more reliable for your workflow.

---

## Where to go next

- `projects.md` — frequently-uploaded files belong in a Project, not in fresh attachments every time.
- `F5-responsible-use.md` — re-read before enabling any connector on data containing client material.
- Your role playbook — recommended files and connectors for your work.
