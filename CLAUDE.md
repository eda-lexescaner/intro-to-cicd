# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install      # Install dependencies
npm test         # Run all Jest tests
npx jest <file>  # Run a single test file
```

## Architecture

This is a minimal Node.js project used for learning CI/CD concepts with GitHub Actions.

- `src/index.js` — exports a single function (`sayHi`)
- `src/index.test.js` — Jest tests for that function
- `.github/workflows/main.yml` — CI pipeline with two jobs: `build` (placeholder) and `test` (runs `npm test` on push)

The CI workflow triggers on every push. The `test` job installs dependencies and runs the Jest suite. The `build` job is a placeholder intended to be replaced with real build steps.

## Known Gotchas

- Branches from upstream default to tracking read-only `quanticedu`, causing 403 on push. Fix: `git push -u origin <branch>`, or set the correct SSH remote.
- Permanent upstream push guard already configured: `git remote set-url --push upstream no_push`
- `npx` commands must be run from `frontend/`, not repo root.
- Two GitHub accounts in use: `github-lex` (personal) and `github-eda` (coursework), routed via `~/.ssh/config`.
