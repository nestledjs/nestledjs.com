---
title: Deployment
nextjs:
  metadata:
    title: Deployment
    description: Deploy your Nestled application to Railway, Docker, or any cloud provider.
---

Nestled applications are ready to deploy with Docker out of the box. This guide covers Railway (the recommended path), manual Docker deployment, CI/CD with GitHub Actions, and a production checklist.

---

## Railway (recommended)

Railway is the fastest way to deploy a Nestled application. It provides managed PostgreSQL, Redis, and automatic deployments from your Git repository. The published [Nestled.js Setup Template](https://railway.com/deploy/nestledjs-setup-template) creates four services — `api`, `web`, `Postgres` (18), and `Redis` (8.2) — which you point at your own repository and deploy branch.

### Plan your domains first

Before setting up Railway, decide on your final domain names. This matters because **auth cookies are scoped to the root domain** — both your API and web app must share the same root domain for authentication to work correctly.

The standard pattern is:

- **Web app**: `yourdomain.com` (or `app.yourdomain.com`)
- **API**: `api.yourdomain.com`

Both share `yourdomain.com` as the root, so cookies set by the API are readable by the web app. Using entirely different domains (e.g., `myapp.com` and `myapi.net`) will break authentication.

{% callout title="Use placeholder values to get started" %}
Railway requires `API_URL` and `SITE_URL` to be set before your first deploy. If your custom domain isn't ready yet, use any valid HTTPS URL as a placeholder (e.g., `https://api.example.com`). The app will deploy and you can update these values once your real domains are configured.
{% /callout %}

### Quick setup

1. **Deploy from the Nestled Railway template** — clone the pre-configured template to get Railway services, environment variables, and build commands wired up automatically
2. **Configure environment variables** (see below) — set `API_URL` and `SITE_URL` to your planned domain names (or placeholders)
3. **Configure build and deploy settings** (see below) — check the build, start, and pre-deploy commands and the health checks on each service before deploying
4. **Set up custom domains** (see below) — point your real domains at your Railway services
5. **Deploy** — once build settings and domains are configured, trigger a deploy from each service
6. **Update `API_URL` and `SITE_URL`** — replace any placeholder values with your real domains and redeploy

### Build and deploy settings (check after template deploy)

These are service settings in Railway, not files in your repository: Railway reads nothing from the repo for them. Don't add a `railway.json` (Railway's config-as-code is deprecated), and there is no Infrastructure-as-Code file to apply. Set them in the dashboard and check them there.

**For the API service** — go to the service → **Settings**:

- **Build command**: `npm run build:api`
- **Start command**: `npm run start:api`
- **Pre-deploy command**: `pnpm prisma:deploy` — runs the secrets preflight and then `prisma migrate deploy` in the built image, with the service's runtime variables, before the new container takes traffic. A failing migration aborts the deploy and the previous version keeps running.
- **Health check path**: `/api/uptime`, with a **timeout** of `300` seconds, so a container that fails to boot never replaces the running one
- Enable **Use Metal build environment**

**For the web service** — go to the service → **Settings**:

- **Build command**: `npm run build:web`
- **Start command**: `npm run start:web`
- Public domain on port `3000` (`PORT=3000`)
- **Health check path**: `/healthz` — answered by the web server alone, so a web deploy never waits on the API
- No pre-deploy command and no database URL
- Enable **Use Metal build environment**

Node.js comes from `engines.node` in `package.json` (`>=24.23.0 <25`, the Node 24 LTS line), which Railway's builder reads before `.nvmrc`.

{% callout title="Batch your changes" %}
You can configure build settings and custom domains at the same time before triggering a deploy — no need to deploy between steps. Make all your changes across both services, then hit **Deploy** once on each.
{% /callout %}

### Required environment variables

Set these on the **api** service:

| Variable                    | Value                                                                                                                                                                                                                                                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NODE_ENV`                  | `production`                                                                                                                                                                                                                                                                                                            |
| `PORT`                      | `3000` (Railway sets this automatically)                                                                                                                                                                                                                                                                                |
| `JWT_SECRET`                | A strong random string — generate with `openssl rand -hex 32`. See [Secrets](#secrets)                                                                                                                                                                                                                                  |
| `API_COOKIE_SECRET`         | Its own `openssl rand -hex 32`                                                                                                                                                                                                                                                                                          |
| `TWO_FACTOR_ENCRYPTION_KEY` | Its own `openssl rand -hex 32` — set it before any user enrolls in 2FA                                                                                                                                                                                                                                                  |
| `API_URL`                   | Your Railway API **origin** (e.g., `https://api.yourdomain.com`) — scheme + host + optional port only. Do **not** include a path or the `/api` suffix; the app appends `/api` itself. An invalid value (a path, or a bare `localhost:undefined`) fails the API at startup rather than producing broken URLs at runtime. |
| `SITE_URL`                  | Your Railway web URL (e.g., `https://yourdomain.com`)                                                                                                                                                                                                                                                                   |
| `ALLOWED_ORIGINS`           | Comma-separated browser origins allowed by CORS — your web app's origin                                                                                                                                                                                                                                                 |
| `API_COOKIE_DOMAIN`         | For a split web/API subdomain deploy, the shared domain with a leading dot (e.g., `.yourdomain.com`). Set it on the **web** service too, so the web app can clear the session cookie                                                                                                                                    |
| `VITE_COOKIE_NAME`          | The session cookie name (e.g., `__session`) — the same value on api and web                                                                                                                                                                                                                                             |
| `DATABASE_URL`              | Referenced from the `Postgres` service — the database's direct private-network URL. There is no connection pooler                                                                                                                                                                                                       |
| `DIRECT_URL`                | Normally unset in production. Only the Prisma CLI reads it (it falls back to `DATABASE_URL`); set it locally when you need to run a CLI command against a database another way than the app reaches it                                                                                                                  |
| `REDIS_URL`                 | Referenced from the `Redis` service (with `REDIS_PASSWORD`)                                                                                                                                                                                                                                                             |
| `TRUST_PROXY_HOPS`          | `1` on Railway (Heroku/Fly too), on the **api** service only — number of proxies in front of the API. Required for correct client-IP handling; see [Signup abuse protection](#signup-abuse-protection)                                                                                                                  |

`.env.example` describes every variable, including the app identity (`APP_NAME`, `APP_URL`, `APP_ADMIN_EMAILS`), `HOST`, and the query-observability flags.

On the **web** service, set `PORT`, `VITE_API_URL` (the API origin), and `VITE_COOKIE_NAME`. `VITE_*` values are compiled into the bundle at build time, so changing one needs a rebuild, not a restart.

### Secrets

Outside local development the API **refuses to start** when `JWT_SECRET` is unset, or when `JWT_SECRET`, `API_COOKIE_SECRET`, or `TWO_FACTOR_ENCRYPTION_KEY` holds a placeholder value — the examples from `.env.example` and these docs, or anything starting `change-this`, `change-me`, `replace-with`, or `your-`. The error names the variable but never prints its value. The pre-deploy secrets preflight runs the same check, so such a deploy stops before it migrates. A real secret shorter than 32 characters, or an unset `TWO_FACTOR_ENCRYPTION_KEY`, is only warned about in the log. No secret has a built-in fallback.

To change `TWO_FACTOR_ENCRYPTION_KEY` without locking out enrolled users, set the old value as `TWO_FACTOR_PREVIOUS_ENCRYPTION_KEY` alongside the new one.

The API also keeps secrets out of its logs: request logs redact secrets in query strings, and `DEBUG_CONFIG=true` shows the cookie signing secret only as `[set]` or `[unset]`.

### Email configuration

| Variable            | Value                           |
| ------------------- | ------------------------------- |
| `EMAIL_PROVIDER`    | `smtp`                          |
| `SMTP_HOST`         | Your email provider's SMTP host |
| `SMTP_PORT`         | Usually `587` for TLS           |
| `SMTP_USER`         | Your SMTP username              |
| `SMTP_PASS`         | Your SMTP password              |
| `APP_EMAIL`         | Your app's "from" email address |
| `APP_SUPPORT_EMAIL` | Support email address           |

### Stripe configuration (if using billing)

| Variable                 | Value                                        |
| ------------------------ | -------------------------------------------- |
| `STRIPE_SECRET_KEY`      | Your live Stripe secret key (`sk_live_...`)  |
| `STRIPE_PUBLISHABLE_KEY` | Your live publishable key (`pk_live_...`)    |
| `STRIPE_WEBHOOK_SECRET`  | Webhook signing secret from Stripe dashboard |
| `STRIPE_CURRENCY`        | `usd` (or your currency)                     |

Set up the Stripe webhook endpoint in your Stripe dashboard pointing to `{API_URL}/api/webhooks/stripe`.

### OAuth configuration (if using social login)

| Variable                     | Value                          |
| ---------------------------- | ------------------------------ |
| `GOOGLE_OAUTH_CLIENT_ID`     | From Google Cloud Console      |
| `GOOGLE_OAUTH_CLIENT_SECRET` | From Google Cloud Console      |
| `GITHUB_OAUTH_CLIENT_ID`     | From GitHub Developer Settings |
| `GITHUB_OAUTH_CLIENT_SECRET` | From GitHub Developer Settings |

Set callback URLs to `{API_URL}/api/auth/google/callback` and `{API_URL}/api/auth/github/callback`.

### Signup abuse protection

The template ships an abuse gate on the **unauthenticated signup surface** — registration, forgot-password, and resend-verification. It combines a per-IP rate limit, optional Cloudflare Turnstile (CAPTCHA), MX-record validation, and disposable-domain blocking. It does **not** affect login or OAuth/SSO sign-in — only the account-creation and password-recovery forms.

#### Trust the proxy (required on Railway)

The rate limit keys on the client IP. Behind Railway's proxy, `TRUST_PROXY_HOPS` **must** be set to `1` on the **api** service — otherwise every visitor appears to share Railway's router IP, and the limit throttles all users together, locking everyone out of register / forgot-password / resend after a few requests. The API logs `[TrustProxy] Trusting 1 proxy hop(s)` at boot; if instead it warns `TRUST_PROXY_HOPS is 0 in production`, it isn't set. (Railway, Heroku, and Fly each put exactly one proxy in front of the API, so `1` is correct.)

#### Cloudflare Turnstile (recommended before opening public signups)

Turnstile is optional — like Stripe, with no key configured it is simply disabled and the widget renders nothing. To enable it, create a widget in the Cloudflare dashboard (**Turnstile → Add widget**, mode **Managed**, and leave **pre-clearance off**) for your web app's hostname, then set **both** keys together:

| Variable                  | Service | Value                                         |
| ------------------------- | ------- | --------------------------------------------- |
| `TURNSTILE_SECRET_KEY`    | api     | Turnstile secret key (server-side siteverify) |
| `VITE_TURNSTILE_SITE_KEY` | web     | Turnstile site key (public)                   |

⚠️ `VITE_TURNSTILE_SITE_KEY` is **build-time** — it is baked into the web bundle via `import.meta.env`, so the web service must **rebuild** to pick it up (Railway rebuilds automatically when the variable changes). If you set the secret on `api` but not the site key on `web` (or the web app hasn't rebuilt), the widget never renders, no token is sent, and **every signup fails validation**. Always set both together.

#### Optional tuning

Sane defaults — leave these unless you need to change them. All on the **api** service:

| Variable                  | Default        | Purpose                                           |
| ------------------------- | -------------- | ------------------------------------------------- |
| `SIGNUP_THROTTLE_ENABLED` | `true` in prod | Master switch for the signup rate limit           |
| `SIGNUP_THROTTLE_LIMIT`   | `3`            | Max signup-surface attempts per window, per IP    |
| `SIGNUP_THROTTLE_TTL`     | `3600`         | Rate-limit window, in seconds                     |
| `SIGNUP_REQUIRE_MX`       | `true` in prod | Reject emails whose domain publishes no MX record |
| `SIGNUP_MX_TIMEOUT_MS`    | `3000`         | MX lookup timeout, in milliseconds                |
| `SIGNUP_BLOCK_DISPOSABLE` | `true`         | Block known disposable-email domains              |

The boolean vars (`SIGNUP_THROTTLE_ENABLED`, `SIGNUP_REQUIRE_MX`, `SIGNUP_BLOCK_DISPOSABLE`) are set with `true` or `false`. "`true` in prod" means the default is on only when `NODE_ENV=production`; set the variable explicitly to override in either direction.

### Storage configuration (if using file uploads)

| Variable           | Value                                    |
| ------------------ | ---------------------------------------- |
| `STORAGE_PROVIDER` | `s3`, `cloudinary`, `imagekit`, or `gcs` |

Then set the provider-specific keys (AWS keys for S3, etc.). Outside local development the API refuses to start on `local` (or with no `STORAGE_PROVIDER`), and on a provider whose required variables are missing; `pnpm prisma:deploy` stops before it migrates in both cases. Railway Storage Buckets work through the `s3` provider and are private, so `API_URL` must be set. See [Storage](/docs/storage).

### Redis

The API's auth cache and pub-sub publisher fail fast when Redis is slow or unreachable (short connect and command timeouts), so requests fall through to the database instead of hanging. At boot the API logs either `Auth cache Redis connected` or `Auth cache Redis connection failed: <reason>` — check for it after your first deploy.

### Database initialization

Nestled uses versioned Prisma migrations — not `prisma db push`. This gives you a full audit trail, safe deploys, and a migration history that's committed to git. The template ships its first migration (`0_init`) under `libs/api/prisma/src/lib/migrations/`, and every deploy applies committed migrations through the api service's pre-deploy command (`pnpm prisma:deploy`). You don't run migrations against production by hand.

**Changing the schema**

1. Edit the schema in `libs/api/prisma/src/lib/schemas/`.
2. Run `pnpm prisma:migrate` (`prisma migrate dev`) against your **local** database to create and apply a migration.
3. Commit the new folder under `libs/api/prisma/src/lib/migrations/` and deploy — the pre-deploy command applies it.

`pnpm prisma:db-push` is for throwaway prototyping only: a pushed change never reaches production and leaves the next migration to fail.

**A database built with `db push`**

A database created with `db push` before migrations existed must be baselined once: generate the initial migration from the schema (`prisma migrate diff --from-empty --to-schema libs/api/prisma/src/lib/schemas --script`), commit it, and mark it applied on that database with `prisma migrate resolve --applied <name>`. Confirm first that the live database matches the schema.

**Seeding a new production database**

Seeding is a one-time bootstrap for a brand-new database. Railway's PostgreSQL is private by default, so to reach it from your machine enable its **TCP Proxy** (PostgreSQL service → **Settings** → **Networking**), copy the **External** connection URL from the **Connect** tab, and point the seed at it for that one command:

```shell
DATABASE_URL="postgresql://postgres:<PASSWORD>@<TCP_HOST>:<TCP_PORT>/railway" pnpm prisma:seed
```

You can disable the TCP proxy again afterwards to reduce the attack surface.

{% callout type="warning" title="Never run migrate dev or migrate reset against production" %}
`prisma migrate dev` and `prisma migrate reset` are destructive — they can drop and recreate your database. The template guards against this: `prisma.config.ts` blocks `migrate dev` and `migrate reset` whenever the resolved connection (`DIRECT_URL` if set, otherwise `DATABASE_URL`) is not localhost. Only `prisma migrate deploy` is meant to run against production.
{% /callout %}

### Custom domains

After deploying, attach your real domains to each Railway service:

1. Open the service in Railway and go to the **Settings** tab
2. Click **Add Custom Domain** under the Custom Domains section
3. Enter your domain (e.g., `api.yourdomain.com`) and set the port to **3000**
4. Railway will show you DNS records to add to your domain registrar

Repeat this for both your API service and your web service.

{% callout title="Cloudflare users" %}
When adding Railway's DNS records in Cloudflare, **do not proxy** (orange cloud) the records for Railway custom domains — set them to DNS-only (grey cloud). Proxying can interfere with Railway's TLS certificate provisioning.
{% /callout %}

Once your domains are live, update `API_URL` and `SITE_URL` in your Railway environment variables to match. Redeploy both services for the change to take effect.

---

## Docker deployment

The template includes a Dockerfile at `.dev/Dockerfile` that builds and runs the **API** on Node 24 (`node:24.23.0-slim`) as a non-root user. The build context is filtered by the root `.dockerignore`, which keeps `.env`, key files, `.git`, and local database data out of the image. Pass secrets at run time with `-e`, never as `ARG` or `ENV` in the Dockerfile.

### Build the image

```shell
docker build -f .dev/Dockerfile -t my-app .
```

### Run the container

```shell
docker run -p 3000:3000 \
  -e NODE_ENV=production \
  -e DATABASE_URL=postgresql://user:pass@host:5432/db \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -e API_URL=https://api.yourdomain.com \
  -e SITE_URL=https://yourdomain.com \
  my-app
```

### Required external services

Your Docker container needs access to:

- **PostgreSQL 18** — the application database
- **Redis 8.2** — for GraphQL subscriptions and caching

These should be provisioned separately (managed database services, or your own Docker Compose in production).

---

## CI/CD with GitHub Actions

The template includes a GitHub Actions workflow at `.github/workflows/ci.yml` that runs on pushes and PRs to the `develop` branch.

### What the CI pipeline does

The workflow runs as parallel jobs on Node 24, using `nx affected` where it can so only what changed is rebuilt and retested:

- **Static checks** — formatting, `nestled-doctor`, workspace typecheck, and other repository guards
- **Secret scan** — gitleaks over the repository
- **Lint**, **Build** (api and everything else), and **Typecheck**
- **Tests** — API and web unit tests with coverage
- **API e2e** — against real PostgreSQL and Redis service containers
- **Generated artifacts** — checks that generated code is up to date

An optional SonarCloud scan runs at the end **only when a `SONAR_TOKEN` secret is configured** on the repository. Fresh clones without it pass CI unchanged (the workflow logs that the scan was skipped); add a `SONAR_TOKEN` repository secret to enable code-quality analysis automatically — no workflow edit needed.

### Services

The e2e job starts PostgreSQL 18 and Redis 8.2 service containers, pinned to the versions production runs. The Postgres credentials are:

```text
Host: localhost
Port: 5432
User: prisma
Password: prisma
Database: nestled_template_test
```

### Extending for deployment

To add automatic deployment, add a step after the test job:

```yaml
- name: Deploy to Railway
  if: github.ref == 'refs/heads/main'
  run: railway up
  env:
    RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

Or for Docker-based deployments:

```yaml
- name: Build and push Docker image
  run: |
    docker build -f .dev/Dockerfile -t registry.example.com/my-app:${{ github.sha }} .
    docker push registry.example.com/my-app:${{ github.sha }}
```

### Stay current with the template in CI

You can also run the [automatic updater](/docs/updates) on a schedule so template security patches and dependency bumps reach you as reviewable pull requests instead of manual work:

```yaml
- name: Check for Nestled template updates
  run: npx @nestledjs/upgrades apply --branch --pr
```

With `--branch`, `apply` works on a dedicated `nestled-update/*` branch, runs your verification, and with `--pr` opens a PR; an upgrade that can't go in cleanly stays pending rather than being forced. That makes it safe to wire into a scheduled workflow. See [Automatic Updates](/docs/updates) for the full flow.

---

## Production checklist

Before going live, verify each of these:

### Security

- [ ] Set strong, unique `JWT_SECRET`, `API_COOKIE_SECRET`, and `TWO_FACTOR_ENCRYPTION_KEY` (each its own `openssl rand -hex 32`; placeholders stop the API at startup)
- [ ] Set `NODE_ENV=production`
- [ ] Set `ALLOWED_ORIGINS` to only your web app's origin
- [ ] Remove or change default seed user credentials

### Database

- [ ] Use a managed PostgreSQL service (not a local container)
- [ ] Set the api pre-deploy command to `pnpm prisma:deploy` so committed migrations are applied on every deploy
- [ ] Run `pnpm prisma:seed` once for initial data (admin user, countries)
- [ ] Set up database backups

### Email

- [ ] Configure a real SMTP provider (SendGrid, AWS SES, Postmark, etc.)
- [ ] Set `EMAIL_PROVIDER=smtp` (not `mock`)
- [ ] Set `APP_EMAIL` and `APP_SUPPORT_EMAIL` to real addresses
- [ ] Verify email deliverability (SPF, DKIM, DMARC records)

### Billing (if using Stripe)

- [ ] Switch to live Stripe keys (`sk_live_...`, `pk_live_...`)
- [ ] Set up the Stripe webhook endpoint: `{API_URL}/api/webhooks/stripe`
- [ ] Configure webhook events: `checkout.session.completed`, `customer.subscription.*`, `invoice.*`
- [ ] Test the full checkout flow with Stripe test mode first

### Storage (if using file uploads)

- [ ] Use a cloud storage provider (not `local`; the API refuses it outside development unless `STORAGE_ALLOW_LOCAL=true`)
- [ ] Set provider-specific keys and bucket/container names (and `API_URL` for a private S3 bucket)
- [ ] Configure CORS on your storage bucket to allow uploads from `SITE_URL`

### Monitoring

- [ ] Set up error tracking (Sentry, etc.)
- [ ] Monitor the `/api/uptime` (api) and `/healthz` (web) health check endpoints
- [ ] Set up log aggregation
- [ ] Configure alerts for failed deployments and error spikes
