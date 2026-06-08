# GitHub Copilot Instructions for ideal-doodle 🔧

> NOTE: This repository currently contains no source files. These instructions are written to be immediately useful and to be updated when project files (e.g., `package.json`, `pyproject.toml`, `README.md`, or `src/`) are added. Please update or correct any placeholders below so AI agents can be more effective.

## Project summary (update me) 💡
- Short description: *Add a one-line project purpose here (e.g., "React app for creating doodles with AI-assisted vector export").*
- Primary language / framework: *e.g., `javascript` / `python` / `dotnet`*
- Entry points to look for when added: `package.json` (scripts), `README.md`, `src/`, `app/`, `cmd/`.

## High-level goals for AI contributors 🎯
- Implement well-scoped feature changes and bug fixes using existing patterns.
- Keep PRs small and focused; include tests and update docs where appropriate.
- Ask follow-up questions when high-level design or missing constraints are unclear.

## Where to start (once code is present) 🚀
1. Open `README.md` to get project overview and local setup steps. If missing, use `package.json` or project manifest to infer build and test commands.
2. Look for top-level directories: `src/`, `app/`, `server/`, or `cli/` for entry points.
3. Locate CI files (`.github/workflows/`) to learn automated checks and required script names.

## Build, run, test and debug (guidance & examples) 🔎
- If `package.json` exists: rely on `npm run build`, `npm test`, and `npm run lint` scripts. Use `--silent` or `--json` flags in automation when available.
- If `pyproject.toml`/`requirements.txt` exists: prefer `python -m venv .venv && pip install -r requirements.txt` then `pytest` for tests.
- For missing manifest files: add a short note in an issue asking the maintainer for preferred commands before making assumptions.

## Conventions & patterns to preserve 🧭
- Preserve filename-based module boundaries (e.g., `routes/` or `components/`) unless a refactor is discussed and agreed.
- Keep public APIs stable—prefer adding new functions over renaming or changing signatures in widely referenced files.
- Follow existing linting/formatting rules (e.g., `eslint`, `black`, `prettier`) if configuration files exist.

## Testing and quality expectations ✅
- Add unit tests for new logic; prefer snapshot or integration tests only when required by the feature.
- Match existing test styles (assertion library, fixtures). If tests are not present, include a short testing plan in the PR description.

## Security, secrets, and CI notes ⚠️
- Never add credentials, API keys, or secrets to the repo. Use environment variables or GitHub secrets.
- If a new external service is introduced, document and add a note to `README.md` about required secrets and setup steps.

## Useful heuristics for PRs and commits ✍️
- Write descriptive commit messages: `type(scope): short description` (e.g., `fix(api): handle empty response`).
- Put tests and documentation updates in the same PR as code changes when straightforward.
- If adding a large feature, split into small PRs: scaffolding → implementation → polish/tests.

## Examples & search patterns to help AI agents 🔍
- Search for `TODO`, `FIXME`, `// NOTE:` anchors to find intended extension points.
- Look for `package.json` `scripts`, `Makefile`, `pyproject.toml`, or `.github/workflows/` to learn CI and dev tasks.

## When information is missing (how the agent should behave) 🤖
- If essential files are missing (manifest, README, CI), add a draft issue or PR describing assumptions and listing changes the agent proposes.
- Ask the repo owner for missing decisions instead of making irreversible changes.

---

If you want, I can adapt this into a richer template that populates specific commands and patterns when you add `package.json`, `README.md`, or source files—would you like me to watch for those files and update this file automatically? 🙋‍♂️