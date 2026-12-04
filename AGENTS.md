# agents

My agentic workflow: markdown files — rules, instructions, reference material — that future agent sessions read, plus sample files that rules point to. There is no code in this repo.

Format markdown with [mdformat](https://mdformat.readthedocs.io/) after editing it, through its [pre-commit](https://pre-commit.com/) hook:

```sh
pre-commit run mdformat --all-files
```

It rewrites unformatted files and fails if it changed any. `--all-files` covers only the files git tracks. Name a new file with `--files <path>` instead, which formats it but reports a pass even if it changed it.
