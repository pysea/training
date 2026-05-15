# P4 — Claude in Office (Word / PowerPoint / Excel Add-in)

> Product manual. The single most useful Claude surface for this audience. Read time: ~15 minutes. Practice time: 20.

---

## Why this surface matters most for this audience

Most of your work happens inside Word, PowerPoint, and Excel. Switching to a browser tab to ask Claude something and then pasting back is friction — small per task, large over a week.

The Office Add-in puts Claude in a side panel inside the app you're already in. It sees the document, slide, or sheet you are looking at. It can read selections, draft into the document, and rewrite in place. You stay in your workflow; Claude comes to you.

If you only get fluent in one Claude surface from this program, make it this one.

---

## What you'll be able to do after this

- Install / confirm the add-in is running in Word, PowerPoint, and Excel.
- Use five repeatable patterns in Word, four in PowerPoint, four in Excel.
- Decide in 5 seconds whether to ask Claude in the pane vs switch to `claude.ai`.
- Apply the same compliance rails as everywhere else, without slowing down.

---

## Installing and the first-time hello

`[awaiting IM Global Partners IT confirmation on the deployment status]`

Typical pattern: the add-in is pushed to your Office installation by IT and appears as a Claude pane in Word, PowerPoint, and Excel. You sign in once with your firm SSO; the add-in remembers you.

If you do not see the Claude pane in your Office apps:

1. Check **Insert → Add-ins → My Add-ins** (or the firm equivalent) — the add-in may be available but not enabled.
2. If not present, contact IT — do not install from a non-firm source.

The first time you open the pane, sign in, accept the data-handling notice, and pick a default model.

---

## The pane — what it sees and what it doesn't

The Claude pane in Office sees:

- The **document, slide, or sheet currently open** in the active window.
- Any **selection** you have highlighted (Claude can be asked to act only on the selection).
- Anything you **paste into the pane** directly.

The pane does **not** see:

- Other documents you have open in other windows.
- Your inbox, OneDrive, SharePoint, or any other tool — unless you explicitly attach or paste from them.
- The internet, unless web search is enabled in the pane.

This matters for both quality (Claude can only act on what it sees) and compliance (Claude can only expose what it sees).

---

## When to use the pane vs `claude.ai`

| Reach for the pane when | Reach for `claude.ai` when |
|---|---|
| The work is happening in the open document | The work is conversational research |
| You want changes applied in place | You want a throwaway exploration |
| You want Claude to act on a selection | You need to attach 3+ source documents |
| Speed and minimal context-switching matter | You want to share or save the conversation |

Rule of thumb: if the next thing you would do with Claude's output is paste it back into the open document, use the pane. If you would not, use the web.

---

## In Word — five patterns

### Word pattern 1 — Draft from a brief

Select nothing. In the pane, paste a short brief and ask Claude to draft in place. Example: "Draft a 200-word internal note explaining [topic] to non-finance colleagues. Use plain language, sober register, three short paragraphs."

Use for: monthly commentary, internal updates, fund-manager messages, board-pack narrative sections.

### Word pattern 2 — Tighten a selection

Select a paragraph or several. Ask the pane: "Rewrite the selection. Same content, tighter, ≤ 30% shorter. Keep the closing sentence." Claude proposes the rewrite; you accept or refine.

Use for: any draft that is too long.

### Word pattern 3 — Restructure a document

With the document open and nothing selected: "Suggest a clearer structure for this note. Audience: [X]. Goal: [Y]. Propose new section headings and a 1-line summary per section. Do not rewrite the prose yet."

Iterate on the structure first, then have Claude (or you) rewrite section by section. Restructure before rewrite — it saves time.

### Word pattern 4 — Translate in place

Select the passage. "Translate the selection to French. Audience: institutional client. Register: formal vouvoiement. Preserve in their canonical French form: [list any regulated terms]. Flag in brackets any phrase you are uncertain about."

Use for: client communications, marketing copy translation, multilingual reporting. Verification by a native speaker still required for anything client-bound.

### Word pattern 5 — Review against a checklist

Paste a review checklist into the pane. "Review the document against this checklist. For each item, mark [PASS / FAIL / N/A] and quote the relevant passage."

Use for: Compliance pre-clearance prep (own work, before sending to Compliance); Legal contract-checklist first passes; Marketing self-review.

---

## In PowerPoint — four patterns

### PPT pattern 1 — Draft a deck from a brief

In a new deck or an existing template, ask the pane: "Draft a 10-slide deck on [topic]. Audience: [X]. Use one idea per slide. Provide a title and 3–5 bullet points per slide. Suggest a visual idea for each slide as a [Notes] entry."

Claude produces the structure; you flesh it out. Far faster than the blank-deck stare.

### PPT pattern 2 — Rewrite a slide

Click on a slide. Ask the pane: "Rewrite this slide. Same message, fewer words. Reduce bullets to 3. Change the tone from [current] to [target]."

Use for: tightening existing decks, adapting to a new audience, reducing visual noise.

### PPT pattern 3 — Generate speaker notes

Select a slide. "Write speaker notes for this slide. ~60 seconds of speech. Conversational. End with the transition into the next slide."

Use for: prep before client meetings, internal presentations, conference talks.

### PPT pattern 4 — Restructure a deck

With the deck open: "Suggest a clearer narrative arc for this deck. Audience: [X]. Goal: [Y]. Output: the new slide order, with 1-line justification per change."

Use for: existing decks that have grown over time and lost their thread.

---

## In Excel — four patterns

A note up front: **Claude does not compute reliably**. Excel formulas compute; Claude writes about them. Use Claude in Excel for *what to do with the data* — formula assistance, narrative explanations, structure suggestions — not as a substitute calculator.

### Excel pattern 1 — Formula assistance

Select a cell or describe what you want. "I have [data structure] in columns A:E. I want a formula in column F that returns [result]. Use standard Excel functions, no VBA."

Claude proposes a formula. You paste, test on a couple of rows, verify the math. Iterate if wrong.

### Excel pattern 2 — Explain a formula

Select a cell with a formula you inherited and don't understand. Ask the pane: "Explain this formula in plain language. What does each part do? What edge cases would break it?"

Use for: inherited workbooks, audit trails, training colleagues.

### Excel pattern 3 — Range analysis

Select a range. "Look at the selected range. Describe the structure, the apparent unit (currency, percent, count), and three things a financial analyst would check before trusting it."

Use for: receiving a workbook from a colleague, reviewing data quality, picking up a new file.

### Excel pattern 4 — Narrative on a pivot or summary

Select a pivot table or summary range. "Write a 3-paragraph narrative explaining the headline pattern in this pivot. Audience: [X]. Highlight: top driver, biggest surprise, one open question for the team."

Use for: turning a pivot into a board-pack page, explaining a variance, drafting management commentary.

---

## Compliance rails specific to in-document work

Everything in `F5-responsible-use.md` still applies. Three notes specific to the pane:

1. **The pane reads the open document.** If the document contains client identifiers, MNPI, or other "never paste" material, the pane has now seen it. Decide what is open in your Office window with that in mind.
2. **Track changes is your friend.** When Claude rewrites in place, you may want to see the diff. Turn on track changes before asking for an in-place rewrite, so you can review what changed.
3. **Save versions before bulk operations.** If you are about to ask Claude to restructure or translate a whole document, save a copy first. Easy undo.

---

## Try it today — one per app, ten minutes each

### Word

Open any document you wrote in the last two weeks. Use Word pattern 2 (tighten selection) on its weakest paragraph. Note what changed and what you would push back on.

### PowerPoint

Take one slide from a recent deck that has too many bullets. Use PPT pattern 2 (rewrite a slide). Compare the two side by side.

### Excel

Open a workbook with a formula you've inherited. Use Excel pattern 2 (explain a formula). Verify the explanation against the actual behavior.

---

## What goes wrong, and how to fix it

| Symptom | Most likely cause | Fix |
|---|---|---|
| Pane is missing in one Office app | Add-in not enabled in that app | Insert → Add-ins → My Add-ins → enable Claude. If not present, contact IT. |
| Claude proposes a formula that returns `#NAME?` | Function syntax incorrect for your Excel locale (FR vs EN) | State your Excel locale in the prompt: "I use the English Excel function names." Or correct the function names yourself. |
| Translation in Word changed regulated phrases | Default behavior; Claude does not know your firm's canonical phrasing | Add canonical forms to the prompt; Compliance reviews regardless. |
| In-place rewrite removed something you wanted to keep | No constraint stated | Re-prompt with: "Keep [specific sentence/paragraph] exactly as is." |
| Output is good in Word but generic in PowerPoint | Brief was for Word; PPT needs more visual / structural guidance | Add slide constraints to PPT prompts: "1 idea per slide, ≤ 12 words per bullet, suggest a visual idea." |
| Pane appears to hang | Long document or network issue | Reduce scope — ask Claude to work on a selection rather than the whole document. |

---

## Recall

1. When should you use the pane vs `claude.ai`?
2. What does the Claude pane see — and what doesn't it see?
3. Why should you restructure a document before rewriting it section by section?
4. Why should you treat Claude as "writes about numbers" rather than "computes numbers" in Excel?
5. What is the one habit to adopt before bulk in-place rewrites?

---

## Application assignment (within 48 hours)

Pick **one** recurring document you produce — a monthly factsheet draft (Marketing), a board-pack narrative section (Finance), a research-note section (Research), an RFP response (Client Services), a meeting brief (Sales), a memo skeleton (Legal). Use **at least two patterns** from this manual on it. Keep the original and the edited version. Bring both to your next session.

---

## Where to go next

- `P5-features/artifacts.md` — when the pane spawns a side artifact for longer outputs.
- `P5-features/projects.md` — Projects' content flows into pane conversations and dramatically improves quality.
- `F4-evaluating-outputs.md` — the rubric applies just as strictly to in-pane output.
- `F5-responsible-use.md` — re-read before using the pane on anything client-related.
- Your role playbook — patterns specific to your work.
