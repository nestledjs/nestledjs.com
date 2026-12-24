---
title: Authentication & RBAC
nextjs:
  metadata:
    title: Authentication & RBAC
    description: How Nestled handles authentication, role-based access control, organization-scoped permissions, guards, and frontend integration.
---

Nestled implements multi-tenant authentication with role-based access control. Every user belongs to one or more organizations, and their permissions are determined by their role within each organization.

---

## Architecture overview

The system is built on these core principles:

1. **Organization-scoped security** -- all user data is scoped to organizations
2. **Role-based permissions** -- roles grant specific permissions within an organization
3. **Permission granularity** -- permissions follow a `subject:action` pattern (e.g., `member:invite`, `organization:update`)
4. **Fresh authorization** -- membership and permissions are read from the database on every request; caches only batch lookups and remember which organization to select
5. **Session-based JWT** -- JWTs contain session IDs and a per-user auth generation, so they can be revoked
6. **Declared access** -- every GraphQL operation declares its access level (`@Public()`, `@Authenticated()`, `@AdminOnly()`), and `GlobalAuthGuard` refuses anything undeclared

### Data model

```text
User
  -> activeOrganizationId -> Organization
  -> OrganizationMember[] (many-to-many via membership)
       -> organizationId -> Organization
       -> roleId -> Role
              -> permissions[] -> Permission (many-to-many)
```

---

## Authentication flow

### Login process

1. User submits `login` mutation with email/password
2. `AuthService.login()` validates credentials with bcrypt (cost factor 10) and adds a 100-200ms random delay to every failure to prevent timing attacks
3. If the account has two-factor authentication enabled, the mutation returns `requires2FA: true` and a 5-minute `tempToken` instead of a session; the client finishes with `complete2FALogin` (see [Two-Factor Auth](/docs/two-factor-auth))
4. Creates a `UserSession` with device/IP info and an expiry
5. Signs a JWT with the payload:

```typescript
{
  userId: string
  sessionId: string
  authGeneration: number // must equal User.authGeneration
  isEmulating?: boolean
  originalAdminId?: string
  adminAuthGeneration?: number // emulation tokens only
}
```

6. Sets an HTTP-only cookie with the JWT token

Session tokens last 7 days, or 30 days with "Remember me". Emulation tokens last 1 hour.

### Session cookie

| Setting  | Value                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------ |
| Name     | `VITE_COOKIE_NAME`, default `__session` (shared by the API and the web app)                            |
| Flags    | `HttpOnly`, `SameSite=Lax`, `Path=/`; `Secure` when `NODE_ENV=production`                              |
| `Domain` | From `API_COOKIE_DOMAIN`: host-only for `localhost`, `127.0.0.1` or `[::1]`; otherwise the first entry |

`API_COOKIE_NAME` is not read; the API refuses to start if it is set to a name other than the session cookie name. For split web/API subdomain deploys (`app.example.com` + `api.example.com`), set `API_COOKIE_DOMAIN=.example.com` on the API **and** the web service, so the web server can expire the same cookie on sign-out.

### Lockout and rate limits

- **Account lockout** -- 5 wrong passwords lock the account for 15 minutes. An admin with the `platform.users.manage` platform permission can lift it with `unlockAccount`.
- **Login throttle** -- `login`, `forgotPassword` and code entry are limited to `LOGIN_THROTTLE_LIMIT` (10) per `LOGIN_THROTTLE_TTL` (900 seconds) per client IP and account, and `LOGIN_THROTTLE_IP_LIMIT` (100) per client IP across all accounts. Set `LOGIN_THROTTLE_ENABLED=false` to turn both off.
- **Client IP** -- the limits key on Express's `req.ip`, so set `TRUST_PROXY_HOPS` to the number of proxies in front of the API (1 on Railway, Heroku and Fly). Left at `0` behind a proxy, every user shares the proxy's address.

### Revoking tokens

Every token carries the user's `authGeneration`. A password reset, account deletion, an admin's forced password reset or deactivation increments it, which invalidates every JWT and API token issued before. Changing your password keeps the current session and invalidates the others.

### JWT strategy

The JWT strategy extracts tokens from both the Authorization header and cookies (priority to header). On every request, it checks that the token is a session credential, that the user is active, and that the token's auth generation and session are still current, then attaches the user to `req.user`.

```typescript
async validate(req: Request, payload: AuthTokenClaims): Promise<User> {
  // The 2FA hand-off token and tokens signed for another purpose are never sessions
  if (!payload?.userId || !isSessionCredential(payload)) {
    throw new UnauthorizedException('Invalid JWT payload.')
  }
  const user = await this.auth.validateUser(payload.userId)
  if (!user || user.isActive === false) {
    throw new UnauthorizedException('User from token not found or invalid.')
  }
  // Auth generation, session validity/ownership/expiry, and the admin's generation for emulation
  if (!(await this.auth.isTokenCurrent(payload, user))) {
    throw new UnauthorizedException('Session has been invalidated.')
  }
  return user
}
```

This allows both API clients (Authorization header) and web browsers (cookies) to authenticate. A few details:

- **API tokens** -- a bearer value that is a 64-character hex string is treated as an API token, not a JWT. An organization-scoped token pins the request to its organization; sending `X-Organization-ID` for another one is refused with a 403 `API_TOKEN_ORGANIZATION_MISMATCH`.
- **Duplicate cookies** -- when a browser sends more than one session cookie (for example a host-only and a parent-domain cookie), the API uses the newest one whose signature verifies.
- **Email verification** -- with `REQUIRE_EMAIL_VERIFICATION=true`, an unverified account is refused with a 403 `EMAIL_NOT_VERIFIED` on every operation except the ones marked `@AllowUnverifiedEmail()`.

### 401 versus 403

The API answers 401 (`UNAUTHENTICATED`) only when the session or token is missing, invalid or expired, and the web app signs the user out only on such an answer. Every other refusal is a 403, often with its own `extensions.code`, and the web keeps the session:

| Code                            | Meaning                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------- |
| `ORGANIZATION_CONTEXT_REQUIRED` | No active organization, or one the user no longer belongs to                            |
| `EMAIL_NOT_VERIFIED`            | The account must verify its email first                                                 |
| `REAUTHENTICATION_REQUIRED`     | A sensitive change needs the current password (or a mailed code)                        |
| `TWO_FACTOR_ATTEMPTS_EXCEEDED`  | A pending two-factor sign-in used up its code attempts                                  |
| `API_TOKEN_*_MISMATCH`          | A valid API token used for another organization, or outside the resource it is bound to |

Use `forbiddenWithCode(code, message)` from `@nestled-template/api/utils` for refusals of your own. Never throw `UnauthorizedException` for anything but a dead session, or users get signed out.

---

## Organization context

In a multi-tenant system, every request must be scoped to an organization. `GqlAuthGuard`, `GqlOrganizationScopedGuard` and `AccessPolicyGuard` load organization context through `OrganizationContextService`, which picks the organization in this order:

1. **Scoped API token** -- the organization an organization-scoped API token is bound to
2. **Header override** -- `X-Organization-ID` header for explicit selection
3. **Active organization** -- the user's `activeOrganizationId` field
4. **Redis cache** -- cached active organization, used only as a selection hint

Whichever organization is selected, the user's membership, role and permissions are then read from the database for this request. A cached permission snapshot never authorizes a request, and with no membership there is no context (a 403 `ORGANIZATION_CONTEXT_REQUIRED` where one is required).

The loaded context includes the organization ID, user ID, role, and permissions. Super admins automatically receive an `all:manage` permission that grants full access.

### OrganizationContext type

```typescript
interface OrganizationContext {
  organizationId: string
  userId: string
  roleId: string
  roleName: string
  permissions: Array<{ subject: string; action: string }>
}
```

### Me query

The `me` query returns the signed-in user, including `activeOrganizationId`. The web app loads organizations, memberships and permissions with a separate `myOrganizations` query:

```graphql
query Me {
  me {
    id
    firstName
    activeOrganizationId
  }
}

query MyOrganizationsWithMembers {
  myOrganizations {
    id
    name
    members {
      userId
      role {
        name
        permissions {
          subject
          action
        }
      }
    }
  }
}
```

---

## Permission system

### Permission model

```prisma
model Permission {
  id          String  @id @default(uuid())
  action      String
  subject     String
  description String?
  roles       Role[]  @relation("RolePermissions")

  @@unique([action, subject])
}
```

Permissions follow the `subject:action` pattern where **subject** is the resource (e.g., `member`, `billing`, `organization`) and **action** is the operation (e.g., `read`, `create`, `update`, `delete`, `manage`).

These are **organization** permissions. Cross-tenant operator work uses a separate set of **platform** roles and dotted permission keys such as `platform.users.read` and `platform.audit.read`, stored in their own `PlatformRole`, `PlatformPermission` and `PlatformRoleAssignment` tables. Both catalogs are code-owned and seeded; administrators compose roles from them but cannot invent keys.

### Usage in resolvers

Declare the policy on the operation with a scoped decorator. Each one applies `@Authenticated()`, `GqlAuthGuard` and `AccessPolicyGuard`:

```typescript
@Mutation(() => String)
@RequireOrganizationPermission(['member:invite'], {
  organizationIdPath: 'input.organizationId',
})
async createOrganizationInvitation(
  @CtxUser() user: User,
  @Args('input') input: CreateInvitationInput,
) {
  // The service still proves that the records it touches belong to input.organizationId
  return this.service.createOrganizationInvitation(user.id, input)
}

@RequirePlatformPermission('platform.audit.read')
adminAuditLogs() {}
```

- Listing several keys admits a caller holding **any** of them. Use `RequireAllOrganizationPermissions` or `RequireAllPlatformPermissions` when every key is required.
- `organizationIdPath` names the argument that carries the target organization. The guard verifies membership in **that** organization rather than trusting the active one. Without it, the request's organization context is used.
- `all:manage`, `platform.*` and super admins grant their wildcard scopes. An ordinary `manage` action does not imply `read`.
- A permission says the caller may attempt the operation. It never proves that a record belongs to the organization: keep that check in the service.

Do not hide operation-level checks inside resolver bodies with `hasPermission` or `requirePermission`. `nestled-doctor` flags that pattern because the policy can no longer be audited from the operation. See [Granular RBAC](/docs/granular-rbac) for the role-management screens.

---

## Role definitions

Three default system roles are created for each organization from a catalog of 18 permissions:

### Organization Owner

Holds all 18 permissions, including `organization:delete`, `billing:manage` and the `role:*` permissions. Can delete the organization and transfer ownership. Cannot be removed from the organization. Only an owner can make someone else an Owner, and doing so asks for their current password (or a mailed code).

### Organization Admin

Can update organization settings, invite members and manage teams, but cannot change member roles, remove members, manage billing, or delete the organization:

- `organization:read`, `organization:update`
- `member:read`, `member:invite`
- `role:read`
- `team:read`, `team:create`, `team:update`, `team:delete`
- `billing:read`, `audit:read`

### Organization Member

Read-only access: `organization:read`, `member:read`, `role:read`, `team:read`.

Owners can add custom roles under **Settings > Roles**. Role assignment and role editing enforce a grant ceiling: nobody can create or assign a role holding a permission they lack.

### Super admin

Users with `isSuperAdmin: true` automatically receive `all:manage` for every organization and every platform permission, bypassing normal permission checks. It is a break-glass root path; delegate operator work with platform roles instead.

### Emulation

Support staff with the `platform.users.emulate` permission (or a super admin) can emulate a user. Emulation never targets a super admin or anyone with equal or higher platform access. The emulation token lasts 1 hour, carries a session owned by the admin, and ends when the admin's sessions are revoked. An emulated session cannot confirm sensitive changes such as creating API tokens, deleting the account or transferring ownership.

---

## Guards and decorators

### Available guards

| Guard                        | Purpose                                                                                |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| `GlobalAuthGuard`            | Global; refuses any operation that does not declare its access level                   |
| `GqlAuthGuard`               | JWT/API token authentication + organization context loading                            |
| `GqlAuthAdminGuard`          | Requires `isSuperAdmin`                                                                |
| `GqlOrganizationScopedGuard` | Requires organization context                                                          |
| `AccessPolicyGuard`          | Enforces the scoped permission decorators (applied by the decorators themselves)       |
| `GqlThrottlerGuard`          | Rate limit keyed on client IP (signed-out mutations)                                   |
| `GqlUserThrottlerGuard`      | Rate limit keyed on the signed-in user; list it after the auth guard                   |
| `AccountConfirmationGuard`   | Requires the current password or a mailed code for sensitive changes; after auth guard |

### Available decorators

| Decorator                                                                   | Purpose                                                               |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `@Public()` / `@Authenticated()` / `@AdminOnly()`                           | Declare the operation's access level (required on every one)          |
| `@RequireOrganizationPermission()` / `@RequireAllOrganizationPermissions()` | Declare an organization permission policy                             |
| `@RequirePlatformPermission()` / `@RequireAllPlatformPermissions()`         | Declare a platform permission policy                                  |
| `@AllowUnverifiedEmail()`                                                   | Open an operation to accounts that have not verified email            |
| `@RequireVerifiedEmail()`                                                   | Require a verified email when `VERIFY_BEFORE_SENSITIVE_ACTIONS` is on |
| `@CtxUser()`                                                                | Extract authenticated user from request                               |
| `@CtxOrganization()`                                                        | Extract full organization context                                     |
| `@CtxOrganizationId()`                                                      | Extract just the organization ID                                      |

### Guard ordering

`@Public()`, `@Authenticated()` and `@AdminOnly()` only declare intent; pair `@Authenticated()` with the guard that performs the check. Guards listed in `@UseGuards` run in order, so the authentication guard comes first:

```typescript
@Mutation(() => Boolean)
@UseGuards(GqlAuthGuard, GqlUserThrottlerGuard)
@Authenticated()
@AllowUnverifiedEmail()
resendMyVerificationEmail(@CtxUser() user: User) {}
```

Every GraphQL root operation must carry an auth guard unless it is listed, with a reason, in `.nestled-updates/security/public-operations.json`. `nestled-doctor` checks this.

---

## Frontend integration

### Global context provider

The frontend stores authentication and organization state in React Context:

```typescript
interface GlobalProviderContextValue {
  user?: MeQuery['me'] | null
  organizations?: AuthOrganization[]
  activeOrganization?: AuthOrganization | null
  activeOrganizationMember?: AuthOrganizationMember | null
}

export function useGlobalCtx() {
  const context = React.useContext(GlobalContext)
  if (!context) {
    throw new Error('useGlobalCtx must be used within a GlobalContextProvider')
  }
  return context
}
```

### Permission component

The `RequirePermission` component conditionally renders children based on the user's permissions:

```typescript
<RequirePermission permission="member:invite">
  <InviteButton />
</RequirePermission>

// Any of multiple permissions
<RequirePermission anyOf={["member:invite", "member:update"]}>
  <ManageMembers />
</RequirePermission>

// All of multiple permissions
<RequirePermission allOf={["member:invite", "member:update"]}>
  <FullMemberManagement />
</RequirePermission>
```

### Apollo Client organization header

The Apollo client automatically includes the active organization ID with every GraphQL request via the `X-Organization-ID` header. The shared organization switch stores the new `activeOrganizationId` in local storage (through `safeLocalStorage`, so a browser that blocks storage does not break the page) whenever the user switches organizations.

The bundled organization switcher reloads the page after a successful switch so Apollo data, route loaders, and the active membership/permission context are rebuilt under the new organization. If you implement switching without a reload, you must explicitly clear or evict organization-scoped cached data and refresh that context after updating the header source. See [Organization switching](/docs/tenant-isolation#organization-switching) for the complete sequence.

---

## Caching strategy

### Three-tier architecture

```text
Request arrives
    -> TIER 1: Request-level cache (req.organizationContext)
    -> TIER 2: Redis cache (10-15 min TTL)
    -> TIER 3: DataLoader (batches DB queries)
    -> Database
```

**Tier 1** -- attached to the Express request by the auth guards, and reused within the request only when it was built for the same user and organization.

**Tier 2** -- Redis (enabled when `REDIS_URL` points at a non-local server) with key-specific TTLs:

- `auth:session:{sessionId}` -- 15 min
- `auth:membership:{userId}:{organizationId}` -- 10 min
- `auth:user-active-org:{userId}` -- 15 min
- `auth:user:{userId}` -- 10 min

Redis never authorizes a request on its own: the token check and the membership/permission lookup read the database on every request, because a role change made elsewhere (admin CRUD, another transaction) may not have invalidated the cache. The cached active organization only decides which organization to look up. If Redis is unreachable the API falls back to the database rather than refusing the request.

**Tier 3** -- DataLoader batches multiple membership lookups into a single database query per request tick.

---

## Security event tracking

All security-relevant operations are logged to the `SecurityEvent` table:

```typescript
enum SecurityEventType {
  PASSWORD_CHANGED
  EMAIL_CHANGED
  TWO_FACTOR_ENABLED
  TWO_FACTOR_DISABLED
  RECOVERY_CODES_GENERATED
  ACCOUNT_LOCKED
  ACCOUNT_UNLOCKED
  SUSPICIOUS_LOGIN_ATTEMPT
  PASSWORD_RESET_REQUESTED
  EMAIL_VERIFICATION_REQUESTED
  LOGIN_LOCATION_CHANGE
  API_TOKEN_CREATED
  API_TOKEN_REVOKED
  API_TOKEN_ROTATED
  TWO_FACTOR_CODE_REJECTED
}
```

---

## Seed data

Permissions are seeded globally (not organization-specific) using `upsert` to safely re-run. Roles are created per organization when a new organization is registered, linking the appropriate permissions. The platform permission catalog and the root platform role are seeded the same way; the seed mirrors `isSuperAdmin` users onto the root role and removes it from users whose flag has been cleared.

See the [Architecture](/docs/architecture) page for how the seed pipeline fits into the overall code generation flow.
