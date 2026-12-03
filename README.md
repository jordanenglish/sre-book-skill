# sre-book

A [Claude Code](https://claude.com/claude-code) skill that uses Google's *Site Reliability Engineering* and *The Site Reliability Workbook* as a reference and a review lens. Ask what the books say about a topic, have an alert rule, SLO, design, rollout, or postmortem reviewed against the relevant chapters, or get a document outline that follows the books' appendices. Every answer cites the chapter it came from.

The skill contains no text from the books. It routes each question to the right chapters and reads them live from [sre.google](https://sre.google), where both books are free to read.

## Install

```bash
git clone https://github.com/jordanenglish/sre-book-skill ~/.claude/skills/sre-book
```

Then ask `/sre-book what does the workbook say about burn-rate alerts?` or `/sre-book review this alert rule: ...`.

Fetching works best with `curl` and `pandoc` on your PATH.

## Files

- `SKILL.md`: modes, topic router, and guardrails.
- `lenses.md`: what to read and look for when reviewing each kind of artifact, and the finding format.
- `chapters.md`: chapter IDs, titles, and URLs.

## Private notes (optional)

If you keep your own notes on a chapter at `book/<id>.md` or `workbook/<id>.md` (IDs from `chapters.md`), the skill reads them instead of fetching. Those directories are gitignored. Keep them private: the books are licensed [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), which does not allow sharing adapted versions.

## License

The skill files are MIT licensed. The books are copyright Google, Inc. and are not included here.
