# Contributing

**Never post real email.** Issues and pull requests are public. Rewrite the line with invented
names, numbers and places.

## Report a bad draft

[Open an issue](https://github.com/jaymenna/my-lexicon/issues/new/choose). Give the AI tool, the
line it wrote, and the line you would have written.

## Suggest a term

Say what insiders call it, what the AI called it, and which line of business it is for.

## Change the prompt

1. Edit [my-lexicon-prompt.txt](../my-lexicon-prompt.txt). It is the only copy of the rules in this
   repository; [SKILL.md](../SKILL.md) reads it.
2. Keep it plain text: ASCII characters, lines of 88 characters or less.
3. Run it in a new chat with the [example samples](../examples/01-scrubbed-samples.txt). Check that
   it asks one question at a time and that the drafts invent no facts.
4. Add a line to [CHANGELOG.md](CHANGELOG.md) and open a pull request.

Your contribution is released under [CC0 1.0](../LICENSE).
