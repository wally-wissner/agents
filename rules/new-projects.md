# Start a new project on main

When you create a new repo, name its first branch `main`.

**Why:** Git's default branch name differs between machines, and branch rules and CI workflows that name `main` do nothing on a repo that starts elsewhere.

**How to apply:** Create the repo with `git init -b main` instead of relying on the machine's `init.defaultBranch` setting.

# Give a new project a README

When you create a new project, include a `README.md` that covers its purpose, setup, how to run it, and how to test it.

**Why:** The README is where anyone new to the project starts.

**How to apply:** Keep setup and usage here, how to work in the repo in `GUIDELINES.md`, and terms in `GLOSSARY.md`. Point to the other two instead of repeating them.

# Give a new project a glossary

When you create a new project, include a `GLOSSARY.md` at its root that gives each concept one name and lists the words to avoid for it.

**Why:** A concept with several names reads as several concepts. Writing down the words not to use keeps synonyms from creeping back in.

**How to apply:** Write it in this shape:

- An opening paragraph says what the glossary covers, how its entries are organized, and what *Avoid:* means.
- Entries are grouped under topic headings and listed alphabetically within each group.
- Each entry is the term in bold, then its definition. When the concept has a home in the code, the entry names it. When the user-facing name differs from the code's, the entry gives both.
- An entry ends in *Avoid:* when other words compete for its concept. They aren't used for it anywhere: docs, code, or UI.

```markdown
## Orders

- **Cart** -- The items a customer has picked and not yet ordered (`Cart` in `shop/carts.py`). *Avoid:* basket, bag, trolley.
```

Start with the concepts the project already has, and leave out general programming terms. Point to the glossary from `README.md` and `GUIDELINES.md`, saying to use its terms and to add an entry when a new concept needs a name.

# Give a new project guidelines

When you create a new project, include a `GUIDELINES.md` at its root that tells any contributor, person or agent, how to work in the repo: its layout, its development commands, where its other docs are, and its conventions. Write it for developers, and don't add an `AGENTS.md` or `CLAUDE.md` to hold or load any of it.

**Why:** One doc for every contributor can't drift from a second copy written for agents. An unwritten convention gets guessed differently by each contributor, and release tooling that reads versions or commit messages breaks on a wrong guess.

**How to apply:** For conventions, cover at least:

- Versioning: where the version lives, what bumps it, whether anyone edits it by hand, and what compatibility the project promises.
- Pull requests: the merge method, the title format, the description format, and an example of both.

Add other repo-wide conventions as they're settled, such as files not to edit by hand. Where tooling enforces a convention, name the tool or workflow. The conventions are the user's decisions, so propose them and record what the user agrees to. Propose Semantic Versioning, Conventional Commits, and squash merging unless the project calls for something else. Point to the guidelines from `README.md`.

# Give a new project its git and editor settings

When you create a new project, include a `.gitignore`, a `.gitattributes`, and an `.editorconfig` at its root.

**Why:** They keep secrets and generated files out of history, and keep line endings and whitespace the same on every machine and editor.

**How to apply:**

- `.gitignore`: `.env` and `.env.*` (but not a committed `.env.example`), `tmp/`, and the files the project's tools generate.
- `.gitattributes`: `* text=auto eol=lf`, and mark the binary formats the project uses as `binary`.
- `.editorconfig`: UTF-8, LF line endings, a final newline, no trailing whitespace, and the indentation the project's formatter uses.

# Ask which license a new project uses

When you create a new project, ask the user which license it gets, if any.

**Why:** A license decides what others may legally do with the code, which only its owner can choose.

**How to apply:** Offer common choices, such as MIT, Apache-2.0, and GPL-3.0, as well as no license, which leaves all rights reserved. Put the chosen license's official text in a `LICENSE` file at the root, without writing or altering its wording.

# Set up pre-commit hooks in a new project

When you create a new project, add pre-commit hooks that check formatting, lint, scan for secrets, and run the tests, configured in `.pre-commit-config.yaml` for the [pre-commit](https://pre-commit.com/) framework.

**Why:** A check that runs on every commit catches a problem before it reaches history, without anyone having to remember to run it.

**How to apply:** Start from the sample at `../samples/pre-commit-config.yaml`, relative to this file. Keep its general file checks and secret scan, and swap its language hooks and test command for the project's. Name the hooks you plan to use and get approval before installing them. Then run `pre-commit autoupdate` to pin current releases, `pre-commit install`, and `pre-commit run --all-files`, after staging the project's files, because it checks only the files git tracks. Keep each tool's version and settings the same as the project's own, so a hook and a manual run agree. Put the install step in the README's setup instructions, because a fresh clone doesn't run the hooks until someone installs them.

# Run a new project's checks in CI

When you create a new project, set up CI that runs its pre-commit hooks, tests included, on every pull request and every push to `main`.

**Why:** Hooks don't run in a clone until someone installs them, and a commit can skip them, so CI is the check that always runs.

**How to apply:** For a project on GitHub, copy the sample at `../samples/github-actions-checks.yml`, relative to this file, to `.github/workflows/checks.yml`, and replace its dependency install with the project's. Run the hooks through `.pre-commit-config.yaml` instead of repeating their commands in the workflow. Keep the secret scan of the whole history, because the scan of staged changes finds nothing in CI. Pin each action to a commit, and give the workflow only the permissions it needs.
