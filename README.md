# HussleMatch

**A unified workspace for the HussleMatch platform.**

HussleMatch is a South African opportunity and networking platform designed to connect people with opportunities, resources, and communities.

This repository brings together the frontend and backend applications into one development workspace using Git submodules.

## Repository Structure

```text
HussleMatch-Monorepo/
├── HM-Frontend/    # React + TypeScript + Vite + Tailwind CSS
├── HM-Backend/     # Backend API and application services
├── .gitmodules
└── README.md
```

## Related Repositories

| Component | Repository |
|---|---|
| Frontend | [HM-Frontend](https://github.com/Utopianboy99/HM-Frontend) |
| Backend | [HM-Backend](https://github.com/Utopianboy99/HM-Backend) |

## Getting Started

### 1. Clone the complete project

```bash
git clone --recurse-submodules https://github.com/Utopianboy99/HussleMatch-Monorepo.git
cd HussleMatch-Monorepo
```

### 2. Initialise submodules if already cloned without them

```bash
git submodule update --init --recursive
```

### 3. Open the workspace

Open the root directory in VS Code or Claude Code.

Both applications are available in the same workspace.

## Working with Git

Each application maintains its own Git history and remote repository.

Commit and push application changes from their respective directories.

```bash
# Frontend
cd HM-Frontend
git add .
git commit -m "Describe frontend changes"
git push origin master

# Backend
cd ../HM-Backend
git add .
git commit -m "Describe backend changes"
git push origin master
```

After pushing changes to either application, return to the root directory and update the submodule references:

```bash
cd ..
git add HM-Frontend HM-Backend
git commit -m "Update frontend and backend references"
git push origin main
```

## Development Philosophy

HussleMatch is developed as a coordinated platform. Frontend and backend changes should be considered together to maintain API compatibility, consistent data structures, authentication flows, and overall application behaviour.