# Contributing to React Projects

Thank you for contributing to **React-Projects**.

## Adding a New React Project

1. Place each application in its own dedicated directory (e.g., `Project-Name/` or `Category/app-name/`).
2. Include an isolated `package.json`, lockfile (`package-lock.json`), `README.md`, and `.gitignore`.
3. Ensure automated tests pass in non-interactive mode (`CI=true npm test`) and the production bundle builds cleanly (`npm run build`).
4. Update the **Project Index** in the root `README.md` and register a CI job or matrix entry in `.github/workflows/ci.yml`.

## Pull Request Checklist

- Keep `node_modules/`, `build/`, and local `.env*` files untracked.
- Document architecture or state flow changes in `docs/SYSTEM_DESIGN.md` when introducing new structural patterns.
- Confirm tests and production builds pass before requesting review.
