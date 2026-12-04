# Contributing

Thanks for helping improve the list. Contributions in English or Chinese are both welcome.

## What makes a good entry

A word belongs here if it changes what an agent builds when you add it to a prompt. Each entry needs:

1. **Term**: the English expert term, as practitioners write it.
2. **Meaning**: one plain sentence.
3. **Ask the agent for**: a concrete request with a behavior or threshold that can be verified. "Make it fast" doesn't count; "a visible change within 100ms of every click" does.
4. **Source**: a primary source (the original paper, book, spec, or author) that uses the term this way. If there is none, mark it as a community term.

Before adding a word, check that it isn't already listed under another name.

## Keep both languages in sync

The list lives in two files:

- [`README.md`](README.md): English
- [`README.zh-CN.md`](README.zh-CN.md): Chinese. Each term has a Chinese name, and each request is given in both Chinese and English.

A change to one file should be made in the other. If you can only write one language, say so in the pull request and a maintainer will add the other.

## How to contribute

- **Propose a word or report a problem**: open an issue with the [new word form](https://github.com/sorrycc/product-words/issues/new?template=new-word.yml).
- **Send a change**: fork, edit both READMEs, and open a pull request. Keep one word or one fix per pull request.

## Checks

CI runs on every pull request:

- [markdownlint-cli2](https://github.com/DavidAnson/markdownlint-cli2) checks Markdown formatting. Run it locally with `npx markdownlint-cli2 "**/*.md"`.
- [lychee](https://github.com/lycheeverse/lychee) checks that links resolve. It also runs weekly and opens an issue when a link breaks.

## License

By contributing, you agree that your contribution is licensed under [CC BY 4.0](LICENSE).
