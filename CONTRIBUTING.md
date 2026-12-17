# Contributing to Clear Answers Skills

Thanks for helping make AI answers clearer. These skills are plain text, so
contributing is simple: no build, no dependencies, no setup.

## Ways to contribute

- **Report a problem** — a rule that produces a bad answer, a confusing
  instruction, or a case the skill handles wrong.
- **Propose an improvement** — a sharper rule, a missing case, a better
  before/after example.
- **Share a real example** — a before/after from your own work (remove private
  details first). Real examples are the most valuable contribution here.
- **Fix wording** — typos, unclear sentences, translation help.

## Before you start

1. Search [existing issues](https://github.com/tarekmedhat359-gif/clear-answers-skills/issues)
   to avoid duplicates.
2. For anything bigger than a typo, open an issue first and describe the change.
   These skills are opinionated on purpose; a short discussion saves rework.

## Proposing a skill improvement

A good proposal answers three questions:

1. **Problem** — what bad answer or failure did you see? Paste a short example.
2. **Change** — which rule would you add, remove, or reword? Quote the exact
   lines in the `SKILL.md`.
3. **Result** — what does the answer look like after your change? Show it.

Keep each proposal to one problem. Small, tested changes beat big rewrites.

## Pull requests

1. Fork the repository and create a branch: `fix/short-name` or
   `improve/short-name`.
2. Edit only the relevant `skills/<name>/SKILL.md` (and the README if the
   change affects what users see).
3. Keep the style: plain words, short lines, no filler. The skills must follow
   their own rules.
4. Test your change: run the edited skill on a real question and paste the
   before/after in the pull request description.
5. Open the pull request with a clear title, for example:
   `easy-read-answers: cap headlines at five`.

## Ground rules

- **Text only.** No scripts, hooks, or dependencies in a skill. A skill must be
  safe to read in one sitting.
- **No personal data.** Never include real names, emails, client details, or
  private project information in examples.
- **One skill, one job.** New skills are welcome as proposals in an issue
  first; they must fix one clear communication problem.
- **Honest claims only.** No invented numbers, users, or results.

## Code of conduct

By participating, you agree to the
[Code of Conduct](CODE_OF_CONDUCT.md). Be kind; we are all here because an
AI answer once wasted our time.
