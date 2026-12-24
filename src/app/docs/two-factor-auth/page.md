---
title: Two-Factor Auth
nextjs:
  metadata:
    title: Two-Factor Auth
    description: TOTP-based two-factor authentication in Nestled — setup flow, backup codes, GraphQL API, and frontend integration.
---

Nestled includes a complete two-factor authentication system using TOTP (Time-based One-Time Passwords), compatible with Google Authenticator, Authy, Microsoft Authenticator, and 1Password.

---

## Configuration

Add these to your `.env` file:

```env
TWO_FACTOR_ISSUER=your-app-name
TWO_FACTOR_WINDOW=2
TWO_FACTOR_ENCRYPTION_KEY=your-32-char-key
```

| Variable                             | Default      | Description                                                                              |
| ------------------------------------ | ------------ | ---------------------------------------------------------------------------------------- |
| `TWO_FACTOR_ISSUER`                  | `APP_NAME`   | Name shown in authenticator apps                                                         |
| `TWO_FACTOR_WINDOW`                  | `2`          | Time drift tolerance (2 = 60 seconds)                                                    |
| `TWO_FACTOR_ENCRYPTION_KEY`          | `JWT_SECRET` | Should be 32+ characters. Generate with `openssl rand -hex 32`                           |
| `TWO_FACTOR_PREVIOUS_ENCRYPTION_KEY` | unset        | The old key while you change keys. Only decrypts, never encrypts. Remove it once rotated |

To leave `TWO_FACTOR_ENCRYPTION_KEY` unset, comment the line out rather than assigning it nothing. Outside local development, a placeholder value stops the API at startup; a short one is only warned about.

{% callout type="warning" title="Security" %}
Use a separate `TWO_FACTOR_ENCRYPTION_KEY` rather than reusing your `JWT_SECRET`. Never commit these keys to version control.
{% /callout %}

### Changing the encryption key

Changing `TWO_FACTOR_ENCRYPTION_KEY` (or `JWT_SECRET`, when the 2FA key is not set) on an installation whose users have set up 2FA locks those users out, unless you keep the old key available:

1. In the same deploy that sets the new key, set `TWO_FACTOR_PREVIOUS_ENCRYPTION_KEY` to the old value. If the installation ran with a blank `TWO_FACTOR_ENCRYPTION_KEY`, set the previous key to blank. The API still reads secrets stored under the old key, and re-encrypts each one when its user next signs in.
2. Run `pnpm auth:rotate-two-factor-key` (see the header of `scripts/rotate-two-factor-key.ts`) to move the rest.
3. Remove `TWO_FACTOR_PREVIOUS_ENCRYPTION_KEY`.

---

## How it works

### Setup flow

1. User calls `setup2FA` mutation
2. Server generates a TOTP secret and QR code
3. User scans QR code with their authenticator app
4. User enters the code from the app, together with their current password (or a mailed code, for an account without a password), to verify setup
5. Server enables 2FA and generates 10 backup codes
6. User saves backup codes securely (shown only once)

### Login flow (when 2FA is enabled)

1. User enters email and password
2. Password is validated; `login` returns `requires2FA: true` and a `tempToken` instead of a session
3. User is prompted for a 6-digit TOTP code
4. The client calls `complete2FALogin` with the `tempToken` and the code (or a backup code)
5. Login succeeds: the session is created and the cookie set only now

The `tempToken` lives 5 minutes and only proves the password step. It carries its own audience, so the API never accepts it as a session.

A Google or GitHub sign-in to an account with 2FA enabled is challenged the same way: the callback redirects to `/login?oauth_2fa=<tempToken>&provider=<provider>`, and no session exists until `complete2FALogin` succeeds.

---

## GraphQL API

### Setup 2FA

```graphql
mutation {
  setup2FA {
    secret
    qrCode
    otpauthUrl
  }
}
```

Returns a base64 data URL for the QR code. Display it for the user to scan with their authenticator app.

### Enable 2FA (verify and complete setup)

```graphql
mutation {
  enable2FA(input: { code: "123456" }) {
    success
    backupCodes
  }
}
```

{% callout type="warning" title="Backup codes shown once" %}
The `backupCodes` array is returned only at this step. The user must save them immediately -- they cannot be retrieved again.
{% /callout %}

`enable2FA` also requires `currentPassword` in the input, or `emailCode` for an account with no password (it signs in through a provider). Without either, the API answers 403 `REAUTHENTICATION_REQUIRED`. The authenticator code is checked before a mailed code is spent.

### Complete a 2FA login

```graphql
mutation {
  complete2FALogin(tempToken: "<tempToken from login>", code: "123456") {
    token
    user {
      id
    }
  }
}
```

Accepts either a TOTP code or a backup code. Backup codes are single-use and removed atomically when used, so the same code cannot complete two sign-ins.

### Verify 2FA code

```graphql
mutation {
  verify2FACode(input: { code: "123456" })
}
```

Checks a 6-digit authenticator code for the signed-in user. It counts toward the same attempt limits as sign-in codes.

### Disable 2FA

```graphql
mutation {
  disable2FA(input: { password: "user-password" })
}
```

Requires the user's current password, or `emailCode` for an account without one. Clears all 2FA secrets and backup codes.

### Confirmation codes for accounts without a password

An account created through Google or GitHub has no password to confirm with. It requests a 6-digit code mailed to its current primary address, then sends it as `emailCode`:

```graphql
mutation {
  requestAccountConfirmationCode
}
```

The code expires in 15 minutes and dies after 5 wrong tries. At most 3 are mailed per 15 minutes and 10 per day. The `me` query's `hasPassword` field tells the client which confirmation to ask for.

---

## Frontend integration

### Step 1: Setup 2FA

```typescript
const { data } = await client.mutate({
  mutation: SETUP_2FA_MUTATION,
})

// Display QR code
<img src={data.setup2FA.qrCode} alt="Scan with authenticator app" />

// Or show secret for manual entry
<p>Manual entry: {data.setup2FA.secret}</p>
```

### Step 2: Enable 2FA

```typescript
const code = getUserInputCode()

const { data } = await client.mutate({
  mutation: ENABLE_2FA_MUTATION,
  variables: { input: { code } },
})

if (data.enable2FA.success) {
  // Show backup codes to user
  alert('Save these backup codes:\n' + data.enable2FA.backupCodes.join('\n'))
}
```

### Step 3: Enhanced login flow

```typescript
const { data } = await client.mutate({
  mutation: LOGIN_MUTATION,
  variables: { input: { email, password } },
})

if (data.login?.requires2FA) {
  const code = await prompt2FACode()

  const { data: completed } = await client.mutate({
    mutation: COMPLETE_2FA_LOGIN_MUTATION,
    variables: { tempToken: data.login.tempToken, code },
  })

  if (completed.complete2FALogin?.token) {
    // Login complete; the session cookie is set
  }
}
```

If `complete2FALogin` answers `TWO_FACTOR_ATTEMPTS_EXCEEDED`, return the user to the password step.

---

## Backup codes

- 10 single-use recovery codes, each 8 hexadecimal characters
- Used when the user loses access to their authenticator app
- Hashed (SHA-256) before storage, and never exposed through GraphQL
- Immediately invalidated after use

Encourage users to save backup codes in a password manager or print a physical copy.

---

## Security features

### Encrypted storage

TOTP secrets are encrypted with AES-256-GCM (authenticated encryption) using `TWO_FACTOR_ENCRYPTION_KEY`. Secrets stored in the older AES-256-CBC format can still be read. Secrets are never stored in plain text.

### Attempt limits

Every code attempt, authenticator or backup, is counted before the code is checked, in the same throttler storage the login limits use (Redis when `REDIS_URL` is set, otherwise in memory per instance):

| Limit                              | Effect when reached                                                     |
| ---------------------------------- | ----------------------------------------------------------------------- |
| 5 attempts per pending sign-in     | The sign-in is void (403 `TWO_FACTOR_ATTEMPTS_EXCEEDED`); start again   |
| 10 attempts per account per 15 min | Every code is refused until the window expires                          |
| 20 wrong codes per account per day | Every code is refused for the day; the account's address is mailed once |

`complete2FALogin` is also under the login throttle (per client IP and account). Nothing locks an account for good. A password reset, or an admin running `unlockAccount` (platform permission `platform.users.manage`), starts clean counts.

### Time drift tolerance

The `TWO_FACTOR_WINDOW` setting (default: 2) allows a time drift of plus or minus 60 seconds to account for clock synchronization issues between the server and the user's device.

### Security event logging

All 2FA operations (enable, disable, backup code usage) are logged to the `SecurityEvent` table with IP address and user agent when available. Rejected codes are logged as `TWO_FACTOR_CODE_REJECTED`.

---

## Database schema

```prisma
model User {
  /// @crudReadOnly
  twoFactorEnabled          Boolean              @default(false)
  /// @graphqlOmit
  twoFactorSecret           String?
  /// @graphqlOmit
  twoFactorRecoveryCodes    String[]
  /// @crudReadOnly
  twoFactorMethod           TwoFactorMethod      @default(NONE)
  /// @graphqlOmit
  twoFactorLimitsResetAt    DateTime?
}

enum TwoFactorMethod {
  NONE
  AUTHENTICATOR
  SMS
  EMAIL
}
```

---

## Troubleshooting

### "Invalid 2FA code" errors

- Check that the server time is synchronized (NTP)
- Increase `TWO_FACTOR_WINDOW` if clocks drift
- Ensure the user enters the current code (refreshes every 30 seconds)
- If every user with 2FA fails after a deploy, the encryption key changed: see [Changing the encryption key](#changing-the-encryption-key). The API logs an error naming the account when a stored secret cannot be decrypted

### Lost authenticator access

- Use backup codes for recovery
- An admin can disable 2FA directly in the database if needed. Generated admin CRUD cannot change `twoFactorEnabled` or `twoFactorMethod`; they are read-only there

### QR code not scanning

- Ensure the QR code image is large enough
- Check that the `otpauthUrl` format is correct
- Try manual entry of the secret instead
