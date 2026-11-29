# Contributing

Thanks for wanting to improve this list. It is curated rather than exhaustive, so the bar is "would a working developer install this", not "is this interesting".

## What gets merged

- The entry does a job better than the alternatives already on the page, and says which job that is.
- It links to the canonical source: the official repository or site, never a mirror, a fork, or a blog post about it.
- It fits an existing section. New sections need an issue first, with a reason the current sections can't hold it.
- It is maintained. No commits in two years, or an archived repository, is a no.
- It is not already on the list under another name. Duplicate entries get removed, not added.

## Entry format

One line per entry, alphabetical order is not required inside a section:

```markdown
- [Project name](https://example.com) - What it does and why you would reach for it, in one sentence.
```

That means: a plain Markdown link, a single `-` between the link and the description, a capital first letter, and a full stop at the end. No bold project names, no trailing slashes in URLs, no emoji.

## Removing things

Dead links, abandoned projects and entries that have been superseded are all fair game to delete. Open a pull request that removes the line and say why; that is as welcome as an addition.

## Checking your work

The list is linted with [awesome-lint](https://github.com/sindresorhus/awesome-lint). Before opening a pull request:

```sh
npx awesome-lint
```

Fixing what it reports is faster than arguing with the reviewer about it.

## License

By contributing you agree that your contributions are released under [CC0 1.0](LICENSE).
