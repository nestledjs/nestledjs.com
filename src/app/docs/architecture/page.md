---
title: Architecture
nextjs:
  metadata:
    title: Architecture
    description: How Nestled structures your full-stack application — monorepo layout, code generation, authentication, and multi-tenancy.
---

Nestled uses an Nx monorepo with a library-based architecture. Applications live in `apps/`, shared code lives in `libs/`, and a code generation pipeline keeps everything in sync with your Prisma schema.

---

## Project structure

```text
my-app/
├── apps/
│   ├── api/                  # NestJS GraphQL API
│   ├── web/                  # React + React Router 7 frontend
│   └── api-e2e/              # E2E tests (Vitest)
├── libs/
│   ├── api/                  # Backend libraries
│   │   ├── config/           # Environment & app configuration
│   │   ├── core/             # Core framework (data-access, feature, models)
│   │   ├── custom/           # Your business logic
│   │   ├── generated-crud/   # Auto-generated CRUD (don't edit)
│   │   ├── integrations/     # Email, SMS, storage, Stripe
│   │   ├── prisma/           # Schema, seeds, migrations
│   │   └── utils/            # Guards, decorators, types
│   ├── shared/               # Code shared between API and web
│   │   ├── apollo/           # Apollo Client configuration
│   │   ├── sdk/              # Auto-generated GraphQL SDK
│   │   ├── styles/           # Tailwind CSS
│   │   └── utils/            # Shared utilities (incl. safe browser storage)
│   ├── web/                  # Web hooks, contexts, layouts, components
│   └── web-ui/               # Component library (Storybook)
├── .dev/                     # Docker Compose (local services), Dockerfile
├── .nestled-updates/         # Upgrade notes and doctor configuration
├── scripts/                  # Dev tooling, test DB management, secrets preflight
└── tools/                    # Workspace tooling (Nx typecheck plugin, fragment-to-select)
```

Some building blocks ship as npm packages rather than as libraries in your workspace, so they update through normal dependency upgrades: `@nestledjs/data-browser` and `@nestledjs/shared-components` (the admin data browser and its UI), `@nestledjs/access-control` (the admin access-control screens), `@nestledjs/mcp` (the [MCP server](/docs/mcp) and its OAuth server), and `@nestledjs/forms`.

Every library uses the `@nestled-template/` path alias prefix, so imports are clean:

```typescript
import { CoreService } from '@nestled-template/api/core/data-access'
import { UserDocument } from '@nestled-template/shared/sdk'
```

---

## Library layers

Backend libraries follow a consistent layering pattern:

- **data-access** — Services, database queries, business logic
- **feature** — GraphQL resolvers, modules, controllers (the public API surface)
- **models** — TypeScript types and GraphQL object types
- **helpers** — Utility functions specific to that library

For example, `libs/api/core/` contains `core/data-access`, `core/feature`, and `core/models`. This separation keeps concerns clean and enables Nx to cache and rebuild only what changed.

---

## Generated vs custom code

This is the most important concept in Nestled. There are two types of code in your project:

### Generated code (overwritten every time)

These files are completely regenerated every time you run `pnpm db-update`. Never edit them — your changes will be lost.

**`libs/api/generated-crud/`** — Admin-only CRUD resolvers for every Prisma model (findOne, findMany, create, update, delete, count), input/output DTOs, typed administrative filters, and database model metadata. Every resolver class is protected by `@AdminOnly()` and `GqlAuthAdminGuard`. This drives the admin tool's data management.

**`libs/shared/sdk/src/__admin/`** — Admin GraphQL fragments, queries, and mutations for every model. Always overwritten to stay in exact sync with your schema. These power the built-in admin dashboard.

**`libs/shared/sdk/src/generated/`** — Auto-generated TypeScript types for all GraphQL operations (both admin and user-facing).

**`libs/api/core/models/`** — TypeScript models generated from the Prisma DMMF.

### Custom code (yours, never overwritten)

The generators preserve these files rather than replacing them. This is where you build your application.

### `libs/api/custom/` — your API logic

The custom library has three folders, each with a distinct purpose:

**`custom/src/lib/default/`** — Additive, model-specific resolver modules you create on demand. If your `Invoice` model needs application behavior, run `nx g @nestledjs/generators:model-extension Invoice`, then define purpose-built operations under `default/invoice/`. These modules do not extend or compose generated admin CRUD. Everything your end users interact with — including logged-in administrators using the application rather than the admin tool — should use explicit operations here or in a plugin.

**`custom/src/lib/plugins/`** — Feature modules for cross-cutting concerns that span multiple models or handle complex features. Auth touches users, sessions, tokens, and emails — so it's a plugin, not a default module. The template includes:

| Plugin            | Purpose                                                                               |
| ----------------- | ------------------------------------------------------------------------------------- |
| `auth/`           | Authentication — register, login, password reset, email verification, JWT, OAuth, 2FA |
| `admin/`          | Admin operations — user emulation, management queries                                 |
| `billing/`        | Stripe subscriptions, checkout, webhook handling                                      |
| `security/`       | Security event tracking, audit logging                                                |
| `storage/`        | Multi-provider file uploads (S3, Cloudinary, ImageKit, GCS, local)                    |
| `api-tokens/`     | Personal, organization, and admin API tokens (bearer authentication)                  |
| `mcp/`            | MCP tools and the host adapter for `@nestledjs/mcp`                                   |
| `access-control/` | Platform access roles and permissions (the admin access-control screens)              |
| `contact-mailer/` | Email sending with templates                                                          |

**`custom/src/lib/middleware/`** — NestJS middleware, such as the API-token middleware that authenticates bearer tokens. Organization context is not set by middleware: Nest middleware runs before guards, so it is resolved and membership-checked by the guards (see [Multi-tenancy](#multi-tenancy)).

### `libs/api/integrations/` — external service providers

A separate library for third-party API integrations. Each integration is a NestJS provider that wraps an external service:

| Integration | Purpose                                                                           |
| ----------- | --------------------------------------------------------------------------------- |
| `email/`    | SMTP email sending (SendGrid, AWS SES, Mailtrap, etc.) with mock mode for testing |
| `sms/`      | Twilio SMS for 2FA delivery                                                       |
| `storage/`  | File storage providers (S3, Cloudinary, ImageKit, GCS, local)                     |
| `stripe/`   | Stripe API client, webhook handling, product/price syncing                        |

When you need to integrate with a new external API (HubSpot, a CRM, a payment processor, etc.), create a new provider in this library.

### `libs/shared/sdk/src/graphql/` — your frontend queries

Application-owned GraphQL fragments, queries, and mutations. As of generators 3.0.3, the SDK generator never creates or deletes per-model files here. Add real documents by feature or model after the corresponding explicit resolver exists; don't rely on generated admin operations for production user-facing features, and don't create empty `.graphql` placeholders.

{% callout title="The golden rule" %}
Never edit generated code — it gets overwritten. All your business logic goes in `custom/` (API) and `sdk/src/graphql/` (frontend). The custom generator preserves your extensions, and the SDK generator preserves existing user-facing documents. When a model needs application behavior, add its custom module deliberately with `model-extension`. If you delete a model, manually review its preserved custom module and SDK folder.
{% /callout %}

{% callout title="Think about your schema first" %}
Because custom code is preserved, the more thought you put into your Prisma schema and application operations upfront, the less cleanup you'll need later. Adding a model automatically updates the admin surface; user-facing behavior stays an explicit design choice.
{% /callout %}

---

## The code generation pipeline

When you run `pnpm db-update`, five things happen:

### Step 1: Generate the Prisma client

`pnpm prisma:generate` regenerates the Prisma client from your current schema. This is explicit because workspaces with `prisma.config.ts` need the client generated before seed code, generated resolvers, or custom services import Prisma.

### Step 2: Generate CRUD resolvers

`nx g @nestledjs/generators:crud` reads your Prisma schema and generates a complete admin GraphQL CRUD API for every model. For each model, you get:

- `{model}` query — read one by ID
- `{models}` query — read many with pagination
- `{models}Count` query — count with filters
- `create{Model}` mutation
- `update{Model}` mutation
- `delete{Model}` mutation

As of generators 3.0.0, every resolver class receives `@AdminOnly()` and `@UseGuards(GqlAuthAdminGuard)`. There is no model- or operation-level override. A schema that still contains the removed `@crudAuth` annotation fails generation before files are written.

This is a deliberate boundary: broad generated inputs, filters, and recursive relation selection power the admin data browser. User-facing operations must instead use custom resolvers with purpose-built inputs, explicit guards, server-derived user or tenant scope, and explicit Prisma `where`/`select` clauses. See [Migrating to 3.0](/docs/migrating-to-3).

### Step 3: Generate TypeScript models

`nx g @nestledjs/generators:models` uses `@prisma/internals` to parse the Prisma DMMF and generate TypeScript classes with GraphQL decorators. These live in `libs/api/core/models/` and are used throughout the API for type-safe resolvers.

Prisma `Json` fields are emitted as `GraphQLJSON`, so object, array, and scalar JSON values are valid GraphQL values.

### Step 4: Maintain the custom API library

`nx g @nestledjs/generators:custom` creates and maintains the custom API library at `libs/api/custom/` — the library and its barrel files. It does not read the Prisma schema, and your existing extensions are never overwritten.

As of generators 2.0.0 this step no longer emits a service + resolver + module shell for every Prisma model. Generated CRUD registers itself through `ApiGeneratedCrudFeatureModule`, so those shells served no purpose. When a specific model needs custom behavior, scaffold it deliberately with `nx g @nestledjs/generators:model-extension <Model>`. See [Migrating to 2.0](/docs/migrating-to-2) if you are coming from 1.1.x.

In generators 3.0.0, these additive modules are also the required home for operations that ordinary users, tenants, or the public can call. They must not import generated CRUD inputs, filters, `ApiCrudDataAccessService`, or its private administrative selection compiler.

### Step 5: Generate the GraphQL SDK

`nx g @nestledjs/generators:sdk` maintains two GraphQL operation source areas:

- **Admin SDK** (`sdk/src/__admin/`) — Overwritten every time. Complete fragments, queries, and mutations for every model with nested relation IDs and count fields. Powers the admin dashboard.
- **Application SDK** (`sdk/src/graphql/<feature>/`) — Fully application-owned. The generator preserves feature and per-model documents and does not seed generic CRUD documents for new models. Organize purpose-built operations by feature or model.

Both sets are processed by GraphQL Code Generator to produce `libs/shared/sdk/src/generated/graphql.ts` — fully typed TypeScript operations for Apollo Client. The SDK generator still maintains the shared core uptime/paging document and SDK configuration.

---

## Authentication

The auth system lives in `libs/api/custom/src/lib/plugins/auth/` and provides registration with email verification, login/logout with JWT tokens in HTTP-only cookies, password reset via email, session tracking with device/IP info, and admin emulation for debugging.

On every request, the JWT strategy validates the session is still active in the database, enabling features like session revocation and "logout everywhere". The template also includes Google and GitHub OAuth plus TOTP-based two-factor authentication.

For the full authentication flow, permission system, guards, and frontend integration, see [Authentication & RBAC](/docs/authentication). For session management details, see [Session Security](/docs/session-security). For OAuth setup, see [OAuth](/docs/oauth). For 2FA configuration, see [Two-Factor Auth](/docs/two-factor-auth).

---

## Multi-tenancy

Nestled uses an organization-based multi-tenancy model where data is scoped to an organization. The organization a request acts on is resolved by the auth guards (`GqlAuthGuard`, `GqlOrganizationScopedGuard`, `AccessPolicyGuard`) through `OrganizationContextService`: from an explicit organization id, an organization-scoped API token, the `x-organization-id` header, or the user's active organization — and it is always checked against the user's current membership in the same request. Resolvers read it with `@CtxOrganizationId()` and scope their Prisma queries with explicit `where` clauses, never with a caller-supplied id that has not been membership-checked.

Organizations add members through an invite system with role-based permissions. Three default roles (Owner, Admin, Member) are created for each organization.

For the full tenant isolation architecture, Prisma extension details, and migration guide, see [Tenant Isolation](/docs/tenant-isolation). For role and permission details, see [Authentication & RBAC](/docs/authentication).

---

## API architecture

### NestJS + GraphQL

The API is a NestJS application using Apollo Server 5 with GraphQL. Key architectural decisions:

- **Webpack build** with `ts-loader` (transpileOnly for speed)
- **Express 5** as the HTTP platform
- **GraphQL subscriptions** via `graphql-ws` + Redis PubSub
- **Query complexity analysis** to prevent expensive queries (configurable limit)

### Module composition

The app module composes three tiers:

1. **Core modules** — Framework-level: Apollo config, Prisma service, PubSub
2. **Generated CRUD modules** — One per Prisma model, auto-generated
3. **Plugin modules** — Hand-maintained business logic (auth, billing, admin, etc.)

### Security middleware

The API bootstraps with a security middleware stack:

- **Helmet** — HTTP security headers, with a Content Security Policy that allows the GraphQL playground
- **CORS** — Configurable origin validation
- **Cookie parser** — For session token extraction
- **HTTPS redirect** — Redirects HTTP to HTTPS in production (via X-Forwarded-Proto)
- **Raw body parsing** — For Stripe webhook signature verification

---

## Web architecture

### React Router 7

The frontend uses React Router 7 with server-side rendering. Routes are declared explicitly in `apps/web/app/routes.tsx`, which maps URLs to the files under `apps/web/app/routes/`:

```text
apps/web/app/routes/
├── _layout.tsx                    # Root shell (global context, Apollo)
├── _public/                       # Public and auth pages
│   ├── login.tsx
│   ├── register.tsx
│   ├── forgot-password.tsx
│   ├── reset-password.tsx
│   └── verify-email.tsx
├── _authenticated/                # Layout for signed-in areas
├── settings/                      # Profile, security, organization, members,
│                                  #   billing, API tokens, AI & MCP, ...
├── admin/                         # Platform admin: users, organizations, billing,
│                                  #   data browser, access control, audit logs, ...
├── members/
├── pricing.tsx
├── checkout/
├── mcp-connect.tsx                # MCP OAuth consent page
├── healthz.ts                     # Web health check
└── logout.tsx
```

Layout routes (`_layout.tsx`, `_public/`, `_authenticated/`) apply layout wrappers — the authenticated layout checks for a valid session, and the public layout provides the auth page shell. `/healthz` sits outside every layout, so the deploy health check never calls the API.

### State management

- **Apollo Client 4** for server state (GraphQL queries and mutations)
- **Jotai** for client-side state (atoms)
- **React Router loaders** for route-level data fetching with SSR

### Styling

Tailwind CSS 4 with the Vite plugin for zero-config setup. The shared styles library at `libs/shared/styles/` provides the base Tailwind import.

### Browser storage

Some browsers block `localStorage` and `sessionStorage` (Safari with "Block All Cookies", some in-app browsers and privacy modes), and merely reading them then throws. Use `safeLocalStorage` and `safeSessionStorage` from `@nestled-template/shared/utils` (`get`, `set`, `remove`, `isAvailable`), which treat any failure, and a server render, as "not stored". A lint rule in the root `eslint.config.mjs` fails on direct use of either storage object outside the helper and tests.

The root layout renders `<SafeScrollRestoration />` (from `apps/web/app/safe-scroll-restoration.tsx`) instead of React Router's `<ScrollRestoration />`. It uses React Router's own scroll-restoration hook and the same inline restore script, but with every storage access guarded, so a browser that blocks storage loses only the saved scroll position, not the page.

---

## Integrations

### Stripe billing

Full subscription lifecycle management:

- Product and price syncing from Stripe
- Checkout session creation
- Webhook handling for subscription events (created, updated, deleted, invoice paid/failed)
- Subscription status tracking per organization
- Test mode works with `stripe listen --forward-to localhost:3000/api/webhooks/stripe`

### Email

Multi-provider email with templates — SMTP for production (SendGrid, AWS SES, Mailtrap), mock mode for CI/testing, and Mailhog for local development. See [Email](/docs/email) for setup and template customization.

### File storage

Multi-provider file uploads with S3 (and S3-compatible services), Cloudinary, ImageKit, GCS, and local storage (development only). Set `STORAGE_PROVIDER` in your `.env` and configure the provider-specific keys. See [Storage](/docs/storage) for provider comparison and configuration.

### SMS

Twilio integration for SMS-based two-factor authentication.

---

## Tech stack

| Layer             | Technology              | Version         |
| ----------------- | ----------------------- | --------------- |
| Runtime           | Node.js                 | 24 LTS (24.23+) |
| Package manager   | pnpm                    | 10.33           |
| Monorepo          | Nx                      | 24.1            |
| Language          | TypeScript              | 6.0             |
| API framework     | NestJS                  | 12.x            |
| API protocol      | GraphQL (Apollo Server) | 5.x             |
| Database ORM      | Prisma                  | 7.x             |
| Database          | PostgreSQL              | 18              |
| Frontend          | React                   | 19.1            |
| Routing           | React Router            | 7.x             |
| GraphQL client    | Apollo Client           | 4.x             |
| Styling           | Tailwind CSS            | 4.x             |
| Build (API)       | Webpack                 | 5.x             |
| Build (Web)       | Vite                    | 8.x             |
| Testing (API)     | Jest                    | 30.x            |
| Testing (Web/E2E) | Vitest                  | 4.x             |
| Linting           | ESLint                  | 10.x            |
| Auth              | Passport JWT            | —               |
| Billing           | Stripe                  | 22.x            |
| Email             | Nodemailer              | 10.x            |
| Caching           | Redis (ioredis)         | 8.2 (server)    |
| Component library | Storybook               | 10.x            |

NestJS 12 is ESM-only, and Jest loads it only on Node 24.9 or later with `--experimental-vm-modules` (already set on the Jest targets).
