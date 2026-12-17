## Description

Please provide a summary of the change and which issue it fixes. Include relevant motivation and context.

Fixes #(issue)

## Type of change

Please delete options that are not relevant.

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Refactor (no functional change)
- [ ] Documentation update
- [ ] CI/CD or tooling change (`.github/`, `package.json`, `.nvmrc`)

## Area affected

- [ ] Customer UI (Landing, Outlet Directory, Seat Checking)
- [ ] Admin Dashboard (`src/app/admin/`)
- [ ] QR Code Check-in / Geolocation
- [ ] Firebase Services (RTDB, Auth, Firestore)
- [ ] CI/CD & Tooling (`.github/`, `package.json`, Husky)
- [ ] Documentation (`CONTRIBUTING.md`, `AGENTS.md`, `docs/`)

## How Has This Been Tested?

- [ ] `pnpm run typecheck` passes
- [ ] `pnpm run lint` passes (0 errors, 0 warnings)
- [ ] `pnpm run format:check` passes
- [ ] `pnpm test` passes
- [ ] `pnpm run build` static export succeeds cleanly

## Checklist

- [ ] My code follows the style and static-export guidelines of this project (see [CONTRIBUTING.md](../CONTRIBUTING.md) and [AGENTS.md](../AGENTS.md))
- [ ] I have performed a self-review of my code
- [ ] I have added or updated tests that prove my fix/feature works
- [ ] I have updated documentation if needed
- [ ] No secrets, credentials, or `.env.local` files are included
- [ ] My commit history is clean and follows Conventional Commits

## PR title convention

The PR title should follow [Conventional Commits](../CONTRIBUTING.md#commit-message-guidelines), e.g.:

- `feat(checking): ...`
- `fix(admin): ...`
- `docs: ...`
