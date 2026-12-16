# PoC test results

This page has the results of the proof of concept (PoC) for the 4 HA data stores of this guide. The discussion is in the issue [opencrvs-core#14158](https://github.com/opencrvs/opencrvs-core/issues/14158).

## Test setup

* **Dates.** 2026-11-24 and 2026-11-25. The follow-up test was on 2026-11-26.
* **Cluster.** A local Kubernetes cluster with 3 nodes (minikube on OrbStack) on one laptop.
* **Storage.** Each pod used a node-local volume (`local-path`). The tests did not need OpenEBS.
* **Data.** Small data sets. The values on this page are examples. Real values depend on your hardware and your data.
* **Method.** A test client wrote to the data store without a stop. Then the test caused a failure. The client counted the failed writes. After the test, the data was compared. A lost write is a write that the data store acknowledged and that was missing afterwards.
* **Servers.** After the PoC, the steps of this guide were tested on servers. Those tests changed the guide. This page does not list them.

## Summary

| Data store      | Pod deleted                          | Node crash                                                  | Rolling restart                                  | Acknowledged writes lost                                      |
| --------------- | ------------------------------------ | ----------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------- |
| Postgres        | Writes stop for 3 to 5 s             | Writes stop for 81 s                                        | Not measured                                     | None in any run                                               |
| RustFS          | No failed request                    | No failed request. One stall of 7.7 s                       | 199 s for 3 pods. No failed request              | None. Checksums of 4854 objects are correct                   |
| Elasticsearch   | No failed write. Longest stop 1.5 s  | 19 of 2178 writes failed (timeouts)                         | 276 s for 3 nodes. No failed write               | None in any run                                               |
| Redis (Valkey)  | Writes stop for 2.5 to 4.9 s         | 3 of 1270 writes failed. The client reconnected after 13 s  | 67 s for 3 pods. 5 of 2430 writes failed         | None in the normal runs. 112 in 1 discarded run (see Redis)   |

## Postgres (CloudNativePG)

Software: chart `cloudnative-pg` 0.29.2 (operator 1.30.2), chart `cluster` 0.9.0, PostgreSQL 17. The cluster had 3 instances: 1 primary and 2 replicas, each on its own node. Source: [issue comment](https://github.com/opencrvs/opencrvs-core/issues/14158#issuecomment-7142355172).

| Test                                        | Result                                                                                                                                  |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Primary pod killed                          | Writes stopped for about 3 s (asynchronous replication) or 5 s (synchronous, 3 runs, 1 run took 20 s). No acknowledged write was lost. |
| Node with the primary crashed               | A new primary after 71 s. Writes stopped for 81 s. No acknowledged write was lost.                                                      |
| Return of the crashed node                  | The node rejoined after 74 s with `pg_rewind`. All 3 instances held the same data.                                                      |
| Cost of synchronous replication             | 11% of the write speed on one laptop (855 to 763 transactions per second).                                                              |
| Restore to a point in time                  | 61 s into a new cluster with 1 instance, from the 3-instance source. Row counts and checksums were equal.                               |
| Restore to the latest state                 | 58 s. The data was equal.                                                                                                               |
| Restore in another Kubernetes cluster       | 75 s in a cluster with 1 node that reads the same bucket. Data, roles and schema were equal.                                            |

Backup: the Barman Cloud plugin v0.16.0 wrote to a RustFS S3 server, without TLS.

Findings:

* The OpenCRVS script `postgres-on-deploy` ran without a change. The key names of the admin secret needed an adapter.
* Barman does not make incremental base backups. Each base backup is a full copy. Only the WAL archive is incremental, and it gives the restore to a point in time.
* The pgBackRest plugin of Dalibo supports `full`, `diff` and `incr`. It was experimental (v0.0.3), it supports S3 and Azure only, and it needs HTTPS. It was not tested.
* Neither plugin supports SSH or NFS targets. Both need an S3 or Azure object store.
* A backup from a replica can wait for a checkpoint. One backup took 4 min 45 s.

Not tested: failure of the operator, the connection pool of the `events` service, network policy, TLS.

## RustFS (S3 object store)

Software: chart `rustfs/rustfs` 1.0.6, RustFS 1.0.6. The cluster had 3 pods on 3 nodes with 1 drive each (1 erasure set of 3 drives). A pod, a node or a drive can fail. 2 failures cannot be tolerated. The test client used the same AWS SDK v3 options and operations as the documents service. Source: [issue comment](https://github.com/opencrvs/opencrvs-core/issues/14158#issuecomment-7190639303).

| Test                                  | Result                                                                                                                            |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1 pod deleted                         | 749 uploads and 749 downloads. None failed.                                                                                       |
| Node of 1 pod crashed                 | 1189 uploads and 1189 downloads. None failed. One stall of 7.7 s when Kubernetes marked the node as not ready.                    |
| Rolling restart under load            | 199 s for 3 pods. 1197 uploads. None failed. The longest stall was 0.55 s.                                                        |
| 2 of 3 pods force-deleted             | The pods were back after 13.5 s. 680 uploads. None failed.                                                                        |
| Only 1 of 3 pods for 60 s             | Reads and writes stopped for about 80 s. 15 of 503 uploads and 14 of 503 downloads failed. No data was lost.                      |
| Presigned URLs                        | Every pod accepted them (30 of 30 requests through the service).                                                                  |
| Data check after every test           | The checksums of all objects (4854 at the end) were correct. No object was lost or damaged.                                       |
| Copy from a standalone RustFS         | 300 objects (2 KB to 24 MiB) in 4.3 s. Content, content type and user metadata were identical.                                    |

Findings:

* The chart sets `RUSTFS_REGION=us-east-1`, and the documents service creates its bucket with the region `local`. Bucket creation fails with `InvalidLocationConstraint` until `config.rustfs.region` is `local`.
* The chart ports are 9000 and 9001, and OpenCRVS uses 3535 and 3536. The liveness probe port is fixed to 9000, so you must override it.
* A change of the config map does not restart the pods.
* The services are `rustfs-svc` and `rustfs-headless`. The values `s3.host`, the ingress and the public endpoint must change.
* The `differential` backup type of the `dependencies` chart copies the data directory of one pod. This pod holds only parts of each object, so it does not make a usable backup. Use a copy over the S3 API.
* A 64 KiB object used about 33 KiB on each drive, so the overhead is about 1.5 times. This is an inference from the file sizes.
* There is no in-place change from 1 pod to erasure coding. A migration is a copy.

Not tested: the real documents service, TLS (the probes of chart 1.0.6 stop the pods when TLS is on), the ingress and the console, an upgrade of RustFS, 4 or more pods, several drives for each pod, network policy.

## Elasticsearch (ECK)

Software: chart `eck-operator` 3.5.0, chart `eck-elasticsearch` 0.20.0, Elasticsearch 8.19.15 (the version of the `dependencies` chart). The cluster had 3 nodes with all roles, each on its own Kubernetes node. The default index (1 shard, 1 replica) was green. Source: [issue comment](https://github.com/opencrvs/opencrvs-core/issues/14158#issuecomment-7167238754).

| Test                                           | Result                                                                                                                                       |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Pod with the master and the primary shard deleted | 1867 writes. 0 failed, 0 lost. The longest stop of writes was 1.5 s.                                                                      |
| Rolling restart after a configuration change   | 276 s for 3 nodes. 2480 writes. 0 failed, 0 lost.                                                                                            |
| Node with the master crashed                   | 19 of 2178 writes failed with timeouts. None lost. 15 of the 19 failures were in the first 52 s. The cluster was green on 2 nodes after 65 s. |
| 2 of 3 nodes crashed                           | No writes for about 70 s. 65 of 868 writes failed. The cluster recovered by itself. None lost.                                               |
| Snapshots to an S3 server (RustFS)             | Incremental: the second snapshot sent 6.2 MB of 36.2 MB.                                                                                     |
| Restore into a new cluster with 1 node         | 3 s. The data was identical. The restore needs `include_global_state: false` and `number_of_replicas: 0` on a single node.                   |

Findings:

* The OpenCRVS `elasticsearch-on-deploy` scripts ran without a change. They needed 3 settings: TLS off on the HTTP layer (the scripts use `http://`), `elasticsearch.host` set to the ECK service `elasticsearch-es-http`, and the admin password in a second secret.
* `helm upgrade` with Helm 4 conflicts with the operator. Use `--server-side=false`.
* The monitoring templates of the `dependencies` chart use the pod `elasticsearch-0` by default, so `elasticsearch.host` must be set.
* ECK needs `vm.max_map_count` 262144. The commented block in the `infrastructure` repository had the value 1.
* The `infrastructure` repository has no Elasticsearch backup, only a `reindex` workflow. So snapshots are optional.
* 15 of the 19 failed writes after the node crash were in the first 52 s. The probable cause is that the service still sent requests to the dead pod.

Not tested: the real `events` service, Kibana and the beats, network policy, failure of the operator, TLS.

## Redis (Valkey)

Software: chart `valkey/valkey` 1.0.0, Valkey 9.1.3. The cluster had 3 Valkey pods (1 master and 2 replicas), 3 Sentinel pods and 2 HAProxy pods. The test client used the same `redis` npm client and options as the `auth` service. Source: [issue comment](https://github.com/opencrvs/opencrvs-core/issues/14158#issuecomment-7171585279).

| Test                                    | Result                                                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Master pod deleted                      | No successful write for 2.5 to 4.9 s. 1 or 2 of about 1000 to 1750 writes failed. None lost.                                   |
| Node with the master crashed            | 3 of 1270 writes failed. The client reconnected after 13 s. None lost.                                                         |
| Rolling restart after a configuration change | 67 s for 3 pods, 2 failovers. 5 of 2430 writes failed. None lost.                                                         |
| All 3 Valkey pods deleted at once       | No successful write for 142 s. The data stayed on the volumes (15,479 keys before and 16,609 after).                           |
| Access control                          | The users `gateway` and `auth` log in through HAProxy. A connection without a password is refused. `SETEX`, `GET`, `GETDEL` and `DEL` work. |

One discarded run lost 112 acknowledged writes (about 11 s) when a node crashed. The Docker engine was out of memory at that time. The second run lost nothing. The cause is not known. Valkey replicates asynchronously, so this can happen. The value `replica.minReplicasToWrite: 1` reduces the risk, but writes stop when both replicas are down. Your country must decide.

Findings:

* The `auth` and `gateway` services use a plain `createClient` with 1 host. They do not support Sentinel. The service `valkey-haproxy` always points to the current master, so the clients need no code change. Do not use the services `valkey` or `valkey-read` for writes, because replicas refuse writes.
* The chart needs the user names in the values, a password secret that has the user names as keys, and a Sentinel password. The random user names in `redis-opencrvs-users` need an adapter step.
* The default `redis.host` of the services chart is the pod `redis-0`. You must change it.
* A dead node keeps its HAProxy pod in the service for about 50 s. During this time, about half of the new connections fail.

Not tested: the real `auth` and `gateway` services, `minReplicasToWrite`, a hard stop of all pods, TLS, network policy, backup.

## Follow-up: 1 instance and growth to 3 instances

On 2026-11-26, the same 4 charts ran with 1 instance each, and the test changed them to 3 instances in place.

| Data store                | Result                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------- |
| Postgres (CloudNativePG)  | `instances: 1` works. The change from 1 to 3 instances took 98 s.                           |
| Elasticsearch (ECK)       | `count: 1` works. The change from 1 to 3 nodes took 49 s.                                   |
| Redis (Valkey)            | `replica.replicas: 1` works. The change from 1 to 3 pods took 165 s.                        |
| RustFS                    | A standalone RustFS does not become a distributed one. The migration is a copy.             |

Idle memory of the operators: CloudNativePG 35 MiB, ECK 51 MiB, cert-manager (3 pods) 66 MiB and the Barman Cloud plugin 16 MiB.
