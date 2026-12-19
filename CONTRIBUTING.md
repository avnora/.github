# Contributing to Avnora

Thank you for helping. Fixing a typo, reporting a bug and reviewing someone else’s change all count.

## Before you start

| You want to | Do this first |
|---|---|
| Fix a typo or a small bug | Open a pull request. No issue needed. |
| Fix a larger bug | Open or comment on an issue so nobody repeats the work. |
| Add or change a feature | Start a discussion. Agree on the design before writing the code. |
| Report a security problem | Follow the [security policy](SECURITY.md). Do not open a public issue. |

## Make a change

1. Fork the repository and create a branch from `main`.
2. Follow the setup steps in that repository’s README.
3. Make one change per pull request. Small ones are reviewed sooner.
4. Add a test that fails without your change.
5. Update the documentation and the `Unreleased` section of `CHANGELOG.md` if users will notice.
6. Open the pull request and fill in the template.

## Commit messages

Start with the type of change, then say what it does in the present tense.

```
fix: keep query parameters when redirecting
feat: add retry limits to queued jobs
docs: explain how config files are merged
```

Use `feat`, `fix`, `docs`, `perf`, `refactor`, `test` or `chore`. Add `!` after the type for a breaking change, for example `feat!: rename the config file`.

## Review

A maintainer will review your change, or tell you when they can. We may ask for changes; that is about the code, not about you. If you can’t finish, say so and someone else can pick it up with credit to you.

## What we look for

- The simplest design that solves the problem.
- The same conventions as the other Avnora projects.
- Errors that say what went wrong and what to do next.
- No new dependency unless it clearly earns its place.

## Licence

By contributing, you agree that your work is released under the licence of the repository you contribute to.
