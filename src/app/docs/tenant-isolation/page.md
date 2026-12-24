---
title: Tenant Isolation
nextjs:
  metadata:
    title: Tenant Isolation
    description: Multi-tenant data isolation in Nestled — organization context, scoped permission decorators, service-level scoping, and organization setup.
---

Nestled isolates tenants with a layered approach: every request resolves an organization from a verified membership, every role-gated operation declares the permission it needs, and every service query names the organization it reads or writes.

{% callout type="warning" title="There is no automatic query filter" %}
The template does not inject `organizationId` into Prisma queries for you. Isolation depends on each service scoping its own queries to the organization the request was authorized for. A permission check alone never proves that a record belongs to that organization.
{% /callout %}

---

## Architecture

### Layer 1: Organization context (request layer)

The auth guards (`GqlAuthGuard`, `GqlOrganizationScopedGuard` and `AccessPolicyGuard`) call `OrganizationContextService.attach()` on every request:

1. Pick the organization: an organization-scoped API token's organization, else the `X-Organization-ID` header, else the user's `activeOrganizationId`, else the cached active organization
2. Read the user's membership in that organization from the database
3. Load the user's role and permissions for that organization
4. Attach `OrganizationContext` to the request, or leave it unset when there is no membership

Membership and permissions are read fresh for each request; a cached permission snapshot never authorizes one. An operation that needs organization context and has none answers 403 `ORGANIZATION_CONTEXT_REQUIRED`, a refusal the web app shows without signing the user out.

### Layer 2: Scoped permission decorators (authorization layer)

Declarative permission checking, enforced by `AccessPolicyGuard`:

```typescript
@Mutation(() => Organization)
@RequireOrganizationPermission(['organization:update'])
async userUpdateOrganization(
  @CtxUser() user: User,
  @CtxOrganizationId() organizationId: string,
  @Args('input') input: UserUpdateOrganizationInput,
) {
  // Only executes if the user holds organization:update in this organization
}
```

When an operation names its target organization in its arguments, pass `organizationIdPath` (for example `'input.organizationId'`). The guard then verifies membership in **that** organization instead of trusting the active one.

### Layer 3: Service-level scoping (data layer)

Services query through `ApiCoreDataAccessService` with explicit Prisma arguments, and every query on organization-owned data includes the authorized `organizationId`:

```typescript
const team = await this.data.team.findFirst({
  where: { id: input.teamId, organizationId },
})
if (!team) throw new NotFoundException('Team not found')
```

### Layer 4: Context decorators (developer experience)

Easy access to organization context in resolvers:

```typescript
@CtxOrganization()     // Full organization context with permissions
@CtxOrganizationId()   // Just the organization ID
@CtxUser()             // Authenticated user
```

---

## How to use

### Read organization data

```typescript
@Query(() => [Team])
@UseGuards(GqlOrganizationScopedGuard)
@Authenticated()
async myTeams(@CtxOrganizationId() organizationId: string) {
  return this.data.team.findMany({ where: { organizationId } })
}
```

`GqlOrganizationScopedGuard` authenticates the caller and requires an organization context. Every operation must also declare its access level (`@Authenticated()` here); `GlobalAuthGuard` refuses operations that declare none.

### With permission checks

```typescript
@Mutation(() => Team)
@RequireOrganizationPermission(['team:create'])
async createTeam(
  @CtxOrganizationId() organizationId: string,
  @Args('input') input: CreateTeamInput,
) {
  return this.data.team.create({
    data: {
      name: input.name,
      organizationId, // always set explicitly
    },
  })
}
```

### Keep policy on the operation

Declare permission policy with the scoped decorators rather than calling `hasPermission` or `requirePermission` inside resolver bodies. `nestled-doctor` flags inline checks because they hide the operation's contract from review. Checks that depend on the record itself (ownership, state transitions, field visibility) still belong in the service. See [Authentication & RBAC](/docs/authentication#permission-system).

---

## Frontend integration

### Organization switching

Switching organizations changes three pieces of state that must stay aligned:

1. **Server state** — `switchActiveOrganization` validates membership and updates the user's `activeOrganizationId`.
2. **Request context** — `activeOrganizationId` in local storage (read and written through `safeLocalStorage`) supplies the `X-Organization-ID` header on subsequent Apollo requests.
3. **Client state** — cached queries, route-loader data, and the active membership/permission context must be rebuilt for the new organization.

The mutation is:

```graphql
mutation {
  switchActiveOrganization(input: { organizationId: "org-123" }) {
    id
    activeOrganizationId
  }
}
```

Every switch in the template (the organization picker, the header switcher and `AuthContext.switchOrganization`) goes through one shared hook, `useSwitchActiveOrganization`. It runs the mutation, and only once the API accepts it writes the answer to the Apollo cache and stores the new ID for the header; a refused switch stores nothing, and an answer that arrives after the user signed out is dropped. The bundled `OrganizationSwitcher` then reloads the page. That reload is intentional: it discards the in-memory Apollo cache and reconstructs route loaders, organization data, and permissions with the new header.

{% callout type="warning" title="Treat an organization switch as a cache boundary" %}
Never leave organization-scoped results from the previous organization in the active Apollo cache. Stale teams, members, invoices, or permissions can make the switch appear broken and, more importantly, show data from the wrong tenant.
{% /callout %}

If you replace the page reload with a fully client-side transition, preserve the same boundary explicitly: update the local-storage/header source before issuing new queries, evict or reset all organization-scoped Apollo data, and refresh the active user, membership, permission, and route-loader context. A broad `client.resetStore()` is one option; targeted eviction is also valid if every organization-scoped field is covered. A reload and a cache reset are alternative strategies, not two required consecutive steps.

### Per-request header override

For API clients or a request that intentionally targets a different organization without changing the user's active organization, set the header directly. The user must still be a member of that organization. An organization-scoped API token cannot be pointed at another organization this way: the request is refused with 403 `API_TOKEN_ORGANIZATION_MISMATCH`.

```typescript
const client = new ApolloClient({
  link: new HttpLink({
    headers: {
      'X-Organization-ID': 'org-123',
    },
  }),
})
```

---

## Important considerations

### Models that are not organization-scoped

Some models are intentionally not scoped to organizations:

- **User** -- users can belong to multiple organizations
- **Email**, **PhoneNumber**, **Address** -- can belong to a user or an organization
- **Country** -- global reference data
- **Permission**, **Plan** -- system-level data

For dual-ownership models, check both `userId` and `organizationId` explicitly.

{% callout type="warning" title="Keep generated CRUD out of application code" %}
Use the injected `ApiCoreDataAccessService` with explicit Prisma arguments for application queries. Generated CRUD is admin-only: application resolvers must not import `ApiCrudDataAccessService`, generated CRUD DTOs, or its recursive selector, because generic filters and relation selection would let a caller query across tenants. ESLint and `nestled-doctor` enforce this boundary.
{% /callout %}

---

## Adding new models

1. Add the model to your Prisma schema with an `organizationId` field
2. Run `pnpm db-update` to regenerate the client, API and SDK
3. Add any new permission keys to the organization permission catalog seed, in the same change as the operations that use them
4. Write purpose-built resolvers with `@RequireOrganizationPermission(...)`, and scope every query in the service by `organizationId`
5. Add refusal tests: another organization's record, a missing permission, and a missing organization context

---

## Debugging

### Enable query logging

```shell
LOG_PRISMA_QUERIES=true pnpm dev:api
```

Check that every query on organization-owned data carries the organization in its `WHERE` clause:

```sql
SELECT * FROM "Team" WHERE "id" = $1 AND "organizationId" = $2
```

`LOG_PRISMA_QUERIES` is ignored when `NODE_ENV=production`, because query parameters contain user data.

### Check organization context

```typescript
@Query(() => String)
@UseGuards(GqlOrganizationScopedGuard)
@Authenticated()
async debugContext(@CtxOrganization() org: OrganizationContext) {
  return JSON.stringify(org, null, 2)
}
```

Returns:

```json
{
  "organizationId": "org-123",
  "userId": "user-456",
  "roleId": "role-789",
  "roleName": "Owner",
  "permissions": [
    { "subject": "organization", "action": "update" },
    { "subject": "member", "action": "invite" }
  ]
}
```

---

## Performance

Organization context costs one membership lookup per request. Within a request the context is reused, and DataLoader batches membership lookups; Redis remembers each user's active organization. Permissions are deliberately not served from a cross-request cache, so a role change takes effect on the next request.

See [Authentication & RBAC](/docs/authentication#caching-strategy) for details on the three-tier caching strategy.

---

## Organization setup

### Registration flow

When a new user registers, the backend automatically creates a default organization with three roles (Owner, Admin, Member), assigns the user as Owner, and sets it as their active organization. The organization is named from the signup form, or after the user's first name. With `REQUIRE_EMAIL_VERIFICATION=true`, the organization is created when the account verifies its email instead.

Removing a member, or deleting an organization, clears `activeOrganizationId` for every user whose active organization it was, in the same transaction.
