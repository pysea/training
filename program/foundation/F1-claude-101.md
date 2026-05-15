# F1 — Claude 101: How to Think About Claude

> Foundation module 1 of 5. Read time: ~12 minutes. Practice time: ~15 minutes the same day.

---

## What you'll be able to do after this

- Describe what Claude is in one sentence to a colleague who has never used it.
- Predict, before you start typing, whether Claude is likely to help with the task on your screen.
- Pick the right Claude surface (web, Desktop, Office add-in, Design) for that task.
- Name what Claude does *not* see — and why that matters for both privacy and output quality.

---

## The task this module sets you up for

It is Monday morning. A 3,000-word fund-manager letter has just landed in your inbox. The all-hands is Wednesday and your team lead has asked for a half-page summary plus three questions for the manager.

You open `claude.ai`. Now what?

That choice — what to type, where, in which model, with what context — is the whole game. The rest of this manual exists to make it easy.

---

## What Claude is, in one sentence

**Claude is a language model**: it reads what is in front of it and produces text that should plausibly follow.

That is the entire foundation. It has been trained extensively to be useful, to follow your instructions, and to refuse things it should refuse. But underneath every single output is one mechanism: "given what I have just read, what is the most likely useful next text?"

This single fact explains almost everything Claude does well and almost every way it can fail. Hold onto it.

---

## What Claude actually reads — exactly

For any given response, Claude sees:

- The chat history of **this conversation** (every message above the one you just sent).
- Any **files, images, or pasted text** you attached to this conversation.
- Any **Project knowledge** if you are inside a Project.
- Any **Memory items** if Memory is enabled and relevant.
- Any **search results** if web search is on and Claude decides to use it.

It does **not** see:

- Previous chats you have had with it (unless you copy them across or store them in Memory).
- Anything on your computer or in your inbox — unless you have attached it, opened it via the Desktop / Cowork agent, or wired up a connector.
- The live internet — unless web search is enabled on this conversation.
- Your colleagues' chats. Your data is yours.

This list matters for two reasons. First, **privacy**: Claude cannot leak something it never saw, but it can be made to see something it should not. Second, **output quality**: most "Claude got it wrong" complaints trace back to "I didn't give Claude what it needed to get it right."

---

## What Claude is good at — and what it is not

| Reliably good at | Not reliable at |
|---|---|
| Synthesizing and compressing long text | Doing arithmetic on numbers |
| Drafting in a consistent voice or register | Naming the *exact* date, price, or holding |
| Restructuring messy input into clean output | Citing real legal cases or regulatory references |
| Translating between languages | Predicting market or fund performance |
| Brainstorming and producing variants | Knowing today's news without web search |
| Reading documents and answering questions about them | Remembering your firm's policies until you load them |
| Critiquing and improving drafts | Acting on data it cannot see |

The right mental shortcut: **Claude is a fluent generalist colleague who has not yet read your specific file, has poor arithmetic, and sometimes invents plausible details.** The way you would work with that colleague is the way you should work with Claude.

---

## The four knobs you control

When Claude's output is not what you want, change one of these. They are listed in order of cost — try cheaper changes first.

1. **Context.** Did Claude have what it needed to do the job? (A 10-line task description with the source document attached beats a 200-line task description with no source.)
2. **Prompt.** Did you tell Claude what to do clearly, including what "good" looks like? (Covered in `F2-prompting-essentials.md`.)
3. **Model.** Are you using Haiku, Sonnet, or Opus? (Covered in `F3-choosing-the-right-model.md`.)
4. **Surface.** Are you in the right place — web, Desktop, Office add-in, Design? (Covered below and in the `products/` manuals.)

If you do not know which knob to turn, **turn Context first.** It is the cheapest fix and the most common cause of bad output.

---

## The four surfaces at IM Global Partners — and when to use each

All four are provisioned. You will use all four. They are not interchangeable.

### Claude on the web — `claude.ai`

Your default for: open-ended chats, document Q&A, ideas, brainstorming, drafting from scratch, anything where you'll iterate over multiple turns. Persistent across devices. Lives in a browser tab. Projects, Files, Artifacts, web search all live here.

Reach for it when: the task is conversational, you have time to iterate, or you want to share the conversation later.

### Claude Desktop (with Cowork / agent mode)

A desktop app that can see local files on your machine and, in agent mode, take actions across them. The interaction is similar to the web, but it can read into local files in a way the browser cannot.

Reach for it when: the input lives on your laptop, you want voice, or you want to delegate a longer multi-step task.

**Care.** Agent mode can read and change files on your machine. Review what it did before treating the result as final. Full coverage in `P2-claude-desktop-cowork.md`.

### Claude in Office (Word / PowerPoint / Excel add-in)

A side panel inside the Office app you are already in. It sees the document or slide or sheet you are looking at. You stay in your workflow; Claude comes to you.

Reach for it when: you are already editing the document and want help in place. This is the highest-leverage surface for most of this audience — most of your work happens in Office, and switching tabs to claude.ai is friction.

### Claude Design

A canvas for producing visual concepts — layouts, slide-level visuals, brand-aligned mockups. Heavier use in Marketing and Sales; useful occasionally elsewhere for one-off visualization.

Reach for it when: the output is supposed to *look* like something specific.

---

## Conversations, Projects, and Memory — three different things

Beginners confuse these. Five-minute clarity:

- **A conversation** is a single chat. Claude remembers everything in it but forgets it the moment you start a new one. Conversations are throwaway scratch space.
- **A Project** is a named workspace with persistent knowledge (files, instructions, custom behavior). Every conversation inside a Project inherits that knowledge. Projects are how you make Claude *yours* for a recurring task — your brand voice for Marketing, your style guide for Research, your DDQ library for Client Services.
- **Memory** is a separate, opt-in feature that lets Claude carry forward things you want it to remember across conversations and Projects ("I prefer concise outputs," "Our flagship strategy is called X").

The three layers stack: conversation context > Project knowledge > Memory. Use them in that order — start in a conversation, graduate to a Project when the same prompt is paying off twice, lean on Memory for the personal preferences that don't change.

Full details in `products/P5-features/projects.md` and `products/P5-features/memory.md`.

---

## A worked starting example

A research analyst pastes a 3,000-word transcript into a new chat and types:

> **Prompt v1.** `summarize this`

The output is a generic 4-bullet executive summary that misses the guidance change the company made halfway through the call. Not useful.

The analyst has identified the missing knob: **Context** — Claude didn't know what mattered. Same chat, same model, second attempt:

> **Prompt v2.** `Read the attached earnings-call transcript. Produce a 1-page digest organized by: (1) headline takeaways for portfolio managers, (2) any change in forward guidance with the exact quote and approximate timestamp, (3) three questions a sceptical PM would ask. If there is a guidance change, mark it clearly at the top.`

This time the digest leads with the guidance change, quotes the exact line, and gives three sharp questions. Total time elapsed: under three minutes.

Two prompts. The second one is the one that pays you back the rest of the year.

---

## Try this today — three starter tasks

Pick the one that fits your morning.

1. **Compress something.** Take any long document on your screen right now — an email thread, a memo, a report. Paste it into `claude.ai`. Ask Claude for a 5-sentence summary structured the way you would explain it verbally. Read the summary. Read the source. Note one thing Claude got right and one thing it missed.

2. **Restructure something.** Find a messy document — bullet points out of order, half-finished prose, an old draft. Paste it. Ask Claude to reorganize it into [headline / 3 sections / closing call to action] or whatever shape you need. Note how much of the rewrite you would keep.

3. **Brainstorm something.** Pick a real task you have this week — a subject line, a question to ask a prospect, three angles for a thematic note. Ask Claude for ten options. Read all ten. Notice which ones you would never have generated yourself.

Time-box each one to ten minutes. The point is not the output — it is the muscle memory.

---

## What you should not do yet

A short list. Each item has a full chapter coming, but you can avoid the common foot-guns from day one.

- **Do not paste client names, account numbers, or fund codes into prompts** without checking the redaction rules in `F5-responsible-use.md`.
- **Do not trust any number Claude produces.** Claude does not compute. Numbers come from the source system.
- **Do not assume Claude has memory across chats.** If you want continuity, use a Project or copy context across.
- **Do not send Claude's output to a client or counterparty without reading it.** Tone, factuality, and compliance are your responsibility. The four-check rubric is in `F4-evaluating-outputs.md`.

---

## Recall — test yourself without scrolling up

1. Name the single sentence that defines what Claude is.
2. Of the four knobs you control, which one should you try first when the output is bad — and why?
3. What is the difference between a conversation, a Project, and Memory?
4. Which Claude surface should you reach for first if the task lives inside a Word document you are already editing?
5. Name one thing Claude is reliably good at and one thing Claude is not reliable at.

If any of these are fuzzy, the answer is above. Find it before you move on.

---

## Application assignment (within 48 hours)

Pick one real task from your inbox or from your week ahead and complete it with Claude on `claude.ai`. Save the conversation. Bring two things to your next session:

- The single most useful sentence in Claude's response.
- The single most wrong-or-weak sentence in Claude's response, and what you think happened.

Two paragraphs total. Five minutes of writing. This is the bar.

---

## Where to go next

- `F2-prompting-essentials.md` — the highest-leverage chapter in this program. Read it next.
- `F3-choosing-the-right-model.md` — the 1-page decision tree.
- Your role playbook — the use cases that pay you back.

If anything in this chapter felt confusing, bring it to office hours. The thing that confuses you almost certainly confuses someone else and the answer belongs in v0.2 of this manual.
