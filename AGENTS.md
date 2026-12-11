# AGENTS.md

Guidance for coding agents (Claude Code, Codex, etc.) working in this repository.

## Project

A suite of experiments measuring how code patterns affect bundle size and
runtime performance across build tools (Vite, SWC/Next.js). Experiments live in
`experiments/`, builders in `builders/`, measurement in `measurement/`, and the
runner in `runner/`. Findings are written up in `FINDINGS.md`.

## Tooling

- Package manager: **Bun**. Use `bun install` / `bun add`; never commit a
  `package-lock.json`, `yarn.lock` or `pnpm-lock.yaml`. `bun.lock` is the lockfile.
- Runtime: Node (latest LTS, see `.github/workflows/ci.yml`).
- Linter/formatter: **Biome** (`biome.json`).

## Checks

Run all of these before committing and make sure they pass:

```sh
bun install --frozen-lockfile
bun run lint        # Biome
bun run typecheck   # tsc --noEmit
```

There is no test suite yet.

## Pull requests

- **Before opening each pull request, run `/code-review` in a fresh subagent**
  (one that has not seen your work, so its read is not anchored on yours) on
  the full diff of the branch. Fix what it finds, or explain in the PR
  description why a finding does not apply.
- Keep each commit focused on one change, so it can be reviewed on its own.
- Do not commit generated output (`dist/`, `results/raw/`, `.next/`).
