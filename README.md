<div align="center">

# 🛡️ Awesome Docker Hardened Images

**A categorized, searchable index of every [Docker Hardened Image](https://hub.docker.com/hardened-images/catalog?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) on Docker Hub.**

Minimal, near-zero-CVE, distroless-style images with SBOMs, provenance, and signed attestations. Free to use, Apache 2.0.

![Repositories](https://img.shields.io/badge/repositories-996-2496ED?logo=docker&logoColor=white)
![Images](https://img.shields.io/badge/images-883-2496ED?logo=docker&logoColor=white)
![Helm charts](https://img.shields.io/badge/helm%20charts-110-0F1689?logo=helm&logoColor=white)
![FIPS](https://img.shields.io/badge/FIPS-778-success)
![STIG](https://img.shields.io/badge/STIG-778-success)
![Updated](https://img.shields.io/badge/updated-2026--12--25-informational)

[**Browse the catalog on Docker Hub →**](https://hub.docker.com/hardened-images/catalog?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)

</div>

---

## 📑 Contents

- [What are Docker Hardened Images?](#-what-are-docker-hardened-images)
- [Quick start](#-quick-start)
- [Browse by category](#-browse-by-category)
- [Most popular images](#-most-popular-images)
- [Recently added](#-recently-added)
- [Special collections](#-special-collections) — Helm charts, FIPS, STIG, A–Z
- [How this list is maintained](#-how-this-list-is-maintained)

## ❓ What are Docker Hardened Images?

Docker Hardened Images (DHI) are secure-by-default, production-ready container images maintained by Docker:

- **Minimal attack surface**: no shell or package manager in runtime variants, so far fewer CVEs.
- **Supply-chain transparency**: every image ships with an SBOM, SLSA Build Level 3 provenance, and VEX statements.
- **Drop-in replacements**: Debian- and Alpine-based variants mirror the upstream images you already use.
- **Compliance-ready**: FIPS-enabled and STIG-hardened variants for regulated environments.

## ⚡ Quick start

```bash
# Sign in with your Docker ID
docker login dhi.io

# Pull a hardened image
docker pull dhi.io/python:3

# Use it in a Dockerfile
FROM dhi.io/node:22
```

Find the exact tags and variants (`-dev`, `-fips`, Alpine/Debian) on each image's catalog page.

## 🗂️ Browse by category

| Category | Repositories | Images | Helm charts | Most popular |
|---|---:|---:|---:|---|
| 🛠️ [**Developer tools**](categories/developer-tools.md) | 216 | 194 | 22 | [DHI Build](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PHP](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [kubectl](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🚀 [**Integration & delivery**](categories/integration-delivery.md) | 200 | 184 | 16 | [Argo executor](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Argo CD Helm Chart](https://hub.docker.com/hardened-images/catalog/dhi/argocd-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Airflow](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📈 [**Monitoring & observability**](categories/monitoring-observability.md) | 192 | 154 | 38 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Grafana](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🗄️ [**Databases & storage**](categories/databases-storage.md) | 180 | 160 | 20 | [PostgreSQL](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Redis](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🔐 [**Security**](categories/security.md) | 145 | 126 | 19 | [Cert-Manager Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [External Secrets Operator Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [cert-manager-acmesolver](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-acmesolver?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🌐 [**Networking**](categories/networking.md) | 124 | 105 | 19 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [HAProxy](https://hub.docker.com/hardened-images/catalog/dhi/haproxy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [ExternalDNS](https://hub.docker.com/hardened-images/catalog/dhi/external-dns?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🤖 [**Machine learning & AI**](categories/machine-learning-ai.md) | 80 | 79 | 1 | [Langfuse](https://hub.docker.com/hardened-images/catalog/dhi/langfuse?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PyTorch](https://hub.docker.com/hardened-images/catalog/dhi/pytorch?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Langfuse Worker](https://hub.docker.com/hardened-images/catalog/dhi/langfuse-worker?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 💻 [**Languages & frameworks**](categories/languages-frameworks.md) | 35 | 35 | 0 | [Python](https://hub.docker.com/hardened-images/catalog/dhi/python?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Node.js](https://hub.docker.com/hardened-images/catalog/dhi/node?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Eclipse Temurin](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-temurin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📨 [**Message queues**](categories/message-queues.md) | 21 | 17 | 4 | [Redis](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Valkey](https://hub.docker.com/hardened-images/catalog/dhi/valkey?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Kafka](https://hub.docker.com/hardened-images/catalog/dhi/kafka?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🖥️ [**Web servers**](categories/web-servers.md) | 21 | 20 | 1 | [Tomcat](https://hub.docker.com/hardened-images/catalog/dhi/tomcat?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Nginx](https://hub.docker.com/hardened-images/catalog/dhi/nginx?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Traefik](https://hub.docker.com/hardened-images/catalog/dhi/traefik?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📊 [**Data science**](categories/data-science.md) | 17 | 16 | 1 | [Airflow](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [DataHub Ingestion](https://hub.docker.com/hardened-images/catalog/dhi/datahub-ingestion?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Apache Druid](https://hub.docker.com/hardened-images/catalog/dhi/druid?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🔌 [**API management**](categories/api-management.md) | 16 | 13 | 3 | [External Secrets Operator Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [External Secrets Operator](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Vault](https://hub.docker.com/hardened-images/catalog/dhi/vault?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📝 [**Content management system**](categories/content-management-system.md) | 7 | 7 | 0 | [WordPress](https://hub.docker.com/hardened-images/catalog/dhi/wordpress?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [MediaWiki](https://hub.docker.com/hardened-images/catalog/dhi/mediawiki?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Nextcloud](https://hub.docker.com/hardened-images/catalog/dhi/nextcloud?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🐧 [**Operating systems**](categories/operating-systems.md) | 4 | 4 | 0 | [Virt Export Proxy](https://hub.docker.com/hardened-images/catalog/dhi/virt-exportproxy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Virt Export Server](https://hub.docker.com/hardened-images/catalog/dhi/virt-exportserver?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [kubernetes-pause](https://hub.docker.com/hardened-images/catalog/dhi/kubernetes-pause?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📉 [**Web analytics**](categories/web-analytics.md) | 3 | 3 | 0 | [Matomo](https://hub.docker.com/hardened-images/catalog/dhi/matomo?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Apache Superset](https://hub.docker.com/hardened-images/catalog/dhi/superset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Metabase](https://hub.docker.com/hardened-images/catalog/dhi/metabase?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📡 [**Internet of things**](categories/internet-of-things.md) | 1 | 1 | 0 | [Eclipse Mosquitto](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-mosquitto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |

## 🔥 Most popular images

| | Name | Description | Pulls | Compliance |
|---|---|---|---|---|
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/python/live/logo-1798179474980" width="24" height="24" alt=""> | [**Python**](https://hub.docker.com/hardened-images/catalog/dhi/python?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/python` | Python is an interpreted, interactive, object-oriented, open-source programming language. | 50M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/node/live/logo-1798179384293" width="24" height="24" alt=""> | [**Node.js**](https://hub.docker.com/hardened-images/catalog/dhi/node?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/node` | Node.js is a JavaScript-based platform for server-side and networking applications. | 50M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/build/live/logo-1798178799989" width="24" height="24" alt=""> | [**DHI Build**](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/build` | Buildkit frontend for building Docker Hardened Images | 10M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/tomcat/live/logo-1798179581313" width="24" height="24" alt=""> | [**Tomcat**](https://hub.docker.com/hardened-images/catalog/dhi/tomcat?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/tomcat` | Apache Tomcat is an open source implementation of the Java Servlet and JavaServer Pages technologies | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/eclipse-temurin/live/logo-1798178993977" width="24" height="24" alt=""> | [**Eclipse Temurin**](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-temurin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/eclipse-temurin` | The Eclipse Temurin project provides code and processes that support the building of runtime binaries and associated technologies that are high performance, enterprise-caliber, cross-platform, open-source licensed, and Java SE TCK-tested for general use across the Java ecosystem. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/envoy/live/logo-1798178999666" width="24" height="24" alt=""> | [**Envoy**](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/envoy` | Envoy is a high-performance L7 proxy and communication bus that enables observability, advanced load balancing, and service mesh capabilities across modern cloud-native architectures. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/postgres/live/logo-1798179449066" width="24" height="24" alt=""> | [**PostgreSQL**](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/postgres` | The PostgreSQL object-relational database system provides reliability and data integrity. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/nginx/live/logo-1798179379399" width="24" height="24" alt=""> | [**Nginx**](https://hub.docker.com/hardened-images/catalog/dhi/nginx?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/nginx` | nginx ("engine x") is an HTTP web server, reverse proxy, content cache, load balancer, TCP/UDP proxy server, and mail proxy server. | 10M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/golang/live/logo-1798179072860" width="24" height="24" alt=""> | [**Go (golang)**](https://hub.docker.com/hardened-images/catalog/dhi/golang?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/golang` | Go (golang) is a general purpose, higher-level, imperative programming language. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/php/live/logo-1798179433328" width="24" height="24" alt=""> | [**PHP**](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/php` | A popular general-purpose scripting language that is especially suited to web development. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/amazoncorretto/live/logo-1798178718077" width="24" height="24" alt=""> | [**Amazon Corretto**](https://hub.docker.com/hardened-images/catalog/dhi/amazoncorretto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/amazoncorretto` | The Amazon Corretto OpenJDK. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubectl/live/logo-1798179263264" width="24" height="24" alt=""> | [**kubectl**](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubectl` | Kubernetes provides a command line tool for communicating with a Kubernetes cluster's control plane, using the Kubernetes API. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/redis/live/logo-1798179483638" width="24" height="24" alt=""> | [**Redis**](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/redis` | Redis is the world's fastest data platform for caching, vector search, and NoSQL databases. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/fluentd-kubernetes-daemonset/live/logo-1798179027067" width="24" height="24" alt=""> | [**Fluentd Kubernetes Daemonset**](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/fluentd-kubernetes-daemonset` | Fluentd DaemonSet for collecting, enriching, and shipping Kubernetes node and container logs. | 5M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/argoexec/live/logo-1798178749612" width="24" height="24" alt=""> | [**Argo executor**](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/argoexec` | Argoexec manages the execution of tasks in workflow pods. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/grafana/live/logo-1798179080778" width="24" height="24" alt=""> | [**Grafana**](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/grafana` | Query, visualize, alert on, and explore your metrics, logs, and traces wherever they are stored. | 5M+ | `FIPS` `STIG` |
|  | [**WordPress**](https://hub.docker.com/hardened-images/catalog/dhi/wordpress?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/wordpress` | Open-source content management system with PHP runtime and extensions | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/valkey/live/logo-1798179594417" width="24" height="24" alt=""> | [**Valkey**](https://hub.docker.com/hardened-images/catalog/dhi/valkey?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/valkey` | Valkey is a high-performance key/value datastore that supports a variety of workloads such as caching, message queues, and can act as a primary database. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/ruby/live/logo-1798179500765" width="24" height="24" alt=""> | [**Ruby**](https://hub.docker.com/hardened-images/catalog/dhi/ruby?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/ruby` | The Ruby programming language | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/composer/live/logo-1798178880616" width="24" height="24" alt=""> | [**Composer**](https://hub.docker.com/hardened-images/catalog/dhi/composer?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/composer` | A dependency manager for PHP | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/dotnet/live/logo-1798178982946" width="24" height="24" alt=""> | [**.NET**](https://hub.docker.com/hardened-images/catalog/dhi/dotnet?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/dotnet` | .NET is the free, open-source, cross-platform framework for building modern apps and powerful cloud services. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/temporalio-server/live/logo-1798179572999" width="24" height="24" alt=""> | [**Temporal Server**](https://hub.docker.com/hardened-images/catalog/dhi/temporalio-server?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/temporalio-server` | Temporal is a durable execution platform that enables developers to build scalable applications without sacrificing productivity or reliability. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aspnetcore/live/logo-1798178751317" width="24" height="24" alt=""> | [**ASP.NET Core**](https://hub.docker.com/hardened-images/catalog/dhi/aspnetcore?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aspnetcore` | ASP.NET Core, an open-source web development framework. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/airflow/live/logo-1798178710814" width="24" height="24" alt=""> | [**Airflow**](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/airflow` | Apache Airflow is a platform created by the community to programmatically author, schedule and monitor workflows. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/traefik/live/logo-1798179582006" width="24" height="24" alt=""> | [**Traefik**](https://hub.docker.com/hardened-images/catalog/dhi/traefik?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/traefik` | Traefik, The Cloud Native Edge Router | 1M+ | `FIPS` `STIG` |

## 🆕 Recently added

| | Name | Type | Description | Pulls | Compliance |
|---|---|---|---|---|---|
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/agent-sandbox-controller/live/logo-1798178706143" width="24" height="24" alt=""> | [**Agent Sandbox Controller**](https://hub.docker.com/hardened-images/catalog/dhi/agent-sandbox-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/agent-sandbox-controller` | Image | The Kubernetes controller that reconciles Sandbox, SandboxClaim, SandboxTemplate and SandboxWarmPool resources for isolated, stateful agent workloads | 1.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/argocd-lovely-plugin/live/logo-1798178747370" width="24" height="24" alt=""> | [**Argo CD Lovely Plugin**](https://hub.docker.com/hardened-images/catalog/dhi/argocd-lovely-plugin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/argocd-lovely-plugin` | Image | The lovely Argo CD config management plugin sidecar, which renders an application directory with any mix of Helm, Kustomize, helmfile and your own pre-processors | 2.3K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-cloudwatchlogs-controller/live/logo-1798178755507" width="24" height="24" alt=""> | [**AWS Controllers for Kubernetes CloudWatch Logs Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-cloudwatchlogs-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-cloudwatchlogs-controller` | Image | Kubernetes controller that manages Amazon CloudWatch Logs log groups, resource policies and log deliveries as custom resources | 1.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/clickhouse-backup/live/logo-1798178849196" width="24" height="24" alt=""> | [**ClickHouse Backup**](https://hub.docker.com/hardened-images/catalog/dhi/clickhouse-backup?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/clickhouse-backup` | Image | A tool for easy ClickHouse backup and restore with support for many cloud and non-cloud storage types. | 1.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/cluster-api-azure-controller/live/logo-1798178875208" width="24" height="24" alt=""> | [**Cluster API Provider Azure**](https://hub.docker.com/hardened-images/catalog/dhi/cluster-api-azure-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/cluster-api-azure-controller` | Image | Controller manager of Cluster API Provider Azure (CAPZ), the Cluster API infrastructure provider that provisions and manages Kubernetes clusters on Microsoft Azure. | 1.3K |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/eraser-manager/live/logo-1798179006564" width="24" height="24" alt=""> | [**Eraser Manager**](https://hub.docker.com/hardened-images/catalog/dhi/eraser-manager?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/eraser-manager` | Image | The Eraser controller manager, a Kubernetes operator that schedules the removal of non-running and vulnerable images from cluster nodes. | 5.3K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/gitlab-certificates/live/logo-1798179050380" width="24" height="24" alt=""> | [**GitLab Certificates**](https://hub.docker.com/hardened-images/catalog/dhi/gitlab-certificates?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/gitlab-certificates` | Image | GitLab Certificates builds the CA trust store for GitLab Cloud Native pods, bundling system and custom CA certificates and removing distrusted ones. | 5.2K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/gitlab-kas/live/logo-1798179052446" width="24" height="24" alt=""> | [**GitLab KAS**](https://hub.docker.com/hardened-images/catalog/dhi/gitlab-kas?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/gitlab-kas` | Image | GitLab KAS (GitLab agent server for Kubernetes) is the GitLab-side component of the GitLab agent for Kubernetes. It holds the agents' connections and proxies Kubernetes API access from GitLab users and CI/CD jobs. | 5.3K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/holmesgpt/live/logo-1798179102415" width="24" height="24" alt=""> | [**HolmesGPT**](https://hub.docker.com/hardened-images/catalog/dhi/holmesgpt?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/holmesgpt` | Image | HolmesGPT is an AI agent for investigating production incidents and alerts, pulling evidence from Kubernetes, observability tools and runbooks to find the root cause. | 2.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/icinga2/live/logo-1798179124833" width="24" height="24" alt=""> | [**Icinga 2**](https://hub.docker.com/hardened-images/catalog/dhi/icinga2?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/icinga2` | Image | Icinga 2 is a monitoring daemon that runs check plugins, sends notifications, and serves a REST API and cluster protocol on port 5665. | 4.9K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubeflow-pipelines-cache-server/live/logo-1798179289723" width="24" height="24" alt=""> | [**Kubeflow Pipelines - Cache Server**](https://hub.docker.com/hardened-images/catalog/dhi/kubeflow-pipelines-cache-server?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubeflow-pipelines-cache-server` | Image | Kubernetes mutating admission webhook that lets Kubeflow Pipelines v1 steps reuse cached results from earlier runs. | 3.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubeflow-pipelines-visualization-server/live/logo-1798179294519" width="24" height="24" alt=""> | [**Kubeflow Pipelines - Visualization Server**](https://hub.docker.com/hardened-images/catalog/dhi/kubeflow-pipelines-visualization-server?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubeflow-pipelines-visualization-server` | Image | The Kubeflow Pipelines Visualization Server renders Python-based visualizations of pipeline run outputs for the Kubeflow Pipelines UI. | 1.5K |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kuberhealthy/live/logo-1798179312453" width="24" height="24" alt=""> | [**Kuberhealthy**](https://hub.docker.com/hardened-images/catalog/dhi/kuberhealthy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kuberhealthy` | Image | Kubernetes operator that runs synthetic health checks as custom resources and reports their results as JSON, Prometheus metrics and a status page. | 3.4K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubernetes-test-infra-commenter/live/logo-1798179317801" width="24" height="24" alt=""> | [**Kubernetes test-infra commenter**](https://hub.docker.com/hardened-images/catalog/dhi/kubernetes-test-infra-commenter?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubernetes-test-infra-commenter` | Image | Kubernetes test-infra robot that searches GitHub issues and pull requests and comments on the matches, run as a one-shot job. | 1.4K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubewatch/live/logo-1798179320495" width="24" height="24" alt=""> | [**Kubewatch**](https://hub.docker.com/hardened-images/catalog/dhi/kubewatch?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubewatch` | Image | A Kubernetes watcher that publishes notifications about changes to cluster resources to Slack, webhooks, and other chat and incident tools | 1.5K | `FIPS` `STIG` |

## ⭐ Special collections

| Collection | Count |
|---|---:|
| ⎈ [Helm charts](categories/helm-charts.md) | 110 |
| 🏛️ [FIPS-compliant](categories/fips-compliant.md) | 778 |
| 🛡️ [STIG-certified](categories/stig-certified.md) | 778 |
| 📚 [Everything, A–Z](categories/all.md) | 996 |

## 🔄 How this list is maintained

This list is generated from the public Docker Hub catalog by [`scripts/update_catalog.py`](scripts/update_catalog.py) and refreshed **daily** by a [GitHub Action](.github/workflows/update-catalog.yml). The raw data lives in [`data/catalog.json`](data/catalog.json).

Categories come straight from Docker Hub, so a repository can appear in more than one category. To regenerate locally:

```bash
python3 scripts/update_catalog.py
```

Found a problem or want a new collection? [Open an issue](../../issues) or send a pull request.

---

<div align="center">

⭐ **Star this repo** if it helped you find a hardened image, and share it with your team.

[Docker Hardened Images Catalog](https://hub.docker.com/hardened-images/catalog?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) · [Documentation](https://docs.docker.com/dhi/)

</div>
