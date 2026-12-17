# Security Policy

## Scope

Clear Answers Skills are **text-only** `SKILL.md` files. They contain no
scripts, no hooks, no executable code, and no dependencies. They make no
network calls and collect no data.

Security issues in scope for this repository:

- Skill text that could trick an AI assistant into unsafe behavior
  (for example, instructions that weaken safety checks, leak private data,
  or hide actions from the user).
- Malicious or deceptive content in any file in this repository.
- Links in this repository that point to harmful destinations.

Out of scope: vulnerabilities in the AI products that run these skills
(Claude, Codex, Cursor, and others). Report those to their vendors.

## Reporting a vulnerability

Please report privately first:

1. Preferred: use GitHub **private vulnerability reporting** on this
   repository — go to the **Security** tab and choose
   **Report a vulnerability**.
2. If that is unavailable, open an issue at
   https://github.com/tarekmedhat359-gif/clear-answers-skills/issues
   with the title `Security report` and a short description that contains
   no sensitive details. The maintainer will arrange a private channel.

Please include:

- Which file and which lines are affected.
- What unsafe behavior the text could cause.
- A short example, if you have one. Remove any private data first.

## What to expect

- Acknowledgement as soon as the maintainer sees the report.
- A fix, or a clear explanation if the report is not accepted.
- Credit in the fix commit if you want it.

Thank you for helping keep these skills safe to install.
