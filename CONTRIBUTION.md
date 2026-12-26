# Contributing to HussleMatch

Thank you for your interest in contributing to HussleMatch. Contributions can include code, bug reports, documentation, testing, accessibility improvements and thoughtful feature suggestions.

## Understand the repository layout

This repository is a workspace containing two Git submodules:

- `HM-Frontend`: the React and TypeScript frontend.
- `HM-Backend`: the Node.js and Express backend.

Each submodule is its own Git repository. Make commits inside the repository you are changing.

## Before starting

1. Check existing issues and pull requests to see whether the work is already being discussed.
2. For a significant feature or architectural change, open an issue first so the approach can be discussed.
3. Identify whether the change affects the frontend, backend or both.
4. For changes affecting both applications, describe the API or data-contract changes clearly.

## Development setup

Clone the workspace and its submodules:

```bash
git clone --recurse-submodules https://github.com/Utopianboy99/HussleMatch-Monorepo.git
cd HussleMatch-Monorepo
```

Follow the setup instructions in the README of the application you intend to work on. Each application has its own `.env.example`; create a local `.env` file from it and never commit real credentials.

## Branches and commits

Create a focused branch in the relevant child repository:

```bash
git switch -c type/short-description
```

Suggested prefixes include `feat/`, `fix/`, `docs/`, `test/` and `refactor/`.

Use clear commit messages, for example:

- `feat: add opportunity filters`
- `fix: handle expired authentication tokens`
- `docs: explain local development setup`

Avoid combining unrelated changes in one pull request.

## Pull requests

1. Push your branch to the relevant child repository.
2. Open a pull request against that repository's default branch.
3. Explain the problem and the solution.
4. Link related issues.
5. Include screenshots or a short recording for visible frontend changes when useful.
6. Describe API changes, environment-variable changes and migration steps.
7. List the tests and checks you ran, including any that could not be run.
8. Update documentation when behaviour or setup changes.

If a change updates a submodule commit, the monorepo pointer can be updated separately after the child-repository change is merged or otherwise ready to be referenced.

## Quality expectations

- Keep changes readable, focused and consistent with the existing code.
- Validate user input and handle errors deliberately.
- Do not weaken authentication, authorisation or data validation to make a feature work.
- Do not add real credentials, tokens, private keys, personal information or production data.
- Avoid introducing dependencies without a clear reason.
- Add or update tests when practical.
- Be respectful when reviewing code and responding to feedback.

## Reporting bugs

When opening a bug report, include:

- What you expected to happen.
- What actually happened.
- Steps to reproduce the problem.
- Relevant error messages and logs, with secrets and personal data removed.
- Browser, operating system or runtime details where relevant.

## Code of conduct

By participating, you agree to follow the project's `CODE_OF_CONDUCT.md`.

## Licence

By submitting a contribution, you agree that your contribution may be distributed under the MIT Licence that applies to the repository you are contributing to. You confirm that you have the right to submit the contribution. If your contribution includes third-party code or assets, identify their source and licence.

Questions? Open a discussion or issue in the relevant repository.
