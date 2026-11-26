# Contributing to SignalHub

Thank you for contributing to this internal fork. By contributing, you agree that your work is provided under the Apache-2.0 license accompanying this repository.

## Ground rules

- Report security issues privately through [SECURITY.md](SECURITY.md). Do not open a public issue with sensitive reproduction details.
- Open an issue before a large or architectural change so maintainers can align on the intended direction.
- Keep pull requests focused. Match the surrounding code's TypeScript style, naming, and comment density.
- Do not commit secrets, real database dumps, browser artifacts, local configuration, or personal data.
- Changes that affect authentication, authorization, CSRF protection, cryptography, audit behavior, or deployment security need explicit test coverage for failure paths.

## Development setup

Requirements:

- Node.js 22.15 or newer
- PostgreSQL 14 or newer; PostgreSQL 18 is used by the Docker Compose configuration
- npm
- Docker Engine and Docker Compose for the recommended container setup

```bash
git clone https://github.com/sagarlpawar123/signalhub.git
cd signalhub
npm ci
cp .env.example .env
```

Edit `.env` and set at least:

- Independent `SESSION_SECRET` and `ENCRYPTION_KEY` values
- A PostgreSQL `DATABASE_URL`
- Local PostgreSQL credentials and database values
- `NEXT_PUBLIC_APP_URL=http://localhost:3301`

Generate each secret independently:

```bash
openssl rand -base64 48
openssl rand -base64 48
```

Apply migrations and create the initial administrator:

```bash
npm run db:migrate
printf '%s' 'choose-a-long-development-password' | npm run bootstrap -- --password-stdin
npm run dev:all
```

The web application runs on <http://localhost:3301>, while the worker runs in the same `dev:all` process tree.

Alternatively, start PostgreSQL and the application with Docker Compose:

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f web worker
```

Keep `.env`, uploaded assets, database dumps, generated runtime files, and credentials out of commits.

## Project layout

| Path | Purpose |
|---|---|
| `app/` | Next.js App Router pages, protected organization UI, platform console, public status pages, and API routes |
| `components/` | Shared and domain-specific React UI components |
| `lib/` | Application logic, domain rules, jobs, authentication, and shared utilities |
| `worker/` | Graphile Worker process for monitors, notifications, exports, audit delivery, maintenance, and retention |
| `db/migrations/` | Numbered SQL migrations and schema changes |
| `scripts/` | Setup, migration, bootstrap, and operator CLI utilities |
| `tests/` | Vitest unit and integration tests plus Playwright end-to-end tests |
| `public/` | Static assets and public-facing resources |
| `deploy/` | Kubernetes and Helm deployment assets |
| `docs/` | Internal repository documentation |

The web application and worker share PostgreSQL. The web process should enqueue work through the application's database-backed job abstraction; the worker process consumes it. Do not move background work into a web request unless the intended behavior is deliberately synchronous.

## Repository rules

### Schema changes

- Add a new numbered SQL migration under `db/migrations/`.
- Update the corresponding Kysely schema types under `lib/postgres/`.
- Never edit an already-applied migration file.
- Test upgrades against a disposable database.
- Keep migrations reversible or document why an irreversible change is necessary.

### Next.js conventions

This project uses Next.js 16 conventions, which differ from older Next.js releases. Read the relevant documentation in `node_modules/next/dist/docs/` before changing routing, caching, server actions, proxy behavior, or server APIs.

### Security-sensitive code

Authentication, authorization, session handling, CSRF guards, secret encryption, MFA, audit records, and proxy/IP trust require tests covering:

- Successful behavior
- Invalid or tampered input
- Unauthorized access
- Expired or revoked state
- Failure or rollback behavior

### Dependencies

Avoid adding a dependency for a small utility or behavior already available in the platform. Verify license compatibility, maintenance status, bundle size, and Node.js compatibility before adding one.

## Running checks

Run the full local verification suite before opening a pull request:

```bash
npm run verify
```

This runs:

1. ESLint with zero warnings allowed
2. TypeScript type checking
3. The Vitest suite
4. The production build

Run focused checks while iterating:

```bash
npx vitest run tests/status.test.ts
npx vitest run -t "test name"
npm run test:integration
npm run test:e2e
```

Database integration tests require an explicitly configured disposable test database. The database name must contain `test`:

```bash
INTEGRATION_DATABASE_URL=postgresql://user:password@localhost:5432/signalhub_integration_test \
  npm run test:integration
```

Never point integration or seed commands at a production database. Development and seed data must remain disabled by default.

## Testing UI changes

- Test desktop and narrow/mobile layouts.
- Test loading, empty, success, validation, and error states.
- Verify keyboard navigation and accessible names for interactive controls.
- Keep synthetic data free of personal or real operational information.
- Include a screenshot or short recording in the pull request for visible UI changes.

## Working with data and credentials

- Use `ALLOW_DEV_SEED=false` and `ENABLE_DEV_QUICK_LOGIN=false` unless deliberately running a disposable development environment.
- Do not commit `.env`, `.env.local`, private keys, passwords, API credentials, database dumps, or uploaded assets.
- Back up the database and encryption key separately before migrations or key rotation.
- When testing notification, identity, object-storage, or monitoring integrations, use isolated test providers or clearly synthetic destinations.

## Commits and pull requests

Use short imperative commit subjects with conventional prefixes, for example:

- `feat: add monitor response filtering`
- `fix: prevent duplicate incident notifications`
- `docs: clarify migration setup`
- `refactor: simplify session lookup`
- `test: cover expired API keys`
- `chore: update build configuration`

For each pull request, describe:

- The problem and the intended behavior
- What changed
- How it was tested
- Any migration or deployment steps
- Known limitations or follow-up work
- Screenshots or recordings for UI changes

Keep one logical change per commit and explain non-obvious implementation decisions in the commit body.

## Documentation

Keep documentation with the behavior it describes:

- Repository setup and local workflow in `README.md` and `CONTRIBUTING.md`
- Environment variables in `.env.example` and relevant documentation
- Deployment behavior in `deploy/` and its readmes
- Security requirements in `SECURITY.md`

Do not describe unverified behavior as shipped behavior. Use synthetic data and redact credentials or internal hostnames from examples.

## Fork maintenance

This repository is maintained as an internal fork of [rameshbgm/signalhub](https://github.com/rameshbgm/signalhub). Contributions and operational changes should account for internal deployment requirements while keeping upstream attribution and licensing intact.
