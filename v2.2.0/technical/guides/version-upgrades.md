---
description: Step-by-step guide for upgrading the version of your OpenCRVS deployment
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Version upgrades

{% hint style="danger" %}
### **Notice: This guide applies only to upgrading from v2.1 to 2.2**

If you are running a earlier previous version of OpenCRVS, please see the next minor version's documentation.
{% endhint %}

## Introduction

OpenCRVS supports incremental upgrades between versions. However, careful preparation is essential — especially for governments operating live civil registration systems.

This guide walks you through planning, testing, and safely upgrading to a newer version of OpenCRVS.

Upgrades impact your infrastructure, data, integrations, and users. Following this structured process helps minimise risk and ensures a smooth transition.

{% hint style="warning" %}
**Critical requirement** — OpenCRVS supports upgrading **one major/minor version at a time**.\
For example: v2.0.x → v2.1.x → v2.2.x (not v2.0 → v2.2 directly).
{% endhint %}

**Need help?** Contact us at [**team@opencrvs.org**](mailto:team@opencrvs.org).

***

## Upgrade process

This guide outlines a step-by-step process for safely upgrading OpenCRVS. Each step builds on the previous one and must be completed in sequence.

The process progresses through environments of increasing importance — local development, QA, staging, and finally production. This staged approach ensures issues are identified and resolved before affecting live systems.

**The upgrade process consists of 7 steps:**

{% stepper %}
{% step %}
#### [Preparation](version-upgrades.md#step-1-preparation)

Review your current setup, customisations, and readiness.
{% endstep %}

{% step %}
#### [Update code and test locally](version-upgrades.md#step-2-update-code-and-test-locally)

Update core and country configuration code, test locally, and commit changes.
{% endstep %}

{% step %}
#### [Update GitHub environments](version-upgrades.md#step-3-update-github-environments)

Update GitHub secrets and environment variables.
{% endstep %}

{% step %}
#### [Deploy to QA environment](version-upgrades.md#step-4-deploy-to-qa-environment)

Deploy and test the new version in QA.
{% endstep %}

{% step %}
#### [Deploy to staging environment](version-upgrades.md#step-5-deploy-to-staging-environment)

Deploy and validate using production-like data.
{% endstep %}

{% step %}
#### [Schedule downtime and notify staff](version-upgrades.md#step-6-schedule-downtime-and-notify-staff)

Prepare users and pause operations safely.
{% endstep %}

{% step %}
#### [Deploy to production](version-upgrades.md#step-7-deploy-to-production)

Run the upgrade in production and resume operations.
{% endstep %}
{% endstepper %}

***

### Step 1 — Preparation

Before upgrading, review the following areas. These are the same considerations used during implementation support, as they directly affect upgrade complexity.

**Version analysis**

* Which version of OpenCRVS are you currently running?
* Which version are you upgrading to?

**Core code customizations**

* Have you modified **opencrvs-core** (Node.js, React, or API logic)?
* Are you maintaining a fork of opencrvs-core?

{% hint style="info" %}
**Important** — If you maintain a fork, you must merge or rebase it with [opencrvs/opencrvs-core](https://github.com/opencrvs/opencrvs-core).

We strongly recommend contributing changes upstream instead of maintaining long-lived forks.
{% endhint %}

**External integrations**

* Have you integrated OpenCRVS with external systems (e.g. population registers, ID systems, HIS, notification services)?

All integrations must be retested after upgrading.

**Country configuration status**

* Is your country configuration fully complete? I.e. have you gone through all the steps on [configuration](configuration/ "mention")

**Staff readiness**

* Are real users actively using the system?
* Will they require training for new workflows or UI changes?

**Data considerations**

* Are you already registering real citizens?
* Do you have reliable backups and a working staging database restore pipeline?

**Infrastructure checks**

If deployed to servers, confirm:

* Do you have dedicated or shared infrastructure?
* What are your environments (dev, QA, staging, production)?
* What are your automated backup and restore processes?
* Do you have sufficient RAM, disk space, and CPU capacity? See [#minimum-server-specifications](installation/deploy-set-up-a-server-hosted-environment/preparation-steps/setup-infrastructure.md#minimum-server-specifications "mention")
* What is the cluster size (1, 3, or 5 nodes — all nodes must be reprovisioned)? See [#server-environments](installation/deploy-set-up-a-server-hosted-environment/preparation-steps/setup-infrastructure.md#server-environments "mention")

{% hint style="info" %}
These checks ensure your infrastructure is healthy, backups are reliable, and upgrades can safely be tested before production deployment.
{% endhint %}

**Version-specific changes**

Read the notes for the version you are upgrading to, for example [#version-specific-notes-for-2.2](version-upgrades.md#version-specific-notes-for-2.2 "mention"), and the [release notes](../../releases/release-notes.md). They list the manual steps that the automated upgrade does not do for you.

### Step 2 — Update code and test locally

The complexity of this step depends on the level of customisation in your country configuration.

**Update opencrvs-core**

```bash
cd <path>/opencrvs-core
git fetch --tags
git checkout v<target-version>
pnpm install
```

You now have the target OpenCRVS release code locally.

**Update your country configuration fork**

```bash
cd <path>/opencrvs-<your-country>

## Create a temporary upgrade branch
git checkout -b upgrade-v<target-version>

## Run the codemod tool of the target version, which upgrades your country
## configuration and then updates @opencrvs/toolkit in package.json itself.
## Do not bump @opencrvs/toolkit by hand first: the tool reads it to check that
## you are upgrading from the previous minor version, and refuses otherwise.
npx @opencrvs/toolkit@<target-version> upgrade

## Update npm dependencies. Use pnpm, or yarn if your country configuration
## has a yarn.lock file.
pnpm install               # or: yarn install --force

## The upgrade also sets @opencrvs/mosip to the toolkit version, and lists the
## changes that you must make by hand when it finishes.
## The upgrade formats the files that it changes with your Prettier config.
## Do not format all of src/: Prettier breaks the Handlebars email templates.
```

**Fix any conflicts**

The upgrade command will have attempted to resolve conflicts but there may be locations where it was not possible to do so automatically.

**Run locally**

Start OpenCRVS locally. Database migrations will run automatically.

**Test thoroughly**

Verify all key flows, integrations, and customisations before proceeding.

**Commit and push**

* Create a pull request for review
* Merge into your main branch
* A new Docker image will be automatically built and pushed.

**Updating infrastructure repository**

```bash
cd <path>/opencrvs-<your-country>-infrastructure

## Ensure upstream points to opencrvs/infrastructure
git remote -v

git fetch --all

## Create a temporary upgrade branch
git checkout -b upgrade-v<target-version>

## Upgrade repository from upstream opencrvs/infrastructure
git merge upstream/release/2.x.x
```

**Fix any conflicts, commit and push**

* Create a pull request for review
* Merge into your main branch

A new Docker image will be automatically built and pushed.

### Step 3 — Update GitHub environments

Back up all existing secrets and variables before making changes.

Each release may introduce:

* New secrets
* Renamed or removed variables
* DevOps improvements

To upgrade your environment details:

```bash
cd <path>/opencrvs-<your-country>-infrastructure

## Moves each inventory file to environments/<environment>/inventory.yml
## and refreshes the environment lists in the GitHub workflows.
## environment:init refuses to run until this has been done.
pnpm environment:upgrade

pnpm environment:init
```

The script will:

* Prompt for missing secrets
* Generate new values where required
* Ask before overwriting existing values (**do not overwrite production secrets**)

### Step 4 — Deploy to QA environment

1. Run the **Provision** GitHub Action:
   1. Go to **Actions** in your repository
   2. Select **Provision** workflow
   3. Click **Run workflow**
   4. Choose **'qa'** as **'Machine to provision'**
   5. Click **Run workflow**
2. Run the **Deploy Dependencies** GitHub Action for **'qa'**. Every release can update the dependencies (databases, logging, monitoring, backups), and **Deploy** does not update them. See [Running a dependencies deployment](installation/deploy-set-up-a-server-hosted-environment/deploy/running-a-dependencies-deployment.md).
3. Run **Deploy** GitHub Action using:
   * New opencrvs-core release version
   * The new countryconfig Docker image git hash
4. **Do not reset** the environment (migrations run automatically)

Monitor migrations in Kibana using: `tag: migration`

Test your new QA deployment before proceeding!

### Step 5 — Provision & Deploy to staging environment

Repeat the steps used for QA, but for staging environment:

1. Provision
2. Deploy Dependencies
3. Deploy

Monitor migrations in **Observability → Logs** using `tag: migration`.

Do not use the deployment until migrations complete. Then perform full validation with your QA team.

{% hint style="info" %}
#### **Because staging contains real citizen data (from production backups), migrations may take hours.**

A release of OpenCRVS can contain automatic database migrations. If you have been running OpenCRVS in production and you have live civil registrations for real citizens, these migrations may take several hours to complete depending on your scale. This will lead to reduced performance of OpenCRVS during this time.
{% endhint %}

{% hint style="warning" %}
Ensure backups are working and can be restored to staging. Keep an offline and online copies of recent backups in case recovery is needed. [Read the backup instructions.](installation/opencrvs-maintenance-tasks/backup-and-restore/)
{% endhint %}

### Step 6 — Schedule downtime and notify staff

{% hint style="danger" %}
Browser caches are cleared during upgrades. Any unsubmitted drafts stored locally will be permanently lost.
{% endhint %}

Use **Email All Users** to instruct staff to:

* Stop work before the upgrade
* Submit all **offline drafts**
* Ensure their **outbox is empty**

<div align="center"><figure><img src="../../.gitbook/assets/Screenshot 2026-06-18 at 17.00.24.png" alt="" width="563"><figcaption><p>Email all users - available to users with the <code>config.update-all</code> scope</p></figcaption></figure></div>

### Step 7 — Provision & Deploy to production

{% hint style="danger" %}
**Never upgrade production without successfully restoring a backup to staging first.**
{% endhint %}

**Pre-upgrade checklist:**

* [ ] Ensure backups restore correctly on staging
* [ ] Maintain a **hard copy** of recent backups
* [ ] Expect database migrations to take **hours**
* [ ] Expect reduced system performance during migration
* [ ] Never upgrade production without validating on staging first

**Upgrade steps**

1. Provision **Backup** server
2. Provision **Production** server
3. Run **Deploy Dependencies**
4. **Deploy** using the new release and countryconfig image
5. Monitor migrations in Kibana (`tag: migration`)
6. Do not use production until migration finishes
7. Log in and test with your QA team
8. Notify staff that operations can resume

***

## Version-specific notes for 2.2

These are the changes in v2.2 that affect your country configuration or your deployment. Work through them alongside the seven steps above. The full list of changes is in the [release notes](../../releases/release-notes.md).

{% hint style="danger" %}
**Upgrade to v2.1.x first.**

v2.2 upgrades only from v2.1.x. If your OpenCRVS or your country configuration is on v2.0.x or earlier, follow the [v2.1 upgrade guide](https://documentation.opencrvs.org/v2.1/technical/guides/version-upgrades) first. The upgrade command stops when your country configuration is not on v2.1.x, and it tells you which version to upgrade to first.
{% endhint %}

### What the upgrade does, and what you do

`npx @opencrvs/toolkit@2.2 upgrade` (Step 2) makes most of the v2.2 changes to your country configuration. Each section below has two lists:

* **Done by the upgrade.** Check these changes in the diff.
* **Do by hand.** The upgrade cannot make these changes, because they need a decision from you, or because your code is not in the shape that the upgrade expects.

The upgrade marks each place that you must change by hand. It adds a comment that starts with `TODO(OpenCRVS 2.2` above the code, or it prints a line that starts with ⚠️ and gives the file and the line. After the upgrade, search your code for `TODO(OpenCRVS 2.2`, and read the output of the upgrade.

The upgrade also formats the TypeScript and JavaScript files that it changes or adds, with the Prettier and the Prettier config of your country configuration. It does not format the other files.

| Change                                                                                                                              | Done by the upgrade                                                                                                                                          | Do by hand                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| [Core signs its requests to country config](version-upgrades.md#core-signs-its-requests-to-country-config)                          | Sets `auth: 'core'` on the routes that core calls. Adds the "Country config" integration and `getCoreApiToken()`. Marks each read of the token of a request. | Change each read of the token. Sign the requests in your tests.                                             |
| [The search reindex runs as a job on each deploy](version-upgrades.md#the-search-reindex-runs-as-a-job-on-each-deploy)              | Sets `auth: 'core'` on `/reindex`. Removes the `record.reindex` scope.                                                                                       | Copy the location sync from the template.                                                                   |
| [The analytics table has fewer rows and fewer indexes](version-upgrades.md#the-analytics-table-has-fewer-rows-and-fewer-indexes)    | Nothing.                                                                                                                                                     | Copy the changes from the template.                                                                         |
| [Country config declares its integrations](version-upgrades.md#country-config-declares-its-integrations-in-get-config-integrations) | Adds `src/api/integration/declared.ts`. Lists the route changes.                                                                                             | Change the routes. Declare your integrations. Give the new credentials to each integration.                 |
| [Only users can make integrations](version-upgrades.md#only-users-can-make-integrations)                                            | Marks each call to `integrations.create`.                                                                                                                    | Declare the integration instead.                                                                            |
| [Records carry `configVersionId`](version-upgrades.md#records-carry-configversionid)                                                | Adds `configVersionId` to the event documents in your code.                                                                                                  | Add it to the event documents that still do not compile.                                                    |
| [The MOSIP client follows the version of core](version-upgrades.md#the-mosip-client-follows-the-version-of-core)                    | Sets `@opencrvs/mosip` to the toolkit version. Adds `eventId` to each MOSIP registration payload.                                                            | Add `eventId` where the upgrade marks a payload.                                                            |
| [The `incomplete` flag is removed](version-upgrades.md#the-incomplete-flag-is-removed)                                              | Changes the workqueue queries. Removes the translation of the flag.                                                                                          | Change the other references to the flag.                                                                    |
| [Action icons must be names from the icon list](version-upgrades.md#action-icons-must-be-names-from-the-icon-list)                  | Removes each unknown action icon and lists it.                                                                                                               | Pick an icon from `AvailableIcons`, if you want one.                                                        |
| [Notifications have their own form](version-upgrades.md#notifications-have-their-own-form-and-core-checks-the-roles-of-notifiers)   | Adds the notification forms. Marks the role scopes that break a rule.                                                                                        | Define each empty notification form. Fix the roles.                                                         |
| [Revocation (optional)](version-upgrades.md#revocation-moving-from-a-custom-action-to-the-core-revoked-status-optional)             | Nothing.                                                                                                                                                     | All of it, if you move to the core `REVOKED` status.                                                        |
| [Empty every outbox](version-upgrades.md#before-deploying-step-6)                                                                   | Nothing.                                                                                                                                                     | Tell the users to empty their outbox before the deploy (Step 6).                                            |
| [Documents are stored in RustFS, not MinIO](version-upgrades.md#documents-are-stored-in-rustfs-not-minio)                           | The dependencies chart deploys RustFS. `environment:init` moves the values.                                                                                  | Back up the documents. Keep the MinIO PVC. Stop MinIO. Move the values if `environment:init` does not manage them. |
| [Keep the staging restore on one version](version-upgrades.md#keep-the-staging-restore-on-one-version)                              | Nothing.                                                                                                                                                     | Turn off the staging restore during the upgrade. Turn it on again after the first 2.2 backup of production. |
| [Logs are kept for 7 days](version-upgrades.md#logs-are-kept-for-7-days)                                                            | The default changes from 30 to 7 days.                                                                                                                       | Set the retention, if you want to keep logs for longer.                                                     |
| [Kubernetes is upgraded to 1.37](version-upgrades.md#kubernetes-is-upgraded-to-1.37)                                                | Provisioning upgrades Kubernetes from 1.36 to 1.37.                                                                                                          | Upgrade to 1.36 first, if a cluster runs an older version.                                                  |

### Before deploying (Step 6)

{% hint style="danger" %}
**Empty every outbox before you deploy.**

v2.2 changes the shape of the event configuration the client keeps offline, so the client clears its local cache the first time it loads after the upgrade. The outbox is part of that cache: **any action still waiting in a user's outbox when v2.2 loads is discarded** and cannot be recovered.

When you notify staff of the downtime, instruct every user, especially those working offline, to connect and wait until their outbox is empty. Anything still queued afterwards must be entered again. Users who had OpenCRVS open during the deploy should reload the page. Until they do, the old version can fail to show records.
{% endhint %}

### Infrastructure (Steps 3 to 7)

#### Documents are stored in RustFS, not MinIO

The `dependencies` chart deploys RustFS in place of MinIO, and the documents service reads its settings from `S3_*` variables. RustFS has its own hostnames (`rustfs.<hostname>` and `rustfs-console.<hostname>`) and its own Service (`rustfs`). RustFS uses the data of MinIO when you point it at the same volume.

**Done by the upgrade:**

* The `dependencies` chart deploys RustFS, and replaces the jobs `minio-backup` and `minio-restore` with `rustfs-backup` and `rustfs-restore`.
* `pnpm environment:init` (Step 3) moves your values from `minio` to `rustfs` and `s3`, and points RustFS at the data of MinIO.

**Do by hand:**

1.  **Back up the documents before you deploy the dependencies.** After RustFS writes to the volume, going back to MinIO loses the user metadata of the objects that RustFS wrote:

    ```bash
    kubectl create job --from cronjob/minio-backup minio-backup-manual -n <dependencies namespace>
    ```
2.  **Keep the PVC of MinIO,** if you use `storage_type: pvc`. Run this before `helm upgrade`, or you can lose all documents:

    ```bash
    kubectl annotate pvc minio helm.sh/resource-policy=keep -n <dependencies namespace>
    ```
3. **Move the values yourself** if `environment:init` does not manage your environment: rename `minio` to `s3`, set `s3.public_endpoint`, point RustFS at the data of MinIO (`rustfs.host_data_path`, or `rustfs.pvc.name: minio`), and rename the `MINIO_*` variables of the documents service to `S3_*`. See [Migrate from MinIO](https://github.com/opencrvs/opencrvs-core/blob/develop/charts/dependencies/README.md#migrate-from-minio).
4.  **Stop MinIO when the backup is complete,** right before you deploy the dependencies. MinIO and RustFS must never run on the same data at the same time. Users cannot open documents until the upgrade is finished:

    ```bash
    kubectl scale statefulset minio --replicas=0 -n <dependencies namespace>
    ```
5. **After the deploy, open a few documents** of existing records, and check that the backup job `rustfs-backup` runs.

#### Keep the staging restore on one version

Staging restores the backup of production every night. During the upgrade, staging and production run different versions, and a restore of a 2.1 backup into a 2.2 staging breaks staging.

**Done by the upgrade:** Nothing.

**Do by hand:**

1.  **Before you upgrade staging (Step 5), turn off the restore of staging.** Set `restore.enabled: false` in the `dependencies` values of staging and deploy the dependencies, or suspend the jobs:

    ```bash
    kubectl patch cronjob postgres-restore -n <staging dependencies namespace> --type merge -p '{"spec":{"suspend":true}}'
    kubectl patch cronjob minio-restore -n <staging dependencies namespace> --type merge -p '{"spec":{"suspend":true}}'
    ```

    If you suspend the jobs, suspend `rustfs-restore` too after you deploy the dependencies of v2.2. The chart makes this new job, and it is not suspended.
2. **After a restore, rebuild the search index.** A restore copies the database and the documents, but not the search index.
3. **After you upgrade production (Step 7), wait for its first 2.2 backup,** or make one by hand. Then turn the restore of staging on again. The next restore copies the 2.2 data of production to staging.

#### Logs are kept for 7 days

v2.1 kept application logs for 30 days by default. v2.2 keeps them for 7 days, so the upgrade can delete older logs.

**Done by the upgrade:** The `dependencies` chart changes the default.

**Do by hand:** To keep logs for longer, set `monitoring.logs.retention_days` before you deploy the dependencies. See [Change the retention period](installation/advanced-topics/elasticsearch-disk-management.md#option-3-change-the-retention-period).

#### Kubernetes is upgraded to 1.37

v2.1 installed Kubernetes 1.36. v2.2 installs 1.37.

**Done by the upgrade:** The **Provision** action (Steps 4, 5 and 7) upgrades Kubernetes on your servers.

**Do by hand:** Check the version of each cluster with `kubectl get nodes` before you provision. Provisioning stops if a cluster runs 1.35 or older, because Kubernetes must be upgraded one minor version at a time:

1.  Add the next version to `environments/<environment>/inventory-vars.yml`. Create the file if it does not exist:

    ```yaml
    kubernetes_version: "v1.36"
    ```
2. Commit the file and run the **Provision** action. Repeat with the next version until the cluster runs 1.36.
3. Remove the line, commit, and run the **Provision** action again. It upgrades the cluster to 1.37.

### Country configuration (Step 2)

#### Core signs its requests to country config

Core no longer sends a token with its requests to country config. It signs each request, and country config verifies the signature with the `core` auth strategy.

**Done by the upgrade:**

* It registers `coreRequestAuth` from `@opencrvs/toolkit/request-signing` and sets `auth: 'core'` on the routes that core calls.
* It removes the `isServiceToken` checks. `isServiceToken` and `SERVICE_USER_ID` are removed from `@opencrvs/toolkit/authentication`.
* It gives country config a system client of its own for its calls to core. It adds `COUNTRY_CONFIG_CLIENT_ID` and `COUNTRY_CONFIG_CLIENT_SECRET` to the environment and the constants, copies `src/api/core-api-token.ts` from the template, and adds the "Country config" integration to `INTEGRATIONS`.
* It adds a TODO comment above each read of the token or the credentials of a request from core.

**Do by hand:**

1.  **Change every read of the token of a request from core.** A handler of a request from core no longer gets a token. To find the reads, search your code for `TODO(OpenCRVS 2.2`. Change every read, also when the code does not use the token:

    * On a route with `auth: 'core'`, `request.auth.artifacts` is not set. So a read of `request.auth.artifacts.token` throws, and the route returns `500`. When this is an action confirmation route, every action that core confirms on it fails.
    * `request.headers.authorization` is empty. A call to core with it fails with `401`.

    To call core, get a token from `getCoreApiToken()` in `src/api/core-api-token.ts`:

    ```diff
    +import { getCoreApiToken } from '@countryconfig/api/core-api-token'
    ...
    -  const token = request.auth.artifacts.token as string
    +  const token = await getCoreApiToken()
    ```

    This is the token of the "Country config" integration. It has only the scopes that you give that integration in `INTEGRATIONS`, in `src/api/integration/declared.ts`. By default, it has only `organisation.read-locations`. Add the scopes that your calls to core need. When the code does not call core, remove the read.

    A check of the credentials of the request, for example of `userType`, no longer works either. On a route with `auth: 'core'`, the credentials hold only the key ID of core. Remove the check: `auth: 'core'` lets only core call the route.

    If your code logs in as a user to call core, use `getCoreApiToken()` there instead. A system client that a user made on the Integrations page keeps working, so code that gets a token with the client id and secret of such a client needs no change.
2. **Remove `payload: { output: 'stream' }` from each route with `auth: 'core'`.** Such a route cannot use it.
3.  **Sign the requests in your tests.** A test that calls a route with `auth: 'core'` must sign its request. The template does this in `src/tests/core-request.ts` and `src/api/notification/notification.informant.email.test.ts`:

    ```ts
    import { createTestCoreKey } from '@opencrvs/toolkit/request-signing'

    const coreKey = createTestCoreKey()

    // Country config asks no token from auth in the test
    vi.mock('../core-api-token', () => ({
      getCoreApiToken: vi.fn().mockResolvedValue('mock-token')
    }))

    beforeEach(async () => {
      // Country config reads the public key of core when the server starts
      vi.spyOn(global, 'fetch').mockResolvedValue(
        new Response(JSON.stringify(coreKey.jwks))
      )
      server = await createServer()
    })

    it('confirms the action', async () => {
      const response = await server.server.inject(
        coreKey.request('POST', '/trigger/events/birth/actions/DECLARE', event)
      )
    })
    ```
4. **Check the endpoints.** Start your country config and run `npx @opencrvs/toolkit verify-endpoints`. The `/config/*` endpoints must reject a request that core did not sign.

#### The search reindex runs as a job on each deploy

The reindex of the search index now runs as a job in the `ocrvs-events` image. The `opencrvs-services` chart runs it after each install and each upgrade when `elasticsearch.reindex_enabled` is `true`, which is the default. The job reads the event configurations from country config. It sends each batch of records to `POST /reindex` on country config, which writes them to the analytics database. Core signs these requests and sends no token.

{% hint style="danger" %}
**When `POST /reindex` fails, the deploy fails.** When country config does not accept a batch of records after 5 tries, the reindex fails. Then the Helm hook that runs it fails too. The reindex also fails when it cannot index a record. Before v2.2, it skipped the record.
{% endhint %}

**Done by the upgrade:**

* It sets `auth: 'core'` on the `/reindex` route.
* It removes the `record.reindex` scope from your roles. When a role still holds `record.reindex`, the events service does not start. The upgrade lists each other reference to the scope for you to remove.

**Do by hand:**

* **The location sync of `/reindex`.** In the reference configuration, `/reindex` also copies the locations into the analytics database. Before v2.2, it called core with the token of the incoming request. This token is gone (see [Core signs its requests to country config](version-upgrades.md#core-signs-its-requests-to-country-config)), so the sync fails, and `/reindex` returns `500` for each batch. Copy `startLocationSync()`, `syncLocations()` and their state from `src/index.ts` of the [country configuration template](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/countryconfig-template/src/index.ts), and call `startLocationSync()` from the action confirmation hook and from `/reindex`:
  * `syncLocations()` gets its own token from `getCoreApiToken()`.
  * After an action or a reindex batch, country config syncs the locations in the background, at most once each hour. The action or the batch does not wait for the sync, and a failed sync does not make it fail.
  * Before v2.2, only `/reindex` wrote the locations, so the Location filter of the dashboards was empty in a new environment. Now an action fills it.
* **Single records.** Core also sends one record to `POST /reindex` when a pending action is accepted, for example when MOSIP accepts a birth registration. If you have your own `/reindex` handler, make sure that it can handle a single record outside a full reindex. See [Action confirmation](configuration/action-triggers/action-confirmation.md). Before v2.2, such an action was missing from analytics until the next action on the record. To add the records that are already missing, run a reindex.
* **Your changes to the old reindex.** The job does not use `assets/elasticsearch/reindex.sh` or the `ocrvs-utilities` image. If you changed `reindex.sh` or `.github/workflows/reindex.yml`, move your changes to the new job.
* **When the hook is off.** If you set `elasticsearch.reindex_enabled` to `false`, no deploy reindexes. Run the reindex yourself after the upgrade, because v2.2 changes what the search index stores (see [The `incomplete` flag is removed](version-upgrades.md#the-incomplete-flag-is-removed)).

Only one reindex can run at a time. A second reindex stops with an error and does not change the index.

#### The analytics table has fewer rows and fewer indexes

A reindex replaces the rows of each record in `analytics.event_actions`, so a smaller table makes the reindex faster. The [country configuration template](https://github.com/opencrvs/opencrvs-core/tree/develop/packages/countryconfig-template) of v2.2 writes fewer rows to this table and creates fewer indexes on it.

**Done by the upgrade:** Nothing.

**Do by hand:** If your country configuration is a copy of the template, make the same changes in your copy:

* **Rows.** In `src/analytics/analytics.ts`, do not write the `READ`, `ASSIGN` and `UNASSIGN` actions to analytics. Copy `ACTION_TYPES_NOT_IN_ANALYTICS` and the check that uses it from the template. Core still stores these actions. The dashboards of the template do not use them. If your own dashboards use one of them, remove it from the list.
* **Old rows.** The next reindex removes the old rows of each record that it indexes. It does not index drafts, so the old rows of a draft stay until the next action on the draft.
* **Indexes.** In `assets/postgres/setup-analytics.sh`, remove `UNIQUE (id, event_id)` from the table `analytics.event_actions`, and remove the index `analytics_idx_event_actions_event_id`. Copy the two `DROP` statements from the template, so that an existing database also loses them. The primary key and `idx_event_actions_event_id` do the same work.

#### Country config declares its integrations in `GET /config/integrations`

Events no longer calls `/trigger/system/ready`, and the integration creator token is removed. Country config declares its integrations in `GET /config/integrations`, without secrets. The deployment makes the client id and the secret of each integration. See [Create a client](configuration/integrations/create-a-client.md#process-of-creation-via-the-country-configuration).

**Done by the upgrade:**

* It copies `src/api/integration/declared.ts` from the template, or adds the "Country config" integration to it.
* It lists the changes to make in `src/index.ts`.

**Do by hand:**

* Add the `GET /config/integrations` route with `declaredIntegrationsHandler`, as in the template.
* Remove the `/trigger/system/ready` route. Move each integration that it made to `INTEGRATIONS`, without a secret.
* Read the client id of each integration from `<NAME>_INTEGRATION_CLIENT_ID`, with an empty default. See step 1 in [Create a client](configuration/integrations/create-a-client.md#process-of-creation-via-the-country-configuration).
* Delete `src/api/integration/handler.ts`, which has the old `systemReadyHandler`. The upgrade does not delete it.
* Remove `EVENTS_URL` from `src/environment.ts` and `src/constants.ts` if nothing else uses it.
* In your infrastructure repository (Step 3), run `pnpm environment:init` again. Give the names of your integrations other than country config, for example `MOSIP`. The script writes them to the `integrations` list in the values of the `opencrvs-services` chart. On the first deploy, the chart makes the Secret of each integration.
* Give the new credentials to each integration. See [Existing integrations get new credentials](version-upgrades.md#existing-integrations-get-new-credentials).

##### Existing integrations get new credentials

On the first deploy of v2.2, the chart generates a new client id and a new secret for each integration. Events makes a new client for each declared integration. For most integrations, this is the simplest upgrade:

1. Deploy the `opencrvs-services` chart. It creates the Secret for each integration.
2. Give the new credentials to the service that logs in as the integration. For MOSIP, deploy the `opencrvs-mosip` chart again. It reads the new credentials from the Secret `mosip-integration-client`. MOSIP itself does not hold the OpenCRVS credentials, so you do not send anything to MOSIP.
3. On the Integrations page, deactivate the old client of each integration. Do not delete it (see below).
4. For MOSIP, delete `OPENCRVS_CLIENT_ID` and `OPENCRVS_CLIENT_SECRET` from your GitHub environment. The `opencrvs-mosip` chart no longer reads them. See [MOSIP Deployment](configuration/integrations/mosip-deployment.md).

Records that wait for MOSIP still complete after the upgrade. The new client has the same scopes, so it can confirm them.

{% hint style="danger" %}
**Deactivate the old client.** Events does not disable it, so the old client id and secret still work, with all their scopes. A deactivated client cannot get a token.
{% endhint %}

Do not delete the old client. The records that it registered or confirmed keep its client id in their history. When the client exists, the history shows its name. After you delete it, the history shows "Missing user" for its actions. Its audit log stays in the database, but the `integrations.audit` endpoint returns `404` for a client that does not exist. So you can no longer read the audit log of the client.

The Integrations list shows both clients with the same name. The new client has the label "Managed by country config".

##### Keep the credentials of an integration (optional)

Do this only when the external system holds the OpenCRVS credentials and cannot change them easily. Events keeps the clients that `/trigger/system/ready` made. When country config declares the client id of such a client, events takes it over. It gives the client the declared name and scopes, and it activates the client again if it was deactivated. Events does not take over a client that a user made in the UI.

`pnpm environment:init` does not ask for the credentials of an integration. It writes only the name of the integration. To keep the old credentials, make the Secret of the integration before the first deploy of v2.2. The chart reads a Secret that exists and does not change it. The name of the Secret is the name of the integration in lower case, with `-` in place of `_`, and `-integration-client` at the end. For example, for MOSIP:

```bash
kubectl create secret generic mosip-integration-client -n <namespace> \
  --from-literal=MOSIP_INTEGRATION_CLIENT_ID=<client id> \
  --from-literal=MOSIP_INTEGRATION_CLIENT_SECRET=<client secret>
```

* Make the Secret in the namespace of the `opencrvs-services` release, with the key names exactly as shown.
* Use the secret that works now. If an administrator refreshed the secret on the Integrations page, use the new value.
* The chart reads the Secret only when Helm runs against the cluster (`helm upgrade`). With `helm template` or `--dry-run`, it does not find the Secret.
* If you deployed v2.2 before you made the Secret, delete the Secret that the chart generated, make yours, and deploy again. Then restart country config.

#### Only users can make integrations

`integrations.create` (`POST /integrations`) now rejects a system client with `403 FORBIDDEN`, even when the client has the `integration.create` scope. A National System Administrator makes integrations on the Integrations page, as before.

**Done by the upgrade:**

* It adds a TODO comment above each call to `integrations.create.mutate()` in your code.

**Do by hand:**

* Declare each of these integrations in `INTEGRATIONS`, in `src/api/integration/declared.ts`. The deployment makes its client id and secret.
* If country config makes the integration only to call core with it, remove the integration. Give its scopes to the "Country config" integration, and get the token with `getCoreApiToken()`. Also remove the code that logs in as a user to make the integration.

#### Records carry `configVersionId`

Each record stores the id of the configuration version that it was created under, in `configVersionId`. The records from before v2.2 have the version `initial`. `EventDocument` requires `configVersionId`, so an event document that your code writes out, for example in a test, does not compile without it.

**Done by the upgrade:**

* It adds `configVersionId: INITIAL_EVENT_CONFIG_VERSION_ID` to each object literal that is declared as an `EventDocument` (`const event: EventDocument = { ... }` or `{ ... } satisfies EventDocument`). It does not change an object with a spread, because the spread can hold the id.

**Do by hand:**

* Add `configVersionId` to each other event document that does not compile. For test data, use `INITIAL_EVENT_CONFIG_VERSION_ID` from `@opencrvs/toolkit/events`.

#### The MOSIP client follows the version of core

`@opencrvs/mosip` is the client of the mosip-api of core. It is released together with the toolkit, so it must be on the same version. Since v2.1, mosip-api requires the id of the record in `eventId` when country config sends a record to MOSIP. A country configuration that still uses an older client sends no `eventId`, and mosip-api rejects the record.

**Done by the upgrade:**

* It sets `@opencrvs/mosip` to the version of the toolkit, when your country configuration depends on it.
* It adds `eventId: <event>.id` next to `trackingId: <event>.trackingId` in each MOSIP `register()` payload that has no `eventId`.

**Do by hand:**

* Add `eventId` to each payload that the upgrade marks with a TODO comment. The client of the new version types `eventId` as required, so the compiler finds a payload that you missed.

#### The `incomplete` flag is removed

`InherentFlags.INCOMPLETE` no longer compiles, and the string `'incomplete'` (e.g. `record.read[flags=incomplete]`) matches nothing. Use the `NOTIFIED` status instead (`status` in workqueues and scope options, `event.status` in conditionals). An archived notification no longer matches, since its status is `ARCHIVED`.

**Done by the upgrade:**

* It replaces `InherentFlags.INCOMPLETE` in workqueue queries with a `NOTIFIED` status filter.
* It removes the `flags.builtin.incomplete.label` translation from `src/translations/client.csv`.
* It lists every other reference to `InherentFlags.INCOMPLETE`.

**Do by hand:**

* Change each other reference that the upgrade lists.

The search index must be rebuilt after the upgrade. The reindex job of the deploy does it (see [The search reindex runs as a job on each deploy](version-upgrades.md#the-search-reindex-runs-as-a-job-on-each-deploy)).

#### Action icons must be names from the icon list

The `icon` of an action must now be a name from `AvailableIcons`. Import it from `@opencrvs/toolkit/events`. Before, core accepted any name and showed the default icon for an unknown name. Now an unknown name stops the event configuration from loading.

**Done by the upgrade:**

* It removes each action `icon` that is not in `AvailableIcons`. The action then shows the default icon, as in v2.1.
* It lists each icon that it removes.

**Do by hand:**

* For each icon that the upgrade lists, pick a name from `AvailableIcons` if you do not want the default icon.

#### Notifications have their own form, and core checks the roles of notifiers

Before v2.2, a user with `record.notify` filled in the declaration form. In v2.2, the `NOTIFY` action has its own notification form (`notificationForm`) and its own review page (`review`). An event without a `NOTIFY` action cannot be notified. When the events service starts, it also checks the roles. If a role breaks one of the rules below, the events service does not start.

**Done by the upgrade:**

* It gives each `NOTIFY` action that has no `notificationForm` and `review` a copy of the declaration form and review page, made with `toNotificationForm()` and `toNotificationReview()`.
* It adds a `NOTIFY` action to each event that a role holds `record.notify` for, when the event has no `NOTIFY` action. The new action has an empty notification form and an empty review page, with a TODO comment above each.
* It adds a TODO comment above each role scope that breaks a rule. It does not change the scopes, because you decide which scope a role keeps.

{% hint style="danger" %}
**Define each empty notification form before you deploy.** An empty notification form compiles and starts. But a notifier then sees no fields, and sends notifications that have no data.
{% endhint %}

**Do by hand:**

* Define each empty notification form. See [Define the notification form](version-upgrades.md#define-the-notification-form).
* Fix each role that breaks a rule. See [Check the roles of notifiers](version-upgrades.md#check-the-roles-of-notifiers).
* When you remove `record.notify` from a role, remove the `NOTIFY` action of each event that no role notifies any more. The upgrade added the `NOTIFY` actions for the roles as they were before your change.

##### Define the notification form

For each `NOTIFY` action that the upgrade added, do one of these:

1.  **Define a notification form of your own.** Put in it only the fields that a notifier fills in. Each field must also be in the declaration form, with the same type. When the record is declared, the values of the notification pre-fill the declaration form. A notification is rejected when a required field of the notification form is empty. For an example, see the birth notification form of the [country configuration template](https://github.com/opencrvs/opencrvs-core/blob/develop/packages/countryconfig-template/src/events/birth/forms/notificationForm.ts).

    ```ts
    {
      type: ActionType.NOTIFY,
      label: { ... },
      notificationForm: BIRTH_NOTIFICATION_FORM,
      review: {
        title: { ... },
        fields: []
      }
    }
    ```
2.  **Use a copy of the declaration form.** `toNotificationForm()` and `toNotificationReview()` copy the form and the review page of the `DECLARE` action. Every field of the copy is optional, so a notifier can send an incomplete record, as in v2.1. A value that the notifier gives must still pass the validations of its field. The copy leaves out the validations of address fields and field groups, because these validations reject an incomplete value.

    ```ts
    {
      type: ActionType.NOTIFY,
      label: { ... },
      notificationForm: toNotificationForm(BIRTH_DECLARATION_FORM),
      review: toNotificationReview(BIRTH_DECLARATION_REVIEW)
    }
    ```

The review page holds the data that only the notifier gives, for example the signature of the notifier. Core keeps these values on the `NOTIFY` action. When the record is declared, the review fields that are also on the review page of the `DECLARE` action are pre-filled.

##### Check the roles of notifiers

Core rejects a role that breaks one of these rules:

* A role must not hold `record.notify` and `record.declare` for the same event. Remove one of the two scopes for that event.
*   A role that holds `record.notify` for an event must not hold a `record.edit` that can match `DECLARED` records of that event. A `record.edit` without the `status` option matches records of every status. Limit it to `NOTIFIED` records:

    ```ts
    { type: 'record.edit', options: { placeOfEvent: 'location', status: ['NOTIFIED'] } }
    ```
* Each event that a role holds `record.notify` for must have a `NOTIFY` action.
* Each event in a scope must be an event in your configuration.

To find these problems before you deploy, wrap your roles with `defineRoles` from `@opencrvs/toolkit/roles`. It checks the same rules when country config loads the roles, so country config does not start with invalid roles:

```ts
import { defineRoles, Roles } from '@opencrvs/toolkit/roles'
import { eventConfigs } from '@countryconfig/events'

const roles: Roles = [
  // ...
]

export default defineRoles(roles, eventConfigs)
```

#### Revocation: moving from a custom action to the core `REVOKED` status (optional)

The upgrade does not change revocation. Do all of these steps by hand.

v2.2 adds the core `REVOKE_REGISTRATION` and `REINSTATE_REGISTRATION` actions and a `REVOKED` status. See [#revoke-and-reinstate-registration](configuration/events/actions/core-actions.md#revoke-and-reinstate-registration "mention").

Before v2.2, countries that needed revocation built it in their own configuration: a custom revoke action that adds a country-defined flag to mark the record as revoked, and a custom reinstate action that removes it. Each country names these itself. The reference country configuration, for example, uses the `REVOKE_REGISTRATION` / `REINSTATE_REVOKE_REGISTRATION` custom actions and a flag with id `revoked`. If your country revokes this way, you can keep doing so. Nothing changes until you move.

Below, "your revoked flag" means the flag your custom revoke adds. The examples use the reference configuration's ids (`'revoked'`, `'REVOKE_REGISTRATION'`, `'REINSTATE_REVOKE_REGISTRATION'`). Replace them with the ids from your own configuration.

{% hint style="danger" %}
**Do not delete the custom revoke action or your revoked flag.** Flags are recalculated from the current configuration, so removing them un-revokes every record revoked with them. Keep both, and stop new custom revocations instead.
{% endhint %}

1.  **Event configuration.** Add the core actions next to the custom ones. Copy the custom actions' `label`, `icon`, `dialogCopy` (`supportingCopy` before 2.2), `form` and `flags`, leaving out every operation on your revoked flag: the `REVOKED` status replaces it. Hide the core revoke on records revoked the old way:

    ```ts
    {
      type: ActionType.REVOKE_REGISTRATION,
      label: { ... },
      form: [ ... ],
      // The custom revoke's flag operations, without { id: 'revoked', operation: 'add' }
      flags: [
        { id: 'pending-first-certificate-issuance', operation: 'remove' },
        ...
      ],
      conditionals: [
        { type: ConditionalType.SHOW, conditional: not(flag('revoked')) }
      ]
    },
    {
      type: ActionType.REINSTATE_REGISTRATION,
      label: { ... },
      form: [ ... ]
    }
    ```

    Add `ActionType.REINSTATE_REGISTRATION` to `actionOrder`. If your custom revoke is named `'REVOKE_REGISTRATION'`, its `actionOrder` entry already places the core revoke. Otherwise add `ActionType.REVOKE_REGISTRATION` too.
2.  **Roles.** Give every role that can perform the custom revoke `record.revoke-registration` instead. Remove the custom revoke from the role's `record.custom-action` scope so it can no longer be performed, and add `record.revoke-registration`. Keep the custom reinstate scope so records revoked the old way can still be reinstated, and add `record.reinstate-registration` next to it. Carry over `event` and `placeOfEvent`:

    ```diff
    -{ type: 'record.custom-action', options: { event: ['birth'], customActionTypes: ['REVOKE_REGISTRATION', 'REINSTATE_REVOKE_REGISTRATION'] } },
    +{ type: 'record.custom-action', options: { event: ['birth'], customActionTypes: ['REINSTATE_REVOKE_REGISTRATION'] } },
    +{ type: 'record.revoke-registration', options: { event: ['birth'] } },
    +{ type: 'record.reinstate-registration', options: { event: ['birth'] } },
    ```
3. **Checks on your revoked flag.** Wherever your configuration checks your revoked flag, also check the `REVOKED` status. Keep the flag check: records revoked the old way are still `REGISTERED`, so only the flag identifies them. Remove it only if no record carries the flag.
   *   **Workqueues.** Wherever a workqueue excludes your revoked flag (`flags: { noneOf: ['revoked'] }` in the reference configuration), exclude the status as well:

       ```diff
        query: {
          ...registeredInMyAdminArea,
       +  status: { type: 'noneOf', terms: ['REVOKED'] },
          flags: { anyOf: ['pending-first-certificate-issuance'], noneOf: ['revoked'] }
        }
       ```
   * **Action conditionals.** Keep the conditionals that hide print, correction and other actions on your revoked flag (`not(flag('revoked'))` in the reference configuration). Core already blocks these actions on `REVOKED` records, so they need no status check.
4. **Dashboards.** Only needed if your dashboards report revocations or reinstatements. These are now recorded in two ways, so count both:
   * Revocations: `action_type = 'CUSTOM'` with your custom revoke's `custom_action_type` (`'REVOKE_REGISTRATION'` in the reference configuration), and `action_type = 'REVOKE_REGISTRATION'`.
   * Reinstatements: your custom reinstate's `custom_action_type` (`'REINSTATE_REVOKE_REGISTRATION'` in the reference configuration), and `action_type = 'REINSTATE_REGISTRATION'`.

Users will see two kinds of revoked record. Records revoked before the move show as Registered with your revoked flag. Records revoked after it show the `Revoked` status.
