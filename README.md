# repo-template

Starting point for new repositories: pinned and linted workflows, CodeQL, dependency review, a pull request template, a security policy and a shared Renovate base.

## After creating a repository from this template

1. Delete `renovate-base.json`. `renovate.json` loads the shared copy from this repository.
2. Add the languages of the project to the matrix in `.github/workflows/codeql.yml`.
3. Add a `LICENSE`.
4. Replace this README.

## Rules for workflows

- Pin every action to a full commit SHA, with the version as a comment.
- Start with `permissions: contents: read` and grant more per job only.
- Set `persist-credentials: false` on every checkout that does not push.
- Never use `pull_request_target` to build or run code from a pull request.
- Pass event data such as titles and branch names through `env:`, never directly into a `run:` script.
- Keep publishing secrets in an environment that is limited to the release tag or branch.
