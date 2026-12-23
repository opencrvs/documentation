# Manual restore / Disaster recovery

### Before you begin

Manual restore process assumes automated backup workflow was already configured and at least one working backup copy exists.

Following components are supported by restore process:

* PostgreSQL
* RustFS

Manual restore process invokes same Kubernetes cronjobs as for automated process. Manual restore process can be executed on environment with configured automated restore or even without automated restore configured.

Usually reasons for manual restore:

* After environment reset
* After OpenCRVS or dependencies upgrade/rollback when data was corrupted
* Migration to new hardware or cloud
* Disaster recovery

**Following restore scenarios are available:**

* **Manual restore when Automated restore is configured** on the cluster and operator needs to manually restore datastores. Scenario applies to staging environment. Restore
* **Manual restore / Disaster recovery. Scenario applies to any environment.**

### Restore a backup from before 2.2

OpenCRVS 2.2 changed the number of PBKDF2 iterations of `dump` backups from 10000 to 600000. To restore a `dump` backup that was made before 2.2, set `BACKUP_ENCRYPTED_ITER` to `10000` for the restore job.

* If automated restore is configured, add this to `environments/<environment>/dependencies/values.override.yaml` and run the "Deploy dependencies" workflow:

  ```yaml
  restore:
    env:
      BACKUP_ENCRYPTED_ITER: '10000'
  ```
* If you use the `helm template` command from [Manual restore / Disaster recovery](#manual-restore-disaster-recovery), add `--set-string restore.env.BACKUP_ENCRYPTED_ITER=10000` to it.

Remove the setting after the restore. A restore of a 2.2 backup fails while the setting is there.

### Manual restore when Automated restore is configured

{% hint style="info" %}
Its recommended to configure connection to cluster as described at [Add new cluster to your default kubeconfig](../../advanced-topics/kubernetes-cluster-access.md#option-3-add-new-cluster-to-your-default-kubeconfig) before running this task.
{% endhint %}

1. From your laptop SSH (login) to backup server and make sure latest backup exists, if for some reasons backup is not there, please follow **Manual restore** scenario.
2. Connect to your cluster with `kubectl`
3.  Change namespace to opencrvs-deps-\<environment>:

    ```
    kubectl config set-context --current --namespace=opencrvs-deps-<environment>
    ```
4.  Run following command to trigger restore jobs for all components:

    ```
    for cj in $(kubectl get cronjob -l job-type=restore -o jsonpath='{.items[*].metadata.name}'); do \
      kubectl delete job $cj-job --ignore-not-found; \
      kubectl create job --from=cronjob/$cj $cj-job; \
    done
    ```

    Example output:<br>

    ```
    job.batch/rustfs-restore-job created
    job.batch/postgres-restore-job created
    ```
5.  Verify all jobs completed without issues:

    ```
    kubectl get job -ljob-type=restore
    ```

    Example output: Check job names like `*-restore-job` without ending number, jobs with number were triggered per schedule:

    ```
    NAME                        STATUS     COMPLETIONS   DURATION   AGE
    rustfs-restore-29384640      Complete   1/1           11s        7h16m
    rustfs-restore-job           Complete   1/1           8s         2m2s
    postgres-restore-29384640   Complete   1/1           11s        7h16m
    postgres-restore-job        Complete   1/1           10s        2m
    ```

### Manual restore / Disaster recovery

{% hint style="info" %}
Its recommended to configure connection to cluster as described at [Add new cluster to your default kubeconfig](../../advanced-topics/kubernetes-cluster-access.md#option-3-add-new-cluster-to-your-default-kubeconfig) before running this task.
{% endhint %}

* From your laptop SSH (login) to backup server
* Find backup that needs to be restored in remote directory `/home/backup/<environment>/`
* Note backup folder name, it should have following format: `YYYY-MM-DD`, e/g 2025-10-23 (Year-Month-Day).
* From your laptop connect to your cluster with `kubectl`
*   Change namespace to opencrvs-deps-\<environment>:

    ```
    kubectl config set-context --current --namespace=opencrvs-deps-<environment>
    ```
* Make sure following kubernetes secrets exist:
  * `backup-server-ssh-credentials`
  * `backup-encryption-secret`
  * `backup-server-known-hosts`
*   Generate values files from helm release:

    ```
    helm get values opencrvs-deps > /tmp/opencrvs-deps.$(date +%F).yaml
    ```
*   Run following command to trigger restore jobs for all components:

    ```bash
    jobs=(rustfs postgres)
    for job in ${jobs[@]}; do
      echo "Starting $job service..."
      kubectl delete job ${job}-restore --ignore-not-found;
      helm template \
      --set restore.enabled=true \
      --set restore.cronjob=false \
      --set restore.host=<BACKUP SERVER IP ADDRESS OR HOSTNAME> \
      --set backup_encryption_secret=backup-encryption-secret \
      --set env.RESTORE_DATE=<YYYY-MM-DD: PUT YOUR DATE> \
      -s templates/${job}-restore-cronjob.yaml \
      -f /tmp/opencrvs-deps.$(date +%F).yaml \
      oci://ghcr.io/opencrvs/opencrvs-dependencies-chart | kubectl apply -f -
    done
    ```

    {% hint style="info" %}
    The backup server hostname is not read from the `backup-server-ssh-credentials` secret. Always pass `restore.host`, because the values of an environment that only runs backups do not contain it.
    {% endhint %}

    Example output:

    ```
    job.batch/rustfs-restore-job created
    job.batch/postgres-restore-job created
    ```
