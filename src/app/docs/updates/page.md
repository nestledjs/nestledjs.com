---
title: Automatic Updates
nextjs:
  metadata:
    title: Automatic Updates & Security Patches
    description: nestled-update is a git-native update channel that pulls template improvements — security patches, dependency bumps, and new capabilities — into every Nestled project with one command, verified and on a branch, with zero lock-in.
---

When you build on a starter template, you get a head start. Then the template moves on — **security patches land, dependencies bump, new capabilities ship** — and your project quietly falls behind. The usual choices are bad ones: diff the template by hand forever, or fork it and never look back.

`nestled-update` is a third option. It's a git-native update channel that brings template improvements into your project — one command, on your schedule, verified by your own tests, with nothing to install and no lock-in.

```shell
npx @nestledjs/upgrades apply
```

That's it. Your project catches up with the template, on the branch you have checked out, with your tests run for you.

{% callout title="Security patches, without the manual diffing" %}
The single most important thing this gives you: when a security fix lands in the template — like the [`@graphqlOmit` GraphQL exposure fix](/docs/generators-changelog#1-1-3) — it flows to your project as a reviewable, tested change instead of something you have to notice, understand, and port by hand. Run `apply --branch --pr` on a schedule or in CI and you simply review the pull requests it opens.
{% /callout %}

---

## The 30-second version

Every project created from the Nestled template can pull updates the moment they're published.

```shell
# once, to record where your project started from
npx @nestledjs/upgrades init

# any time you want to catch up
npx @nestledjs/upgrades check    # what's new for me?
npx @nestledjs/upgrades apply    # bring it in — verified and committed on your current branch
```

No dependency is added to your project. `npx` runs the latest updater on demand, so your tooling is always current while the updates themselves come from the channel you chose.

---

## How it works

### An update channel, in git

Template maintainers publish each release into the template repository itself — an ordered list of changes plus the patches that deliver them. Your project reads that feed directly over git. There's no separate service to trust, no account to create, and nothing new in your dependency tree. **If your project can reach the template repo, it can update.**

### Your project remembers where it is

The first `init` records a **baseline** — the exact template version your project was created from — in `.nestled/upgrade-log.yaml`. From then on, `check` and `apply` only ever surface what's genuinely new to _you_. Two projects created months apart each get exactly the updates they're missing, no more.

### Stable and canary channels

Updates flow through channels. New projects follow **stable** by default — changes that have already been proven across the live Nestled fleet before they ever reach you. Teams who want to help validate releases early can follow **canary**. You're never the crash-test dummy unless you opt in.

### Every apply is safe by construction

`apply` works on the branch you have checked out — usually a branch you created for the upgrade. Pass `--branch` and it creates (or reuses) a dedicated `nestled-update/<channel>-<release>` branch instead. It:

1. applies each pending change — a patch with a 3-way merge fallback so unrelated local edits are respected, a package version bump with a lockfile refresh, or both,
2. runs verification — the note's own `verification` commands when it lists them, otherwise your project's `lint` and `test` scripts (override with `--verify "<cmd>,<cmd>"`),
3. commits — or, with `--branch --pr`, pushes and opens a pull request for review,
4. records an outcome in `.nestled/upgrade-log.yaml` only for notes that don't have one yet. A decision you already recorded there is never overwritten.

If anything fails, it **rolls back its own work cleanly**. You never end up with a half-applied update or a broken tree.

`apply` refuses up front, before changing anything, when it can't finish cleanly: on a detached HEAD without `--branch`, with uncommitted changes (unless you pass `--allow-dirty`), or with `--pr` on a long-lived branch such as `main` or `develop`. It has no `--dry-run`; use `check` to preview what's pending. These behaviors arrived in `@nestledjs/upgrades` 0.4.0 — earlier versions always switched to a `nestled-update/*` branch.

---

## What's automatic — and what asks for you

Be clear-eyed about this, because it's where the design earns its trust.

**Automatic.** When a change touches code you haven't customized, it just applies — patch, dependency bump, tests, commit. You can run `apply --branch --pr` on a schedule (or in CI) and simply review the pull requests it opens. No babysitting.

**Deliberately not automatic.** When a change collides with code you've forked — or when your tests fail after applying — `nestled-update` stops, rolls the run back, and reports the change as **needing adaptation**, along with a plain-language description of the _intent_ of the change (this is the same [upgrade note](/docs/upgrade-notes) the maintainer authored). The note stays pending and is offered again on the next run. That's your signal to make the equivalent edit yourself, or hand the intent to a coding agent. The tool will never silently overwrite a decision you made in your own codebase.

**Needs your judgment.** Some notes carry a `review` instruction — a decision the template author can't make for you, such as which storage providers your app actually uses. `apply` still performs any mechanical part of the note and commits it, but records it as `needs-review` and keeps surfacing the review text on every `check` and `apply` until you resolve it.

### Recording what you did

Once you've adapted a note (or decided it doesn't apply), record the outcome yourself in `.nestled/upgrade-log.yaml`, keyed by the note's exact `id`: `adapted`, `skipped`, `superseded`, `not-applicable`, or `blocked` if it genuinely can't go in. Then run `apply` again from the project:

```shell
npx @nestledjs/upgrades apply --project .
```

Your recorded outcomes are kept as written. Once every note in a release has a terminal outcome (`applied`, `adapted`, `skipped`, `superseded`, or `not-applicable`), the project's baseline moves past that release; any later pending notes are applied and verified on the same branch. Commit the ledger change. Never edit `baselineRelease` by hand. A note you recorded as `blocked` is never re-attempted, and it holds the baseline below its release, so reserve it for changes that really can't go in.

{% callout title="Apply everything that's safe, be honest about everything that isn't" %}
That boundary is the whole point. Clean changes land untouched; anything that would collide with your customizations stops for review instead of guessing. Your branches stay yours, and your tests gate every change.
{% /callout %}

---

## Running a fleet of apps?

If you maintain many Nestled apps, the same machinery drives all of them from one place. Maintainers cut a release to `canary`, roll it across the fleet to catch problems early, and only then promote it to `stable` for everyone else:

```shell
feed-publish --channel canary     # cut a release for the fleet
fleet-update                      # roll it across every managed app
feed-promote --to stable          # once validated, release it to the world
```

Your fleet dogfoods every change before your customers ever see it.

---

## Why it's built this way

- **No lock-in.** Nothing is installed in your project. Stop using it and there's nothing to remove.
- **No new trust surface.** The feed lives in the template repo you already use. Patches are exact git blobs tied to the commit that produced them.
- **No surprises.** It never switches branches unless you ask, your tests gate every change, and conflicts stop for review instead of guessing.
- **Always current tooling.** Because you run it via `npx`, you always get the latest updater — while the updates themselves come from the channel you chose.

---

## How this relates to upgrade notes

`nestled-update` is the tooling; [upgrade notes](/docs/upgrade-notes) are the contract it reads. Each note records the _intent_ of a template change — what it should accomplish and why — so that clean changes can be applied automatically and blocked ones can be handed to you (or a coding agent) with enough context to adapt them safely. If you want to understand the format behind the blocked-change reports, start there.

---

## Get started

In any project created from the Nestled template:

```shell
npx @nestledjs/upgrades init
npx @nestledjs/upgrades check
npx @nestledjs/upgrades apply
```

Run `npx @nestledjs/upgrades help` for the full command and option list (`status` prints your channel, baseline, and recorded outcomes). Your first update is one command away.
