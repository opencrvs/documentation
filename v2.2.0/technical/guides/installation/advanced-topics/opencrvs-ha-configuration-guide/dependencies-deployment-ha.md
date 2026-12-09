### Dependencies deployment

#### Disable the data stores

Next step you will need to disable data stores depending on which components were deployed as HA.

Open the file `environments/<environment name>/dependencies/values.override.yaml`. Add these lines:

```yaml
postgres:
  enabled: false
rustfs:
  enabled: false
elasticsearch:
  enabled: false
  host: elasticsearch-es-http.opencrvs-elasticsearch-<environment name>.svc.cluster.local
redis:
  enabled: false
```

The monitoring components read the value `elasticsearch.host`.
Replace `<environment name>` with the name of the environment.  This value is the name of the Kubernetes service of the HA Elasticsearch (`<cluster name>-es-http.<namespace>.svc.cluster.local`).

#### Deploy dependencies helm chart

Follow steps from [Deploy dependencies](../../deploy-set-up-a-server-hosted-environment/deploy/running-a-dependencies-deployment.md)