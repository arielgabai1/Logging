# EFK Logging Stack

Helm values and Kubernetes manifests for deploying a production-grade EFK (Elasticsearch, Fluent Bit, Kibana) logging stack on Kubernetes. Configured to collect, parse, and ship logs from multiple sources into isolated indices.

![Kibana Dashboard](logging_dashboard.png)

---

## Stack

| Component | Chart | Purpose |
|---|---|---|
| Elasticsearch | `elastic/elasticsearch` | Log storage and search, xpack security + TLS |
| Fluent Bit | `fluent/fluent-bit` | DaemonSet log collector and processor |
| Kibana | `elastic/kibana` | Log visualization and dashboards |

---

## Log Sources

Fluent Bit collects from 5 sources, each tagged and routed separately:

| Tag | Source | Index prefix |
|---|---|---|
| `kube.*` | DemoCRM app, MongoDB, application containers | `logstash-*` |
| `host.*` | Kubelet systemd logs | `node-*` |
| `kube.*` (mongodb) | MongoDB replica set and arbiter | `mongo-*` |
| `nginx.*` | nginx Ingress Controller access logs | `nginx-*` |

Routing MongoDB to its own index (`mongo-*`) prevents field mapping conflicts with application logs.

---

## Fluent Bit Pipeline

### Parsers

- **nginx_access**: regex parser extracting method, path, status, latency, upstream from nginx access log format
- **mongo_json**: JSON parser for MongoDB structured logs
- **multiline-node**: custom multiline parser reassembling Node.js stack traces split across log lines

### Filters

- Kubernetes metadata enrichment (pod name, namespace, labels) via the `kubernetes` filter
- MongoDB "lie detector": a `modify` filter that promotes messages containing `error`, `fail`, `refused`, or `timeout` keywords to `severity: error`, catching cases where MongoDB logs errors at a lower severity

### Security

Elasticsearch is configured with xpack security enabled. All Fluent Bit outputs connect over TLS. The Elasticsearch password is injected at deploy time and should not be hardcoded.

---

## Elasticsearch TLS

Internal TLS for the Elasticsearch cluster is issued by cert-manager using a self-signed `Issuer`. The certificate covers all K8s DNS names for the service:

```yaml
dnsNames:
  - elasticsearch-master
  - elasticsearch-master.logging
  - elasticsearch-master.logging.svc
  - elasticsearch-master.logging.svc.cluster.local
```

---

## Repository Contents

| File | Purpose |
|---|---|
| `elasticsearch-values.yaml` | Elasticsearch Helm values: xpack security, TLS, storage |
| `fluentbit-values.yaml` | Fluent Bit Helm values: inputs, filters, parsers, outputs |
| `kibana-values.yaml` | Kibana Helm values: ES connection, encryption keys, ingress |
| `democrm-values.yaml` | DemoCRM app Helm values used alongside the logging stack |
| `cert-manager-resources.yaml` | Self-signed Issuer and Certificate for Elasticsearch TLS |

---

## Deploy Order

```bash
# 1. Issue TLS certs for Elasticsearch
kubectl apply -f cert-manager-resources.yaml

# 2. Deploy Elasticsearch
helm install elasticsearch elastic/elasticsearch -n logging -f elasticsearch-values.yaml

# 3. Deploy Fluent Bit
helm install fluent-bit fluent/fluent-bit -n logging -f fluentbit-values.yaml

# 4. Deploy Kibana
helm install kibana elastic/kibana -n logging -f kibana-values.yaml
```

The Elasticsearch password must be stored in a Kubernetes secret named `elasticsearch-master-credentials` before deploying Fluent Bit.
