# Instructions for AI agents

## Commands

A single-file Express server (`server.mjs`) that exchanges a GitHub OAuth code for a token. Use `yarn install` (Yarn 1).

* Run: `yarn start` with a `config.json` made from `config.json.example` (client id and secret of the GitHub OAuth application: never commit it).
* There are no tests and no lint script (`yarn test` only prints an error); `node --check server.mjs` checks the syntax. Check a change by running the server against a development OAuth application.
* The server handles secrets: do not log tokens, codes or the contents of `config.json`.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Leave alone when cleaning up comments: `c-viz/` and `ctowasm/external/wabt/` (submodules, owned by other repositories)
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
