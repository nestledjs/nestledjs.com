---
title: AI Docs
nextjs:
  metadata:
    title: AI Docs
    description: The agent instructions, blueprints, decision records, and security guides that ship with every Nestled project so AI coding assistants follow the template's conventions.
---

Every Nestled project ships with documentation written for AI coding assistants as well as people: a repository-wide agent guide, implementation blueprints, architecture decision records, and security guides. Together they give tools like Claude Code, Cursor, Codex, and Copilot the context they need to produce code that matches the template's conventions and security boundaries.

---

## Why ship agent docs with the code

AI coding assistants work best when they have access to clear, structured guidelines. Rather than scattering these across README files or inline comments, the template keeps them in a few predictable places, versioned with the code they describe. When the template changes a convention, the docs change in the same commit and reach your project through the [update feed](/docs/updates).

---

## What ships with your project

### AGENTS.md

`AGENTS.md` at the repository root is the main agent guide. It covers:

- **Project structure** — where the API, web app, and shared libraries live
- **Build, test, and development commands** — including typecheck memory guidance and Prisma, code generation, and Docker scripts
- **Coding style and testing guidelines**
- **Commit and pull request rules** — including the pre-commit hook, which must never be bypassed
- **Generated CRUD and security-sensitive exceptions** — why generated CRUD stays admin-only and where user-facing operations belong
- **Prisma import paths, route registration, and the code generation workflow**
- **Auth, billing, production migrations, and configuration tips**
- **SonarQube quality expectations** and Nx workspace guidance

`CLAUDE.md` and `WARP.md` contain `@AGENTS.md`, so Claude Code and Warp read the same guide; most other tools read `AGENTS.md` directly. You can add nested `AGENTS.md` files for guidance that applies only to files under a particular directory.

### docs/blueprints/

Blueprints are canonical implementation recipes for humans and agents. Each one describes the intended behavior, the files it touches, the generation commands, the security checks, and how to verify the result. The template ships full blueprints for:

- **Extend a default model** — model-adjacent custom resolver and service methods without touching generated CRUD
- **Add an API plugin** — cross-model feature modules with resolvers, services, and DTOs
- **Add an API integration** — injectable wrappers around external providers and SDKs

The blueprint index also lists the key checks for common changes that don't have a full recipe yet, such as adding a tenant-scoped model, an admin-managed model, a billing-gated feature, a file upload field, an MCP tool, or a settings page.

### docs/decisions/

Short architecture decision records (ADRs) — for example, why generated CRUD defaults to admin-only and how scoped RBAC and its management surfaces are designed. Keeping security-sensitive decisions in the repository lets humans and AI review tools check code against the intended design.

### docs/security/ and docs/storage.md

The threat model, trust-boundary map, authorization review guide, auth invariants, scoped RBAC design, dependency review guide, and the storage guide. Point an agent at the relevant file before it changes auth, permissions, uploads, or anything else security-sensitive.

### Agent tool configuration

- **`.claude/settings.json`** enables the Nx plugin for Claude Code and registers a `SessionStart` hook (`.claude/hooks/session-start.sh`). The hook does nothing in a local session; in a Claude Code cloud session it installs dependencies and generates the Prisma client before the first turn, so the pre-commit hook is wired and commits come out formatted.
- **`opencode.json`** registers the Nx MCP server (`npx nx mcp`) for opencode.

---

## Pointing your agent at the right file

`AGENTS.md` is read automatically by most tools. For the rest, reference the specific guides in your agent configuration, or in the task itself. For example:

```markdown
## References

Before changing these areas, read:

- `docs/blueprints/extend-default-model.md` — adding behavior to a generated model
- `docs/blueprints/add-plugin.md` — new API feature modules
- `docs/security/authorization-review.md` — any change to guards or permissions
- `docs/storage.md` — file uploads and storage providers
```

This way, every AI session starts with the right context without you having to repeat instructions.

---

## Adding your own docs

You can add any Markdown file that would help an AI assistant write better code for your project. Good candidates:

- A UI style guide — colors, typography, spacing, and component conventions as Tailwind classes the agent can copy
- API conventions (naming, error handling, response shapes)
- Testing patterns
- Code review standards
- Domain-specific terminology
- New blueprints for changes your team makes often, following the format in `docs/blueprints/README.md`

Keep each file concise and scannable — AI assistants work best with clear, structured guidelines. After adding a file, reference it from `AGENTS.md` (or a nested `AGENTS.md`) so agents find it.
