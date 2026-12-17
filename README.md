<div align="center">

<img src="assets/banner.svg" alt="Clear Answers Skills" width="100%">

# Clear Answers Skills

**AI answers you can read in ten seconds, edits you can check in seconds,
projects that survive a new chat.**

### 🌍 Works with any AI assistant

Claude, ChatGPT, Gemini, Muse, Cursor, Codex, and any other AI.
These skills are plain-text instructions: paste them into any AI chat,
or install them where your tool supports skills. No Claude account needed.

[![License: MIT](https://img.shields.io/github/license/tarekmedhat359-gif/clear-answers-skills?color=16adb9)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/tarekmedhat359-gif/clear-answers-skills?color=2E006E)](https://github.com/tarekmedhat359-gif/clear-answers-skills/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/tarekmedhat359-gif/clear-answers-skills?color=1A6FA8)](https://github.com/tarekmedhat359-gif/clear-answers-skills/commits)
![Skills: 3](https://img.shields.io/badge/skills-3-16adb9)
![Text only](https://img.shields.io/badge/text--only-no%20scripts-2E006E)

[Install](#install) · [The skills](#the-three-skills) · [Before / after](#before--after) · [FAQ](#faq) · [Support](#support) · [License](#license)

</div>

AI assistants are smart, but their answers are often hard to use: walls of
text, vague summaries, silent edits, and projects that die when a chat gets
long. These three skills fix exactly that.

- **Answer first** — the conclusion is the first line, never buried.
- **Phone-first** — short headlines and tiny bullets fit one or two screens.
- **No silent edits** — every change is reported: changed, added, removed.
- **Proof, not promises** — a Tested line says what was actually checked.
- **No re-explaining** — handoff files carry your project into a new chat.
- **Safe by design** — plain text only. No scripts, no hooks, no data collection.

Built by **Tarek Medhat** from real daily work running a business with an AI
assistant. Every rule exists because its absence caused a real problem.

## ✨ The three skills

| 📱 easy-read-answers | 🧾 change-report | 🔁 session-handoff |
|---|---|---|
| **Problem:** five paragraphs, answer buried, no next step | **Problem:** AI edits your files and says only "Done!" | **Problem:** new chat knows nothing; you re-explain everything |
| **Result:** bold answer line, short headlines, tiny bullets, one next step | **Result:** fixed Changed / Added / Removed / Tested report after every edit | **Result:** handoff, changelog, and project-instruction files for the next chat |
| **Helps:** anyone reading on a phone or in a second language | **Helps:** anyone letting AI touch real files or a real website | **Helps:** anyone running a long project with an AI |

Install all three, or pick one. They work together, and each works alone.

## 🔄 Before / after

Same question, same facts. Without the skill:

> Good question, and I need to correct my wording: no page on your site says
> "please index me." I checked the audit detail again. Here is the exact
> situation... the mixed signal is something else: your sitemap is public and
> lists 9 pages... In practice, search engines obey the noindex tag, so your
> pages stay out of Google. This is not an emergency... Sorry for the unclear
> wording earlier.

With **easy-read-answers**:

> **No page says "index me." Your setting works.**
>
> **What is true**
> - Every page carries noindex. Correct.
> - Hidden pages also block indexing.
>
> **The mixed signal**
> - Your sitemap is public. It lists 9 pages.
> - Search engines still obey noindex.
>
> **Your next step**
> - Nothing now. Clean the sitemap before launch.

And after an edit, **change-report** replaces "Done! I cleaned up a few
things" with:

> **Changed** — Background ribbons now use brand colours.
> **Added** — New design file, 1440×1800, plus phone preview.
> **Removed** — Nothing.
> **Tested** — Rendered and checked at phone size.
> **What you should do now** — Approve, or name one change.

## 🚀 Install

**Any AI chat (ChatGPT, Gemini, Muse, Claude, and others)** — no install
needed. Open a skill file, copy its full text, and paste it into your chat
or your AI's custom instructions:

- [easy-read-answers](skills/easy-read-answers/SKILL.md)
- [change-report](skills/change-report/SKILL.md)
- [session-handoff](skills/session-handoff/SKILL.md)

Tell the AI: "Follow these rules in every reply." That is all.

**Coding agents and skill tools** — all three at once, for any agent that
reads `SKILL.md` (Claude Code, Codex, Cursor, and others):

```bash
npx skills add tarekmedhat359-gif/clear-answers-skills
```

One skill only:

```bash
npx skills add tarekmedhat359-gif/clear-answers-skills --skill easy-read-answers
```

<details>
<summary>More install options</summary>

**Claude Code plugin marketplace**

```text
/plugin marketplace add tarekmedhat359-gif/clear-answers-skills
/plugin install clear-answers-skills
```

**Manual** — copy any `skills/<name>/` folder into your agent's skills
directory, for example `~/.claude/skills/`.

**Claude app (.skill file)** — zip one skill folder so the zip contains
`<name>/SKILL.md`, rename it to `<name>.skill`, and upload it in the Claude
app skills settings.

**About the `.claude-plugin` folder** — that folder is only Claude's
marketplace install format. It is one optional way to install. The skills
themselves, in the `skills/` folder, are universal plain text and work with
any AI assistant.

</details>

## 🛠️ Usage

- **easy-read-answers** applies to every reply once installed.
- **change-report** applies after any reply that edits, creates, or deletes.
- **session-handoff** triggers when you ask for a handoff, a changelog,
  project instructions, or say the chat is getting long.

## ❓ FAQ

**Do these skills run code?**
No. Each skill is one plain-text `SKILL.md`. No scripts, no hooks, nothing to
audit beyond reading the file.

**Which AI assistants do they work with?**
Any of them: Claude, ChatGPT, Gemini, Muse, Cursor, Codex, and others.
Each skill is plain-text instructions. Paste the text into any AI chat or
custom instructions, or install it in tools that support skills. The
`.claude-plugin` folder is only Claude's optional install format — the
skills are not Claude-only.

**Can I install only one?**
Yes. Each skill works alone; together they cover answers, edits, and
continuity.

**Can I change the rules?**
Yes. MIT license. Edit your copy freely; improvements are welcome back via
[CONTRIBUTING.md](CONTRIBUTING.md).

**Why so strict about format?**
Because vague answers cost real time. A fixed shape makes missing information
visible instead of hiding it in prose.

## ❤️ Support

These skills are free and MIT-licensed. If they save you time, a star helps
other people find them.


## 🤝 Contributing

Improvements, real before/after examples, and fixes are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md),
and [SECURITY.md](SECURITY.md).

## 📜 License

<div align="center">

<img src="assets/banner.svg" alt="Clear Answers Skills" width="70%">

</div>

Copyright © 2026 Tarek Medhat. This project is [MIT](LICENSE) licensed.
Use them, change them, share them.

<div align="center">

Made with care by **Tarek Medhat** · [Back to top](#clear-answers-skills)

</div>
