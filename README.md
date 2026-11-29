# review-guidelines

Review rules for the adamtty repositories, written as plain Markdown so any reviewer, human or tool, can use them.
CodeRabbit applies them to every adamtty repository through its organisation settings (Code Guidelines,
`repo:path` entries with `applyTo`):

| File | Applies to |
|---|---|
| [`github-actions.md`](github-actions.md) | `.github/workflows/**`, `.github/actions/**` |
| [`shell.md`](shell.md) | `**/*.sh`, `**/*.bash` (CodeRabbit matches by path, so extensionless scripts aren't covered) |

Changes here take effect at the next review: CodeRabbit reads this repository's default branch each time.
