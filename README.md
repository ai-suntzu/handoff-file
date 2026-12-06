<p align="center"><img src="assets/social-preview.png" alt="handoff-file: A briefing file for a different session: it says what the next session would get wrong, then tells the reader to delete it." width="100%"></p>

# handoff-file

**A briefing file for a different session: it says what the next session would get wrong, then tells the reader to delete it.**

A Claude Code skill for handing work to another session. A handoff file exists to brief one session and then stop existing, so it is not documentation. Two rules shape it: the first line is a delete-it-now instruction (delete at the start, not the end, because nobody remembers at the end), and the first section is what the next session would otherwise get wrong, not a diary of what you did.

## Install (Claude Code)

Copy the file into your skills directory. Claude Code loads it by its description, so you can also call it by name.

```bash
# all projects
mkdir -p ~/.claude/skills/handoff-file
cp SKILL.md ~/.claude/skills/handoff-file/SKILL.md

# one project only
mkdir -p .claude/skills/handoff-file
cp SKILL.md .claude/skills/handoff-file/SKILL.md
```

On Windows PowerShell: `New-Item -ItemType Directory -Force $HOME\.claude\skills\handoff-file`, then copy `SKILL.md` into it. Restart Claude Code, then run `/handoff-file` or describe the situation in the skill's description.

## What goes in the file

1. A delete-this-file block at the very top.
2. What the next session would get wrong, and why.
3. What is already fixed, so it is not re-diagnosed.
4. Measured facts (versions, IDs, paths read off the machine), marked as measured.
5. Ranked leads, cheapest first, each with cost and how to undo it.
6. Gotchas that already burned time, with the working command.
7. A pointer to the full record instead of a copy.

## Before and after

**Without the skill**

> A handoff note reads like a diary: "First I looked at the logs, then I tried restarting, then..." The next session repeats the same wrong guess, and the note sits in the folder for months as stale advice.

**With the skill**

> HANDOFF-login-timeout.md opens with `DELETE THIS FILE once you've read it`, then "Do not suspect the database: it was measured healthy (latency 4 ms). The timeout is in the proxy." Three ranked leads follow, each with its undo. The next session starts at the right place and removes the file.

## Why Sun Tzu?

> "We are not fit to lead an army on the march unless we are familiar with the face of the country—its mountains and forests, its pitfalls and precipices, its marshes and swamps."
> Sun Tzu, *The Art of War*, ch. VII, "Maneuvering" (Lionel Giles translation, 1910)

A good briefing tells the next commander what the ground really is. It leaves out the story of how you marched.

## Topics

`claude-code`, `claude-skills`, `ai-agents`, `agent-skills`, `handoff`, `context-management`, `sun-tzu`

## More from AI Suntzu

- [open-firecrawl](https://github.com/ai-suntzu/open-firecrawl): a self-hosted web scraper and search server, built so agents stop burning API credits.
- [agentic-crew](https://github.com/ai-suntzu/agentic-crew): the LLM Council with hands, tools and work zones: plan, build and review as separate steps.

## License

MIT. See [LICENSE](LICENSE).
