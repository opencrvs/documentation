
# Postgres (CloudNativePG)

## Install the operator

Add helm repository:
```
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update
```

Check the latest versions of the charts. This guide uses the charts `cnpg/cloudnative-pg` 0.29.2 and `cnpg/cluster` 0.9.0:

```bash
helm search repo cnpg
```

The column `CHART VERSION` shows the latest version of each chart. To list all versions of one chart, add the flag `--versions`, for example `helm search repo cnpg/cluster --versions`. Test a newer version in a test environment before you use it in production. Then change the value of `--version` in the commands below and the versions in the table in the [overview](README.md).

Install operator:
```bash
helm upgrade --install cnpg cnpg/cloudnative-pg --version 0.29.2 \
  --namespace cnpg-system --create-namespace --wait
kubectl get pods -n cnpg-system
```

The operator runs in its own namespace and manages clusters in all namespaces.

## Create the values file

Save this file as `postgres-cluster.values.yaml`:

```yaml
fullnameOverride: postgres          # the services are postgres-rw, postgres-ro and postgres-r

type: postgresql
version:
  postgresql: '17'                  # the dependencies chart uses PostgreSQL 17
mode: standalone

cluster:
  instances: 3                      # 1 primary and 2 replicas

  storage:
    size: 5Gi                      # [TODO] Calculate size for production cluster
    storageClass: data-local

  # Run only on worker nodes: the master node has no /data-volumes disk.
  # One instance on each node.
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: DoesNotExist
    topologyKey: kubernetes.io/hostname
    podAntiAffinityType: required

  # The deploy job of OpenCRVS needs the superuser.
  # CloudNativePG creates the secret `postgres-superuser` with a random password.
  enableSuperuserAccess: true

  # [TODO] Set requests and limits for production.
  #        Start from lower values and increase if needed
  # resources:
  #   requests: { cpu: '1', memory: 1Gi }
  #   limits: { memory: 4Gi }

  postgresql:
    # A commit waits until at least 1 of the 2 replicas has the data.
    synchronous:
      method: any
      number: 1
      # Promote a replica only when the operator can prove that it has all committed data.
      failoverQuorum: true
```

Configuration tips:
* With synchronous replication, no acknowledged write is lost when the primary fails. The cost in the PoC was about 11% of the write speed. If both replicas are down, the primary blocks writes by design.
* Set `cluster.imageName` for an air-gapped registry.
* Add `cluster.postgresql.parameters` (for example `max_connections`) that match the load of OpenCRVS.
* The local path provisioner ignores the value of `cluster.storage.size`. Each instance can use all the free space in `/data-volumes` on its node. Monitor the free disk space on each worker node.

## Set common environment variables
```bash
export ENV=production
export NS_PG=opencrvs-postgres-${ENV}
export NS_APP=opencrvs-${ENV}
export BACKUP_HOST=<backup IP>
```

## Install the cluster
```bash
helm upgrade --create-namespace --install postgres cnpg/cluster --version 0.9.0 \
  --namespace "$NS_PG" -f postgres-cluster.values.yaml
kubectl wait --for=condition=Ready cluster/postgres -n "$NS_PG" --timeout=600s
```

The command `helm` ends when Kubernetes has the resources, and the pods are not ready yet. The command `kubectl wait` waits until the cluster is ready.

The chart prints the warning `Backups not enabled` and the line `Monitoring: Disabled`. This is normal at this step. The section [Backup configuration](#backup-configuration) sets up the backups. Do not use the cluster in production before you set them up. OpenCRVS monitoring does not use the Prometheus monitoring of this chart.

## Verify

```bash
kubectl get cluster postgres -n "$NS_PG"
kubectl get pods -n "$NS_PG" -l cnpg.io/cluster=postgres -o wide
```

* The cluster reports `Cluster in healthy state` and 3 ready instances.
* The 3 pods run on 3 different nodes.

Check the replication:

```bash
kubectl exec -n "$NS_PG" postgres-1 -c postgres -- \
  psql -U postgres -c "select application_name, state, sync_state from pg_stat_replication;"
```

You see 2 replicas with the state `streaming` and the sync state `quorum`.

Output example:
```
 application_name |   state   | sync_state 
------------------+-----------+------------
 postgres-2       | streaming | quorum
 postgres-3       | streaming | quorum
(2 rows)
```

The primary can be another pod than `postgres-1`. Use `kubectl get cluster postgres -n "$NS_PG" -o jsonpath='{.status.currentPrimary}'`.

Output example:
```
postgres-1
```


## Create the secret for OpenCRVS

CloudNativePG generates a random password for the superuser and stores it in the secret `postgres-superuser` in the namespace `$NS_PG`. The `opencrvs-services` chart reads the superuser from a secret in the namespace `$NS_APP`. This secret must have the keys `POSTGRES_USER` and `POSTGRES_PASSWORD`. Copy the credentials into a new secret:

```bash
PG_USER=$(kubectl get secret postgres-superuser -n "$NS_PG" \
  -o jsonpath='{.data.username}' | base64 -d)
PG_PASSWORD=$(kubectl get secret postgres-superuser -n "$NS_PG" \
  -o jsonpath='{.data.password}' | base64 -d)

kubectl create namespace "$NS_APP" || true
kubectl create secret generic postgres-ha-admin-user -n "$NS_APP" \
  --from-literal=POSTGRES_USER="$PG_USER" \
  --from-literal=POSTGRES_PASSWORD="$PG_PASSWORD"
```

The namespace can exist already. Then the first command prints an error that you can ignore.

Do not use the name `postgres-admin-user`. The OpenCRVS workflows create this secret from the GitHub secrets `POSTGRES_USER` and `POSTGRES_PASSWORD`, and they overwrite it at each run. The chart reads the name of the secret from the value `postgres.admin_user_secret_name`. The next step sets this value to `postgres-ha-admin-user`.

If you create the cluster again, for example after a restore, CloudNativePG generates a new password. Create the secret `postgres-ha-admin-user` again with the new password.

#### Point OpenCRVS to Postgres HA cluster

Open the file `environments/<environment name>/opencrvs-services/values.override.yaml`. Add these lines:

```yaml
postgres:
  host: postgres-rw.opencrvs-postgres-<environment name>.svc.cluster.local
  admin_user_secret_name: postgres-ha-admin-user
```

Replace `<environment name>` with the name of the environment. Then commit the change.

* The default value of `postgres.host` is the Postgres of the `dependencies` chart. Without the new value, the services connect to a server that does not exist.
* `postgres-rw` is the service of CloudNativePG that always points to the current primary. Do not use `postgres-ro` or `postgres-r`. The service `postgres-ro` points only to replicas, and `postgres-r` points to any instance. Replicas refuse writes.
* The secret `postgres-ha-admin-user` must exist in `$NS_APP` before you run the workflow **Deploy OpenCRVS**. If it does not exist, the installation of the chart fails.

# Backup configuration

The Barman Cloud plugin of CloudNativePG writes base backups and the continuous WAL archive to the S3 bucket `postgres` on the backup server. [Prepare the backup server](backup-server-ha.md) before you start. The retention is 30 days (chart value). Base backups are always full copies. The WAL archive is incremental and gives point-in-time recovery.

## Give the cluster the backup credentials

```bash
kubectl create secret generic backup-s3-credentials -n "$NS_PG" \
  --from-literal=ACCESS_KEY_ID=<backup access key> \
  --from-literal=ACCESS_SECRET_KEY=<backup secret key>
```

Tip:
* Store the backup keys in a password manager, and in the GitHub secrets of the environment if you want to rebuild the environment from them. Choose the names of the secrets.

## Install the plugin

The plugin needs cert-manager (see the requirements in the [overview](README.md#requirements)) and runs in the namespace of the operator:

```bash
# Make sure cert-manager is running:
kubectl get pods -n cert-manager
# Install Barman
helm upgrade --install barman-cloud cnpg/plugin-barman-cloud --version 0.9.0 \
  --namespace cnpg-system --wait
```

## Configure the backups

The `cluster` chart creates all backup objects from values. Add this block to `postgres-cluster.values.yaml`, at the top level (next to `cluster:`):

```yaml
backups:
  enabled: true
  method: plugin
  pluginConfiguration: { name: barman-cloud.cloudnative-pg.io }
  provider: s3
  endpointURL: http://<backup server IP>:9000      # for HTTPS, see "Use HTTPS to the backup server"
  destinationPath: s3://postgres/
  secret: { create: false, name: backup-s3-credentials }   # the secret of the section "Give the cluster the backup credentials"
  wal: { encryption: '' }
  data: { encryption: '' }
  retentionPolicy: 30d
  scheduledBackups:
    - name: daily
      schedule: '0 0 1 * * *'          # six fields: seconds first. Every day at 01:00:00.
      backupOwnerReference: self
      method: plugin
      pluginConfiguration: { name: barman-cloud.cloudnative-pg.io }
```

Before you run the upgrade, make sure that the cluster has 3 ready instances (`kubectl get cluster postgres -n "$NS_PG"` shows `3` in the columns `INSTANCES` and `READY`). Run the upgrade:

```bash
helm upgrade --install postgres cnpg/cluster --version 0.9.0 \
  --namespace "$NS_PG" -f postgres-cluster.values.yaml
kubectl wait --for=condition=Ready cluster/postgres -n "$NS_PG" --timeout=600s
```

The chart creates these objects from the block `backups`:

* The `ObjectStore` `postgres-backups`. It describes the destination.
* The `ScheduledBackup` `postgres-daily`. The chart sets `immediate: true`, so the first backup starts when the upgrade ends. It can fail while the pods restart (see [Check the first backup](#check-the-first-backup)).
* The entry of the plugin in the `Cluster`, with the WAL archive on. You do not need the block `cluster.plugins`.

CloudNativePG recreates the 3 pods one at a time. Each pod gets a backup sidecar. Postgres is available during the restart (a short stop of writes when the primary restarts, it may take up to 5 minutes).

* The empty `encryption` values are needed. The default of the chart is `AES256`. It asks the S3 server for server-side encryption, and RustFS may refuse it.
* Choose the time of the backup (outside the registration hours).

## Check the first backup

The first backup starts when the upgrade ends. Watch it:

```bash
kubectl get backup -n "$NS_PG" -w
```

The backup is `completed` after a few seconds to some minutes. The backup runs on a replica by default, and can wait for a checkpoint (up to 5 min in the PoC).

Then check the conditions of the cluster. The command prints one line for each condition (type, status, reason and message):

```bash
kubectl get cluster postgres -n "$NS_PG" -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\t"}{.message}{"\n"}{end}'
```

* The condition `ContinuousArchiving` is `True` when the WAL archive works.
* The condition `LastBackupSucceeded` is `True` when the last backup is complete.

Then look at the files in the bucket:

```bash
aws --endpoint-url "http://${BACKUP_HOST}:9000" s3 ls s3://postgres/ --recursive | head
```

The first part of each path (`postgres/`) is the name of the cluster in the bucket (`serverName`). The prefix `postgres/wals/` has the WAL files. When a backup is `completed`, the prefix `postgres/base/` has the base backup too.

## The first backup fails with "requested plugin is not available"

The first backup can end with the phase `failed`. The condition `LastBackupSucceeded` is `False` with the reason `LastBackupFailed`, and its message is:

```text
requested plugin is not available: barman-cloud.cloudnative-pg.io
```

After the upgrade, the operator restarts the 3 pods one at a time. The first backup can start on a pod that does not have the sidecar of the plugin yet. The configuration is not wrong, and the next backup works. The condition `ContinuousArchiving` becomes `True` only when the primary has the sidecar. In the test cluster this happened 69 minutes after the failed backup, because the cluster had only 2 of 3 instances for some time. **\[CHECK]** The cause comes from the code of the operator and from the time of the failure (the same second as the start of the backup). It was not confirmed on the pod.

1.  Wait until the 3 pods are ready with 2 containers each (`2/2`):

    ```bash
    kubectl get pods -n "$NS_PG" -l cnpg.io/cluster=postgres
    ```
2.  Start a backup by hand:

    ```bash
    kubectl create -f - <<EOF
    apiVersion: postgresql.cnpg.io/v1
    kind: Backup
    metadata:
      generateName: postgres-manual-
      namespace: ${NS_PG}
    spec:
      cluster:
        name: postgres
      method: plugin
      pluginConfiguration:
        name: barman-cloud.cloudnative-pg.io
    EOF
    ```
3.  Watch the backup with `kubectl get backup -n "$NS_PG" -w`. When it is `completed`, the condition `LastBackupSucceeded` is `True`. The `ScheduledBackup` makes the next backup at 01:00.

## Use HTTPS to the backup server

The block `backups` above connects to the backup server with HTTP. If the backup server uses HTTPS (see [RustFS configuration with TLS](backup-server-ha.md#rustfs-configuration-with-tls)), the plugin must use HTTPS too.

1.  If the certificate of the backup server is self-signed, or a private CA signed it, put the certificate or the CA file in a secret in `$NS_PG`. The secret must be in the namespace of the `ObjectStore`. For the self-signed certificate of the backup server page, the file is `rustfs_cert.pem`.

    ```bash
    kubectl create secret generic backup-server-ca -n "$NS_PG" --from-file=ca.crt=<path of the CA file>
    ```
2.  Change these lines in the block `backups` of `postgres-cluster.values.yaml`:

    ```yaml
    backups:
      endpointURL: https://<backup server host name>:9000                   # changed
      endpointCA: { create: false, name: backup-server-ca, key: ca.crt }    # new
    ```
3.  Run the `helm upgrade` command of the section "Configure the backups" again. Then check the condition `ContinuousArchiving` and the files in the bucket, as in the section "Check the first backup".

Tips:
* The host name in the URL must be one of the names in the certificate. An IP address works only if the certificate has an entry for this IP address.
* If a public CA signed the certificate, do not add `endpointCA`.
* The restore uses the `ObjectStore` `postgres-backups`. A restore in another Kubernetes cluster needs the same secret, the same `endpointURL` and the same `endpointCA`.
* The check at the end of the section "Check the first backup" uses HTTP. Use `https://` in the AWS CLI command, and add the option `--ca-bundle <path of the CA file>`.
* The certificate expires after 365 days. See the notice [Certificate lifetime](backup-server-ha.md#rustfs-configuration-with-tls). After a renewal, replace the secret `backup-server-ca` with the new file.

#### Restore configuration

A restore creates a **new** cluster from the backup. The PoC restored into a cluster with 1 instance in 58 to 75 s (small data set) and the data was identical. The new cluster can run in the same Kubernetes cluster or in another one that can reach the backup server.

1.  Save this file as `postgres-restore.yaml`. For a point in time, keep `recoveryTarget`. For the latest state, remove it.

    ```yaml
    apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    metadata:
      name: postgres-restore
      namespace: opencrvs-postgres-<environment name>
    spec:
      instances: 1
      imageName: ghcr.io/cloudnative-pg/postgresql:17
      storage:
        size: 5Gi                    # the size in postgres-cluster.values.yaml
        storageClass: data-local
      bootstrap:
        recovery:
          source: origin
          recoveryTarget:
            targetTime: '2026-11-24 20:15:52.823773+00'
      externalClusters:
        - name: origin
          plugin:
            name: barman-cloud.cloudnative-pg.io
            parameters:
              barmanObjectName: postgres-backups
              serverName: postgres
    ```
2.  Apply it and wait:

    ```bash
    kubectl apply -f postgres-restore.yaml
    kubectl wait --for=condition=Ready cluster/postgres-restore -n "$NS_PG" --timeout=900s
    ```
3. Check the data (for example the number of rows in the main tables).
4. To use the restored cluster for OpenCRVS, do one of these. **\[TODO]** Write the exact steps and test them:
   * Run the [disaster recovery steps](opencrvs-ha-deployment-guide.md#3.8-disaster-recovery-order). They replace the failed cluster by a new HA cluster with the name `postgres`.
   * Point `postgres.host` in the services chart to `postgres-restore-rw` for a test.

**\[CHECK]** After a restore, the passwords of the database roles are the passwords from the backup. The new cluster has its own secrets. Confirm that the OpenCRVS secrets (`postgres-ha-admin-user`, `postgres-opencrvs-users`, `postgres-urls`) still match the roles in the restored database.

#### Additional information

* **Drain a node.** Before you drain the node of the Postgres primary, switch over the primary to another instance.