---
title: Upgrade Notes
nextjs:
  metadata:
    title: Upgrade Notes
    description: How the Nestled starter template tracks upstream changes — intent-based upgrade notes that ship inside every clone, where to find them, and how to read them.
---

The starter template does not ship a traditional changelog. Instead, every upstream change that downstream projects should review is recorded as an **upgrade note** — a small YAML file that describes the _intent_ of a change, not just its diff. Because your cloned project will diverge from the template over time, intent-based notes let you (and coding agents) decide whether to adapt a change, bump a dependency, skip it, or supersede it — rather than blindly applying a patch.

This is separate from the [generators changelog](/docs/generators-changelog), which tracks published versions of the `@nestledjs/generators` npm package. Upgrade notes track changes to the **template itself**.

## Where to find them

Upgrade notes live in your project at:

```text
.nestled-updates/upgrade-notes/*.yaml
```

Each file is date-prefixed with a stable slug, so the directory reads as a chronological history:

```text
.nestled-updates/upgrade-notes/
  2026-12-20-private-bucket-storage.yaml
  2026-12-23-nx-24-1-nestjs-12.yaml
  2026-12-24-safe-browser-storage.yaml
  2026-12-24-security-refresh-remove-verdaccio.yaml
  archive/
  README.md
```

The `workspace-setup` generator deliberately preserves `.nestled/` and `.nestled-updates/` when it renames a fresh clone, so this history stays intact for the life of your project.

`archive/` holds notes from before the template's convergence reset on 2026-08-19. They are history, not a backlog: the template's current state already contains every one of those changes, so never replay them or count them as work you're missing.

You don't need to work out which notes are new to you by reading filenames. The [automatic updater](/docs/updates) tracks that for you: `npx @nestledjs/upgrades check` lists exactly the notes your project hasn't received yet.

{% callout title="Notes are authored upstream only" %}
Upgrade notes are written in the source template and reach the public template by promotion. Don't create notes in a project cloned from the template — nothing reads a note committed downstream. Your project receives template changes through the update feed.
{% /callout %}

## Anatomy of a note

Every propagating note carries the same core fields:

| Field      | Purpose                                                                  |
| ---------- | ------------------------------------------------------------------------ |
| `id`       | Matches the filename without `.yaml`.                                    |
| `title`    | One-line summary of the change.                                          |
| `priority` | `high` / `normal` / `ignore` (see below).                                |
| `area`     | Subsystem touched — `auth`, `api`, `admin`, etc.                         |
| `type`     | `security`, `feature`, `deps`, `fix`, …                                  |
| `delivery` | How the change should propagate — see [Delivery modes](#delivery-modes). |
| `intent`   | What the change should accomplish in your project.                       |
| `why`      | The reasoning, so you can judge whether it applies to you.               |

Recommended fields sharpen how a note is applied:

- **`affectedPaths`** — hints at which files are involved (treat as pointers, not exact patch targets, since your project may have diverged).
- **`skipIf`** — conditions under which the note does not apply to you (e.g. "project has custom auth with documented expiry enforcement").
- **`verification`** — commands to run after applying, such as `pnpm lint`, `pnpm test`, or `pnpm build:api`.
- **`agentHints`** — guidance for a coding agent adapting the change.

Some notes also carry:

- **`packageReleases`** — required for `package-release` and `hybrid` notes: each entry names a package, its `targetVersion`, and its `versionRange`. A note without a target version describes a release that isn't published yet; don't apply it.
- **`applyAfter`** — the id (or list of ids) of notes this one must be applied after, used when two notes in a release edit the same file.

```yaml
id: 2026-05-13-data-browser-bulk-actions
title: Data browser bulk actions
priority: normal
area: admin
type: feature
delivery: package-release
intent: >
  Make the new admin data browser bulk action UI available by upgrading the published package.
why: >
  The implementation lives in the published package, so projects should not copy its source.
packageReleases:
  - name: '@nestledjs/data-browser'
    targetVersion: 1.1.0
    versionRange: ^1.1.0
verification:
  - pnpm install
  - pnpm build:web
```

## Delivery modes {% #delivery-modes %}

The `delivery` field tells you _how_ to bring a change into your project:

- **`code-patch`** — Adapt files in your own repository to match the note's `intent`. Use the described behavior as the target; don't assume your files are byte-identical to the template.
- **`package-release`** — The change lives in a published Nestled package (`@nestledjs/data-browser`, `@nestledjs/shared-components`, `@nestledjs/access-control`, or `@nestledjs/mcp`). Update the dependency version in `package.json` and your lockfile; **do not** copy source out of the package.
- **`hybrid`** — Do the package update first, then adapt local source. Used when a published package changed _and_ template app usage around it changed.

In the update feed, a release can also carry an **`intent-only`** note: no patch and no package bump, because the change is a pattern you apply to your own content (for example, annotating fields in your own `schema.prisma`). Its `review` field tells you what to go and do. Any note can carry `review` when it needs a judgment call the template author can't make for you; the updater records it as `needs-review` until you resolve it.

{% callout title="priority: ignore" %}
A note marked `priority: ignore` is a historical or decision record, not an actionable update. It exists for context — do not apply a patch, bump packages, or block your upgrade on it.
{% /callout %}

## Applying an upgrade

The fastest path is the automated updater — see [Automatic Updates](/docs/updates). Run `npx @nestledjs/upgrades apply` and it applies every change that's new to your project on your current branch (or a dedicated one with `--branch`), applies clean patches with a 3-way merge, runs your tests, and commits (or, with `--branch --pr`, opens a pull request). Anything that collides with code you've customized is rolled back and reported as **needing adaptation**; it stays pending, with the note's `intent` as your guide to adapting it by hand or handing it to a coding agent.

After adapting a note, record the outcome in `.nestled/upgrade-log.yaml` under the note's exact `id` — `adapted`, `skipped`, `superseded`, `not-applicable`, or `blocked` — and run `npx @nestledjs/upgrades apply --project .` again to move your baseline forward. An entry keyed by anything other than the exact `id` is never matched, so the note would stay pending forever. Record `blocked` only when the change itself can't go in, not for a pre-existing test failure: a `blocked` note holds your baseline back.

Either way, the notes themselves are the contract — they carry everything you need to apply a change: apply or adapt each one per its `delivery` mode, honor any `skipIf`, and run the listed `verification` commands.

The full authoring contract for these notes lives in your project at `.nestled-updates/UPGRADER-CONTRACT.md`.
