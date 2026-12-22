---
name: shortcuts
description: Personal shorthand for the agent. The owner types two letters and the agent does the whole instruction behind them. Use when they want to add, change, remove or see their shortcuts ("make rv a shortcut for...", "from now on xx means...", "my shortcuts"), or when they send a very short message that looks like an abbreviation you don't know.
---

# Shortcuts

A shortcut is a short word with a full instruction behind it. The owner types `rv` and you do "Review what we just changed and list only real problems".

## Where they live

In one block in the owner's personal instructions file, because that file is read in every session:
- Claude Code: `~/.claude/CLAUDE.md`
- Codex: `~/.codex/AGENTS.md`

Only this project: the `CLAUDE.md` or `AGENTS.md` in the project folder. Default is personal; ask only when the instruction clearly belongs to one project.

```
<!-- shortcuts:start -->
## My shortcuts
When my whole message is one of these words, do what's behind it. Text after the word is extra detail for that one time. The same word inside a normal sentence means nothing special. A shortcut never counts as approval for more than its own text says.

| I type | You do |
|---|---|
| rv | Review what we just changed. List only real problems, worst first. |
<!-- shortcuts:end -->
```

Read the file before you write. Change only what is between the two marks and leave every other line as it is. No file yet: make it with only this block. No marks yet: add the block at the end. Marks that are damaged or there twice: show it and ask.

## Add or change one

1. Take their words. Vague ("make it good"): write it out as an instruction that would work in a new session with no memory of this one, and show it.
2. Check the word:
   - already a shortcut: show the old meaning and ask before replacing it
   - a word they also send as an ordinary reply ("ok", "no", "go", "yes", "stop"): advise another one, since it would fire by accident
   - starts with `/`: that's a command, leave the slash off
3. Something that sends, publishes, pays or deletes: put "show me first, then wait for my yes" in the text, unless they say it may go straight through.
4. Never put a password or key in one. Name where it is kept.
5. Save, read the block back and answer in one line: "`rv` works from the next session on. Here I'll use it right away."

## Use one

- The whole message is the word, in capitals or not: do it. Don't explain what it stands for.
- Word plus text ("rv only the login page"): do it with that detail.
- Two shortcuts in a row ("rv cp"): do them in that order.
- A short message that isn't in the list: if the meaning is plain from the conversation, just answer. Otherwise ask once, "What does `xx` mean?", and offer to save the answer.

## Show, remove, suggest

- **"My shortcuts":** the table, nothing else. None yet: the starter list below.
- **Remove:** take out the row, say which one went.
- **Suggest:** when they ask, look for instructions they typed three times or more in this conversation, and offer at most three as shortcuts with a word for each. Save only what they pick.

## No shortcuts yet

Offer these, and save only what they pick:

| I type | You do |
|---|---|
| cp | Save where we are: what is done, what is open and what comes next, in the project's notes, so a new session can carry on. |
| st | Tell me where we stand in five lines or less: done, busy, waiting on me. |
| rv | Review what we just changed. List only real problems, worst first. |
| eli | Explain your last answer in plain words, with one example. |
| nx | Say what the best next step is and why, in two lines. Don't start it. |
