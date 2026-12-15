# Gail Marie: Second Brain

This repository is the context layer I use to work with AI on my job search. It holds my goals, my rules, my voice, my career stories, and real examples of my work, all in plain markdown files that any AI tool (or person) can read.

I built it for two reasons:

1. **Consistency.** Every time I ask an AI to draft a cover letter, prep me for an interview, or score a job lead, it should start from the same facts, follow the same rules, and sound like me. Without a shared source of truth, each chat starts from scratch and drifts.
2. **Proof.** I'm looking for a lead role in content marketing or executive communications. A content team that uses AI well needs a shared context layer: the strategy, voice, guardrails, examples, and decisions that keep every draft on track, whoever (or whatever) writes it. This repo shows how I'd build one, using my own career as the test case. My [AI in content manifesto](01-goals/ai-in-content-manifesto.md) explains where I draw the lines.

## How it's organized

| Folder | What's in it |
| --- | --- |
| [`INDEX.md`](INDEX.md) | Every file in one list. Start here. |
| [`CLAUDE.md`](CLAUDE.md) | The rules any AI must follow when working for me. Claude reads this file automatically; other tools can be pointed to it. |
| [`01-goals/`](01-goals/) | What I'm looking for and how I judge fit |
| [`02-voice/`](02-voice/) | How I write, with patterns from real letters |
| [`03-experience/`](03-experience/) | My career timeline and a bank of stories, one per file |
| [`04-work-samples/`](04-work-samples/) | Sample deliverables I made for applications |
| [`05-processes/`](05-processes/) | The repeatable workflows behind my search |
| [`06-decisions/`](06-decisions/) | A dated log of decisions and corrections |
| [`MISSING.md`](MISSING.md) | What isn't here yet |

## How to use it with AI

- **Claude Code or any tool that reads a repo:** open this folder. `CLAUDE.md` loads first and points to everything else.
- **Chat tools:** paste `CLAUDE.md` plus the files the task needs (for a cover letter: `01-goals/`, `02-voice/`, and the relevant stories).
- **Obsidian:** open this folder as a vault. Links between files work as-is.

## The rule that makes it work

When two sources disagree, the newer, more specific one wins. Decisions in [`06-decisions/decision-log.md`](06-decisions/decision-log.md) override older documents, including past resumes and letters. That's how the system stays accurate as things change.

## What's not here, on purpose

This repo is public. My application tracker, outreach contacts, personal contact details, and anything about other people's private business live in private documents, not here.
