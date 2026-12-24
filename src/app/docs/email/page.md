---
title: Email
nextjs:
  metadata:
    title: Email
    description: Configure SMTP email for development and production — Mailhog, Mailtrap, SendGrid, AWS SES, and custom templates.
---

Nestled includes a built-in email service that supports multiple providers. In development, use a local mail catcher to preview emails without sending them. In production, plug in your SMTP provider of choice.

---

## Development setup

### Option A: Mailhog (recommended)

Mailhog is included in the local Docker Compose stack (`.dev/docker-compose.yml`) alongside Postgres and Redis. Start the stack with:

```shell
pnpm docker:up
```

Then in your `.env` file:

```env
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_USER=test
SMTP_PASS=test
```

Access the Mailhog UI at [http://localhost:8025](http://localhost:8025) to view captured emails.

Mailhog's ports are published on `127.0.0.1` only, so captured emails are never reachable from other machines on your network. The host ports come from `MAILHOG_SMTP_PORT` and `MAILHOG_UI_PORT` in `.env` (defaults `1025` and `8025`); if you change `MAILHOG_SMTP_PORT`, set `SMTP_PORT` to the same value.

### Option B: Mailtrap

[Mailtrap](https://mailtrap.io) is a cloud-based email testing service. Sign up for a free account, copy your SMTP credentials from the inbox settings, and update your `.env` file.

### Option C: Log emails instead of sending them

Set `EMAIL_PROVIDER=mock` to use the mock provider, which logs each email's recipient and subject to the API log instead of sending it. This is what tests and CI use. Users will not receive verification or password reset emails.

---

## Production setup

Set `EMAIL_PROVIDER=smtp` (the default) and real SMTP credentials on the API service:

```env
# SendGrid
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASS=your_sendgrid_api_key
```

```env
# AWS SES
SMTP_HOST=email-smtp.us-east-1.amazonaws.com
SMTP_PORT=587
SMTP_USER=your_ses_smtp_username
SMTP_PASS=your_ses_smtp_password
```

{% callout title="Restart required" %}
After changing `.env` variables, restart the API server for the changes to take effect.
{% /callout %}

---

## Email templates

Templates are located in `libs/api/integrations/src/lib/email/templates/`. Each template is a TypeScript file that exports a `TemplateDefinition` object containing template metadata, subject line (with Handlebars variables), HTML template, plain text fallback, and required/optional variables.

The built-in templates:

| Template                                | Purpose                                                       |
| --------------------------------------- | ------------------------------------------------------------- |
| `email-verification.template.ts`        | Verify email addresses                                        |
| `password-reset.template.ts`            | Password reset requests                                       |
| `password-changed.template.ts`          | Password change notification                                  |
| `welcome.template.ts`                   | Welcome email for new users                                   |
| `twofa-enabled.template.ts`             | Two-factor authentication was turned on                       |
| `organization-invitation.template.ts`   | Invitation to join an organization                            |
| `account-confirmation-code.template.ts` | One-time code to confirm a sensitive account change           |
| `account-security-notice.template.ts`   | Security-relevant account changes (e.g. email change request) |
| `unused-account-notice.template.ts`     | Warning before an unused account is deactivated               |

### Creating a new template

1. Create a new file in `libs/api/integrations/src/lib/email/templates/`
2. Import the `TemplateDefinition` interface
3. Export your template following the existing pattern
4. Import and add it to the `EMAIL_TEMPLATES` map in `index.ts`

Templates are compiled into the JavaScript bundle -- no file copying or runtime file reading needed.

---

## Troubleshooting

- **Check API logs** -- the API logs template loading and any errors
- **Test SMTP connection** -- the email service has a `testConnection()` method
- **Use Mailhog for development** -- captures all emails locally without sending them
- **Rebuild after template changes** -- templates are part of the compiled code, so run `npx nx build api` after modifying them
