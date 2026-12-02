# Changelog

## 1.0.0 - 2026-12-02

First tagged release.

### Added
- Drafts use only the facts you give. A missing fact becomes a placeholder.
- A clear order when rules conflict: facts and terms, then your lexicon, then the other rules.
- The skill saves the approved lexicon to `~/.claude/my-lexicon.md` and loads it for later drafts.
- Modes to change a lexicon and to draft without one.
- Instructions for fewer than 20 samples.
- A full invented example.

### Fixed
- A request for a draft no longer restarts the setup questions.
- The lexicon may hold your openers, sign-offs and short phrases. The old text banned all quotes.
- The banned word list no longer overrides words your lexicon shows you use.
- The prompt is wrapped at 88 characters, so it reads without sideways scrolling.

### Changed
- `SKILL.md` reads `my-lexicon-prompt.txt` and no longer holds a second copy of it.
