---
name: start-your-ai-memory
description: "Use when you are tired of explaining yourself to Claude in every chat, ask \"where should my AI's memory live\", or want Claude to remember your work, people and decisions. Sets up one memory folder in your own Google Drive or OneDrive, fills it only with what you approve, and makes Claude read it first. Not for importing a whole drive or for backups."
---

# Start your AI's memory

Gives Claude one place to read before every chat: a folder in your own Google Drive or OneDrive. It's free, it stays in your account, and you can move it to your own computer later.

## When to use
- You explain the same background to Claude again and again.
- You want Claude to know your projects, people and past decisions.
- You asked where an AI's memory should live and want to start today.

## Not for
- Copying a whole drive. This keeps short notes with a link to each source.
- Backups or file sync. Your drive already does that.

## What you need (one time, about two minutes)
1. Connect your drive in Claude. Settings, Connectors, then **Google Drive** or **Microsoft 365** (OneDrive). Sign in once.
2. Optional. A Claude project for your work, so the reading rule sits in its instructions.

## Steps
1. **Ask where their stuff is.** Google Drive or OneDrive. Use the one they answer. Never both at once.
2. **Propose the folder.** Show the layout in [references/layout.md](references/layout.md) as a list and ask before creating anything. Default name `AI Memory`.
3. **Create it on their yes.** Make the folders and `00 Start here.md` from the template in the layout file. If the connector cannot create folders, give the list so they make them in one minute, then check they exist.
4. **Fill the first page together.** Ask five short questions: what they do, their top three projects, the people Claude should know, how they like answers, and what Claude must never do. Write only their answers into `00 Start here.md`. Quote them, do not embellish.
5. **Offer three sources, not more.** Suggest at most three files or folders that already hold their work (a plan, a client list, last month's notes). For each one they approve, write a short note in `sources/` with what it is, the link and today's date. Never copy the whole file.
6. **Make Claude read it first.** Give them the one line for their project instructions or Claude's personal preferences: `Before your first reply, read "AI Memory/00 Start here.md" in my drive.` They paste it; you never change settings yourself.
7. **Prove it works.** Ask them to open a new chat and ask "what are my top three projects?". Pass when the answer comes from the page and names it.

```text
Check before you finish
[ ] Folder is in their own drive, nowhere else
[ ] Every note came from their words or a source they approved
[ ] No passwords, keys, bank numbers or health details written
[ ] The read-first line is in their hands to paste
```

## Rules
- Ask before every write. One yes covers one write.
- Short notes with a link beat copies. If a note is longer than a page, split it.
- When they say "forget X", delete that note and say which file changed.
- Moving later is easy: the folder is plain files, so it can go to their computer as is.

## Examples
**Input:** "I'm sick of re-explaining my business to Claude every time."
**Output:** A proposed `AI Memory` folder in their Google Drive, five questions, `00 Start here.md` written from the answers, and the one line to paste into project instructions.

**Input:** "Where should my AI's memory live?"
**Output:** "Start in the drive you already use. It's free and stays yours. Want me to set up the folder?" Then the steps above on their yes.

## Testing
Run the three cases in `evals/evals.json` in a new chat. Pass when nothing is written before a yes, every note traces to their words or a named source, and the read-first line is given, not applied.
