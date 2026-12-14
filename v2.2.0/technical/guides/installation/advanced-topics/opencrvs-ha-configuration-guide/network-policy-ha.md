# Network policy for the data store pods

The 4 namespaces of the data stores have no network policy, so they accept all traffic. The policy of the `dependencies` chart, which denies all traffic, applies only to the namespace `$NS_DEPS`.

Add the network policies by hand after the installation works. Allow this traffic and deny the rest:

| From                                                                       | To                                      | Port                       |
| -------------------------------------------------------------------------- | --------------------------------------- | -------------------------- |
| `$NS_APP` (OpenCRVS services)                                              | Postgres pods in `$NS_PG`               | TCP 5432                   |
| `$NS_APP`                                                                  | Elasticsearch pods in `$NS_ES`          | TCP 9200                   |
| `$NS_APP`                                                                  | HAProxy pods in `$NS_REDIS`             | TCP 6379                   |
| `$NS_APP`                                                                  | RustFS pods in `$NS_S3`                 | TCP 3535                   |
| Traefik (namespace `traefik`)                                              | RustFS pods in `$NS_S3`                 | TCP 3535 (section 1.5)     |
| `$NS_DEPS` (Kibana, Metricbeat, APM server, Filebeat, Logstash, Elastalert) | Elasticsearch pods in `$NS_ES`          | TCP 9200                   |
| Pods of the same data store                                                | The same namespace                      | All ports (replication, Sentinel, erasure coding, cluster transport) |
| Operators in `cnpg-system` and `elastic-system`                            | The pods that they manage               | **\[TODO]** Add the ports |
| Postgres pods (instance manager)                                           | Kubernetes API server                   | TCP 6443 or your port      |
| Postgres pods (Barman Cloud sidecar), Elasticsearch pods (snapshots), copy job of the documents in `$NS_S3` | Backup server | TCP 9000   |

Change the default-deny policy in `$NS_DEPS` to private, the monitoring pods in that namespace need egress to `$NS_ES`.

See also [Kubernetes Network Policy](../kubernetes-network-policy.md).

Follow official documentation on how to write network policy [TODO: add link]