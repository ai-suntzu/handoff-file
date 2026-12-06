---
name: handoff-file
description: Write a briefing file for a DIFFERENT session to read, usually one debugging a related problem or continuing work this session can't finish. Use when the user says "drop a handoff file", "write a handoff", "brief the next session", or "leave notes for another session". Not for saving your own state to resume later.
allowed-tools:
  - Write
---

# Handoff file

A handoff file exists to brief ONE session and then stop existing. It is not documentation. If it
should outlive the session that reads it, it isn't a handoff: put it in the project folder as a
real doc instead.

## Rule 1: first line is a self-delete instruction

Every handoff file opens with this block, before the title text, before anything:

```markdown
> **DELETE THIS FILE once you've read it.** It exists only to brief one session.
> `rm "<absolute path to this file>"`
> Do it at the start, right after reading, not at the end, or it gets forgotten.
```

Delete-at-start, not delete-when-done. A session that plans to clean up at the end forgets, and
the file rots in the folder as stale advice someone later mistakes for current.

Use a plain instruction. No scheduled task, no cleanup script, no self-deleting wrapper: those
leave a job running on the machine after the file is gone.

**Omit the block only if:**
- the user says to keep the file, OR
- it fails this test: *does anyone need this after the receiving session ends?* If yes, it's a
  document, not a handoff. Say so and write it as one, in the project folder, with no delete line.

Judging "keep it" is allowed. Silently dropping the line is not: if you omit it, say why in your
reply.

## Rule 2: lead with what the next session would get wrong

Not a chronology of what you did. The most valuable thing in a handoff is the assumption the next
session would otherwise make and waste hours on. Put that first, under its own heading, and say
plainly why it's wrong.

## Then, only what saves the next session work

- **What was already fixed**, so it isn't re-diagnosed.
- **Measured facts**: versions, IDs, paths, settings actually read off the machine. Mark them
  measured so nobody re-derives them.
- **Ranked leads**, cheapest first, each with its cost and how to undo it. Flag any lead that's a
  diagnostic test rather than a fix.
- **Gotchas** that already burned time this session, with the working command.
- **Pointer to the full record** (plan file, transcript) instead of copying it in.

Cut anything the next session can find in ten seconds itself.

## Where to put it

Alongside the work it concerns, named for the problem, not the date: `HANDOFF-<topic>.md`. Tell
the user the exact path and the one thing the file most needs to convey.
