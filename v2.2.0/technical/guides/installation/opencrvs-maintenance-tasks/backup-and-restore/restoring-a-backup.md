# Automated restore configuration

{% hint style="danger" %}
Before going live, it's very important that you confirm that OpenCRVS is successfully backing up and restoring. Make a test registration in production with image attachments, and wait 24 hours. This test registration should exist in your staging environment the day after you created it. "View" the registration on staging and make sure that image attachments are available. To learn more about all the technical checks that you should perform before going live with your OpenCRVS installation, read the [Pre-deployment Checklist section. To reset your all your environments including production in readiness for going live, read the section.](/broken/pages/bE7VkNapRl5ZDhP4JAZn)
{% endhint %}

### Automated restore configuration

{% hint style="info" %}
Usually restore is configured on staging server. In this way, your staging server contains citizen data that is 24 hours old. The staging server can be used as a pre-production mirror for you to test any OpenCRVS upgrades or configuration changes on real citizen data without disturbing your production environment.
{% endhint %}

Usually restore job is configured on staging environment to restore data from production backups stored on backup server. Backup server is provisioned as part of production infrastructure.

**Complete following steps to configure automated restore on staging**

1. [Copy backup secrets from production to staging](restoring-a-backup.md#copy-secrets-from-production-to-staging)
2. [Enable restore in Dependencies helm chart values](restoring-a-backup.md#enable-restore-in-dependencies-helm-chart-values)
3. [Enable reindex in OpenCRVS helm chart values](restoring-a-backup.md#enable-reindex-in-opencrvs-helm-chart-values)

#### Copy secrets from production to staging

Before setting up the restore jobs, make sure you copy the required secrets — `backup-server-ssh-credentials`, `backup-server-known-hosts` and `restore-encryption-secret` — from the production cluster to the staging cluster.

The restore job needs SSH credentials to access the backup server and download backup files. These credentials are stored in the production environment in the `opencrvs-deps-<environment>` namespace under the secret name `backup-server-ssh-credentials`.

It connects only to a backup server that presents one of the SSH host keys stored in the `backup-server-known-hosts` secret of the same namespace. The host name in this secret must be the same as `restore.host`. If staging reaches the backup server by another IP address than production, do not copy this secret: "Deploy Dependencies" workflow creates it on staging for `RESTORE_HOST`, see [Backup server known hosts](automated-backup-configuration.md#backup-server-known-hosts).

It also requires the backup encryption key, which is stored in the same namespace in the `backup-encryption-secret` secret.

The steps for copying these secrets from the production cluster, adjusting them as needed, and creating them in the staging cluster are described below.

{% hint style="info" %}
Its recommended to configure connection to cluster as described at [Add new cluster to your default kubeconfig](../../advanced-topics/kubernetes-cluster-access.md#option-3-add-new-cluster-to-your-default-kubeconfig) before running this task.
{% endhint %}

1.  Connect to production cluster with `kubectl` :

    ```
    kubectl config use-context <production environment context>
    ```
2.  Change namespace to opencrvs-deps-\<environment>, where `<environment>` is production environment name:

    ```
    kubectl config set-context --current --namespace=opencrvs-deps-<environment>
    ```
3.  Get secrets as yaml manifest:<br>

    ```
    kubectl get secret \
      backup-encryption-secret \
      backup-server-ssh-credentials \
      backup-server-known-hosts -oyaml > /tmp/production-backup-secrets.yaml
    ```
4. Update file `/tmp/production-backup-secrets.yaml` :
   1. Delete following fields:
      1. creationTimestamp
      2. resourceVersion
      3. uid
      4. annotations
      5. namespace
   2. Update `name: backup-encryption-secret` to `name: restore-encryption-secret`
5. If you are working remotely, copy `/tmp/production-backup-secrets.yaml` to staging server
6.  Connect to staging cluster with `kubectl` :

    ```
    kubectl config use-context <staging environment context>
    ```
7.  Change namespace to opencrvs-deps-\<environment>, where `<environment>` is staging environment name:

    ```
    kubectl config set-context --current --namespace=opencrvs-deps-<environment>
    ```
8.  Create secrets on staging cluster:

    ```
    kubectl apply -f /tmp/production-backup-secrets.yaml 
    ```

    Example output:

    ```
    secret/restore-encryption-secret created
    secret/backup-server-ssh-credentials created
    secret/backup-server-known-hosts created
    ```

Example how your temporal file will look before your apply changes:

```yaml
apiVersion: v1
items:
- apiVersion: v1
  data:
    backup_encryption_key: dEV...SQ==
  kind: Secret
  metadata:
    name: restore-encryption-secret
  type: Opaque
- apiVersion: v1
  data:
    ssh_key: LS0hr...S0VZLS0tLS0K
    user: YmFja3Vw
  kind: Secret
  metadata:
    name: backup-server-ssh-credentials
  type: Opaque
- apiVersion: v1
  data:
    known_hosts: MTAuMC4xLjIg...VVQLwo=
  kind: Secret
  metadata:
    name: backup-server-known-hosts
  type: Opaque
kind: List
metadata:
  resourceVersion: ""
```

{% hint style="info" %}
The backup server hostname is not read from the `backup-server-ssh-credentials` secret. If your secret still contains a `host` key, it is ignored. The hostname is configured with `restore.host` in the helm chart values, see below.
{% endhint %}

#### Enable restore in Dependencies helm chart values

Add following section to `environments/<environment>/dependencies/values.override.yaml` and run "Deploy dependencies" workflow:

* Update `backup_server_dir` value to match with your environment name, e/g `/home/backup/production`
* Update `schedule` to reflect best time backup job to be started,
* Update `host` to the backup server IP address or hostname
* Set `enabled` to `true`

```
# Restore configuration
restore:
  enabled: true
  # Schedule job
  schedule: "0 0 * * *"
  backup_server_secret: backup-server-ssh-credentials
  backup_known_hosts_secret: backup-server-known-hosts
  backup_server_dir: /home/backup/production
  backup_encryption_secret: restore-encryption-secret
  host: <backup server IP address or hostname>
```

{% hint style="warning" %}
Restore jobs fail if `restore.host` is not set. When the environment is managed by the `pnpm environment:init` script, the value is populated from the `RESTORE_HOST` GitHub environment variable. Re-run `pnpm environment:init` for the environment if `RESTORE_HOST` is missing.
{% endhint %}

{% hint style="warning" %}
The `dump` backups of PostgreSQL and RustFS are encrypted with a key that OpenSSL derives with 600000 PBKDF2 iterations. A restore must use the same number as the backup. Backups from before 2.2.0 use 10000 iterations. To restore one of them, set `BACKUP_ENCRYPTED_ITER` to `10000` in the restore job, and remove it after the restore:

```yaml
restore:
  env:
    BACKUP_ENCRYPTED_ITER: '10000'
```
{% endhint %}

Push your changes to github and Re-[Deploy Dependencies](../../deploy-set-up-a-server-hosted-environment/deploy/running-a-dependencies-deployment.md)

#### Enable reindex in OpenCRVS helm chart values

Add following section to `environments/<environment>/opencrvs-services/values.override.yaml` and run "Deploy OpenCRVS" workflow:

* `enabled`: Enable reindex
* `schedule`: Cronjob schedule for reindex, see [https://crontab.guru/](https://crontab.guru/)

```
elasticsearch:
  reindex:
    enabled: true
    schedule: "0 2 * * *"
```

Push your changes to github and Re-[Deploy OpenCRVS](../../deploy-set-up-a-server-hosted-environment/deploy/running-a-opencrvs-deployment.md)

## Verify restore configuration

Usually to make sure restore was successful you need to verify data from Production is present on Staging environment. Additional verification steps are described here.

**Verify kubernetes jobs are present:**

1. Connect to your cluster with `kubectl`
2.  Run following command:

    ```
    kubectl get cronjob -l job-type=restore -n opencrvs-deps-<environment>
    ```

    Example output:

    ```
    NAME               SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
    rustfs-restore      0 0 * * *   <none>     False     0        <none>          62s
    postgres-restore   0 0 * * *   <none>     False     0        <none>          61s
    ```

### **Verify Kubernetes jobs were executed per schedule:**

Wait at least for first job execution, usually takes at to 24 hours

1. Connect to your cluster with `kubectl`
2.  Run following command:

    ```
    kubectl get job -l job-type=restore -n opencrvs-deps-<environment>
    ```

    Example output:

    ```
    NAME                        STATUS     COMPLETIONS   DURATION   AGE
    rustfs-restore-29384640      Complete   1/1           11s        7h16m
    postgres-restore-29384640   Complete   1/1           11s        7h16m
    ```

## Disable/Enable restore

In same cases during upgrade or testing restore should be disabled.

**Steps to disable:**

1. Connect to your cluster with `kubectl`
2.  Change namespace:<br>

    ```
    # Full command:
    kubectl config set-context --current --namespace opencrvs-deps-<environment>
    # Alias:
    kns opencrvs-deps-<environment>
    ```
3.  Run following command to verify cronjob status:

    ```
    kubectl get cronjob -l job-type=restore
    ```

    Example output:

    ```
    NAME               SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
    rustfs-restore      0 0 * * *   <none>     False     0        <none>          62s
    postgres-restore   0 0 * * *   <none>     False     0        <none>          61s
    ```
4.  Disable all restore cronjobs:

    ```
    for cj in $(kubectl get cronjobs -l job-type=restore -o jsonpath='{.items[*].metadata.name}'); do
      kubectl patch cronjob "$cj" -p '{"spec":{"suspend":true}}'
    done
    ```
5.  Verify status (SUSPEND should be set to `true`):<br>

    ```
    NAME               SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
    rustfs-restore      0 0 * * *   <none>     True      0        <none>          62s
    postgres-restore   0 0 * * *   <none>     True      0        <none>          61s
    ```
6.  (Optionally) Disable particular cronjob:

    ```
    kubectl patch cronjob <cronjob-name> -p '{"spec":{"suspend":true}}'
    ```
