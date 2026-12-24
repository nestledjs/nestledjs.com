---
title: OAuth
nextjs:
  metadata:
    title: OAuth
    description: Google and GitHub OAuth integration in Nestled — provider setup, authentication flow, account linking, and frontend integration.
---

Nestled supports OAuth authentication with Google and GitHub out of the box. Users can sign in with their existing accounts or link OAuth accounts to their existing profiles.

---

## Configuration

Add these to your `.env` file:

```env
# Google OAuth
GOOGLE_OAUTH_CLIENT_ID=your-google-client-id
GOOGLE_OAUTH_CLIENT_SECRET=your-google-client-secret

# GitHub OAuth
GITHUB_OAUTH_CLIENT_ID=your-github-client-id
GITHUB_OAUTH_CLIENT_SECRET=your-github-client-secret

# Required for OAuth redirects
API_URL=http://localhost:3000
SITE_URL=http://localhost:4200
```

OAuth providers are automatically enabled when both client ID and secret are provided. If credentials are missing, that provider is silently disabled. Placeholder values beginning with `your-` count as missing, so an uncommented `.env.example` line does not enable a provider by accident.

---

## Google OAuth setup

### 1. Create credentials

1. Go to [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Create a new project or select an existing one
3. Enable the **Google Identity** API
4. Go to **Credentials** then **Create Credentials** then **OAuth 2.0 Client ID**
5. Configure the consent screen if prompted
6. Select **Web application** as the application type
7. Add the authorized redirect URI:

```text
http://localhost:3000/api/auth/google/callback
```

For production:

```text
https://your-domain.com/api/auth/google/callback
```

### 2. Configure environment

```env
GOOGLE_OAUTH_CLIENT_ID=123456789-abcdefghijklmnop.apps.googleusercontent.com
GOOGLE_OAUTH_CLIENT_SECRET=GOCSPX-your-client-secret
```

---

## GitHub OAuth setup

### 1. Create an OAuth app

1. Go to [GitHub Settings - Developer Settings](https://github.com/settings/developers)
2. Click **New OAuth App**
3. Fill in the application details:
   - **Application name**: Your App Name
   - **Homepage URL**: `http://localhost:4200`
   - **Authorization callback URL**: `http://localhost:3000/api/auth/github/callback`

For production, use your real domain for the callback URL:

```text
https://your-domain.com/api/auth/github/callback
```

4. Click **Register application** and generate a client secret

### 2. Configure environment

```env
GITHUB_OAUTH_CLIENT_ID=Iv1.your-client-id
GITHUB_OAUTH_CLIENT_SECRET=your-client-secret
```

---

## How it works

### OAuth flow

```text
User clicks "Sign in with Google/GitHub"
  -> Redirect to: {API_URL}/api/auth/{provider}/authorize
       (sets a signed, short-lived state cookie)
  -> Provider authentication page
  -> Callback to: /api/auth/{provider}/callback?code=...&state=...
  -> Backend checks the state against the cookie, then exchanges code for user profile
  -> Find or create user account
  -> 2FA enabled? Redirect to {SITE_URL}/login?oauth_2fa=... for the code
  -> Set authentication cookie
  -> Redirect to: {SITE_URL}/auth/oauth-success
```

### State and nonce

The authorize route issues a random `state`, sends it to the provider, and stores it in an `HttpOnly`, `SameSite=Lax`, host-only cookie signed with `JWT_SECRET` that expires after 10 minutes. Over HTTPS the cookie is named `__Host-nestled_oauth_state_<provider>`, over plain HTTP `nestled_oauth_state_<provider>`. The callback clears the cookie and refuses with `invalid_state`, before any code is exchanged, unless exactly one such cookie is present, it is valid, and its state matches the callback's. Google sign-in also sends a `nonce` derived from the state and checks it in the ID token.

{% callout type="warning" title="Sign-in links must go to the API's own origin" %}
Because the state cookie is host-only, every sign-in button must link to `{API_URL}/api/auth/google/authorize` or `{API_URL}/api/auth/github/authorize`, on the same host as the callback URL registered with the provider. A link that goes through another host (such as a path the web server proxies) or straight to the provider ends on the `invalid_state` error page. A sign-in must also be finished in the same browser within 10 minutes; with two sign-ins to the same provider open in two tabs, only the last one started completes.
{% /callout %}

### New user registration via OAuth

When a user signs in with OAuth for the first time and no account holds the address:

1. Email and name are fetched from the provider
2. The signup checks a password signup gets are applied: public signup must be open (`PUBLIC_SIGNUP_ENABLED`), the address must pass the email hygiene checks, and the per-IP signup limit applies. The provider redirect stands in for the captcha
3. A new user account is created with the OAuth email
4. The email is marked as verified only if the provider asserts it is verified. Otherwise, with `REQUIRE_EMAIL_VERIFICATION=true`, the account verifies by email before it gets a session
5. No password is set (OAuth-only account)
6. An `OAuthAccount` record links the user to the provider
7. A JWT token is generated and set as an httpOnly cookie

### Address matches an existing account

When the provider identity is not linked yet but its address belongs to an existing account:

| Situation                                                                                      | Result                                              |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| The provider does not assert the address as verified                                           | Refused (`email_not_verified`)                      |
| The account's email row for the address is verified                                            | Provider linked, user signed in                     |
| The address is the unverified primary of an account that has never proven any address          | The provider sign-in claims the account (see below) |
| The address is unverified on an established account (verified before, or email change pending) | Refused (`account_not_verified`); nothing changes   |
| The address is only an unverified secondary address                                            | Refused (`account_not_verified`)                    |
| The account is deactivated                                                                     | Refused (`account_disabled`)                        |

When a provider sign-in claims a never-verified account, the provider's verification is the first proof of who owns the address. The account keeps its profile, organizations, memberships and data, but loses every credential issued before: its password, sessions, API and MCP tokens, two-factor setup and other linked providers. The address is mailed a notice, and the user can set a password later with "Forgot your password?".

### Existing user linking

Logged-in users can link an OAuth account to their profile. The system verifies the token with the provider and ensures the OAuth account is not already linked to another user. Linking and unlinking are sensitive changes: they need the current password (or a mailed code, for an account without one) in the `confirmation` argument, and only the account owner's own signed-in session can make them, not an emulated session or an API token. Linking a provider mails a notice to the account's address. A token the provider rejects is a 403 `OAUTH_PROVIDER_REJECTED`, which does not sign the user out.

---

## GraphQL API

### Get available providers

```graphql
query AvailableOAuthProviders {
  availableOAuthProviders {
    provider
    enabled
    name
  }
}
```

Returns which providers are configured and enabled.

### Link an OAuth account

```graphql
mutation LinkOAuthAccount(
  $input: LinkOAuthInput!
  $confirmation: AccountConfirmationInput
) {
  linkOAuthAccount(input: $input, confirmation: $confirmation)
}
```

Input:

```typescript
{
  provider: OAuthProvider // GOOGLE | GITHUB
  token: string // OAuth access token or ID token
}
// confirmation: { currentPassword?: string; emailCode?: string }
```

### Unlink an OAuth account

```graphql
mutation UnlinkOAuthAccount(
  $input: UnlinkOAuthInput!
  $confirmation: AccountConfirmationInput
) {
  unlinkOAuthAccount(input: $input, confirmation: $confirmation)
}
```

{% callout type="warning" title="Account safety" %}
Users cannot unlink their only authentication method. They must have a password or another linked OAuth account before unlinking.
{% /callout %}

---

## Frontend integration

### OAuth sign-in buttons

```typescript
function signInWithGoogle() {
  window.location.href = `${API_URL}/api/auth/google/authorize`
}

function signInWithGitHub() {
  window.location.href = `${API_URL}/api/auth/github/authorize`
}
```

### Success and error handling

Create redirect handlers in your frontend:

**Success page** (`/auth/oauth-success`):

```typescript
useEffect(() => {
  // Cookie is automatically set by the backend
  navigate('/dashboard')
}, [])
```

**Error page** (`/auth/oauth-error`):

```typescript
const searchParams = new URLSearchParams(window.location.search)
const provider = searchParams.get('provider')
const error = searchParams.get('error')
```

Both parameters come from an untrusted redirect: show your own text for the codes you know rather than echoing them. The API sends `invalid_state`, `email_not_verified`, `account_not_verified`, `account_disabled`, `signup_disabled`, `too_many_attempts`, `email_not_accepted` and `authentication_failed`, or the provider's own `error` value.

### Linking an OAuth account

```typescript
const [linkOAuth] = useMutation(LINK_OAUTH_ACCOUNT)

const handleLinkGoogle = async () => {
  const googleToken = await getGoogleTokenViaPopup()

  await linkOAuth({
    variables: {
      input: {
        provider: 'GOOGLE',
        token: googleToken,
      },
      confirmation: { currentPassword },
    },
  })
}
```

### Check available providers

```typescript
const { data } = useQuery(AVAILABLE_OAUTH_PROVIDERS)

return (
  <div>
    {data?.availableOAuthProviders?.map(
      provider =>
        provider.enabled && (
          <button key={provider.provider}>Sign in with {provider.name}</button>
        ),
    )}
  </div>
)
```

---

## Database schema

```prisma
model OAuthAccount {
  id             String   @id @default(uuid())
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
  provider       String
  providerUserId String
  userId         String
  user           User     @relation("User_hasMany_OAuthAccounts", fields: [userId], references: [id])

  @@unique([provider, providerUserId])
}
```

---

## Security features

- **Email verification** -- an account created through OAuth starts verified only when the provider asserts the address is verified
- **State and nonce** -- the callback is bound to the browser that started the sign-in
- **Second factor** -- users with 2FA enabled must still enter their code after a provider sign-in
- **Account protection** -- users cannot unlink their only authentication method
- **Secure token storage** -- JWT tokens are stored in httpOnly cookies with SameSite=Lax
- **Provider verification** -- Google ID tokens and GitHub authorization codes are verified server-side
- **Duplicate prevention** -- unique constraint on `[provider, providerUserId]` prevents the same OAuth account from linking to multiple users

---

## Troubleshooting

### "OAuth is not configured"

Missing environment variables. Check that both client ID and secret are set for the provider.

### "Redirect URI mismatch"

The OAuth app redirect URI does not match the actual callback URL. Verify:

- Google: `{API_URL}/api/auth/google/callback`
- GitHub: `{API_URL}/api/auth/github/callback`
- `API_URL` in `.env` matches your actual API URL

### "Invalid token" errors

- For Google: ensure you are passing the `id_token`, not the `access_token`
- For GitHub: ensure you are passing the authorization `code`, not the access token
- Check that redirect URIs match exactly (including http vs https)

### "GitHub account must have a verified email address"

The GitHub user has no verified email or their email is private. Go to GitHub Settings then Emails and verify at least one email address.

### `invalid_state` after the provider screen

The sign-in did not start at the API's own `/api/auth/{provider}/authorize` route on the callback's host, it took longer than 10 minutes, or it was finished in another browser. The API logs a warning when a callback arrives without its state cookie.

### "This OAuth account is already linked"

The OAuth account is already connected to another user. Sign in with that OAuth provider instead, or unlink from the other account first.

---

## Adding custom providers

To add a new OAuth provider (e.g., Microsoft, Apple):

1. Create a provider verification method in `oauth.service.ts`
2. Add the provider to the `OAuthProvider` enum
3. Create controller endpoints for authorize and callback, issuing and checking `state` the same way (`issueOAuthState` and `oauthStateMatches` in `oauth-state.ts`)
4. Route the "address matches an existing account" case through the same logic as Google and GitHub
5. Add environment variables for the client ID and secret

See the existing Google and GitHub implementations for reference.
