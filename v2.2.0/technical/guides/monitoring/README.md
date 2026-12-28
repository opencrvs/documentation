# Monitoring

### 1. Introduction

{% hint style="info" %}
All key OpenCRVS components support the OpenTelemetry tracing standard starting from version 2.1, enabling seamless integration with cloud providers such as AWS, Azure, and GCP, as well as managed monitoring solutions such as Datadog and New Relic.
{% endhint %}

{% hint style="info" %}
**Server-hosted environments only** — These tools are only available for server-hosted environments and are not part of the development environment.
{% endhint %}

Monitoring helps keep an OpenCRVS installation healthy, reliable, and performant by providing visibility into infrastructure, application performance, and system behavior.

OpenCRVS includes pre-installed tools for monitoring and debugging live installations. The  [Elastic Stack](https://www.elastic.co/elastic-stack) collects metrics, logs, and alerts, while [Kibana](https://www.elastic.co/kibana) provides access to this observability data.

By default, infrastructure metrics are retained for the last 30 days, and application logs and APM data (traces, errors and service metrics) for the last 7 days. Log and metric retention can be changed with `monitoring.logs.retention_days` and `monitoring.metrics.retention_days` in the dependencies helm chart values, see [elasticsearch-disk-management.md](../installation/advanced-topics/elasticsearch-disk-management.md "mention").

This page gives you brief overview how to use preconfigured monitoring solution.

Additional reading:

* For more information how to setup monitoring please visit helm chart documentation [README.md](https://github.com/opencrvs/opencrvs-core/blob/v2.1.0/charts/dependencies/README.md)
* Additional information how to manage disk space for Elasticsearch check [elasticsearch-disk-management.md](../installation/advanced-topics/elasticsearch-disk-management.md "mention")

### 2. Monitoring features

OpenCRVS monitoring provides the following core capabilities:

* **Reading and searching application logs** — view detailed logs from all services to debug issues and understand system behaviour.
* **Infrastructure performance insights** — monitor disk space, CPU, and memory usage to know when to scale up.
* **Application Performance Monitoring (APM)** — track service performance, detect bottlenecks, and identify errors.
* **Automated alerting** — receive notifications for application errors and infrastructure health issues.
* **Request tracing** — follow requests through multiple services to understand the full lifecycle.

***

### 3. Turn monitoring on or off

`pnpm environment:init` asks whether to enable monitoring, so you do not need to edit YAML files. The answer turns all of these on or off together:

* Kibana, APM, Filebeat, Metricbeat and Elastalert
* The OpenTelemetry Collector, and tracing in the OpenCRVS services and Traefik

The answer is saved in the `MONITORING_ENABLED` GitHub environment variable. To change it, run `pnpm environment:init` again, commit the changed files, and run **Deploy Dependencies** and then **Deploy OpenCRVS**. Traefik tracing changes when you provision the servers again.

Turn monitoring off when several environments, such as `qa` and `qa-hotfix`, share one Kubernetes cluster. One environment runs the monitoring tools, and the others send their data to it. This saves memory, CPU and disk space. Keep monitoring on in production, unless you monitor it with another tool.

{% hint style="info" %}
Turning monitoring off does not remove an OpenTelemetry Collector that is already installed. To remove it, run `helm uninstall opentelemetry-collector -n opencrvs-deps-<environment>`.
{% endhint %}

#### Example: point a new environment at a shared OpenTelemetry Collector

In this example, `qa` runs the monitoring tools, and `qa-hotfix` is a new environment on the same cluster. `pnpm environment:init` does not ask for the address of a collector, so you set it in a YAML file.

1. Run `pnpm environment:init` for `qa-hotfix`, and answer **No** to the monitoring question.
2.  Add this to `environments/qa-hotfix/opencrvs-services/values.override.yaml`:

    ```yaml
    otel:
      enabled: true
      deployment_environment: qa-hotfix
      exporter_otlp_endpoint: "opentelemetry-collector.opencrvs-deps-qa.svc.cluster.local:4317"

    network_policy:
      allowed_namespaces:
        - opencrvs-deps-qa-hotfix # its own datastores
        - opencrvs-deps-qa # the shared collector
    ```

    This list replaces the generated one, so keep the environment's own namespace in it.
3. Commit the files, and run **Deploy Dependencies** and then **Deploy OpenCRVS** for `qa-hotfix`.
4. Open Kibana of `qa`, go to **Observability** → **APM** → **Services**, and select `qa-hotfix` in the **Environment** filter.

You do not need to set up anything for logs and metrics: Filebeat and Metricbeat of `qa` collect them from the whole cluster.

### 4. Getting started with Kibana

Once the environment is installed, the monitoring suite can be accessed using the `kibana.<your_domain>` URL.

#### Login credentials

The login credentials from [GitHub environment creation process](../installation/deploy-set-up-a-server-hosted-environment/create-a-github-environment/):

* `KIBANA_USERNAME` and `KIBANA_PASSWORD`&#x20;
* username "elastic" and `ELASTICSEARCH_SUPERUSER_PASSWORD`.

### 5. Monitoring tools

OpenCRVS uses several specialized tools as part of the monitoring stack:

#### 5.1 Metricbeat

Metricbeat gets installed on all host machines in your infrastructure. Its sole purpose is to collect data about the network, the host machines, and the Kubernetes environment. The data is stored in the OpenCRVS Elasticsearch database.

This data can be viewed by navigating to **Observability** → **Metrics** and selecting either **Inventory** or **Metrics Explorer**. The data can be visualized, grouped, and filtered in these views.

#### 5.2 Application Performance Monitoring (APM)

The OpenCRVS monitoring stack comes with a pre-installed Application Performance Monitoring tool (APM). This tool collects performance metrics, errors, and HTTP request information from each of the services in the OpenCRVS stack.

You can find this tool in Kibana by navigating to **Observability** → **APM** → **Services**. This tool can be used to:

* Catch anomalies such as errors happening inside the services
* Detect bottlenecks in the architecture
* Identify which services should be scaled up

#### 5.3 How traces are collected (OpenTelemetry)

OpenCRVS core services, the NGINX servers of the client and login applications, and the Traefik ingress controller are instrumented with [OpenTelemetry](https://opentelemetry.io/). They send traces and metrics over OTLP (gRPC) to an OpenTelemetry Collector running in the dependencies namespace. The collector forwards the data to the Elastic APM Server, which stores it in Elasticsearch, where it appears under **Observability** → **APM** in Kibana:

```
OpenCRVS services / NGINX / Traefik
        │  OTLP gRPC (port 4317)
        ▼
opentelemetry-collector.opencrvs-deps-<environment>.svc.cluster.local
        │
        ▼
apm-server (port 8200) → Elasticsearch → Kibana APM
```

The collector is installed by the **Deploy dependencies** GitHub Actions workflow of your infrastructure repository when monitoring is on and `environments/<environment>/opentelemetry/values.yaml` exists. This file is generated by the `pnpm environment:init` script.

Tracing is configured in the `otel` section of `environments/<environment>/opencrvs-services/values.yaml`:

```yaml
otel:
  enabled: true
  deployment_environment: <environment>
  exporter_otlp_endpoint: "opentelemetry-collector.opencrvs-deps-<environment>.svc.cluster.local:4317"
```

* `enabled`: Enables OpenTelemetry instrumentation. `pnpm environment:init` sets it to `true` when monitoring is on.
* `deployment_environment`: Environment name reported with every trace. Defaults to `NODE_ENV`.
* `exporter_otlp_endpoint`: Collector address. Required when `enabled` is `true`.
* `exporter_otlp_protocol`: (Optional) Defaults to `grpc`.

Only traces and metrics are sent through OpenTelemetry. Application logs are still collected by Filebeat.

{% hint style="info" %}
To send traces to another backend, such as a cloud provider or a managed monitoring service (Datadog, New Relic), add an exporter to the collector configuration in `environments/<environment>/opentelemetry/values.override.yaml` and redeploy dependencies.
{% endhint %}

### 6. Monitoring topics

The following pages provide detailed guidance on specific monitoring topics:

#### [application-logs.md](application-logs.md "mention")

Learn how to access, search, and trace application logs to debug issues and understand system behavior.

#### [infrastructure-health.md](infrastructure-health.md "mention")

Monitor critical infrastructure metrics such as disk space, CPU usage, and memory consumption to proactively manage resources.

#### [routine-monitoring.md](routine-monitoring.md "mention")

Establish daily monitoring practices and understand the built-in alerts to maintain a healthy installation.

#### [setting-up-alerts.md](setting-up-alerts.md "mention")

Configure custom alerts to notify you when critical conditions occur, ensuring rapid response to issues.

***

### 7. Read more

* [elasticsearch-disk-management.md](../installation/advanced-topics/elasticsearch-disk-management.md "mention")
* [OpenCRVS Dependencies and monitoring helm chart README.md](https://github.com/opencrvs/opencrvs-core/blob/v2.1.0/charts/dependencies/README.md)
* [Kibana — your window into Elastic](https://www.elastic.co/guide/en/kibana/current/introduction.html#introduction)
* [Application Performance Monitoring (APM)](https://www.elastic.co/observability/application-performance-monitoring)
