# Contributing to StudyMate

## Workflow

1. Pick or open an issue that describes the problem.
2. Create a branch from `main`.
3. Make one focused change.
4. Run the checks below.
5. Open a pull request and fill in every section of the template.

Do not commit directly to `main`.

## Branch names

Use `type/short-description`, for example `fix/duplicate-ai-requests`.

| Type | Use for |
|---|---|
| `feat` | New behaviour |
| `fix` | Bug fixes |
| `docs` | Documentation only |
| `refactor` | Code changes with no change in behaviour |
| `test` | Tests only |
| `ci` | Pipelines and automation |
| `chore` | Dependencies and housekeeping |

## Commit messages

Use `type: what changed`, in the present tense. Say what changed, not only that something was fixed.

- Good: `fix: stop sending a second AI request after a timeout`
- Avoid: `fixed input bug`

## Checks before a pull request

Run these from `study-companion/`:

```bash
npm run lint
npm run build
```

There is no automated test command yet. The browser test page is described in the [README](README.md#testing).

## Secrets

- Never commit `.env` files, API keys or tokens.
- Vite copies every variable starting with `VITE_` into the public JavaScript. Never put a production secret in one.
- If a key is exposed, replace it first, then clean up.

## Documentation

If a change affects behaviour, setup or architecture, update the documentation in the same pull request.
