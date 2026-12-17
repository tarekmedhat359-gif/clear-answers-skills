---
name: session-handoff
description: Produce the files needed to continue a long project in a new chat. Creates a handoff markdown (project state, file map, decisions, open items), a changelog of what was changed together, and project instructions the user can paste into a Claude project. Use this whenever the user asks for a handoff, summary file, "md file to continue in a new chat", changelog of the session, project instructions, or says the chat is getting long or they want to start fresh.
---

# Session handoff

A new chat knows nothing. These files carry the state, the rules and the history so work resumes without re-explaining.

## Decide which file the user means

Users mix these up. Pick by their words, and if unclear produce the likely one and name the others:
- **Handoff**: state of the project now (what exists, where, how it works, what is open).
- **Changelog**: what changed, round by round.
- **Project instructions**: standing rules to paste into the project settings.

## Handoff file

Sections, in this order:
1. Standing rules for working with the user (report format, tone, tool rules such as what to do if a tool stops).
2. The project in one paragraph.
3. Environment facts (URLs, theme, plugins, key settings, anything switched on or off).
4. File map: each important file with one line on its job, plus backup naming and cache-version names.
5. Behaviour and design decisions already made (so they are not reopened).
6. Data: what is stored where, and what is not stored anywhere yet.
7. How changes are deployed and tested.
8. Open items, risks and unconfirmed assumptions.
9. First steps for the next chat.

Keep it factual and verifiable. Mark guesses as guesses. Do not include secrets or passwords.

## Changelog file

Use the change-report format per round (Changed, Added, Removed, tested). Oldest round first. Include known issues found later, files that have backups, and a "Still open" list.

## Project instructions file

Write it as instructions to the assistant: role, what exists, mandatory reply format, working rules (back up, exact-match edits, test behaviour, no deleting without being asked, honesty about limits), tool rules, writing style, and the design rules already decided. Keep it under about 600 words so it stays readable.

## Delivery

Create the markdown files, present them, and add a short note of what each file is for. Check the real current state (files, settings) before writing facts you only remember.
