---
title: Session Security
nextjs:
  metadata:
    title: Session Security
    description: Session tracking and management in Nestled — device detection, IP tracking, concurrent session limits, and logout everywhere.
---

Nestled tracks every login as a database-backed session with device and IP information. This enables features like "view active sessions", "logout from a specific device", and "logout everywhere".

---

## How it works

Every time a user logs in, registers, or authenticates via OAuth, the system creates a `UserSession` record. The session ID is embedded in the JWT payload so the API can validate or revoke sessions on every request.

Each session expires with the token issued for it: 7 days, or 30 days with "Remember me". An emulation session lasts 1 hour and belongs to the admin who started it, so revoking the admin's sessions ends the emulation too. On every request the API checks that the token's session is still valid, belongs to the token's user, and has not passed its `expiresAt`. It also checks the token's auth generation, which lets the API revoke every token a user holds at once (see [Revoking sessions](#revoking-sessions)).

---

## Session service

Located at `libs/api/custom/src/lib/plugins/auth/session.service.ts`, the session service provides:

| Method                                                              | Purpose                                         |
| ------------------------------------------------------------------- | ----------------------------------------------- |
| `createSession(userId, sessionInfo, twoFactorVerified, expiresAt?)` | Create a new session with device/IP tracking    |
| `validateSession(sessionId)`                                        | Check if a session exists and is valid          |
| `invalidateSession(sessionId)`                                      | Invalidate a specific session                   |
| `invalidateAllUserSessions(userId, exceptSessionId?)`               | Logout everywhere                               |
| `getUserActiveSessions(userId)`                                     | Get all valid, unexpired sessions for a user    |
| `detectNewLocationOrDevice(userId, sessionInfo)`                    | Anomaly detection for new devices/IPs           |
| `extractSessionInfo(request)`                                       | Extract device and IP info from an HTTP request |
| `cleanupOldSessions(daysOld)`                                       | Remove old invalid sessions                     |

---

## Security features

### Concurrent session limits

`SESSION_MAX_CONCURRENT` sets how many active (valid, unexpired) sessions one user may hold at once. The default is 5.

```shell
# .env — optional
SESSION_MAX_CONCURRENT=5
```

Signing in past the limit ends the user's least recently active session (the one with the oldest `lastActiveAt`) to make room for the new one; the user is not refused. If the user already holds more sessions than the limit — for example after you lower it — enough of the least recently active ones are ended to bring them back under it.

The value must be a whole number of at least 1, or the API refuses to start: config validation (`libs/api/config/src/lib/validation.ts`) rejects `0`, negative and fractional values, since a limit of 0 would sign every user out on each sign-in. `configuration.ts` maps the variable to the `session.maxConcurrent` key that `SessionService` reads.

### Device detection

The session service parses the `User-Agent` header to identify the browser and operating system for each session.

### IP tracking

IP addresses are extracted with proxy support via `X-Forwarded-For` and `X-Real-IP` headers.

### New location detection

The system compares the current IP and device against the user's sessions from the last 30 days to flag logins from unfamiliar locations or devices.

### Activity tracking

`lastActiveAt` moves forward at most once an hour per session, in a single conditional write that never fails the request. Emulation sessions do not count as the user's activity.

---

## Revoking sessions

| Event                                                         | Effect                                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `logout`                                                      | Ends the session the presented token names, if it belongs to that token's user |
| `invalidateSession(sessionId)`                                | Ends one of the caller's own sessions                                          |
| `invalidateAllSessions`                                       | Ends all of the caller's sessions except the current one                       |
| `changePassword`                                              | Ends every other session; the current one stays signed in                      |
| Password reset                                                | Ends every session and increments the user's auth generation                   |
| Account deletion, admin deactivation or forced password reset | Increments the auth generation                                                 |

Incrementing `User.authGeneration` invalidates every JWT, API token, emulation token and pending two-factor sign-in issued before it, because each carries the generation it was issued under.

`logout` verifies the token's signature (an expired but genuine token can still end its own session) and always clears the cookie, even when ending the session fails.

### How the web app signs users out

The web app signs a user out only on an unambiguous answer that the session is dead: an HTTP 401 or a GraphQL `UNAUTHENTICATED` error, with no sign of an outage. An unreachable API or a 502/503/504 keeps the session and shows a self-recovering error screen instead; if the session really has expired, the first request after recovery gets a clean 401. The message text of an error never decides.

That verdict is made once per request on the server, by a root session middleware (`apps/web/app/session/session-middleware.server.ts`) that runs before any loader. A 401 in the browser only asks the server for the verdict again. Every sign-out the web server performs expires the session cookie both host-only and for the configured cookie domain, so on a split web/API subdomain deploy set `API_COOKIE_DOMAIN` (or `VITE_COOKIE_DOMAIN`) on the web service too.

---

## GraphQL API

### Query active sessions

```graphql
query GetUserSessions {
  getUserSessions {
    id
    createdAt
    lastActiveAt
    deviceInfo
    ipAddress
    isValid
    twoFactorVerified
    isCurrent
  }
}
```

The `isCurrent` field indicates which session belongs to the current request.

### Invalidate a specific session

```graphql
mutation InvalidateSession($sessionId: String!) {
  invalidateSession(sessionId: $sessionId)
}
```

### Logout everywhere

```graphql
mutation LogoutEverywhere {
  invalidateAllSessions
}
```

Ends every session except the current one and returns the count of invalidated sessions.

---

## Frontend integration

### Display active sessions

```typescript
const { data } = useQuery(GET_USER_SESSIONS)

return (
  <div>
    <h2>Active Sessions</h2>
    {data?.getUserSessions.map(session => (
      <div key={session.id}>
        <div>{session.deviceInfo}</div>
        <div>{session.ipAddress}</div>
        <div>{session.isCurrent ? 'Current Session' :
          <button onClick={() => invalidateSession(session.id)}>
            Logout This Device
          </button>
        }</div>
      </div>
    ))}
  </div>
)
```

### Logout everywhere button

```typescript
const [logoutEverywhere] = useMutation(INVALIDATE_ALL_SESSIONS)

const handleLogoutEverywhere = async () => {
  const { data } = await logoutEverywhere()
  alert(`Logged out from ${data.invalidateAllSessions} devices`)
}
```

---

## Database schema

```prisma
/// @skipCrud
model UserSession {
  id                String    @id @default(uuid())
  createdAt         DateTime  @default(now())
  updatedAt         DateTime  @updatedAt
  lastActiveAt      DateTime  @default(now())
  userId            String
  user              User      @relation(fields: [userId], references: [id])
  deviceInfo        String?
  ipAddress         String?
  isValid           Boolean   @default(true)
  twoFactorVerified Boolean   @default(false)
  // When the token issued with this session expires. Null on sessions created before it existed.
  expiresAt         DateTime?
}
```

`@skipCrud` keeps sessions out of the generated admin CRUD; they change only through the session APIs above. Ending a session sets `isValid` to `false`, and that is final: a database trigger refuses to make a revoked session valid again or to extend a session's `expiresAt`, whichever path the write comes from. A new sign-in creates a new session.

---

## Security considerations

- **Audit trail** -- sessions are marked invalid rather than deleted, preserving a history of login activity. `cleanupOldSessions(daysOld)` deletes invalid sessions older than 30 days when you call it (the template does not schedule it)
- **IP privacy** -- IP addresses are stored for security and should be handled according to your privacy policy
- **Session rotation** -- session IDs are unique per login and are not rotated during an active session
- **2FA integration** -- the `twoFactorVerified` flag is updated after successful two-factor verification
- **Concurrent limits** -- `SESSION_MAX_CONCURRENT` (default 5) caps the sessions one user holds at once; a sign-in past it ends their least recently active session
- **Audit log** -- logout, ending one session and ending all sessions are recorded as `LOGOUT`, `SESSION_INVALIDATED` and `ALL_SESSIONS_INVALIDATED` audit entries

---

## Integration with authentication

Sessions are automatically created during login, registration, and OAuth flows. The JWT strategy validates the session on every request:

```typescript
const sessionInfo = this.sessionService.extractSessionInfo(context.req)
const userToken = await this.service.login(input, sessionInfo)
```

See [Authentication & RBAC](/docs/authentication) for the full auth flow and [Two-Factor Auth](/docs/two-factor-auth) for 2FA integration.
