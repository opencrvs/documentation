# OpenCRVS HA deployment guide

## Overview

OpenCRVS needs 4 data stores: Postgres, S3, Elasticsearch and Redis. OpenCRVS has no options for high availability (HA) or non-HA data stores. Each service connects to a data store with a host name and credentials. The service does not know how the data store runs behind this host name.

Your country decides how to run each data store. You can use a different option for each data store:

* **The `dependencies` chart.** This is the default. The chart runs each data store as 1 pod.
* **External.** The data store runs on your own server, outside the Kubernetes cluster.
* **Cloud provider.** The data store is a managed service of a cloud provider.
* **HA on Kubernetes.** The data store runs as an HA cluster in your Kubernetes cluster. The OpenCRVS team does not provide Helm charts for this option. Use the HA solution of the vendor or the community that owns the data store: a Helm chart or a Kubernetes operator.

You do not need HA for all 4 data stores. For each data store, decide how much downtime and how much data loss your country can accept. For example, you can run Postgres in HA mode and keep Redis from the `dependencies` chart.

For the options External and Cloud provider, see [Deploy OpenCRVS with external data stores](../deploy-opencrvs-with-external-data-stores.md). It has the steps for all 4 data stores.

**This guide is one example of an HA configuration. It runs the 4 data stores in HA mode on a Kubernetes cluster with 3 nodes. It also backs up the data to a dedicated backup server.**

{% hint style="info" %}
Each data store has its own namespace. The namespace names in this guide are examples. To use 1 namespace for all data stores, set the 4 variables `NS_PG`, `NS_S3`, `NS_ES` and `NS_REDIS` to the same value.

The namespaces of the data stores have no network policy. If the `opencrvs-services` chart denies egress (`network_policy.egress_mode: deny`), add the namespaces of the data stores to `network_policy.allowed_namespaces`. See [Kubernetes network policy](../kubernetes-network-policy.md) and [Network policy for the data store pods](./network-policy-ha.md).
{% endhint %}

{% hint style="info" %}
In this topology, each data store survives the failure of 1 pod or 1 node.
{% endhint %}

## Software components used in this guide

| Data store                   | Chart/Software versions                                                                       | HA solution/Component                                                                                          | Topology in this guide                              |
| ---------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Postgres                     | Chart: `cnpg/cloudnative-pg` 0.29.2<br>Software: CloudNativePG 1.30.2                         | [CloudNativePG](https://cloudnative-pg.io/): operator                                                          | 1 operator pod for the whole Kubernetes cluster     |
| Postgres                     | Chart: `cnpg/cluster` 0.9.0<br>Software: PostgreSQL 17                                        | CloudNativePG: `cluster` chart                                                                                 | 1 primary and 2 replicas, synchronous replication   |
| Postgres (backup)            | Chart: `cnpg/plugin-barman-cloud` 0.9.0<br>Software: Barman Cloud plugin 0.16.0               | CloudNativePG: Barman Cloud plugin                                                                             | Used only for the backup of Postgres, see [Backup configuration](./cloudnative-pg.md#backup-configuration) |
| S3 object store              | Chart: `rustfs/rustfs` 1.0.6<br>Software: RustFS 1.0.6                                        | [RustFS Helm chart](https://charts.rustfs.com), distributed mode                                               | 3 pods, 1 drive each, erasure coding                |
| Elasticsearch                | Chart: `elastic/eck-operator` 3.5.0<br>Software: ECK 3.5.0                                    | [Elastic Cloud on Kubernetes (ECK)](https://www.elastic.co/docs/deploy-manage/deploy/cloud-on-k8s): operator   | 1 operator pod for the whole Kubernetes cluster     |
| Elasticsearch                | Chart: `elastic/eck-elasticsearch` 0.20.0<br>Software: Elasticsearch 8.19.15                  | ECK: `eck-elasticsearch` chart                                                                                 | 3 nodes with all roles                              |
| Redis (Valkey)               | Chart: `valkey/valkey` 1.0.0<br>Software: Valkey 9.1.3, HAProxy 3.2                           | [Valkey Helm chart](https://valkey.io/valkey-helm/)                                                            | 3 Valkey pods, 3 Sentinel pods and 2 HAProxy pods   |
| All data stores (storage)    | Manifest: `rancher/local-path-provisioner`<br>Software: v0.0.37                  | [Local path provisioner](https://github.com/rancher/local-path-provisioner)                                    | Volumes in `/data-volumes` on each worker node      |

## What this guide does not cover

* A migration of an existing non-HA environment to HA. A migration needs a dump or a copy of the data, not an in-place change. See the documentation of each vendor for the steps.
* Several Kubernetes clusters or several zones.
* The `Backup` and `Restore` workflows of the `infrastructure` repository. They work only with the single-pod data stores of the `dependencies` chart. Use the backup and restore sections of this guide instead.
* The sizes of the volumes, and the resource requests and limits of each data store. The values files in this guide have example values. Change them for production.
* The backup server: disk preparation and redundancy, keys with least privilege for each bucket, and installation without internet access.
* Backup retention for documents, the times of the backup jobs, and alerts for the backup jobs.
* **\[TODO]** Describe disaster recovery steps and a full test of them.
* **\[TODO]** Describe PodDisruptionBudgets and the node drain procedure.

## Before you start

## Topology
This guide uses this topology:
- 1 Kubernetes master node
- 3 worker nodes
- 1 backup server

```mermaid
flowchart LR
  subgraph K8S ["Kubernetes cluster"]
    M["Master<br/>Control plane<br/>No data stores, no /data-volumes disk"]
    subgraph W ["3 worker nodes"]
      W1["Worker 1<br/>/data-volumes"]
      W2["Worker 2<br/>/data-volumes"]
      W3["Worker 3<br/>/data-volumes"]
    end
    M --- W
  end
  B["Backup server<br/>RustFS, S3 API on TCP 9000<br/>Outside the Kubernetes cluster"]
  W -- "Backups" --> B
```

## Requirements

| Item                | Requirement                                                                                                                                                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kubernetes cluster  | At least 3 worker nodes. The pods of each data store run on different worker nodes. Nodes with the label `node-role.kubernetes.io/control-plane` do not run the pods of the data stores.                                            |
| Disk                | A disk on each worker node, mounted at `/data-volumes`. See [Kubernetes server configuration](./kubernetes-server-ha-configuration.md).                                                                                             |
| Memory and CPU      | Each HA data store runs 3 pods, so it uses more CPU and memory than 1 pod. Measure the use of the single-pod setup in a performance test or in a pilot project. Then multiply the numbers by 3.                                     |
| Backup server       | A Linux server (Ubuntu) with a disk that is large enough for the backups. The 3 nodes must reach its IP address on TCP port 9000. It does not need Docker or Kubernetes. See [Backup setup](./backup-server-ha.md).                 |
| Workstation         | `kubectl` with access to the cluster (see [Kubernetes cluster access](../kubernetes-cluster-access.md)), `helm` 3.x or 4.x, `openssl`, `base64`, `curl` and the AWS CLI                                                             |
| OpenCRVS            | An environment that you created with the OpenCRVS GitHub workflows (see [Deploy](../../deploy-set-up-a-server-hosted-environment/deploy/README.md))                                                                                 |

## Variables used in this guide

Set these variables in the shell where you run the commands. Replace the values.

```bash
export ENV=production                         # name of the GitHub environment
export NS_DEPS="opencrvs-deps-${ENV}"         # namespace of the dependencies chart. The workflows keep the secrets here.
export NS_APP="opencrvs-${ENV}"               # namespace of the opencrvs-services chart
export NS_PG="opencrvs-postgres-${ENV}"       # namespace of Postgres (CloudNativePG)
export NS_S3="opencrvs-rustfs-${ENV}"         # namespace of RustFS
export NS_ES="opencrvs-elasticsearch-${ENV}"  # namespace of Elasticsearch (ECK)
export NS_REDIS="opencrvs-redis-${ENV}"       # namespace of Redis (Valkey)
export BACKUP_HOST=<backup server IP>         # IP address of the backup server
```

## Configuration steps

1. [Prepare Kubernetes servers](./kubernetes-server-ha-configuration.md)
2. [Set up the backups](./backup-server-ha.md)
3. [Create GitHub environment and Provision infrastructure](./environment-init-ha-options.md)
4. [Prepare the cluster](./prepare-kubernetes-cluster.md): storage, Helm repositories and other settings
5. Deploy the data stores that you run in HA mode:

    5.1 [Postgres (CloudNativePG)](./cloudnative-pg.md)

    5.2 [RustFS](./rustfs-ha.md)

    5.3 [Elasticsearch (ECK)](./elasticsearch-ha.md)

    5.4 [Redis (Valkey)](./redis-ha.md)

6. [Dependencies chart configuration](./dependencies-deployment-ha.md)
7. [OpenCRVS services chart configuration](./opencrvs-deployment-ha.md)
8. [Disaster recovery](./disaster-recovery.md)
9. [Network policy for the data store pods](./network-policy-ha.md)
