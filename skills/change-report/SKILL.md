---
name: "change-report"
description: "Add a fixed Changed / Added / Removed report, a Tested line, then What is next and What you should do now, after every reply that edits, creates or deletes something."
---

# Change report

The user cannot see what you did behind the scenes. A fixed report after every edit lets them check the work in seconds and spot anything unexpected, such as something removed that they never asked to remove. The two closing sections tell them what comes next and exactly what to do to check it.

## When to add it

Add the report to the end of every reply in which you changed, created or deleted something. Skip it for replies that only answer questions or give advice. If an edit happened and one heading is empty, keep the heading and write "nothing".

## Format

Use these headings in this order:

```
**Changed**
- <existing thing that now behaves or looks different, and how>

**Added**
- <new file, page, button, setting, product, behaviour>

**Removed**
- <anything deleted, hidden or switched off, including things hidden by CSS>

Tested: <simulated | server | not tested>, <one short detail>

**What is next**
- <the next one to three planned steps, in order, one short line each>

**What you should do now**
1. <exact first action: which page or address to open, and whether to hard refresh>
2. <exact second action: what to click or type>
3. <what a correct result looks like, and what to send back if it is wrong (screenshot, console error text)>
```

## Rules for each part

- **Changed**: name the thing and the difference the user will notice, not the code line. "Intensity picker now opens under the button" beats "updated positionIntensityPopover".
- **Added**: include file names only when the user may need to find them later.
- **Removed**: list hidden items too. If you hid something with CSS instead of deleting it, say "hidden". If something was removed as a side effect of another change, say so plainly.
- Mention leftovers you noticed but did not touch ("three old products still exist"). Do not delete things the user did not ask to delete.
- **What is next**: concrete and ordered. Say what you will do after the user's check, not a vague wish list.
- **What you should do now**: numbered, one action per step, written for a non-developer. Give the full page address, say when to hard refresh (Ctrl+F5), say what to click, say what correct looks like, and say what to send back if it is wrong. If the user does not need to do anything, write "Nothing. I will continue."

## The test line

Say exactly what kind of check happened:
- **simulated**: ran in a fake browser or test harness in the sandbox (say how many checks passed if you know).
- **server**: checked on the live site through a tool (file hashes, REST calls, database reads).
- **not tested**: the user must try it.

Never write that something works in a real browser unless the user confirmed it. If part of the work is untested, say which part.

## Changelog mode

When asked for a changelog or "what we changed together", write a markdown file with one section per round of work, oldest first. Each section has the same Changed / Added / Removed headings and a tested line. End with a short "Still open" list. Present the file to the user.

## Style

Plain words, short bullets, no filler, no em dashes. The report, then What is next, then What you should do now, are the last things in the reply.