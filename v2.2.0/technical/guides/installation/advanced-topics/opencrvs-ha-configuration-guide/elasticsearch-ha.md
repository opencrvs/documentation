# Elasticsearch (ECK)

## Install the operator

```bash
helm repo add elastic https://helm.elastic.co
helm repo update

helm upgrade --install elastic-operator elastic/eck-operator --version 3.5.0 \
  --namespace elastic-system --create-namespace --wait
```

## Create the values file

Save this file as `elasticsearch.values.yaml`:

```yaml
fullnameOverride: elasticsearch     # the service is elasticsearch-es-http (port 9200)
version: 8.19.15                    # the version of the dependencies chart

# The OpenCRVS scripts and the events service call http://.
http:
  tls:
    selfSignedCertificate:
      disabled: true

nodeSets:
  - name: default
    count: 3                        # 3 nodes with all roles. Any 1 node can fail.
    config:
      cluster.routing.allocation.disk.threshold_enabled: false   # same as the dependencies chart
    podTemplate:
      spec:
        # Run only on worker nodes: the master node has no /data-volumes disk.
        # One node on each Kubernetes node.
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
                - matchExpressions:
                    - key: node-role.kubernetes.io/control-plane
                      operator: DoesNotExist
          podAntiAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              - topologyKey: kubernetes.io/hostname
                labelSelector:
                  matchLabels:
                    elasticsearch.k8s.elastic.co/cluster-name: elasticsearch
        containers:
          - name: elasticsearch
            resources:
              # ECK sets the Java heap to half of the memory limit.
              # [TODO] Size for production. The dependencies chart uses a request of 2Gi and a limit of 8Gi.
              requests:
                memory: 2Gi
                cpu: '1'
              limits:
                memory: 2Gi
    volumeClaimTemplates:
      - metadata:
          name: elasticsearch-data
        spec:
          accessModes:
            - ReadWriteOnce
          storageClassName: data-local
          resources:
            requests:
              storage: 5Gi         # [TODO] size for production
```

## Set common environment variables
```bash
export ENV=production
export NS_ES="opencrvs-elasticsearch-${ENV}"
export NS_APP="opencrvs-${ENV}"
export NS_DEPS="opencrvs-deps-${ENV}"
```

## Install

```bash
helm upgrade \
    -f elasticsearch.values.yaml \
    --create-namespace \
    --install elasticsearch \
    --namespace "$NS_ES" \
    --version 0.20.0 \
    --server-side=false \
    elastic/eck-elasticsearch

kubectl wait --for=jsonpath='{.status.health}'=green es/elasticsearch -n "$NS_ES" --timeout=600s
```

{% hint style="info" %}
With Helm 4, `helm upgrade` fails with a server-side apply conflict with the field manager `elastic-operator`. The flag `--server-side=false` avoids this. Helm 3 has no `--server-side` flag: leave it out with Helm 3.
{% endhint %}

## Verify

```bash
kubectl get es -n "$NS_ES"
kubectl get pods -n "$NS_ES" -l elasticsearch.k8s.elastic.co/cluster-name=elasticsearch -o wide

PASSWORD=$(kubectl get secret elasticsearch-es-elastic-user -n "$NS_ES" -o jsonpath='{.data.elastic}' | base64 -d)
kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
  curl -s -u "elastic:$PASSWORD" "http://localhost:9200/_cluster/health?pretty"
```

* The health is `green` and the cluster has 3 nodes.
* The pods run on 3 different worker nodes. No pod runs on the master node.

## Create the secret for Dependencies and OpenCRVS

ECK generates a random password for the user `elastic` and stores it in the secret `elasticsearch-es-elastic-user` in the namespace `$NS_ES`. 
The `dependencies` and  `opencrvs-services` charts read the password from a secret `elasticsearch.admin_user_secret_name`. This secret must have the key `ELASTIC_PASSWORD`. Copy the password into a new secret:

```bash
ES_PASSWORD=$(kubectl get secret elasticsearch-es-elastic-user -n "$NS_ES" \
  -o jsonpath='{.data.elastic}' | base64 -d)

kubectl create namespace "$NS_APP" || true
kubectl create secret generic elasticsearch-ha-admin-user -n "$NS_APP" \
  --from-literal=ELASTIC_PASSWORD="$ES_PASSWORD"

kubectl create namespace "$NS_DEPS" || true
kubectl create secret generic elasticsearch-ha-admin-user -n "$NS_DEPS" \
  --from-literal=ELASTIC_PASSWORD="$ES_PASSWORD"
```

The namespace can exist already. Then the `kubectl create namespace` command prints an error that you can ignore:

```
Error from server (AlreadyExists): namespaces "opencrvs-deps-prod-ha" already exists
```

Do not use the name `elasticsearch-admin-user`. The OpenCRVS workflows create this secret from the GitHub secret `ELASTICSEARCH_SUPERUSER_PASSWORD`, and they overwrite it at each run. The chart reads the name of the secret from the value `elasticsearch.admin_user_secret_name`. The next step sets this value to `elasticsearch-ha-admin-user`.

If you create the cluster again, ECK generates a new password. Create the secret `elasticsearch-ha-admin-user` again with the new password.

## Point Dependencies and OpenCRVS to Elasticsearch

Open the file `environments/<environment name>/opencrvs-services/values.override.yaml`. Add these lines:

```yaml
elasticsearch:
  host: elasticsearch-es-http.opencrvs-elasticsearch-<environment name>.svc.cluster.local
  port: 9200
  admin_user_secret_name: elasticsearch-ha-admin-user
```

Open the file `environments/<environment name>/dependencies/values.override.yaml`. Add these lines:

```yaml
elasticsearch:
  enabled: false
  host: elasticsearch-es-http.opencrvs-elasticsearch-<environment name>.svc.cluster.local
  admin_user_secret_name: elasticsearch-ha-admin-user
  port: 9200

network_policy:
  egress_mode: private
```

Replace `<environment name>` with the name of the environment. Then commit the change.

* `elasticsearch-es-http` is the service of ECK for all nodes. The values file of this page turns TLS off, so the services use HTTP.
* The secret `elasticsearch-ha-admin-user` must exist in `$NS_APP` before you run the workflow **Deploy OpenCRVS**.
* `egress_mode: private` lets the pods in `$NS_DEPS` reach Elasticsearch in another namespace. The generated file `values.yaml` of the environment sets `egress_mode: deny`.


## Elasticsearch snapshots (optional)

Elasticsearch can be rebuilt from Postgres with the [Reindexing](../../opencrvs-maintenance-tasks/reindexing.md) job. A snapshot avoids a long reindex on a large data set.

**Enable snapshots only when reindex time exceeds your expectations.**

Snapshots are incremental: the second snapshot sends only the new files. A snapshot contains the security index (users and roles) when `include_global_state` is true (the default).

1.  Create the secret with the S3 keys. ECK puts the keys in the Elasticsearch keystore. The key names are fixed:

    ```bash
    kubectl create secret generic es-s3-credentials -n "$NS_ES" \
      --from-literal=s3.client.default.access_key=<backup access key> \
      --from-literal=s3.client.default.secret_key=<backup secret key>
    ```
2.  Add this to `elasticsearch.values.yaml`. The change restarts the Elasticsearch nodes one at a time (about 5 minutes in the PoC).

    ```yaml
    secureSettings:
      - secretName: es-s3-credentials

    nodeSets:
      - name: default
        config:
          # keep the settings that you already have, and add:
          s3.client.default.endpoint: <backup server IP>:9000
          s3.client.default.protocol: http            # for HTTPS, see "Use HTTPS to the backup server" below
          s3.client.default.path_style_access: true
    ```

    Run the `helm upgrade` command.
3.  Register the repository:

    ```bash
    PASSWORD=$(kubectl get secret elasticsearch-es-elastic-user -n "$NS_ES" -o jsonpath='{.data.elastic}' | base64 -d)
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X PUT "http://localhost:9200/_snapshot/backup" \
      -H 'Content-Type: application/json' \
      -d '{"type":"s3","settings":{"bucket":"elasticsearch","client":"default","base_path":"opencrvs"}}'
    ```
4.  Take a snapshot:

    ```bash
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X PUT "http://localhost:9200/_snapshot/backup/snap-$(date +%Y%m%d)?wait_for_completion=true" \
      -H 'Content-Type: application/json' -d '{"indices":"events_*","include_global_state":false}'
    ```

    **NOTE** Check the index names that OpenCRVS creates (`events_*`, `ocrvs`, `reindexing_status`).
5.  Create a snapshot lifecycle policy (SLM). It takes a snapshot every day at 01:30, and it deletes the snapshots that are older than 30 days. It keeps at least 5 and at most 50 snapshots. The second command starts the policy now and returns the name of the snapshot. The name `<snap-{now/d}>` is date math. Elasticsearch replaces it with the date in UTC, for example `snap-2026.12.03`, and adds a unique suffix to each snapshot. The characters `<` and `>` are required.

    ```bash
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X PUT "http://localhost:9200/_slm/policy/daily" \
      -H 'Content-Type: application/json' \
      -d '{"schedule":"0 30 1 * * ?","name":"<snap-{now/d}>","repository":"backup","config":{"indices":["events_*"],"include_global_state":false},"retention":{"expire_after":"30d","min_count":5,"max_count":50}}'
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X POST "http://localhost:9200/_slm/policy/daily/_execute"
    ```

    The policy was tested with Elasticsearch 8.19.15 and RustFS 1.0.6 (as backup server) outside Kubernetes: the manual start made a snapshot of 1 index, and a restore under another index name returned all documents. After the first night, check `GET _slm/policy/daily`: `last_success` has the name and the time of a snapshot, and `last_failure` is `null`.
To restore a snapshot, see [Restore configuration](#restore-configuration).

#### Use HTTPS to the backup server

The steps above connect to the backup server with HTTP. If the backup server uses HTTPS (see [RustFS configuration with TLS](backup-server-ha.md#rustfs-configuration-with-tls)), Elasticsearch must use HTTPS too. These steps follow the [ECK documentation for S3-compatible services](https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/cloud-on-k8s).

Elasticsearch checks the certificate with the trust store of the JVM. If the certificate of the backup server is self-signed, or a private CA signed it, add it to a copy of this trust store:

1.  Copy the trust store from a node, add the certificate, and put the result in a secret. The command `keytool` must be on your workstation. The default password of the trust store is `changeit`. For the self-signed certificate of the backup server page, the file is `rustfs_cert.pem`.

    ```bash
    kubectl cp -c elasticsearch "$NS_ES/elasticsearch-es-default-0:/usr/share/elasticsearch/jdk/lib/security/cacerts" cacerts
    keytool -importcert -noprompt -keystore cacerts -storepass changeit -alias backup-server -file <path of the CA file>
    kubectl create secret generic es-backup-truststore -n "$NS_ES" --from-file=cacerts
    ```
2.  Change `elasticsearch.values.yaml`. Merge these keys into the existing `config` and `podTemplate`, and keep the other keys (for example `affinity` and `resources`). Remove the line `s3.client.default.protocol`: the scheme in the endpoint replaces it.

    ```yaml
    nodeSets:
      - name: default
        config:
          s3.client.default.endpoint: https://<backup server host name>:9000
        podTemplate:
          spec:
            volumes:
              - name: backup-truststore
                secret: { secretName: es-backup-truststore }
            containers:
              - name: elasticsearch
                volumeMounts:
                  - { name: backup-truststore, mountPath: /usr/share/elasticsearch/config/backup-truststore, readOnly: true }
                env:
                  - name: ES_JAVA_OPTS
                    value: '-Djavax.net.ssl.trustStore=/usr/share/elasticsearch/config/backup-truststore/cacerts -Djavax.net.ssl.trustStorePassword=changeit'
    ```

    Run the `helm upgrade` command of section 2.3 again. The nodes restart one at a time.
3.  Check the repository:

    ```bash
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X POST "http://localhost:9200/_snapshot/backup/_verify"
    ```

Tips:
* The host name in the URL must be one of the names in the certificate. An IP address works only if the certificate has an entry for this IP address.
* If a public CA signed the certificate, skip step 1 and the keys `volumes`, `volumeMounts` and `env` of step 2. Change only the endpoint.
* The file `cacerts` comes from the JDK of your version of Elasticsearch. After an upgrade of Elasticsearch, do step 1 again with a node of the new version.
* The variable `ES_JAVA_OPTS` can replace the heap setting of ECK. After the restart, check the value `heap_max_in_bytes` in the answer of `GET _nodes/jvm`.
* The restore uses the same settings. Add them to the new cluster too.
* The certificate expires after 365 days. See the notice [Certificate lifetime](backup-server-ha.md#rustfs-configuration-with-tls). After a renewal, do step 1 again, and restart the nodes.

### Restore configuration

A restore reads a snapshot from the backup server into a cluster. The new cluster can run in the same Kubernetes cluster or in another one that can reach the backup server. The restore of 121,254 documents took 3 s in the PoC.

1.  Prepare the new cluster as in steps 1 and 2 of [Elasticsearch snapshots](#elasticsearch-snapshots-optional): the secret with the S3 keys, and the S3 settings in `elasticsearch.values.yaml`. If the backup server uses HTTPS, add the settings of [Use HTTPS to the backup server](#use-https-to-the-backup-server) too.
2.  Register the same repository on the new cluster. The setting `"readonly": true` stops the new cluster from writing to the repository:

    ```bash
    PASSWORD=$(kubectl get secret elasticsearch-es-elastic-user -n "$NS_ES" -o jsonpath='{.data.elastic}' | base64 -d)
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X PUT "http://localhost:9200/_snapshot/backup" \
      -H 'Content-Type: application/json' \
      -d '{"type":"s3","settings":{"bucket":"elasticsearch","client":"default","base_path":"opencrvs","readonly":true}}'
    ```
3.  List the snapshots. The name of a snapshot from the policy has a unique suffix, so you cannot guess it. The column `id` has the names, and the newest snapshot is the last line:

    ```bash
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" "http://localhost:9200/_cat/snapshots/backup?v&s=end_epoch"
    ```
4.  Restore the snapshot. Replace `<snapshot name>` with a name from the column `id`:

    ```bash
    kubectl exec -n "$NS_ES" elasticsearch-es-default-0 -c elasticsearch -- \
      curl -s -u "elastic:$PASSWORD" -X POST "http://localhost:9200/_snapshot/backup/<snapshot name>/_restore?wait_for_completion=true" \
      -H 'Content-Type: application/json' \
      -d '{"indices":"events_*","include_global_state":false}'
    ```

* Do not restore the global state. It brings back the users and roles of the old cluster.
* On a cluster with 1 node, add `"index_settings":{"index.number_of_replicas":0}` to the body of step 4. Without it, the index stays yellow.
