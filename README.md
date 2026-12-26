# HussleMatch

**A unified development workspace for the HussleMatch platform.**

HussleMatch is a South African opportunity and networking platform. Its goal is to help people discover opportunities, connect with others, and access resources that support personal and professional development.

This repository coordinates the frontend and backend as Git submodules. The application code and its Git history remain in their own repositories.

## Repositories

| Component | Repository | Description |
|---|---|---|
| Frontend | [HM-Frontend](https://github.com/Utopianboy99/HM-Frontend) | React, TypeScript, Vite and Tailwind CSS application |
| Backend | [HM-Backend](https://github.com/Utopianboy99/HM-Backend) | Node.js and Express API, MongoDB/Mongoose and Firebase Admin integration |

## Project structure

```text
HussleMatch-Monorepo/
├── HM-Frontend/     # Frontend Git submodule
├── HM-Backend/      # Backend Git submodule
├── .gitmodules
└── README.md
```

## Requirements

Install Git, Node.js and npm. Use a currently supported Node.js LTS release. Each application has its own dependencies and environment variables.

## Getting started

### Clone the complete workspace

```bash
git clone --recurse-submodules https://github.com/Utopianboy99/HussleMatch-Monorepo.git
cd HussleMatch-Monorepo
```

If you already cloned the workspace without its submodules:

```bash
git submodule update --init --recursive
```

### Configure and run the backend

```bash
cd HM-Backend
npm install
```

Copy `.env.example` to `.env`, then replace the placeholders with your own development credentials. See the backend README for the required variables.

Start the API:

```bash
node server.js
```

The example configuration uses port 3001 so it matches the frontend's default API URL. If you change the backend port, update `VITE_API_BASE_URL` in the frontend environment file to match.

### Configure and run the frontend

Open a second terminal:

```bash
cd HM-Frontend
npm install
```

Copy `.env.example` to `.env` and configure the Firebase client settings and API base URL.

Start Vite:

```bash
npm run dev
```

The frontend development server is configured to use port 5173.

## Useful frontend commands

Run these from `HM-Frontend`:

```bash
npm run dev       # Start the development server
npm run build     # Type-check and create a production build
npm run lint      # Run ESLint
npm run preview   # Preview the production build
npm run e2e       # Run Playwright end-to-end tests
```

## Working with Git submodules

The frontend, backend and monorepo have separate Git histories.

Make and commit frontend changes inside `HM-Frontend`, and backend changes inside `HM-Backend`. Push those commits to the relevant child repository first.

Then update the submodule pointer in the parent repository:

```bash
cd ..  # Return to the monorepo root
git add HM-Frontend HM-Backend
git commit -m "chore: update application submodules"
git push origin main
```

Do not commit application source changes as if they were ordinary files in the parent repository. The parent tracks the exact commit of each submodule.

## Contributing

Contributions are welcome. Before opening a pull request:

1. Read the relevant repository's `CONTRIBUTION.md`.
2. Open an issue to discuss substantial changes before implementing them.
3. Keep frontend and backend changes compatible.
4. Run the available checks and explain anything you could not test.
5. Never commit secrets, private keys, real user data or production environment files.

See the [frontend contribution guide](https://github.com/Utopianboy99/HM-Frontend/blob/master/CONTRIBUTION.md) and [backend contribution guide](https://github.com/Utopianboy99/HM-Backend/blob/master/CONTRIBUTION.md).

## Security

Please do not publish security vulnerabilities in public issues. Read the [security policy](https://github.com/Utopianboy99/HM-Backend/blob/master/SECURITY.md) for responsible reporting instructions.

## Licence

The project is released under the MIT Licence. See the `LICENSE` file in this repository and in each application repository.

## Project status

HussleMatch is an evolving open-source project. Features, APIs and setup instructions may change as development continues. Check the relevant repository's issues and documentation before relying on a feature in production.
