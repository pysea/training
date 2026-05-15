# Artifacts

> Feature deep-dive. The side-canvas Claude uses for substantive structured outputs. Read time: ~5 minutes.

---

## What an Artifact is, in one paragraph

When Claude produces a long, structured, reusable output — a multi-section draft, a table, a slide outline, a checklist, a structured document — it opens that output in a side panel called an **Artifact**. The chat on the left is your conversation; the Artifact on the right is the work product. The Artifact is editable, exportable, and can be revised by asking Claude in the chat.

The shift: the chat is for instructions. The Artifact is for the deliverable.

---

## When Claude makes one (and when it doesn't)

Claude tends to create an Artifact when the output is:

- More than a short paragraph of prose.
- Structured (sections, tables, lists, code).
- Likely to be reused, edited, or exported.

It does **not** create one when the response is a short conversational reply, a quick clarification, or a single-paragraph answer. That's fine — those are chat outputs.

You can also **explicitly ask** for one: "Put the response in an Artifact" or "Produce this as a document I can edit."

---

## Working with an Artifact — three things to do

### 1. Read it as the deliverable

When the Artifact opens, the right pane is the work. Read it there, not in the chat. The chat will only show a summary or preview.

### 2. Ask for revisions in the chat

To change the Artifact, type the instruction in the chat: "Tighten section 2 by 30%." "Add a third column for compliance status." "Change the tone of the opening to more direct." Claude updates the Artifact in place; the chat keeps the conversation thread.

### 3. Export when you're done

Three exit paths:

- **Copy** — copy the contents of the Artifact, paste into Word / PowerPoint / your tool of choice.
- **Download** — for some Artifact types, download as a file.
- **Iterate further inside Office** — paste into Word and continue refining with the Office Add-in (`P4`).

---

## Artifacts vs Projects vs Memory — clearing the confusion

Three things that sound related and aren't:

- **An Artifact** is the output of a single conversation. It lives inside that conversation. It does not carry over to other conversations.
- **A Project** is a persistent workspace with knowledge files and instructions that every conversation inside the Project inherits. Artifacts produced inside a Project conversation live inside that conversation; the *Project setup* persists.
- **Memory** is a cross-conversation preference / fact store. It is not where Artifacts go.

If you want to keep an Artifact reusable, **save its content somewhere you control** (Word, your document store, a Project knowledge file). Artifacts are not a long-term filing system.

---

## Common use cases per role

| Team | High-value Artifact |
|---|---|
| Finance / Accounting | Monthly commentary draft; reconciliation narrative; board-pack section |
| Research | Earnings digest; thematic note; comparison table across companies |
| Marketing | Factsheet draft; pitch-copy variants; brand voice rewrite |
| Legal | Contract review checklist; redline summary table; memo skeleton |
| Client Services | DDQ response set; reporting-package narrative; multilingual reply |
| Sales | Prospect pre-meeting brief; tailored pitch outline; follow-up email |

In all six cases, the Artifact is the artifact you keep; the chat history is the working notes.

---

## Gotchas

- **Long Artifacts can be slow to update.** When iterating, ask Claude to revise only the specific section rather than rewriting the whole thing.
- **Don't lose the Artifact by closing the chat.** Artifacts live inside their conversation. If you delete the chat, the Artifact goes with it. Export anything you want to keep.
- **Artifacts inherit the conversation's data classification.** A factsheet draft produced inside a confidential conversation is still confidential.
- **The chat doesn't always show the latest Artifact version verbatim.** Always work from the Artifact pane, not the chat summary.

---

## Try it

Open `claude.ai`, attach any long document, and ask: "Produce a structured 1-page summary as an Artifact, with sections for: headline takeaways, key numbers (verify against the source), and three questions." Read the Artifact. Ask one revision. Export. Five minutes.

---

## Where to go next

- `projects.md` — Artifacts you find yourself producing weekly are signals you should set up a Project.
- `P1-claude-web.md` — Artifacts feature most prominently on the Web surface.
- `P4-claude-office-addin.md` — when the Artifact's natural home is Word/PPT/Excel.
