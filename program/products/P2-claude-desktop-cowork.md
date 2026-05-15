# P2 — Claude Desktop & Cowork (agent mode)

> Product manual. The surface where Claude can see your local files and act on your machine. Read time: ~10 minutes.
>
> **Important.** Agent mode (Cowork) is more powerful than the web — and the safety rails are correspondingly higher. Read the "what agent mode can do" section before turning it on for the first time.

---

## What this surface adds beyond the web

The Desktop app does three things the browser cannot.

1. **Reads files on your computer directly** — no need to upload them; Claude reaches into the folder you point it at.
2. **Acts on your machine in agent mode** — opens files, edits files, runs allowed tools, executes multi-step tasks across a folder.
3. **Voice and ambient interaction** — talk to Claude rather than type, when that fits the moment.

For everything else — chat, attachments, Projects, Artifacts — Desktop and Web behave the same way. Your chats and Projects sync between the two.

---

## When to use Desktop vs Web

| Reach for Desktop when | Reach for Web when |
|---|---|
| The input lives in a folder on your laptop | You're on someone else's machine |
| You want Claude to take multi-step action across files | You want a quick, throwaway chat |
| You want voice interaction | You want to share the chat with a colleague |
| The task is a longer "do this for me" delegation | The task is a single Q&A round |

If you're not sure, start in the Web. Move to Desktop when you find yourself uploading or downloading the same files repeatedly.

---

## Installing — the IT-managed first run

`[awaiting IM Global Partners IT confirmation on the install flow]`

Typical pattern: install from a firm-managed software portal, sign in with your firm SSO, accept the data-handling notice. If Desktop is not yet available on your machine, contact IT — do not download from a non-firm source.

After install, sign in once. The app will remember your sign-in and sync with your Web account.

---

## The two modes

### Chat mode — the default

Looks and behaves like the Web. Same chat input, same model picker, same attachments. The only added power is the **Files** drawer — you can browse and attach files from your laptop without going through an upload dialog.

This mode has the same safety profile as the Web. Treat it as `claude.ai` with better file access.

### Cowork / agent mode — the action mode

You delegate a task and Claude does it. Examples of what this looks like:

- "Read every PDF in this folder and produce a one-page summary of each, saved next to the PDF."
- "Open last month's commentary draft, apply the same structure to this month's data, save as a new file."
- "Go through this folder of audit responses, redact any client names, and produce a redacted bundle."

Claude operates step by step, narrating what it is about to do. You see each step before it happens (in most cases) and can stop or redirect at any point.

**This is a real shift in working pattern.** You go from "Claude helps me draft" to "Claude does the draft while I do something else, and I review when it's done." That shift is the productivity unlock — and the safety question.

---

## The single rule for agent mode

> **Treat Claude's agent actions the same way you would treat a junior colleague's first attempt at the task.** Review what it did before treating any output as final. Always.

Three concrete habits:

1. **Read the action plan before approving.** Claude usually summarizes what it's about to do — "I will: (1) open these 6 files, (2) extract the headings, (3) write a summary to a new file." If the plan is wrong, stop it now.
2. **Sample the outputs.** If the agent has produced 30 files, open three at random and compare to source. Same for emails drafted, slides modified, redactions applied.
3. **Run on a copy first.** For irreversible operations (modifying many files, sending emails), point the agent at a copy of the folder until you trust the workflow.

---

## What agent mode can do — and the safety implications

Agent mode can, in different configurations:

- Read files in a folder you point it at.
- Create new files in a folder you point it at.
- Modify existing files in a folder you point it at.
- Open and use applications on your machine (within firm-allowed permissions).
- Call connectors (see `P5-features/files-and-connectors.md`).
- Browse the web (with web search).

It will not (in normal configuration):

- Access folders you have not granted it access to.
- Send email from your account without an explicit step you approve.
- Modify system files or anything outside the user-scoped permissions.
- Read documents from other applications that have not been granted to it.

**Audit trail.** Agent actions are logged. Behave accordingly. The pattern "I'll just let Claude do something I shouldn't and then tidy up" is auditable. Don't.

---

## Voice mode — when it earns its place

Talking to Claude is faster than typing for certain tasks. It is slower for almost everything else.

**Good use cases:** dictating a long unstructured brief while walking to a meeting; asking quick questions while your hands are on a slide; rough-drafting an email aloud, then polishing the transcript.

**Bad use cases:** anything with proper names, numbers, or specifics that voice will mis-transcribe; anything sensitive (voice transcripts are still data, see `F5`); anything in an open-plan office where the conversation can be overheard.

---

## Use cases per team

A starting menu. Full role-specific patterns live in each team's playbook.

| Team | Highest-value Desktop / Cowork use |
|---|---|
| Finance / Accounting | Drafting monthly commentary by pointing Claude at the prior-month draft + this-month numbers file, asking for a redraft in the same structure |
| Research | Pointing Claude at a folder of earnings transcripts + 10-Ks for a sector and asking for a synthesis |
| Marketing | Bulk-tightening a folder of social-post drafts in the firm voice (after a Project is set up); reviewing visual concepts saved locally |
| Legal | Producing first-pass review checklists across a folder of contracts (redacted, sample-checked) |
| Client Services | Drafting a batch of DDQ responses from an answer library, each saved to a per-prospect file |
| Sales | Generating pre-meeting briefs across a folder of prospect dossiers in one pass |

---

## What goes wrong, and how to fix it

| Symptom | Most likely cause | Fix |
|---|---|---|
| Agent does the wrong thing on file #1, then does it on files #2–30 | You approved the plan without reading; the agent did exactly what the plan said | Stop. Run on a copy. Re-prompt with sharper constraints. |
| Agent says it cannot access a folder | Permission not granted in the OS or in the app | Grant folder access in the app settings, or move the source folder to an allowed location. |
| Output files appear in the wrong place | Default output location is the source folder unless told otherwise | Specify the target folder explicitly in the prompt. |
| Voice mis-transcribes a fund name three times | Voice models, like all models, struggle with rare proper nouns | Switch to typed input for this kind of work. Or paste the canonical name in the chat first. |
| The agent loops or stalls | Plan was too vague, or the task is genuinely beyond it | Break the task into smaller chunks. Run one chunk; verify; do the next. |

---

## Compliance rails specific to Desktop

Everything in `F5-responsible-use.md` still applies. Three extra notes:

1. **Local file access broadens what Claude can see.** Be precise about which folder you grant access to. "Read everything on my laptop" is not what you mean.
2. **Agent-produced files inherit your data classification.** A summary of confidential documents is itself confidential. Save it in the right place from the start.
3. **Voice transcripts are data.** They sit in the conversation history. Treat them like text.

---

## Try it today

Pick **one** of these. Time-box to 20 minutes.

1. Open Desktop. Point Claude at a folder of two or three documents you already know well (your own old drafts, public PDFs, anything non-sensitive). Ask it to summarize each in one paragraph and save the summaries next to the sources. Inspect the results.
2. Pick a recurring "shuffle these files around" task in your week. Describe it to Claude in chat mode (without running it). Read Claude's proposed plan. Note what you would need to change in the plan before you'd let it run.

---

## Recall

1. What are the three capabilities Desktop adds beyond the Web?
2. What is the single rule for agent mode?
3. Name three concrete habits that operationalize that rule.
4. When does voice mode earn its place — and when does it not?

---

## Application assignment (within 48 hours)

Identify **one** recurring multi-file task in your week that you could reasonably delegate to agent mode. Write a 3-paragraph note: what the task is, what the plan would look like, what would need to be reviewed before treating the output as final. Bring this to your next session. We will pick one and run it together.

---

## Where to go next

- `P5-features/files-and-connectors.md` — the data sources agent mode can reach.
- `P5-features/projects.md` — Projects sync between Web and Desktop and dramatically improve agent output.
- `F5-responsible-use.md` — re-read the rails before your first agent run.
- Your role playbook — agent patterns specific to your work.
