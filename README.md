# Clear Answers Skills

**Three small skills that fix how your AI assistant talks to you.**

AI assistants are smart, but their answers are often hard to use: walls of text, vague summaries, silent edits, and projects that die when a chat gets long. These three skills fix exactly that. Each one is a single `SKILL.md` file. No scripts, no hooks, no dependencies.

Built by **Tarek Medhat** from real daily work running a business with an AI assistant. Every rule below exists because its absence caused a real problem.

| Skill | Problem it fixes | What changes |
|---|---|---|
| **easy-read-answers** | Long answers you skim and lose the point of | One bold answer line, short headlines, tiny bullets, one next step. Fits one or two phone screens |
| **change-report** | The AI edits your files or website and you cannot see what it did | A fixed Changed / Added / Removed report after every edit, so you check the work in seconds |
| **session-handoff** | A long chat ends and the next chat knows nothing | Handoff, changelog, and project-instruction files, so work continues without re-explaining |

Install all three, or pick one. They work together, and each one also works alone.

---

## 1. easy-read-answers

**The problem.** You ask a simple question. You get five paragraphs. The answer is buried in the middle, wrapped in filler, and you still do not know what to do next. On a phone, it is worse.

**The fix.** Every reply follows one shape:

1. **Answer line.** One bold sentence at the top. The conclusion.
2. **Short headlines.** Two to four words each, maximum five.
3. **Tiny bullets.** One idea per bullet, plain words.
4. **Your next step.** Exactly one action, at the end.

**Before** — same question, same facts, no skill:

> Good question, and I need to correct my wording: no page on your site says "please index me." I checked the audit detail again. Here is the exact situation: your WordPress setting "discourage search engines" is ON, and every checked page carries a noindex tag. That part is working exactly as you set it. The mixed signal is something else: your sitemap is public and lists 9 pages for search engines to discover... In practice, search engines obey the noindex tag, so your pages stay out of Google. This is not an emergency... Sorry for the unclear wording earlier.

**After** — with easy-read-answers:

> **No page says "index me." Your setting works.**
>
> **What is true**
> - Every page carries noindex. Correct.
> - Hidden pages also block indexing.
>
> **The mixed signal**
> - Your sitemap is public.
> - It lists 9 pages for search engines.
> - Search engines still obey noindex.
>
> **Your next step**
> - Nothing now. Clean the sitemap before launch.

Same facts. Ten seconds to read instead of a minute. Nothing important lost.

**Who it helps:** anyone who reads AI answers on a phone, works in a second language, or simply wants the point first.

## 2. change-report

**The problem.** You let an AI edit your website, your documents, or your code. It replies "Done!" You cannot see what it changed, what it added, or — the dangerous one — what it removed that you never asked it to remove.

**The fix.** After every reply that edits, creates, or deletes something, the assistant must end with this fixed report:

```text
**Changed**
- <existing thing that now behaves or looks different, and how>

**Added**
- <new thing that did not exist before>

**Removed**
- <anything deleted, hidden, or switched off>

**Tested**
- <what was checked, and the result>

**What is next**
- <the next step in the work>

**What you should do now**
- <exactly one action for you>
```

Empty sections stay and say "nothing", so silence can never hide a change.

**Before:**

> Done! I updated the design and cleaned up a few things. Let me know what you think.

Cleaned up what? Removed what? Tested how? You have to ask, or go check everything yourself.

**After:**

> **Changed**
> - Background ribbons now use brand colours.
>
> **Added**
> - New design file, 1440×1800, plus phone preview.
>
> **Removed**
> - Nothing.
>
> **Tested**
> - Rendered and checked at phone size. All text readable.
>
> **What is next**
> - Your approval, then the other formats.
>
> **What you should do now**
> - Open the preview and approve or name one change.

You check the work in seconds and spot anything unexpected immediately.

**Who it helps:** anyone who lets an AI touch real files, a real website, or real money-adjacent work — and wants proof, not promises.

## 3. session-handoff

**The problem.** You build a project with an AI over days or weeks. The chat gets long, slow, or full. You start a new chat — and it knows nothing. You re-explain the project, the rules, the decisions, and the mistakes, every single time.

**The fix.** Ask for a handoff, and the assistant produces the files a new chat needs:

- **Handoff file** — project state now: what exists, where it is, how it works, what is open, and your standing rules.
- **Changelog** — what changed, round by round, so history is not lost.
- **Project instructions** — standing rules you paste into the new project once.

**Before:** new chat, blank memory, thirty minutes of re-explaining, and the assistant repeats mistakes you already corrected.

**After:** new chat reads the handoff file and continues from the exact point you left, with your rules intact.

**Who it helps:** anyone running a long project with an AI — a website, a business, a book, a codebase.

---

## Install

### Any agent that reads SKILL.md (Claude Code, Codex, Cursor, and others)

All three:

```bash
npx skills add tarekmedhat359-gif/clear-answers-skills
```

Or one skill only:

```bash
npx skills add tarekmedhat359-gif/clear-answers-skills --skill easy-read-answers
```

### Claude Code plugin marketplace

```text
/plugin marketplace add tarekmedhat359-gif/clear-answers-skills
/plugin install clear-answers-skills
```

### Manual

Copy any `skills/<name>/` folder into your agent's skills directory, for example `~/.claude/skills/`.

### Claude app (.skill file)

Zip one skill folder so the zip contains `<name>/SKILL.md`, rename it to `<name>.skill`, and upload it in the Claude app skills settings.

## Usage

- **easy-read-answers** applies to every reply once installed. Ask anything; the answer comes in the short format.
- **change-report** applies after any reply that edits, creates, or deletes something.
- **session-handoff** triggers when you ask for a handoff, a changelog, project instructions, or say the chat is getting long.

## Author

**Tarek Medhat** — built and used daily in real business work with an AI assistant.

## License

MIT. Use them, change them, share them. A star helps other people find them.
