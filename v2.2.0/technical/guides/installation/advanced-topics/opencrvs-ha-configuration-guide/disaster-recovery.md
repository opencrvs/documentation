### Disaster recovery order

Use this order when the whole environment is lost and you rebuild it from the backup server. **\[TODO]** Write the detailed steps and test the full drill at least once.

1. Prepare the cluster and deploy the OpenCRVS dependencies (sections 1.1 to 1.3 and 2.0). Restore the GitHub environment secrets from your password manager.
2. Deploy RustFS (section 2.2) and restore the documents ([Restore configuration](rustfs-ha.md#restore-configuration)).
3. Restore Postgres into a new cluster ([Restore configuration](cloudnative-pg.md#restore-configuration)). Use the name `postgres` for the final cluster. **\[TODO]** Write how to convert a restored 1-instance cluster to 3 instances (change `instances` to 3 in the chart values: the PoC added 2 replicas in 98 s).
4. Deploy Elasticsearch (section 2.3). Restore a snapshot (section 3.5), or run the [Reindexing](../../opencrvs-maintenance-tasks/reindexing.md) job after the deployment of OpenCRVS.
5. Deploy Redis (section 2.4).
6. Run **Deploy OpenCRVS**. Do not run the seed job: the data is in the restored databases. **\[CHECK]** Confirm which jobs of the chart run again on an existing database.
7. Log in and open a recent registration with its documents.

### Test your backups

* Run a restore drill at least every 3 months, on a staging environment. A backup that nobody restored is not a backup.
* Check that the backup server has free disk space, and that the 3 backup jobs (Barman, documents, snapshots) succeed each day. **\[TODO]** Add the alerts (see [Elasticsearch disk management](../elasticsearch-disk-management.md) and [Disk space management](../disk-space-management.md) for alerts that exist).

---

## Appendix: expected behavior during failures

These values come from the PoC on a local cluster with small data sets. Real values depend on your hardware and data.

| Failure                          | Postgres                                 | RustFS                                           | Elasticsearch                              | Redis (Valkey)                            |
| -------------------------------- | ---------------------------------------- | ------------------------------------------------ | ------------------------------------------ | ----------------------------------------- |
| One pod deleted                  | Writes stop for 3 to 5 s. No data lost.  | No failed request.                               | No failed write. Stop of about 2 s.        | Writes stop for 2.5 to 5 s.               |
| Node crash                       | Writes stop for about 80 s. No data lost. | No failed request. A stall of 8 s.               | Some timeouts for about 50 s. No data lost. | Writes stop for about 13 s.               |
| Rolling restart (config change)  | -                                        | 199 s for 3 pods. No failed request.             | 276 s for 3 nodes. No failed write.        | 67 s for 3 pods. 5 failed writes of 2430. |
| 2 of 3 pods down                 | -                                        | Reads and writes stop until a pod returns.       | Stop for about 70 s, then recovery.        | -                                         |
| All pods deleted                 | -                                        | -                                                | -                                          | Stop for about 140 s. Data is kept.       |
