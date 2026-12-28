# PR development

This page describes how to contribute changes to [opencrvs-core](https://github.com/opencrvs/opencrvs-core). It assumes you already have a running OpenCRVS installation; see the setup guides if not.

The reference country configuration and the end-to-end test suite live inside `opencrvs-core` as packages, so a task that once needed pull requests in several repositories is now usually a single one.

### Workflow at a glance

1. Find or open a GitHub issue.
2. Create a branch, conventionally `ocrvs-<issue-number>`.
3. Make your change, with tests.
4. Open a PR against `develop` with a [conventional commit](https://www.conventionalcommits.org/) title.
5. Get CI green, request a review, and shepherd the PR until it merges.

All contributions to core are made through pull requests against the `develop` branch. Releases are cut from `develop` on a cadence, so anything merged will ship in the next release.

### 1. Start from a linked issue

We strongly recommend that every PR is linked to a GitHub issue. This keeps a clean chain from requirement → issue → PR → release → deployment, which we rely on for traceability.

Open your issue from the [issue chooser](https://github.com/opencrvs/opencrvs-core/issues/new/choose) and pick the type that fits. The available types are described in [Contributing](./).

The one common exception is purely technical work that doesn't change behaviour — dependency upgrades, for example — where an issue is optional.

### 2. Branch naming

Create your branch from the latest `develop` when contributing to the upcoming minor release, or from `release/<number>` for a hotfix to an existing release.

```
git checkout develop
git pull
git checkout -b ocrvs-<issue-number>
```

`ocrvs-<issue-number>` is a recommended default, not an enforced rule. The one thing to keep in mind is that a change also needing work in [`opencrvs/e2e`](https://github.com/opencrvs/e2e) requires a branch of the same name there (See _Related repositories_ below).

### 3. Make the change

#### Which country configuration do I change?

Core ships two country configuration packages. They serve different purposes, and a change to configuration behaviour or to user-facing copy usually belongs in **both**.

|                    | [`packages/testland`](https://github.com/opencrvs/opencrvs-core/tree/v2.1.0/packages/testland) | [`packages/countryconfig-template`](https://github.com/opencrvs/opencrvs-core/tree/v2.1.0/packages/countryconfig-template) |
| ------------------ | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| What it is         | The reference country configuration                                                            | The scaffolding template                                                                                                   |
| In local dev       | Starts by default with `pnpm dev`; pass `--no-testland` to run your own country config instead | Never runs — it is excluded from `start` and `start:prod`                                                                  |
| What depends on it | End-to-end tests, CI feature environments, seed data                                           | `@opencrvs/create-countryconfig`, which implementers use to scaffold a new country configuration                           |

Rule of thumb: change **testland** so that end-to-end tests and feature environments exercise your change, and change **countryconfig-template** so that newly scaffolded country configurations get it too. CI enforces this pairing for translations, but for nothing else — so it is on you to check.

#### Tests

Almost every core contribution touches at least one of three kinds of test:

- **Unit tests** for business logic, front and backend
- **Storybook interaction tests** for component behaviour
- **End-to-end tests** in [`packages/testland/e2e`](https://github.com/opencrvs/opencrvs-core/tree/develop/packages/testland/e2e), for user-facing functional changes

Prefer real assertions over snapshots — a snapshot that future contributors blindly regenerate doesn't catch much.

#### End-to-end tests

The tests are [Playwright](https://playwright.dev/) specs in `packages/testland/e2e/testcases`. Before you write one, read [How to write a test](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/testland/e2e/HOW-TO-WRITE-A-TEST.md).

To run them locally:

1. Start OpenCRVS with `pnpm dev`. If the database is empty, seed it with `pnpm seed:dev`.
2. Build the toolkit, which the tests import, and install the browser:

   ```bash
   pnpm --dir packages/toolkit build:all
   pnpm --dir packages/testland exec playwright install chromium
   ```

3. Open the Playwright UI and pick the tests to run:

   ```bash
   pnpm e2e-dev
   ```

The [e2e README](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/testland/e2e/README.md) explains how to run the tests against a deployed environment.

#### Database migrations

Migrations of the events database are SQL files in `packages/migration/src/migrations/events`. If your change needs one:

1.  Create it, and write both the `-- Up Migration` and the `-- Down Migration` section:

    ```bash
    pnpm --dir packages/migration create:events <description-of-change>
    ```

2.  With the local database running, apply it and update the TypeScript types of the database:

    ```bash
    pnpm --dir packages/migration migrate:events
    pnpm --dir packages/events generate-db-types
    ```

3.  Commit the migration together with the changed types.

#### Related repositories

Infrastructure changes might require companion pull requests in the following repositories:

- [**`opencrvs/e2e`**](https://github.com/opencrvs/e2e) — owns the workflow that deploys your branch to a feature environment. The end-to-end tests themselves live and run in core. Core resolves which branch of that repository to use: a branch matching your PR's head branch if one exists, otherwise one matching your PR's base branch, otherwise `develop`. Give your branch there the same name as core's and it is picked up automatically; with nothing to add, the fallback covers you and you do nothing.
- [**`opencrvs-testland-infrastructure`**](https://github.com/opencrvs/opencrvs-testland-infrastructure) — environment definitions for the testland deployments, which might need the same changes as the e2e repo. The branch does not have to share the same branch name, though naming it the same does no harm.

### 4. Open the pull request

#### Title

Use a [conventional commit](https://www.conventionalcommits.org/) title, scoped to the package you changed:

```
feat(events): limit user.list input to 100 ids
fix(client): truncate long location names in LocationPicker
chore(testland): refresh e2e shard weights
```

The scope matters more in a monorepo than it used to — it tells a reader which package a change lands in without opening the diff.

#### Description

Write a **concise** summary of what's changing and why, and link the issue it closes. Please avoid long AI-generated descriptions — short and accurate is more useful than long and generic. Screenshots or short screen recordings are very welcome; they help reviewers verify the change has actually been exercised.

#### Changelog

A relevant changelog entry should be added to `CHANGELOG.md`, a bot comments on any PR that doesn't.

The changelog is read by country implementers, who are not always familiar with OpenCRVS internals. Keep entries high-level and avoid references to internal code. For each entry, answer:

- What's new?
- Why was the change made?
- Why should I care?

If the change is breaking, include a migration guide answering "what do I need to do to upgrade?".

#### CI

Make sure all checks pass before requesting a review. You can also request a first pass from GitHub Copilot — this catches obvious issues early and saves reviewer time.

**End-to-end tests** run in core's own pipeline, in the **Deploy PR to feature environment** workflow:

1. Core builds images from your branch, and the `opencrvs/e2e` repository deploys them to a feature environment. A comment on your PR gives its address.
2. Core runs the tests against that environment, split into parallel `shard-<n>` jobs ([how sharding works](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/testland/e2e/SHARDING.md)).
3. The results show in the PR checks. The required check is `e2e-tests`.

If a test fails, open the failed `shard-<n>` job from the PR checks, and download its `playwright-report-*` artifact from the workflow run. See [How to debug E2E tests on CI](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/testland/e2e/README.md#how-to-debug-e2e-tests-on-ci).

{% hint style="info" %}
End-to-end tests do not run on PRs from forks, even though `e2e-tests` shows as passed. Run the relevant tests locally, and say in the PR which ones you ran. PRs to `release/2.1.x` still run the tests in the `opencrvs/e2e` repository.
{% endhint %}

**Postgres checks** test the migrations and the generated database types:

| Failed check                                                                | What it tests                                                                                              | What to do                                                                                                                                                                                                                                             |
| --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `check-postgres-migrations`, step _Run migrations_                          | All migrations run on an empty database                                                                    | Fix the SQL of your migration                                                                                                                                                                                                                          |
| `check-postgres-migrations`, step _Fail if generated database types differ_ | The committed types, generated with [Kanel](https://kristiandupont.github.io/kanel/), match the migrations | Run `migrate:events` and `generate-db-types` (see [Database migrations](#database-migrations)) and commit the result. If the diff has changes that are not yours, your local database has migrations from another branch: start from an empty database |
| `Test events`, in `migrations.test.ts`                                      | Each migration can be applied, rolled back and applied again                                               | Fix the `-- Down Migration` section. If the change cannot be undone, leave the section out and explain why in a comment that starts with `-- One-way:`                                                                                                 |

To run the rollback test locally, with Docker running:

```bash
pnpm --dir packages/events exec vitest run src/storage/postgres/migrations.test.ts
```

There is no test schema to generate or commit: the events tests build their database from the migrations.

Two labels change what CI does with your PR:

- **`Skip e2e`** — runs lint and unit tests only, for faster feedback while iterating. Remove it before merging, or your change merges without the end-to-end suite ever having run.
- **`🔒 Keep e2e`** — keeps your feature environment. Without it, the environment is removed as soon as the tests pass. If they fail, it stays for at least three hours, which is enough for most debugging. The label is removed automatically when the PR merges.

#### Reviewers

Request a review from one or more core contributors. You'll typically get a faster response if you also reach out directly on Slack or in person — a review request that's only visible in GitHub is easy to miss.

### 5. Your PR is yours until it merges

You're responsible for your PR through to merge. That means responding to review comments, rebasing or resolving conflicts against `develop`, and keeping CI green as the branch evolves.

{% hint style="warning" %}
PRs with 100s of changed files and many commits may be rejected outright. You may need to split your feature into multiple PRs.
{% endhint %}

A PR that goes quiet is labelled `Stale` after 20 days and closed automatically after 30. If yours is stalled because you're waiting on something from us, ping a reviewer — we'd rather unblock you than have the PR time out.

---

Once your PR merges into `develop`, or the appropriate release branch, it will be included in the next release. Thanks for contributing.
