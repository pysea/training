# Memory

> Feature deep-dive. Cross-conversation, opt-in. The thing that lets Claude carry preferences across chats. Read time: ~5 minutes.

---

## What Memory is

By default, Claude does not remember things across conversations. Every new chat starts fresh.

Memory is an opt-in feature that lets you tell Claude things you want it to **carry forward** — across chats, across Projects, across days. It is small, opinionated, and review-able. You can see what Claude has remembered, edit it, and delete it.

Think of Memory as **the standing notes you would otherwise have to repeat in every chat.**

---

## The three things Memory is good for

### 1. Personal working preferences

"I prefer concise outputs." "I want headings in bold." "I always work in English."  "Default to British spelling." "When I ask for variants, give me five not three."

Things about how you like to work. Trivial individually, valuable cumulatively.

### 2. Recurring role context

"I work in Client Services at IM Global Partners, a Paris-based asset manager." "Most of my clients are French institutional fund-of-funds." "I draft mostly in English and translate to French."

Things about the shape of your job that change rarely.

### 3. Firm conventions that apply broadly

"At IM Global Partners, we never use the phrases 'best-in-class' or 'top-quartile' in marketing copy." "Our flagship strategy is called X." "Performance numbers always come from the official source, never from generation."

Firm-wide rules that you would otherwise have to restate.

---

## The three things Memory is NOT for

### 1. Client PII

No client names. No accounts. No contact details. Memory is persistent — putting PII in Memory means it sits there for every conversation. That is the opposite of the "redact before paste" rule.

### 2. MNPI or firm-confidential material

Same logic, sharper edge. Material that should not be in any single prompt should especially not be in persistent Memory.

### 3. Anything you'd be uncomfortable with a colleague seeing in a screenshot

The Memory store can be exported and audited (depending on the configuration). Treat the entries the way you would treat a sticky note on your monitor — visible.

---

## Setting it up

`[awaiting IM Global Partners confirmation that Memory is enabled in the firm's Claude configuration]`

Typical pattern: in your account settings on `claude.ai` or Desktop, enable Memory. From then on, Claude may occasionally propose to remember something ("Would you like me to remember that you prefer concise outputs?"). You accept, decline, or edit.

You can also add Memory entries directly: in settings, paste preferences as a list. Keep entries short and discrete — one fact or one rule per entry.

---

## Reviewing what Claude has remembered

This is the habit that keeps Memory healthy.

- **Open the Memory settings monthly** for a 60-second review.
- **Delete anything stale.** Roles change. Preferences evolve.
- **Edit anything wrong.** Claude may have remembered something with a tweak you didn't intend.
- **Confirm no PII / MNPI / confidential material is in there.** If you find any, delete immediately and (if material) flag to Compliance per the escalation playbook in `F5`.

---

## Memory vs Projects vs custom instructions — three layers

These three are often confused. Quick disambiguation:

- **Memory** is *about you*. Cross-conversation, cross-Project. "I prefer concise outputs."
- **Project custom instructions** are *about the task*. Scoped to a single Project. "Within this Project, always cite the page."
- **Conversation prompts** are *about this turn*. Scoped to a single chat. "For this specific email, use a warm register."

Use the narrowest layer that fits. Default to per-conversation. Promote to Project when it recurs. Promote to Memory only for genuinely cross-everything preferences.

---

## Gotchas

- **Memory does not equal knowledge.** Putting "I work in Research" in Memory does not make Claude factually expert in your sector. That's what Project knowledge files are for.
- **Memory can produce surprises.** A remembered preference may apply in a context where you didn't want it. If outputs are unexpectedly off, the first place to check is Memory.
- **Memory is not a long-term notebook.** Don't paste lists of facts into Memory hoping Claude will recall them as reference data. Use Project knowledge files for that.

---

## Try it

Open Memory settings. Add **two** entries:

1. One personal working preference. ("I prefer outputs in plain language, no marketing register.")
2. One role context line. ("I work at IM Global Partners, a Paris-based asset manager. My primary language is English.")

Open a fresh chat. Ask a generic drafting question that would normally need you to set context. Note whether the output reflects your Memory entries without you re-stating them.

---

## Where to go next

- `projects.md` — for task-scoped persistent context. Most of what people think they want from Memory actually belongs in a Project.
- `F5-responsible-use.md` — re-read before adding any firm-related content to Memory.
- Your role playbook — suggested Memory entries for your role.
