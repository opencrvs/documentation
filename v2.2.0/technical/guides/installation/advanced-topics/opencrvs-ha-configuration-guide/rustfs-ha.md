
### RustFS (S3 object store)

RustFS runs in distributed mode: 3 pods with 1 drive each. RustFS stores each object as an erasure-coded set over the 3 drives. The overhead is about 1.5 times the size of the data. The store survives the loss of 1 pod, 1 node or 1 drive. With 2 pods down, reads and writes stop until a pod returns.

#### Add RustFS helm chart repository

```
helm repo add rustfs https://charts.rustfs.com
helm repo update
```

#### Create the values file

Save this file as `rustfs.values.yaml`:

```yaml
fullnameOverride: rustfs

replicaCount: 3
drivesPerNode: 1

mode:
  standalone:
    enabled: false
  distributed:
    enabled: true

config:
  rustfs:
    # The ports of the OpenCRVS dependencies chart. The value s3.port of the services chart stays 3535.
    address: ':3535'
    console_address: ':3536'
    region: local

service:
  endpoint:
    port: 3535
  console:
    port: 3536

# The chart fixes the port of the liveness probe to 9000. Override it, or Kubernetes kills the pods.
livenessProbe:
  httpGet:
    path: /health
    port: 3535
    scheme: HTTP

# The route of the OpenCRVS section 1.5 replaces the ingress of the chart.
ingress:
  enabled: false

storageclass:
  name: data-local
  dataStorageSize: 5Gi            # [TODO] size for production
  logStorageSize: 256Mi

# Run only on worker nodes: the master node has no /data-volumes disk.
# One pod on each node (a required rule).
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: node-role.kubernetes.io/control-plane
              operator: DoesNotExist
  podAntiAffinity:
    enabled: true
    topologyKey: kubernetes.io/hostname

pdb:
  create: true
  maxUnavailable: 1
```

#### Set common environment variables
```bash
export ENV=production
export NS_S3=opencrvs-rustfs-${ENV}      # namespace of RustFS
export NS_APP=opencrvs-${ENV}              # namespace of the opencrvs-services chart
export BACKUP_HOST=<backup IP>            # IP address of the backup server
```


#### Generate the credentials

RustFS needs a root access key and a root secret key. The chart does not generate them, and it refuses the default value `rustfsadmin`. Generate random keys:

```bash
RUSTFS_ACCESS_KEY=$(openssl rand -hex 10)
RUSTFS_SECRET_KEY=$(openssl rand -hex 20)
```

Do not write the keys in the values file.

#### Install

```bash
helm upgrade --install rustfs rustfs/rustfs --version 1.0.6 \
  --create-namespace \
  --namespace "$NS_S3" -f rustfs.values.yaml \
  --set secret.rustfs.access_key="$RUSTFS_ACCESS_KEY" \
  --set secret.rustfs.secret_key="$RUSTFS_SECRET_KEY"
kubectl rollout status statefulset/rustfs -n "$NS_S3" --timeout=300s
```

The chart creates the secret `rustfs-secret` in the namespace `$NS_S3` with the keys `RUSTFS_ACCESS_KEY` and `RUSTFS_SECRET_KEY`.

For each later `helm upgrade`, pass the same keys again with `--set`. Without keys, the chart does not render. Read the keys from the secret:

```bash
RUSTFS_ACCESS_KEY=$(kubectl get secret rustfs-secret -n "$NS_S3" \
  -o jsonpath='{.data.RUSTFS_ACCESS_KEY}' | base64 -d)
RUSTFS_SECRET_KEY=$(kubectl get secret rustfs-secret -n "$NS_S3" \
  -o jsonpath='{.data.RUSTFS_SECRET_KEY}' | base64 -d)
```

#### Verify

```bash
kubectl get pods -n "$NS_S3" -l app.kubernetes.io/name=rustfs -o wide
kubectl logs rustfs-0 -n "$NS_S3" | grep -E "DistErasure|drives_per_set"
```

* 3 pods run on 3 different nodes.
* The log shows `setup_type: DistErasure` and `drives_per_set: 3`.

#### Create the secret for OpenCRVS

The `opencrvs-services` chart reads the credentials of the object store from a secret in the namespace `$NS_APP`. This secret must have the keys `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_ADMIN_ACCESS_KEY` and `S3_ADMIN_SECRET_KEY`. The chart uses the root keys of RustFS for all 4 keys. Copy the keys into a new secret:

```bash
S3_ACCESS_KEY=$(kubectl get secret rustfs-secret -n "$NS_S3" \
  -o jsonpath='{.data.RUSTFS_ACCESS_KEY}' | base64 -d)
S3_SECRET_KEY=$(kubectl get secret rustfs-secret -n "$NS_S3" \
  -o jsonpath='{.data.RUSTFS_SECRET_KEY}' | base64 -d)

kubectl create namespace "$NS_APP" || true
kubectl create secret generic s3-ha-users -n "$NS_APP" \
  --from-literal=S3_ACCESS_KEY="$S3_ACCESS_KEY" \
  --from-literal=S3_SECRET_KEY="$S3_SECRET_KEY" \
  --from-literal=S3_ADMIN_ACCESS_KEY="$S3_ACCESS_KEY" \
  --from-literal=S3_ADMIN_SECRET_KEY="$S3_SECRET_KEY"
```

The namespace can exist already. Then the first command prints an error that you can ignore.

Do not use the name `s3-opencrvs-users`. The OpenCRVS workflows create this secret from the GitHub secrets `S3_ADMIN_ACCESS_KEY` and `S3_ADMIN_SECRET_KEY`, and they overwrite it at each run. The chart reads the name of the secret from the value `s3.users_secret`. The next step sets this value to `s3-ha-users`.


#### Point OpenCRVS to RustFS

Open the file `environments/<environment name>/opencrvs-services/values.override.yaml`. Add these lines:

```yaml
s3:
  host: rustfs-svc.opencrvs-rustfs-<environment name>.svc.cluster.local
  port: '3535'
  protocol: http
  users_secret: s3-ha-users
```

Replace `<environment name>` with the name of the environment. Then commit the change. The secret `s3-ha-users` must exist in `$NS_APP` before you run the workflow **Deploy OpenCRVS**.


#### Expose RustFS for presigned URLs

Browsers download documents with presigned URLs. The URL points to `rustfs.<domain>`. The `dependencies` chart created the Traefik route for this host. With `rustfs.enabled: false` the route is gone, and RustFS runs in the namespace `$NS_S3`.

The route must:

* Match the host `rustfs<subdomain_separator><hostname>` (`rustfs.<domain>` by default).
* Send the traffic to the service `rustfs-svc`, port 3535, in the namespace `$NS_S3`.

This is an example that was not tested. Save it as `rustfs-route.yaml`, and change it to match the old route:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: rustfs-route
  namespace: opencrvs-rustfs-<environment>
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`rustfs.<your domain>`)
      kind: Rule
      services:
        - name: rustfs-svc
          port: 3535
    # Console rule is optional and can be disabled
    - match: Host(`rustfs-console.<your domain>`)
      kind: Rule
      services:
        - name: rustfs-svc
          port: 3536
```

```bash
kubectl apply -f rustfs-route.yaml
```

The `opencrvs-services` chart signs presigned URLs for `s3.public_endpoint`. Its default is `https://rustfs.<domain>`, so you do not need to set it. **\[TODO]** Add the RustFS console route (`rustfs-console.<domain>`, port 3536) if the operators use the console, and restrict it with the admin allowlist (see [IP Allowlisting](../ip-allowlisting.md)).


#### Backup configuration

RustFS stores the documents of the registrations (bucket `ocrvs`). A copy job copies all objects with their metadata to the bucket `documents` on the backup server. The documents service reads the user metadata of objects, so the copy must keep it. [Prepare the backup server](./backup-server-ha.md) before you start.

1.  Create the secret for the job (the keys of the RustFS cluster and of the backup server):

    ```bash
    kubectl create secret generic documents-backup-credentials -n "$NS_S3" \
      --from-literal=SRC_ACCESS_KEY_ID="$(kubectl get secret rustfs-secret -n "$NS_S3" -o jsonpath='{.data.RUSTFS_ACCESS_KEY}' | base64 -d)" \
      --from-literal=SRC_SECRET_ACCESS_KEY="$(kubectl get secret rustfs-secret -n "$NS_S3" -o jsonpath='{.data.RUSTFS_SECRET_KEY}' | base64 -d)" \
      --from-literal=DST_ACCESS_KEY_ID=<backup access key> \
      --from-literal=DST_SECRET_ACCESS_KEY=<backup secret key>
    ```
2.  Create the job:

    ```yaml
    apiVersion: batch/v1
    kind: CronJob
    metadata:
      name: documents-backup
      namespace: opencrvs-rustfs-<environment name>
    spec:
      schedule: '30 1 * * *'
      concurrencyPolicy: Forbid
      jobTemplate:
        spec:
          backoffLimit: 2
          template:
            spec:
              restartPolicy: OnFailure
              containers:
                - name: rclone
                  image: rclone/rclone:1.68   # an air-gapped installation needs this image in a local registry
                  args:
                    - copy
                    - src:ocrvs
                    - dst:documents
                    - --metadata
                    - --transfers=4
                    - -v
                  env:
                    - { name: RCLONE_CONFIG_SRC_TYPE, value: s3 }
                    - { name: RCLONE_CONFIG_SRC_PROVIDER, value: Other }
                    - { name: RCLONE_CONFIG_SRC_ENDPOINT, value: 'http://rustfs-svc.opencrvs-rustfs-<environment name>.svc.cluster.local:3535' }
                    - { name: RCLONE_CONFIG_SRC_REGION, value: local }
                    - { name: RCLONE_CONFIG_SRC_FORCE_PATH_STYLE, value: 'true' }
                    - name: RCLONE_CONFIG_SRC_ACCESS_KEY_ID
                      valueFrom: { secretKeyRef: { name: documents-backup-credentials, key: SRC_ACCESS_KEY_ID } }
                    - name: RCLONE_CONFIG_SRC_SECRET_ACCESS_KEY
                      valueFrom: { secretKeyRef: { name: documents-backup-credentials, key: SRC_SECRET_ACCESS_KEY } }
                    - { name: RCLONE_CONFIG_DST_TYPE, value: s3 }
                    - { name: RCLONE_CONFIG_DST_PROVIDER, value: Other }
                    - { name: RCLONE_CONFIG_DST_ENDPOINT, value: 'http://<backup server IP>:9000' }   # for HTTPS, see below
                    - { name: RCLONE_CONFIG_DST_REGION, value: us-east-1 }
                    - { name: RCLONE_CONFIG_DST_FORCE_PATH_STYLE, value: 'true' }
                    - name: RCLONE_CONFIG_DST_ACCESS_KEY_ID
                      valueFrom: { secretKeyRef: { name: documents-backup-credentials, key: DST_ACCESS_KEY_ID } }
                    - name: RCLONE_CONFIG_DST_SECRET_ACCESS_KEY
                      valueFrom: { secretKeyRef: { name: documents-backup-credentials, key: DST_SECRET_ACCESS_KEY } }
    ```

    `rclone copy` does not delete objects on the backup server. **\[TODO]** Decide how long deleted documents stay on the backup server, and how to clean up (for example a lifecycle rule or a second job).
3.  Run the job once and check the result:

    ```bash
    kubectl create job --from=cronjob/documents-backup documents-backup-test -n "$NS_S3"
    kubectl logs -n "$NS_S3" job/documents-backup-test
    aws --endpoint-url "http://${BACKUP_HOST}:9000" s3 ls s3://documents --recursive --summarize | tail -3
    ```

    Example output of `kubectl logs`:

    ```text
    2026/12/03 12:04:43 NOTICE: Config file "/config/rclone/rclone.conf" not found - using defaults
    2026/12/03 12:04:44 INFO  : events/7e11b3a8-fc6c-40d3-967c-5f4c55cc38d2/32aa38bd-515e-412d-bd8b-454d21f10d5f.png: Copied (new)
    ...
    2026/12/03 12:04:44 INFO  : events/f89724c4-6f82-4b2d-870d-dba0769aa79b/cc41b660-f4a8-4030-8916-3d3935130085.png: Copied (new)
    2026/12/03 12:04:44 INFO  : 
    Transferred:      753.444 KiB / 753.444 KiB, 100%, 0 B/s, ETA -
    Transferred:            4 / 4, 100%
    Elapsed time:         0.3s
    ```

##### Use HTTPS to the backup server

The job above connects to the backup server with HTTP. If the backup server uses HTTPS (see [RustFS configuration with TLS](./backup-server-ha.md#rustfs-configuration-with-tls)), the job must use HTTPS too. If the job uses HTTP with an HTTPS server, the pod stays in the state `Running` and the log shows no error. The option `-v` does not show the retries of `rclone`.

1.  If the certificate of the backup server is self-signed, or a private CA signed it, put the certificate or the CA file in a config map. For the self-signed certificate of the backup server page, copy the file `/etc/rustfs/tls/rustfs_cert.pem` from the backup server. A certificate is not secret.

    ```bash
    kubectl create configmap backup-server-ca -n "$NS_S3" --from-file=ca.pem=<path of the CA file>
    ```
2.  Change the job. Make these changes in `spec.jobTemplate.spec.template.spec` and apply the manifest again:

    ```yaml
    containers:
      - name: rclone
        args:
          - copy
          - src:ocrvs
          - dst:documents
          - --metadata
          - --transfers=4
          - --ca-cert=/etc/backup-server-ca/ca.pem     # new
          - -v
        env:
          # ... the other variables do not change
          - { name: RCLONE_CONFIG_DST_ENDPOINT, value: 'https://<backup server host name>:9000' }   # changed
        volumeMounts:                                   # new
          - { name: backup-server-ca, mountPath: /etc/backup-server-ca, readOnly: true }
    volumes:                                            # new
      - name: backup-server-ca
        configMap: { name: backup-server-ca }
    ```
3.  Run the job once, as in step 3 of the section above.

* The host name in the URL must be one of the names in the certificate. An IP address works only if the certificate has an entry for this IP address. If the host name has no DNS record, add `hostAliases` with the IP address and the host name to the pod.
* If a public CA signed the certificate, do not add the config map, the option `--ca-cert` and the volume.
* To test without the CA file, use the option `--no-check-certificate` in place of `--ca-cert`. Do not use it in production.
* The restore uses the same `rclone` settings. Add the same changes to the job of the restore.
* The check in step 3 of the section above uses HTTP. Use `https://` in the AWS CLI command, and add the option `--ca-bundle <path of the CA file>`.
* The certificate expires after 365 days. See the notice [Certificate lifetime](./backup-server-ha.md#rustfs-configuration-with-tls). After a renewal, replace the config map `backup-server-ca` with the new file.

#### Restore configuration

A restore copies the documents from the backup server into a new RustFS cluster.

1.  Install RustFS as described above. The new cluster can have another size or layout than the old one. The new cluster has new random keys, unless you use the old keys again. Create the secret `s3-ha-users` in `$NS_APP` again with the new keys.
2.  Create the bucket `ocrvs` with the location constraint `local`. You can also start the documents service, which creates the bucket.
3.  Run the same `rclone copy` as the backup job in the other direction: `src` is the bucket `documents` on the backup server, and `dst` is the bucket `ocrvs` in the new RustFS cluster.

See [Disaster recovery](./disaster-recovery.md) for the steps to restore the backups in a new cluster.

#### Additional information

{% hint style="warning" %}
* The chart does not restart the pods when you change `config.*`. After such a change run `kubectl rollout restart statefulset/rustfs -n "$NS_S3"`. The restart takes about 3 minutes for 3 pods and does not stop requests.
* You cannot change a single RustFS pod into a distributed cluster in place.
{% endhint %}

* **Presigned URLs.** Browsers download documents with presigned URLs for `rustfs.<domain>`. The route for this host is not part of this chapter. See [Expose RustFS for presigned URLs](#expose-rustfs-for-presigned-urls).
