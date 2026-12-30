# Contributing to BrandForge Frontend

Thank you for your interest in contributing to the BrandForge landing page!

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Run checks before committing:
   ```bash
   npm run lint
   npm run build
   ```

## Commit Conventions

We follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat(<scope>):` new feature or section
- `fix(<scope>):` bug fix
- `docs(<scope>):` documentation or JSDoc updates
- `a11y(<scope>):` accessibility improvements
- `chore:` tooling, config, or maintenance tasks

## Pull Requests

- Keep changes focused and well-scoped.
- Ensure `npm run lint` and `npm run build` pass without errors.
