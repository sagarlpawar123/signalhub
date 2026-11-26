<div align="center">

# SignalHub

**Your services. Your status page. Your infrastructure.**

Self-hosted status pages, service monitoring, and incident communication for teams that want to own the whole workflow.

[Apache-2.0](LICENSE) · [Next.js](https://nextjs.org/) · [PostgreSQL](https://www.postgresql.org/)

</div>

SignalHub brings monitoring, incident response, and customer communication together in one application that you run. Create public or private status pages, monitor service health, coordinate incidents and maintenance, and keep subscribers informed.

> This repository is a fork of [rameshbgm/signalhub](https://github.com/rameshbgm/signalhub), maintained for an internal project. This README describes this checkout; its available configuration and deployment files are the source of truth.

## What it includes

- **Status pages and hubs** for publishing service health and organizing pages.
- **Service monitoring** through configurable checks and a background worker.
- **Incident and maintenance workflows** to coordinate operational updates.
- **Notifications and integrations** managed through the platform configuration.
- **Organization and platform administration** with authentication, access controls, and audit records.
- **A scoped API** for status information and supported management operations.
- **Docker Compose and Helm deployment files** for running the application in your environment.

## Quick start with Docker Compose

### Requirements

- Docker Engine and Docker Compose v2.
- A host with ports `3301` and `5432` available locally. The web service is bound to `127.0.0.1` by default; put a TLS-terminating reverse proxy in front of it for remote access.

### 1. Configure the environment

```sh
git clone https://github.com/sagarlpawar123/signalhub.git
cd signalhub
cp .env.example .env
```

Edit `.env`. Set a strong PostgreSQL password and generate independent secrets for `SESSION_SECRET` and `ENCRYPTION_KEY`:

```sh
openssl rand -base64 48
openssl rand -base64 48
```

Keep these values private, do not reuse the same value for both keys, and back up the encryption key securely. Review the other settings in `.env.example` before exposing the service.

### 2. Start the services

```sh
docker compose up --build -d
```

Compose starts PostgreSQL, applies database migrations, then starts the worker and web application. Check the service status and logs with:

```sh
docker compose ps
docker compose logs -f web worker
```

### 3. Create the initial administrator

After the services are healthy, create the bootstrap administrator. The command reads the password from standard input so you do not have to put it in shell history:

```sh
printf '%s' 'choose-a-strong-password' \
  | docker compose exec -T web node dist-runtime/bootstrap.mjs --password-stdin
```

Open <http://localhost:3301> and sign in with the bootstrap identity configured in `.env` (`STATUS_BOOTSTRAP_EMAIL` defaults to `admin@example.com`). Change the initial password after signing in.

> Do not use sample or development seed data in production. Keep `.env`, credentials, and generated keys out of version control.

## Run from source

Use Node.js and a PostgreSQL database, then configure the connection and secrets in `.env` as described above.

```sh
npm ci
cp .env.example .env
# Edit .env with your PostgreSQL URL and independent secrets.
npm run db:migrate
printf '%s' 'choose-a-strong-password' | npm run bootstrap -- --password-stdin
npm run dev:all
```

The web application is available at <http://localhost:3301>. `npm run dev:all` starts both the Next.js web process and the Graphile Worker process. For separate processes, use `npm run dev` and `npm run worker:dev` in separate terminals.

## Architecture

SignalHub runs as two application processes sharing a PostgreSQL database:

- **Web application:** Next.js App Router application that serves the status pages, administration interface, and APIs.
- **Worker:** Graphile Worker process that handles monitoring, notifications, exports, audit delivery, and scheduled maintenance tasks.
- **Database:** PostgreSQL stores application data and the background job queue.

The web application enqueues background work; the worker processes it independently. This lets the web and worker processes be deployed and scaled separately.

## Useful commands

| Command | Purpose |
|---|---|
| `npm run dev:all` | Run the web app and worker for local development. |
| `npm run build` | Build the web app and runtime bundles. |
| `npm run verify` | Run linting, type checking, tests, and the production build. |
| `npm test` | Run the unit test suite. |
| `npm run test:e2e` | Run the Playwright end-to-end suite. |
| `npm run db:migrate` | Apply database migrations. |
| `npm run signalhubctl` | Run the operational CLI. |
| `npm run statusctl` | Run the status administration CLI. |

Integration tests require a disposable PostgreSQL database whose name contains `test`:

```sh
INTEGRATION_DATABASE_URL=postgresql://user:password@localhost:5432/signalhub_integration_test npm run test:integration
```

## Deployment

- **Docker Compose:** use the root `docker-compose.yml` for a single-host deployment.
- **Kubernetes:** see the chart in [`deploy/helm/status`](deploy/helm/status) and its [chart README](deploy/helm/status/README.md).
- **Configuration:** see [`.env.example`](.env.example) for supported environment variables.

For production, use HTTPS, manage secrets outside source control, restrict access to administration endpoints, configure trusted proxy settings deliberately, and establish tested database and asset backups. See [`SECURITY.md`](SECURITY.md) for additional security guidance.

## Upstream project

This fork is based on [SignalHub by rameshbgm](https://github.com/rameshbgm/signalhub). Please refer to the upstream repository for its original project background and broader documentation. This repository may differ from upstream in code, configuration, and available documentation.

## License

This project is distributed under the [Apache License 2.0](LICENSE).
