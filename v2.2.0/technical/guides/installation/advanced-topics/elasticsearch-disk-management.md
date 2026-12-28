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

