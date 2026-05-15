# P1 — Claude on the Web

> Product manual. The default surface. Where most learners will spend most of their time. Read time: ~10 minutes. Practice time: 15.

---

## What this surface is for

`claude.ai` is the open-ended, browser-based home for Claude. Reach for it when:

- The task is conversational and you want to iterate over several turns.
- You need to bring a few documents into the conversation as attachments.
- You want to save the conversation, share it, or come back to it later.
- You are using a Project, an Artifact, or web search.
- You are on someone else's computer (it works in any browser).

If you are already inside Word, PowerPoint, or Excel, use the Office Add-in instead (`P4`). If you are working with files on your laptop or want agent actions, use Desktop (`P2`).

---

## The interface in 60 seconds

Five things on the screen. Learn them once.

1. **The chat area.** Where you type and where Claude replies.
2. **The model picker.** Top of the chat. Default Sonnet. Switch per the decision tree in `F3`.
3. **The attachment button.** Beside the input box. Drag-and-drop also works. Supports PDFs, Word docs, images, plain text, spreadsheets — most things your week generates.
4. **The sidebar.** Lists your recent chats and your Projects. Hover any chat to rename, archive, or delete.
5. **The "new" button.** Top of the sidebar. Starts a fresh conversation. Use it often — fresh chats are cheap; long polluted chats are expensive.

You do not need to learn anything else before you start. The other features (web search, Artifacts, voice) reveal themselves contextually.

---

## Five things every learner does on the web

These five tasks together cover ~80% of `claude.ai` use. If you can do them, you are productive here.

### 1. Start a chat with attached source

Drag the source document into the chat. Type the prompt (use a Pattern A/B/C/D from `F2`). Hit send. Claude reads the attachment and responds.

The single most common rookie mistake: typing the question first, then attaching. Always attach first, then write the prompt referring to "the attached document." It saves Claude (and you) from re-asking what you meant.

### 2. Recognize and work with an Artifact

When Claude produces a long structured output — a multi-page draft, a table, a deck outline — it often opens on the right as an **Artifact**. The Artifact panel is editable, exportable, and can be revised by asking Claude in the chat.

Full coverage in `products/P5-features/artifacts.md`. For now: when you see one, treat it as the "real output" — the chat is for instructions, the Artifact is for the work product.

### 3. Save a recurring workflow as a Project

If you have used the same prompt structure twice, you are about to use it a third time. Promote it to a Project.

Three minutes of setup; weeks of payoff. See `products/P5-features/projects.md`.

### 4. Turn on web search when it matters

For any task where today's information matters — recent news on a prospect, a regulator's latest publication, a peer's earnings — enable web search on the conversation. Claude will fetch and cite.

Default off; turn on per task. Without it, Claude is working from training data that has a knowledge cutoff and does not know about anything since then.

### 5. Share or export a conversation

Three useful exits from a chat:

- **Copy the response.** Click the copy icon on the message. Pastes as Markdown into Word, Slack, email.
- **Share a link.** Top right of the chat. Generates a read-only URL of the conversation — useful for handing over context to a colleague.
- **Export.** Some plans allow exporting the conversation history. Use sparingly; conversations should not become an alternative document store.

---

## Working with attachments — practical notes

- **One attachment per turn is usually best.** Multiple attachments work, but Claude reads them all every turn — context grows fast and the output may drift.
- **PDFs are first-class.** You can ask "what is on page 14" and Claude will look.
- **Spreadsheets are read structurally.** Claude sees the cells and values; it does *not* run formulas. Treat results as a read, not as a recalculation.
- **Images are read.** Useful for charts you cannot easily transcribe ("describe what this chart is showing") and for layouts ("read the text on this slide").
- **Long documents.** If the document is genuinely long (≥80 pages), switch to Opus with the long-context option (`F3`).

---

## Web search — when to turn it on

Default off. Turn it on when:

- The task involves recent news, prices, regulatory updates, or company announcements.
- You are doing prospect research (Sales) or peer scanning (Research / Marketing).
- A prior answer was clearly out of date.

Leave it off when:

- You have provided the source document yourself.
- You want fully deterministic, attached-source-only behavior (Pattern C in `F2`).
- The task is generation or restructuring rather than research.

When web search is on, Claude will cite the URLs it used. Spot-check at least one citation per response — search results are also subject to factuality issues (page might say something different than the snippet, page might be from a content farm).

---

## Three small workflow tips that compound

1. **Use "/" or `@` to reference a Project or file** (when available in your version). It is faster than navigating.
2. **Rename chats as you go.** Sidebar fills with "Untitled chat" otherwise, and you will not find anything in two weeks.
3. **Archive a chat instead of deleting it** if it might be useful again. Deleted is gone; archived is just hidden.

---

## What goes wrong, and how to fix it

| Symptom | Most likely cause | Fix |
|---|---|---|
| Output got cut off mid-sentence | Long response hit a length limit, or the network blipped | Ask "continue from where you stopped." Or ask for a shorter version. |
| Attachment "failed to upload" | File is too large or the format is not supported | Save as PDF or split into chunks. |
| Claude says "I cannot access [thing]" | Claude does not have that surface enabled in this conversation | Confirm web search is on, or attach the source explicitly. |
| Claude gave a generic answer when you wanted a specific one | Missing Context, no attachment | Re-prompt with the source attached. (See `F2`.) |
| You ran out of message quota for the day | Heavy usage day on a constrained plan | Switch to a lighter model (Haiku) for less demanding tasks; check with IT if quota issues recur. |
| The conversation became a 40-turn mess | Source drift; Claude is confused by its own outputs | Open a new chat with the original source and a clean prompt. |

---

## Try it today

Pick **two** of the following. Time-box each to ten minutes. The point is the muscle memory, not the result.

1. Open `claude.ai`. Attach any document on your desktop. Ask one Pattern A (compression) question from `F2`. Read the output. Note one improvement you would make to your prompt.
2. Find an old chat in the sidebar. Read it. Decide whether it should become a Project (does a similar task recur?). If yes, set up the Project.
3. Turn on web search. Ask Claude one question about a company in your prospect list (Sales) or in your coverage (Research). Read the cited URLs. Verify one citation.

---

## Recall

1. When should you reach for `claude.ai` instead of the Office add-in or Desktop?
2. What is the single most common mistake when working with an attachment?
3. When should web search be on, and when should it be off?
4. What is the right move when a conversation has reached 40 turns and is drifting?

---

## Application assignment (within 48 hours)

Set up **one** Project on `claude.ai` for a task you do recurrently. Load the Project with at least one knowledge file and one set of standing instructions. Use it once on a real piece of work. Bring the Project name and the first output to your next session.

---

## Where to go next

- `P5-features/artifacts.md` — the side-canvas for substantive outputs.
- `P5-features/projects.md` — the biggest single multiplier on `claude.ai`.
- `P4-claude-office-addin.md` — when the work is happening inside Word / PPT / Excel.
- Your role playbook — patterns applied to your work.
