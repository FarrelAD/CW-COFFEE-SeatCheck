# Contributing to CW-COFFEE-SeatCheck

Welcome to **CW-COFFEE-SeatCheck**! We welcome contributions from collaborators, open-source contributors, and AI coding agents to improve our real-time cafe seat availability and monitoring system.

This guide outlines the development setup, architectural rules, git workflow, and quality gates expected for every contribution.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Questions & Support](#questions--support)
- [Reporting Issues](#reporting-issues)
  - [Submitting a Bug Report](#submitting-a-bug-report)
  - [Proposing a Feature](#proposing-a-feature)
- [Pull Request (PR) Workflow](#pull-request-pr-workflow)
- [Development Setup](#development-setup)
  - [Prerequisites](#prerequisites)
  - [Install Dependencies](#install-dependencies)
  - [Environment Variables](#environment-variables)
  - [Run Locally](#run-locally)
  - [Linting, Formatting & Typechecking](#linting-formatting--typechecking)
  - [Testing](#testing)
  - [Production Static Build](#production-static-build)
- [Coding Rules & Architecture](#coding-rules--architecture)
- [AI Agent Contribution Protocol](#ai-agent-contribution-protocol)
- [Branch Naming](#branch-naming)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Quality Gates & CI/CD](#quality-gates--cicd)
- [License](#license)

---

## Code of Conduct

Help us keep this project open, welcoming, and respectful. All participants are expected to follow our [Code of Conduct](./CODE_OF_CONDUCT.md).

---

## Questions & Support

Please **do not open GitHub issues for general support questions**. Before asking:

1. Check [AGENTS.md](./AGENTS.md) for Next.js static-export and React 19 rules.
2. Check [docs/ai-agents-guide.md](./docs/ai-agents-guide.md) for system architecture and Firebase Realtime Database schema.
3. Check [docs/testing-guide.md](./docs/testing-guide.md) for Jest and Cypress testing conventions.

If a question reveals a bug or missing capability, open an issue using the templates below.

---

## Reporting Issues

Before opening an issue, search the [issue tracker](https://github.com/FarrelAD/CW-COFFEE-SeatCheck/issues) to avoid duplicates.

### Submitting a Bug Report

Use the [Bug Report Form](.github/ISSUE_TEMPLATE/bug_report.yml) and include:

- **Affected area** (Customer Outlet/Seat UI, Admin Dashboard, QR Check-in, Firebase Integration, CI/CD, Docs).
- **Minimal reproduction steps**, expected behavior, and actual behavior.
- **Environment details** (OS, Node.js version, pnpm version, browser/device).
- **Logs or screenshots** if applicable.

### Proposing a Feature

Use the [Feature Request Form](.github/ISSUE_TEMPLATE/feature_request.yml):

- For **major features** (e.g., new Firebase RTDB structures, new outlet/admin flows, or architectural changes), open an issue first to align on design before writing code.
- For **small improvements** or bug fixes, you may directly open a Pull Request.

---

## Pull Request (PR) Workflow

1. **Search** existing [open and closed PRs](https://github.com/FarrelAD/CW-COFFEE-SeatCheck/pulls) to avoid duplicate effort.
2. **Fork & Branch** from `main` using our [Branch Naming](#branch-naming) convention:
   ```bash
   git checkout -b feat/outlet-capacity-filter main
   ```
3. **Implement & Test**: Follow the [Coding Rules & Architecture](#coding-rules--architecture) and add or update unit/E2E tests where appropriate.
4. **Run Quality Gates**: Verify `typecheck`, `lint`, `format:check`, `test`, and `build` pass locally before pushing.
5. **Commit** using [Conventional Commits](#commit-message-guidelines). Note that the [Husky pre-commit hook](./.husky/pre-commit) automatically runs `lint-staged` and `pnpm test` on every commit.
6. **Open a PR** against `main` and fill out the [Pull Request Template](.github/pull_request_template.md). Ensure the PR title follows Conventional Commits.
7. **Address Review Feedback**: Apply requested changes, re-run verification, and rebase onto `main`:
   ```bash
   git fetch origin main
   git rebase origin/main
   git push --force-with-lease
   ```

---

## Development Setup

### Prerequisites

| Tool        | Pinned Version                 | Source / Notes                                                                                                                                           |
| :---------- | :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Node.js** | `26.15.0` (`>=26.0.0 <27.0.0`) | Pinned in [`.nvmrc`](./.nvmrc) & `engines` in [`package.json`](./package.json). Run `nvm install` / `nvm use`.                                           |
| **pnpm**    | `11.18.0`                      | Pinned via `packageManager` in [`package.json`](./package.json). Enable via `corepack enable` or install `pnpm@11.18.0`. Do **not** use `npm` or `yarn`. |

### Install Dependencies

```bash
# 1. Switch to the pinned Node.js version
nvm use

# 2. Install dependencies
pnpm install
```

### Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.local.example .env.local
   ```
2. Populate your Firebase client configuration (`NEXT_PUBLIC_FIREBASE_*`) in `.env.local`.
3. **Never commit secrets**: `.env.local` and credential files are gitignored. Never commit real API keys, service account JSONs, or private credentials.

### Run Locally

```bash
# Start Next.js development server (http://localhost:3000)
pnpm dev
```

### Linting, Formatting & Typechecking

```bash
pnpm run typecheck     # TypeScript compiler check (tsc --noEmit)
pnpm run lint          # ESLint (0 errors and 0 warnings policy)
pnpm run format:check  # Prettier format verification
pnpm run format        # Auto-format all files with Prettier
```

### Testing

See [docs/testing-guide.md](./docs/testing-guide.md) for detailed patterns.

```bash
pnpm test              # Run Jest unit & component tests
pnpm run test:watch    # Run Jest in watch mode
pnpm run test:coverage # Run Jest with coverage report
pnpm run e2e           # Run Cypress E2E tests headlessly
pnpm run e2e:headed    # Run Cypress E2E tests with browser UI
```

### Production Static Build

```bash
pnpm run build         # Builds static export into ./out
```

---

## Coding Rules & Architecture

CW-COFFEE-SeatCheck runs **Next.js 16** with **React 19** in **Static Export mode** (`output: "export"`). Every contributor must respect these constraints (see [AGENTS.md](./AGENTS.md) for full details):

1. **Static Export Constraints**:
   - No Node.js runtime server APIs (`cookies()`, `headers()`, server actions, or dynamic API routes).
   - Every dynamic route segment (`[outletName]`, `[outletId]`) MUST export `generateStaticParams()`.
   - Images must remain compatible with `images: { unoptimized: true }`.
   - All dynamic real-time data is fetched client-side via the Firebase v12 client SDK.
2. **React 19 Rules**:
   - Do not call `setState` synchronously at the top level of `useEffect` (`react-hooks/set-state-in-effect`).
   - Do not read or write `ref.current` during render (`react-hooks/refs`).
   - Keep `"use client"` directives at the leaves of the component tree.
   - Dynamically import heavy client-only libraries (e.g. `@zxing/library`) only when needed.

---

## AI Agent Contribution Protocol

Autonomous AI coding agents collaborating on this repository MUST:

1. Read [AGENTS.md](./AGENTS.md) and [docs/ai-agents-guide.md](./docs/ai-agents-guide.md) before modifying code.
2. Run all local quality gates (`typecheck`, `lint`, `format:check`, `test`, `build`) after their final edit before reporting completion.
3. Preserve existing comments, docstrings, and documentation unrelated to their task.

---

## Branch Naming

Use lowercase, descriptive branch names with a standard prefix:

- `feat/<short-description>` (e.g., `feat/qr-checkin-timeout`)
- `fix/<short-description>` (e.g., `fix/outlet-capacity-sync`)
- `docs/<short-description>` (e.g., `docs/update-testing-guide`)
- `refactor/<short-description>` (e.g., `refactor/seat-grid-hook`)
- `test/<short-description>` (e.g., `test/firebase-rtdb-mock`)
- `chore/<short-description>` (e.g., `chore/pin-node-26`)

---

## Commit Message Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional-scope>): <short description>
```

**Allowed types:**

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Formatting or whitespace changes (no logic change)
- `refactor`: Code refactoring without functional changes
- `test`: Adding or updating tests
- `chore`: Tooling, dependencies, or maintenance tasks
- `ci`: CI/CD workflow changes

**Examples:**

- `feat(checking): add distance validation feedback banner`
- `fix(admin): prevent duplicate seat IDs on layout save`
- `chore(deps): pin Node.js 26.15.0 in .nvmrc and CI`

---

## Quality Gates & CI/CD

Every Pull Request targeting `main` is verified by [`.github/workflows/pr-check.yml`](.github/workflows/pr-check.yml):

1. **Format & Security Audit**: `pnpm run format:check` and `pnpm audit --audit-level high --ignore-unfixable`
2. **Typecheck & Lint**: `pnpm run typecheck` and `pnpm run lint`
3. **Unit Tests**: `pnpm test`
4. **Production Build**: `pnpm run build` (static export verification)
5. **PR Verification Gate**: Aggregator check required before merging.

---

## License

This project is licensed under the **GNU Affero General Public License v3.0** — see [LICENSE](./LICENSE) for details.
