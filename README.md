# gh-actions-playground

A repository of the `maxGraph` organization to test GitHub Actions setups before applying them to
[maxGraph](https://github.com/maxGraph/maxGraph), where a mistake can publish a package or leave a tag that cannot be
deleted.

It mirrors the access and the rulesets of `maxGraph`. The `maxgraph-release` GitHub App is installed here.

## Release automation hypotheses

The `Test release hypotheses` workflow, launched by hand, tests the behaviours the automated release of `maxGraph` relies
on (ADR 0005 of `maxGraph`). Pick one test per run:

| Test | Expected |
|---|---|
| `signed-commit` | a commit created through the GitHub API by the App lands on `main` and is "Verified" |
| `signed-commit-on-moved-branch` | the same commit fails when `main` moved after the checkout |
| `tag-with-rest-api` | a tag created with `POST /git/refs` by the App starts the `On tag` workflow |
| `tag-with-git-push` | the fallback: a tag pushed with git and the App token starts it too |

The tag tests need a tag name that was never used: tags cannot be deleted here, as on `maxGraph`.
