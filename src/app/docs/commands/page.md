---
title: Commands
nextjs:
  metadata:
    title: Commands
    description: Reference for every npm script and Nx command available in the Nestled template.
---

A complete reference for every command available in your Nestled project.

---

## First-time setup

### `nx g @nestledjs/generators:workspace-setup --name my-app`

Run this once after cloning the template. It renames the workspace from `nestled-template` to your project name, ensures `.env` exists, validates that `DATABASE_URL` points at a local database, starts Docker services, applies Prisma migrations, generates the Prisma client, generates GraphQL types, and seeds initial data. The `--name` becomes your import namespace (`@my-app/...`) and must match `^[a-z][a-z0-9-]*$`.

---

## The most important command

### `pnpm db-update`

This is the command you'll run most often. After any change to your Prisma schema, run this to regenerate your entire stack:

```shell
pnpm db-update
```

Under the hood (`scripts/db-update.mjs`), it runs these steps in sequence:

1. **`pnpm db-update:generate`** — a preflight `nestled-doctor` run, then `prisma:generate` and `verify:prisma-client`, then the `crud`, `models`, `sdk`, and `custom` generators from `@nestledjs/generators`
2. **Refreshes `api-schema.graphql`** — reuses your running `nx serve api` watcher if there is one; otherwise it boots a one-shot API against a disposable local database (external credentials are disabled for that run) and stops it afterwards
3. **Regenerates the typed SDK** — waits for your running `pnpm sdk:watch` if there is one, otherwise runs `pnpm sdk` once
4. **Runs `nestled-doctor`** against the refreshed schema and SDK

`db-update` does not change your development database. To create and apply a migration for your schema change:

```shell
pnpm prisma:migrate
```

{% callout title="This is the workflow" %}
Design your Prisma schema → `pnpm db-update` → `pnpm prisma:migrate` → commit the migration folder under `libs/api/prisma/src/lib/migrations/`. That's it. The more thought you put into your schema, the less manual code you write.
{% /callout %}

{% callout type="warning" title="Generators 3 and later reject @crudAuth" %}
Generated CRUD is always admin-only. Before upgrading a 2.x workspace, follow [Migrating to 3.0](/docs/migrating-to-3) to replace lower-privilege generated operations with explicit application resolvers, then remove every `@crudAuth` annotation.
{% /callout %}

---

## Development

| Command                 | Description                                            |
| ----------------------- | ------------------------------------------------------ |
| `nx serve api`          | Start the API dev server on port 3000                  |
| `nx serve web`          | Start the web dev server on port 4200                  |
| `pnpm sdk:watch`        | Watch GraphQL operations and auto-regenerate types     |
| `pnpm dev:api`          | Alias for `nx serve api`                               |
| `pnpm dev:web`          | Alias for `nx serve web`                               |
| `pnpm typecheck`        | Type-check every project, then `scripts/` and `tools/` |
| `pnpm typecheck:watch`  | Watch mode for React Router typegen                    |
| `pnpm storybook:web-ui` | Launch Storybook for the component library             |

`pnpm typecheck` runs each project's `typecheck` target one at a time (`--parallel=1`) to keep memory under about 2 GB, then `pnpm typecheck:workspace`. Each target checks every TypeScript config the project references and fails when a config checks no files or a tracked `.ts`/`.tsx` file is in no checked config. On a larger machine, `pnpm exec nx run-many -t typecheck --parallel=3 && pnpm typecheck:workspace` is faster.

---

## Database

| Command                     | Description                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------- |
| `pnpm prisma:migrate`       | Create and apply a migration from schema changes (`prisma migrate dev`, local only) |
| `pnpm prisma:deploy`        | Check secrets (`secrets:preflight`), then apply committed migrations                |
| `pnpm prisma:apply`         | Format the schema, then apply committed migrations (`prisma migrate deploy`)        |
| `pnpm prisma:db-push`       | Push the schema without a migration — throwaway prototyping only                    |
| `pnpm prisma:format`        | Format the Prisma schema file                                                       |
| `pnpm prisma:generate`      | Regenerate the Prisma client                                                        |
| `pnpm verify:prisma-client` | Verify the generated Prisma client (Doctor; runs in `db-update`)                    |
| `pnpm prisma:seed`          | Seed the database with initial data                                                 |
| `pnpm prisma:studio`        | Open Prisma Studio — a visual database browser                                      |
| `pnpm prisma:reset`         | Reset the database and re-seed (destructive)                                        |
| `pnpm secrets:preflight`    | Fail on secrets or storage settings the deployed API would refuse to start with     |

{% callout type="warning" title="Migrations, not pushes" %}
Schema changes are migrations: edit the schema, run `pnpm prisma:migrate` against your local database to create and apply a migration, commit the new folder under `libs/api/prisma/src/lib/migrations/`, and let the deploy apply it (`pnpm prisma:deploy` is what runs before each deploy). `pnpm prisma:db-push` is for throwaway prototyping only — a pushed change never reaches production and leaves the next migration to fail.
{% /callout %}

---

## Code generation

| Command                                            | Description                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| `pnpm db-update`                                   | Full pipeline: generators, API schema refresh, typed SDK, Doctor |
| `nx g @nestledjs/generators:crud`                  | Regenerate admin-only CRUD resolvers from Prisma schema          |
| `nx g @nestledjs/generators:models`                | Generate TypeScript and GraphQL models from Prisma schema        |
| `nx g @nestledjs/generators:custom`                | Maintain the custom API library and its barrels                  |
| `nx g @nestledjs/generators:model-extension Model` | Scaffold a resolver module for one model (2.0.0+, run on demand) |
| `nx g @nestledjs/generators:sdk`                   | Regenerate admin documents and maintain SDK source/config        |
| `pnpm sdk`                                         | Run GraphQL codegen once                                         |
| `pnpm sdk:watch`                                   | Run GraphQL codegen in watch mode                                |
| `pnpm generate:models`                             | Shortcut for `nx g @nestledjs/generators:models`                 |

---

## Building for production

| Command          | Description                                                                  |
| ---------------- | ---------------------------------------------------------------------------- |
| `pnpm build:api` | Build the API (generates the Prisma client, then a webpack production build) |
| `pnpm build:web` | Build the web app (React Router production build)                            |
| `pnpm start:api` | Start the production API server (`node dist/apps/api/main.js`)               |
| `pnpm start:web` | Start the production web server (`node apps/web/server.js`)                  |

---

## Docker

| Command             | Description                                             |
| ------------------- | ------------------------------------------------------- |
| `pnpm docker:up`    | Start dev services (PostgreSQL, Redis, Mailhog)         |
| `pnpm docker:down`  | Stop dev services                                       |
| `pnpm docker:logs`  | View last 50 lines of service logs                      |
| `pnpm docker:build` | Build a production Docker image from `.dev/Dockerfile`  |
| `pnpm docker:run`   | Run the production Docker image (maps port 8000 → 3000) |
| `pnpm docker:push`  | Push the Docker image to a registry                     |

The Docker Compose file is at `.dev/docker-compose.yml`, driven through `scripts/dev-docker.sh` so the host ports come from your root `.env`. It starts:

- **PostgreSQL 18** on port 5432 (user: `prisma`, password: `prisma`, database: `prisma`)
- **Redis 8.2** on port 6379
- **Mailhog** with SMTP on port 1025 and web UI on port 8025

Every host port is bound to `127.0.0.1` and can be changed with `POSTGRES_PORT`, `POSTGRES_TEST_PORT`, `REDIS_PORT`, `MAILHOG_SMTP_PORT`, and `MAILHOG_UI_PORT`, so several projects' stacks can run at once. Data lives in `.dev/tmp` (or `NESTLED_DEV_DATA_DIR`); from a git worktree the scripts reuse the main checkout's `.env` and containers. Match the Postgres and Redis image versions to what your production database runs.

---

## Testing

| Command              | Description                                                 |
| -------------------- | ----------------------------------------------------------- |
| `pnpm test`          | Run every project's unit tests (never starts the E2E suite) |
| `pnpm test:coverage` | Run unit tests with coverage                                |
| `pnpm test:e2e`      | Run the full E2E test suite (manages test DB automatically) |
| `pnpm test:e2e:auth` | Run only auth-related E2E tests                             |
| `pnpm test:api`      | Run the API E2E suite through Nx (`nx e2e api-e2e`)         |
| `pnpm test:db:start` | Start the test database container (port 5433)               |
| `pnpm test:db:stop`  | Stop the test database container                            |
| `pnpm test:db:reset` | Reset the test database (destructive)                       |

The E2E test runner (`scripts/run-e2e-tests.sh`) automatically starts the test database, runs migrations, executes tests, and cleans up. The test database runs on port 5433 so it doesn't interfere with your development database.

Test runs refuse to touch anything that isn't disposable. The E2E setup stops when `NODE_ENV=production`, or when `DATABASE_URL` or `DIRECT_URL` points at a host other than `localhost`, `127.0.0.1`, `::1`, or one listed in `E2E_ALLOWED_DB_HOSTS` (for example a CI database service name). Under `NODE_ENV=test`, the API's database service applies the same host check, so no test process can reach a remote database.

---

## Nx workspace

| Command                    | Description                                          |
| -------------------------- | ---------------------------------------------------- |
| `npx nx graph`             | Visualize the workspace dependency graph             |
| `npx nx affected -t test`  | Run tests only for projects affected by your changes |
| `npx nx affected -t lint`  | Lint only affected projects                          |
| `npx nx affected -t build` | Build only affected projects                         |
| `pnpm lint`                | Lint every project (`nx run-many -t lint`)           |
| `pnpm format`              | Format code with Prettier (`nx format:write`)        |
| `pnpm format:check`        | Check formatting against `develop` without writing   |

### Pre-commit hook

`pnpm install` runs the `prepare` script, which points git at `.githooks/`. The pre-commit hook formats only your staged files with Prettier and re-stages them, then scans them for secrets with [gitleaks](https://github.com/gitleaks/gitleaks) when it is installed — a finding blocks the commit. With a gitleaks older than 8.19 the hook falls back to `gitleaks protect --staged`; without gitleaks it prints one line saying the scan was skipped and lets the commit through (CI still runs gitleaks). Don't bypass the hook with `--no-verify`.

---

## Checks and baselines

These run inside `db-update` and CI; you can run them on their own too. They come from [`@nestledjs/doctor`](https://www.npmjs.com/package/@nestledjs/doctor).

| Command                               | Description                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------- |
| `pnpm nestled-doctor`                 | Check the workspace against Nestled's structural and security rules          |
| `pnpm verify:selects`                 | Verify Prisma select constants                                               |
| `pnpm verify:select-coverage`         | Verify select coverage                                                       |
| `pnpm verify:fragments`               | Verify GraphQL fragment coverage                                             |
| `pnpm security:update-guard-baseline` | Rewrite `.nestled-updates/security/guard-baseline.json` after a guard change |
| `pnpm sdk:update-contract-baseline`   | Rewrite the SDK contract baseline after an intended API change               |

---

## Utility

| Command                            | Description                                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `pnpm vite:clean`                  | Clear Vite cache and dist folder                                                                          |
| `pnpm accounts:backfill-verified`  | List (dry run) or, with `--apply`, mark established accounts verified before requiring email verification |
| `pnpm accounts:cleanup-unverified` | List (dry run) the unused unverified accounts the cleanup sweep would deactivate or delete                |
| `pnpm auth:rotate-two-factor-key`  | Re-encrypt stored two-factor secrets when their encryption key changes                                    |
| `pnpm update`                      | `nx migrate latest` — start an Nx upgrade                                                                 |

To pull template changes into your project, use the [automatic updater](/docs/updates): `npx @nestledjs/upgrades check` and `npx @nestledjs/upgrades apply`.
