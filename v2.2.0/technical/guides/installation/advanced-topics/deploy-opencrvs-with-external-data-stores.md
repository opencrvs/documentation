# Deploy OpenCRVS with external data stores

## General information

OpenCRVS can be deployed on decoupled infrastructure with clear permissions and responsibilities segregation. Default environment configuration script doesn't support advanced deployment scenario.

On managed Kubernetes you can grant access to managed data stores per pod rather than per node by mapping OpenCRVS service accounts to cloud identities, see [Kubernetes service accounts](kubernetes-service-accounts.md).

Only full backup and restore process jobs have support for decoupled data stores. Please refer to official Postgres and RustFS documentation how to configure backup/restore.

Supported data stores:

* Postgres
* S3 object store
* Elasticsearch
* Redis

## Postgres

This guide doesn't cover Postgres installation and configuration

Assumptions made:

* Database server port 5432 is available from Kubernetes nodes
* OpenCRVS DevOps/Sysadmin has Postgres admin user credentials

### Configure OpenCRVS to use external Postgres

1. Modify GitHub secrets for your environment:
   1. `POSTGRES_USER`
   2. `POSTGRES_PASSWORD`
2. Modify Dependencies helm chart configuration:
   1.  Open `environments/<environment>/dependencies/values.override.yaml` and add following lines to disable postgres:

       ```yaml
       postgres:
         enabled: false
       ```
   2.  Open `environments/<environment>/opencrvs-services/values.override.yaml` and add following lines to point OpenCRVS to external database server:<br>

       ```yaml
       postgres:
         host: <hostname or IP address>
       ```
3. Commit your changes to GitHub
4. Deploy Dependencies
5. Deploy OpenCRVS

### Postgres admin user configuration

Suppose you want your admin user to be called `adminuser`:

```sql
CREATE ROLE adminuser WITH LOGIN PASSWORD 'your_secure_password';
ALTER ROLE adminuser WITH SUPERUSER CREATEDB CREATEROLE REPLICATION;
```

Copy

**Explanation:**

* `WITH LOGIN`: Allows the user to log in.
* `PASSWORD 'your_secure_password'`: Sets the password (replace this with a strong password).
* `SUPERUSER`: Grants all access; the user can create roles, databases, schemas, tables, etc.
* `CREATEDB`: Allows creating new databases.
* `CREATEROLE`: Allows creating new roles.
* `REPLICATION`: Not necessary unless you want replication privileges (optional).

## S3 Storage

Assumptions made:

* S3 API port is available from Kubernetes cluster nodes
* OpenCRVS DevOps/Sysadmin has RustFS admin user credentials
* S3 API is available for clients browsers (required for presigned URLs).

### Configure OpenCRVS to use external S3 backend

1. Modify GitHub secrets for your environment:
   1. `S3_ADMIN_ACCESS_KEY`
   2. `S3_ADMIN_SECRET_KEY`
2. Modify Dependencies helm chart configuration:
   1.  Open `environments/<environment>/dependencies/values.override.yaml` and add following lines to disable RustFS:

       ```yaml
       rustfs:
         enabled: false
       ```
   2.  Open `environments/<environment>/opencrvs-services/values.override.yaml` and add following lines to point OpenCRVS to external S3 storage:<br>
        ```yaml
        s3:
          # hostname or IP address, port and protocel for OpenCRVS backend calls
          protocol: https
          host: 1.2.3.4
          port: 3535
          # Public endpoint for client (browser) calls
          public_endpoint: https://s3.example.com
        ```
       Google Cloud example:
        ```yaml
        s3:
          host: storage.googleapis.com
          port: 443
          protocol: https
          public_endpoint: https://storage.googleapis.com
        ```
3. Commit your changes to GitHub
4. Deploy Dependencies
5. Deploy OpenCRVS

## Elasticsearch

Assumptions made:

* Elasticsearch server port 9200 is available from Kubernetes nodes
* Elasticsearch admin user name is `elastic` and OpenCRVS DevOps/Sysadmin has password.

### Configure OpenCRVS to use external Elasticsearch

1. Modify GitHub secret for your environment:
   1. `ELASTICSEARCH_SUPERUSER_PASSWORD`
2. Modify Dependencies helm chart configuration:
   1.  Open `environments/<environment>/dependencies/values.override.yaml` and add following lines to disable Elasticsearch:

       ```yaml
       elasticsearch:
         enabled: false
       ```
   2.  Open `environments/<environment>/opencrvs-services/values.override.yaml` and add following lines to point OpenCRVS to external Elasticsearch server:<br>

       ```yaml
       elasticsearch:
         host: <hostname or IP address>
       ```
3. Commit your changes to GitHub
4. Deploy Dependencies
5. Deploy OpenCRVS

## Redis

Assumptions made:

* The Redis server is version 6.2 or later, or a compatible server such as Valkey
* The Redis server accepts connections on port 6379 without TLS. OpenCRVS has no setting for another port or for TLS.
* Redis port 6379 is available from Kubernetes nodes
* OpenCRVS DevOps/Sysadmin created 2 users on the Redis server: 1 user for the `auth` service and 1 user for the `gateway` service. Each user can run the commands `SET`, `SETEX`, `GET`, `GETDEL` and `DEL`.

### Configure OpenCRVS to use external Redis

1. Create the secret `redis-opencrvs-users` in the namespace of the `opencrvs-services` chart (`opencrvs-<environment>`). The `opencrvs-services` chart never creates this secret. For an external Redis, the workflows do not create it either.

   ```bash
   kubectl create namespace opencrvs-<environment> || true
   kubectl create secret generic redis-opencrvs-users -n opencrvs-<environment> \
     --from-literal=GATEWAY_REDIS_USERNAME=<gateway user name> \
     --from-literal=GATEWAY_REDIS_PASSWORD=<gateway password> \
     --from-literal=AUTH_REDIS_USERNAME=<auth user name> \
     --from-literal=AUTH_REDIS_PASSWORD=<auth password>
   ```

   The namespace can exist already. Then the first command prints an error that you can ignore.
2. Modify Dependencies helm chart configuration:
   1.  Open `environments/<environment>/dependencies/values.override.yaml` and add following lines to disable Redis:

       ```yaml
       redis:
         enabled: false
       ```

       The workflow **Deploy OpenCRVS** copies the secret `redis-opencrvs-users` from the namespace of the `dependencies` chart to the namespace of OpenCRVS, if the secret exists there. The copy replaces your secret. With `redis.enabled: false`, the `dependencies` chart does not create the secret, so there is nothing to copy.
   2.  Open `environments/<environment>/opencrvs-services/values.override.yaml` and add following lines to point OpenCRVS to external Redis server:

       ```yaml
       redis:
         host: <hostname or IP address>
       ```
3. Commit your changes to GitHub
4. Deploy Dependencies
5. Deploy OpenCRVS
