# Elasticsearch disk management

### General information

By default, OpenCRVS deploys an Elasticsearch instance that is shared by the application and observability services. Elasticsearch data is stored on the same disk partition as other persistent services, such as PostgreSQL and RustFS, under `/data`.

In many environments, this disk partition is encrypted and has limited available space. Observability data, especially monitoring metrics and application logs, can require significantly more storage over time. As a rough estimate, monitoring data for a single-node environment can use approximately 5 GB per month. Logging storage is harder to estimate because it depends on several factors, including the number of active users, the number of registrations processed each day, enabled log levels, and retention settings.

As the system grows, Elasticsearch may require more disk space than was allocated during the initial setup. This guide explains how to reconfigure Elasticsearch so that it stores its indices on an additional disk partition or external folder.

### Storage options for Elasticsearch

#### Option 1: Use a dedicated Elasticsearch host

OpenCRVS can be configured to use an external Elasticsearch datastore instead of the Elasticsearch service deployed with the default OpenCRVS stack. This is the recommended approach when you want to run Elasticsearch on a dedicated host or managed infrastructure.

For setup instructions, see [Deploy OpenCRVS with external data stores](deploy-opencrvs-with-external-data-stores.md#elasticsearch).

#### Option 2: Use a dedicated disk partition for Elasticsearch data

This option keeps Elasticsearch deployed as part of the OpenCRVS dependencies chart, but moves its persistent data directory to a separate disk partition or mounted folder.

Use this approach when the server has enough CPU and memory for Elasticsearch, but the default `/data` partition does not have enough space for Elasticsearch indices, logs, and monitoring data.

{% hint style="warning" %}
This moves all Elasticsearch data, including the search index with citizens' data. If `/data` is encrypted, encrypt the new disk too.
{% endhint %}

Before starting, make sure Elasticsearch is using `host_path` storage type, check helm chart values (`storage_type` or `elasticsearch.storage_type`).&#x20;

1. Attach the new disk or volume to the server.
2.  Mount the disk to a directory on the host, for example:

    ```
    /data2/elasticsearch
    ```
3.  Scale down the Elasticsearch StatefulSet to stop Elasticsearch before moving its data.&#x20;

    ```
    kubectl scale statefulset elasticsearch --replicas=0 -n opencrvs-deps-<environment>
    ```
4.  Copy the existing Elasticsearch data from the default location to the new mount point:

    ```
    sudo rsync -av /data/elasticsearch/ /data2/elasticsearch/
    ```
5.  Update `values.override.yaml` for the appropriate environment and set the new host data path. The path is configured with `elasticsearch.host_data_path`, as described in the [dependencies chart README](https://github.com/opencrvs/opencrvs-core/blob/v2.1.0/charts/dependencies/README.md#elasticsearch):

    ```
    elasticsearch:
      host_data_path: /data2/elasticsearch
    ```
6. Redeploy the OpenCRVS dependencies Helm chart.

After deployment, Elasticsearch will mount the new host path and continue storing its data on the dedicated disk partition.

#### Option 3: Change the retention period

Shorter retention is usually the simplest way to reduce the disk space that Elasticsearch uses. By default, application logs are kept for 7 days and monitoring metrics for 30 days. APM data (traces and errors) is kept for 7 days and is not affected by these settings.

1.  Set the number of days in `environments/<environment>/dependencies/values.override.yaml`. You can set logs and metrics independently:

    ```yaml
    monitoring:
      logs:
        retention_days: 30
      metrics:
        retention_days: 14
    ```
2. If you make the retention longer, check that the disk has enough space, see [Logging disk space requirements](../deploy-set-up-a-server-hosted-environment/preparation-steps/setup-infrastructure.md#logging-disk-space-requirements).
3. Redeploy the OpenCRVS dependencies Helm chart.
4.  Restart Filebeat and Metricbeat, which read the retention period only when they start:

    ```bash
    kubectl rollout restart daemonset filebeat metricbeat -n opencrvs-deps-<environment>
    ```

Elasticsearch Index Lifecycle Management (ILM) then deletes older indices automatically.

Shorter retention means that older logs and metrics will no longer be available in Kibana after they are deleted. This may affect troubleshooting, audit investigations, and historical performance analysis.

Before reducing retention, consider how long your team needs to keep logs for operational support and incident investigation. For production environments, avoid setting retention too low unless there is another system collecting or archiving logs.

### Shard and memory limits

Elasticsearch can also stop working because it runs out of shards or memory. OpenCRVS records are safe in both cases, because they are stored in PostgreSQL.

| | Out of shards | Out of memory |
| --- | --- | --- |
| **Cause** | Elasticsearch allows 1,000 shards per node. Each log index holds up to 200 MB and uses 2 shards (one is a replica), so about 100 GB of logs can reach the limit | By default, the Java heap can grow to 8 GB, which is also the memory limit of the pod. Kubernetes stops the pod when it uses more |
| **What happens** | Elasticsearch cannot create new indices. New logs and metrics are not saved, and the reindex that runs in each deployment fails | Elasticsearch restarts again and again. Search and workqueues fail during each restart, and a reindex can time out |
| **How to spot it** | `this cluster currently has [1000]/[1000] maximum normal shards open` in the logs of Filebeat or the reindex job | The pod has many restarts, and its last state is `OOMKilled` (exit code 137) |

The error `all shards failed` or `NoShardAvailableActionException` is not the shard limit. It means that Elasticsearch cannot open an index, for example because it has just restarted or the [disk is full](disk-space-management.md#data-partition).

#### Check the state of Elasticsearch

Check the restarts and the last state of the pod:

```bash
kubectl describe pod elasticsearch-0 -n opencrvs-deps-<environment>
```

Open a shell in the pod. Run all `curl` commands below in this shell:

```bash
kubectl exec -it elasticsearch-0 -n opencrvs-deps-<environment> -- bash
```

Check the number of shards and the heap. Add up all rows of the `shards` column, including `UNASSIGNED`:

```bash
curl -s -u "elastic:$ELASTIC_PASSWORD" "localhost:9200/_cat/allocation?v&h=node,shards,disk.percent"
curl -s -u "elastic:$ELASTIC_PASSWORD" "localhost:9200/_cat/nodes?v&h=name,heap.percent,heap.max"
```

#### Recover from the shard limit

1.  Remove the replicas of the log indices. The default setup has one Elasticsearch node, so replicas are never used, but they count towards the limit:

    ```bash
    curl -X PUT -u "elastic:$ELASTIC_PASSWORD" "localhost:9200/filebeat-*/_settings" \
      -H 'Content-Type: application/json' -d '{"index":{"number_of_replicas":0}}'
    ```
2.  If that is not enough, list the log indices from old to new, and delete the oldest ones. The deleted logs cannot be restored:

    ```bash
    curl -s -u "elastic:$ELASTIC_PASSWORD" "localhost:9200/_cat/indices/.ds-filebeat-*?v&h=index,store.size,creation.date.string&s=creation.date"
    curl -X DELETE -u "elastic:$ELASTIC_PASSWORD" "localhost:9200/<index name>"
    ```
3. Run the deployment that failed again, or [reindex](../opencrvs-maintenance-tasks/reindexing.md#running-a-reindex-manually).

New log indices get a replica again, so also shorten the retention (see [Prevent it](#prevent-it)). Raising `cluster.max_shards_per_node` gives you time, but more shards need more memory.

#### Recover from running out of memory

1.  Set a higher memory limit in `environments/<environment>/dependencies/values.override.yaml`. Use twice the heap, so 16 GB, and check that the server has this memory free:

    ```yaml
    elasticsearch:
      resources:
        memoryLimit: '16Gi'
    ```
2. Redeploy the OpenCRVS dependencies Helm chart.
3. When the pod no longer restarts, run the deployment that failed again, or [reindex](../opencrvs-maintenance-tasks/reindexing.md#running-a-reindex-manually).

If the server does not have enough memory, make the heap smaller instead. The next dependencies deployment resets this change, so run it again after each one:

```bash
kubectl set env statefulset/elasticsearch ES_JAVA_OPTS="-Xms4g -Xmx4g" -n opencrvs-deps-<environment>
```

{% hint style="warning" %}
Do not set `ES_JAVA_OPTS` in `elasticsearch.env`. The chart already sets this variable, and an upgrade ignores your value.
{% endhint %}

#### Prevent it

* Keep the log retention short, see [Change the retention period](#option-3-change-the-retention-period).
* Set the memory limit to twice the heap before you go live.
* Turn monitoring off in environments that do not need it, see [Turn monitoring on or off](../../monitoring/README.md#id-3.-turn-monitoring-on-or-off).
* Check the shards, the restarts and the disk space regularly. The chart turns off the disk limits of Elasticsearch, so it writes until the disk is full.
