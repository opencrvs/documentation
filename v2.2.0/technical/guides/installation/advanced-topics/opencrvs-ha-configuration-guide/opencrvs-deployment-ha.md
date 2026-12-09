## OpenCRVS configuration

OpenCRVS needs 3 changes to use the HA data stores:

* The `dependencies` chart must have its own data stores disabled with `enabled: false`
* The credentials of the data stores must exist as Kubernetes secrets with the names that OpenCRVS reads
* The `opencrvs-services` chart must point to the new services.

Check appropriate guides for data stores in this section how to apply these changes.

### Pre-deploy verification steps
1. Verify all required secrets exists
    ```
    kubectl get secret -n $NS_APP
    ```
    Example output:
    ```
    NAME                          TYPE     DATA   AGE
    elasticsearch-ha-admin-user   Opaque   1      16m
    postgres-ha-admin-user        Opaque   2      23h
    redis-opencrvs-users          Opaque   5      14s
    s3-ha-users                   Opaque   4      8h
    ```
2. Open `environments/<environment>/opencrvs-services/values.override.yaml`. Following example shows OpenCRVS pointed to external data stores:
    ```yaml
    postgres:
      host: postgres-rw.opencrvs-postgres-<environment>.svc.cluster.local
      port: 5432
      admin_user_secret_name: postgres-ha-admin-user
    elasticsearch:
      host: elasticsearch-es-http.opencrvs-elasticsearch-<environment>.svc.cluster.local
      port: 9200
      admin_user_secret_name: elasticsearch-ha-admin-user
    redis:
      host: valkey-haproxy.opencrvs-redis-<environment>.svc.cluster.local
    s3:
      host: rustfs-svc.opencrvs-rustfs-<environment>.svc.cluster.local
      port: '3535'
      protocol: http
      users_secret: s3-ha-users
    ```


### Deploy OpenCRVS

1. Commit the `values.override.yaml` change of the `opencrvs-services` chart.
2. Run deployment steps from [Deploy OpenCRVS](../../deploy-set-up-a-server-hosted-environment/deploy/running-a-opencrvs-deployment.md)
