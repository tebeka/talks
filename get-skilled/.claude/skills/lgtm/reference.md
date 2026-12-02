# Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <summary>

<optional body>
```

- `type` is one of: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.
- Summary is in imperative mood, lower case, no period, at most 72 characters.
- Body explains *why*, not *what*. Wrap at 72 characters.
- Breaking changes: add `!` after the type and a `BREAKING CHANGE:` footer.

Examples:

```
feat(taxi): run queries in a read-only transaction
fix: report truncated output in JSON mode
```
