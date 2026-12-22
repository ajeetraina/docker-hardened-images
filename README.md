<div align="center">

# 🛡️ Awesome Docker Hardened Images

**A categorized, searchable index of every [Docker Hardened Image](https://hub.docker.com/hardened-images/catalog?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) on Docker Hub.**

Minimal, near-zero-CVE, distroless-style images with SBOMs, provenance, and signed attestations. Free to use, Apache 2.0.

![Repositories](https://img.shields.io/badge/repositories-963-2496ED?logo=docker&logoColor=white)
![Images](https://img.shields.io/badge/images-851-2496ED?logo=docker&logoColor=white)
![Helm charts](https://img.shields.io/badge/helm%20charts-109-0F1689?logo=helm&logoColor=white)
![FIPS](https://img.shields.io/badge/FIPS-748-success)
![STIG](https://img.shields.io/badge/STIG-748-success)
![Updated](https://img.shields.io/badge/updated-2026--12--22-informational)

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
| 🛠️ [**Developer tools**](categories/developer-tools.md) | 209 | 187 | 22 | [DHI Build](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PHP](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [kubectl](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🚀 [**Integration & delivery**](categories/integration-delivery.md) | 184 | 169 | 15 | [Argo executor](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Argo CD Helm Chart](https://hub.docker.com/hardened-images/catalog/dhi/argocd-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Airflow](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📈 [**Monitoring & observability**](categories/monitoring-observability.md) | 183 | 145 | 38 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Grafana](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🗄️ [**Databases & storage**](categories/databases-storage.md) | 176 | 156 | 20 | [PostgreSQL](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Redis](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🔐 [**Security**](categories/security.md) | 142 | 123 | 19 | [Cert-Manager Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [External Secrets Operator Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [cert-manager-acmesolver](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-acmesolver?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🌐 [**Networking**](categories/networking.md) | 123 | 104 | 19 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [HAProxy](https://hub.docker.com/hardened-images/catalog/dhi/haproxy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [ExternalDNS](https://hub.docker.com/hardened-images/catalog/dhi/external-dns?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🤖 [**Machine learning & AI**](categories/machine-learning-ai.md) | 75 | 74 | 1 | [Langfuse](https://hub.docker.com/hardened-images/catalog/dhi/langfuse?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PyTorch](https://hub.docker.com/hardened-images/catalog/dhi/pytorch?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Langfuse Worker](https://hub.docker.com/hardened-images/catalog/dhi/langfuse-worker?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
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
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/python/live/logo-1797920227089" width="24" height="24" alt=""> | [**Python**](https://hub.docker.com/hardened-images/catalog/dhi/python?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/python` | Python is an interpreted, interactive, object-oriented, open-source programming language. | 50M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/node/live/logo-1797920121162" width="24" height="24" alt=""> | [**Node.js**](https://hub.docker.com/hardened-images/catalog/dhi/node?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/node` | Node.js is a JavaScript-based platform for server-side and networking applications. | 50M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/build/live/logo-1797919583784" width="24" height="24" alt=""> | [**DHI Build**](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/build` | Buildkit frontend for building Docker Hardened Images | 10M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/tomcat/live/logo-1797920348450" width="24" height="24" alt=""> | [**Tomcat**](https://hub.docker.com/hardened-images/catalog/dhi/tomcat?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/tomcat` | Apache Tomcat is an open source implementation of the Java Servlet and JavaServer Pages technologies | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/eclipse-temurin/live/logo-1797919750325" width="24" height="24" alt=""> | [**Eclipse Temurin**](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-temurin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/eclipse-temurin` | The Eclipse Temurin project provides code and processes that support the building of runtime binaries and associated technologies that are high performance, enterprise-caliber, cross-platform, open-source licensed, and Java SE TCK-tested for general use across the Java ecosystem. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/envoy/live/logo-1797919756339" width="24" height="24" alt=""> | [**Envoy**](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/envoy` | Envoy is a high-performance L7 proxy and communication bus that enables observability, advanced load balancing, and service mesh capabilities across modern cloud-native architectures. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/postgres/live/logo-1797920205438" width="24" height="24" alt=""> | [**PostgreSQL**](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/postgres` | The PostgreSQL object-relational database system provides reliability and data integrity. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/nginx/live/logo-1797920108038" width="24" height="24" alt=""> | [**Nginx**](https://hub.docker.com/hardened-images/catalog/dhi/nginx?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/nginx` | nginx ("engine x") is an HTTP web server, reverse proxy, content cache, load balancer, TCP/UDP proxy server, and mail proxy server. | 10M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/golang/live/logo-1797919815399" width="24" height="24" alt=""> | [**Go (golang)**](https://hub.docker.com/hardened-images/catalog/dhi/golang?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/golang` | Go (golang) is a general purpose, higher-level, imperative programming language. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/amazoncorretto/live/logo-1797919511843" width="24" height="24" alt=""> | [**Amazon Corretto**](https://hub.docker.com/hardened-images/catalog/dhi/amazoncorretto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/amazoncorretto` | The Amazon Corretto OpenJDK. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/php/live/logo-1797920185222" width="24" height="24" alt=""> | [**PHP**](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/php` | A popular general-purpose scripting language that is especially suited to web development. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubectl/live/logo-1797919980853" width="24" height="24" alt=""> | [**kubectl**](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubectl` | Kubernetes provides a command line tool for communicating with a Kubernetes cluster's control plane, using the Kubernetes API. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/redis/live/logo-1797920235545" width="24" height="24" alt=""> | [**Redis**](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/redis` | Redis is the world's fastest data platform for caching, vector search, and NoSQL databases. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/fluentd-kubernetes-daemonset/live/logo-1797919771263" width="24" height="24" alt=""> | [**Fluentd Kubernetes Daemonset**](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/fluentd-kubernetes-daemonset` | Fluentd DaemonSet for collecting, enriching, and shipping Kubernetes node and container logs. | 5M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/argoexec/live/logo-1797919526760" width="24" height="24" alt=""> | [**Argo executor**](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/argoexec` | Argoexec manages the execution of tasks in workflow pods. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/grafana/live/logo-1797919818972" width="24" height="24" alt=""> | [**Grafana**](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/grafana` | Query, visualize, alert on, and explore your metrics, logs, and traces wherever they are stored. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/wordpress/live/logo-1797920409974" width="24" height="24" alt=""> | [**WordPress**](https://hub.docker.com/hardened-images/catalog/dhi/wordpress?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/wordpress` | Open-source content management system with PHP runtime and extensions | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/valkey/live/logo-1797920360019" width="24" height="24" alt=""> | [**Valkey**](https://hub.docker.com/hardened-images/catalog/dhi/valkey?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/valkey` | Valkey is a high-performance key/value datastore that supports a variety of workloads such as caching, message queues, and can act as a primary database. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/ruby/live/logo-1797920248010" width="24" height="24" alt=""> | [**Ruby**](https://hub.docker.com/hardened-images/catalog/dhi/ruby?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/ruby` | The Ruby programming language | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/composer/live/logo-1797919671402" width="24" height="24" alt=""> | [**Composer**](https://hub.docker.com/hardened-images/catalog/dhi/composer?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/composer` | A dependency manager for PHP | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/dotnet/live/logo-1797919739577" width="24" height="24" alt=""> | [**.NET**](https://hub.docker.com/hardened-images/catalog/dhi/dotnet?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/dotnet` | .NET is the free, open-source, cross-platform framework for building modern apps and powerful cloud services. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/temporalio-server/live/logo-1797920337013" width="24" height="24" alt=""> | [**Temporal Server**](https://hub.docker.com/hardened-images/catalog/dhi/temporalio-server?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/temporalio-server` | Temporal is a durable execution platform that enables developers to build scalable applications without sacrificing productivity or reliability. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aspnetcore/live/logo-1797919529109" width="24" height="24" alt=""> | [**ASP.NET Core**](https://hub.docker.com/hardened-images/catalog/dhi/aspnetcore?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aspnetcore` | ASP.NET Core, an open-source web development framework. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/airflow/live/logo-1797919504681" width="24" height="24" alt=""> | [**Airflow**](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/airflow` | Apache Airflow is a platform created by the community to programmatically author, schedule and monitor workflows. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/traefik/live/logo-1797920349306" width="24" height="24" alt=""> | [**Traefik**](https://hub.docker.com/hardened-images/catalog/dhi/traefik?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/traefik` | Traefik, The Cloud Native Edge Router | 1M+ | `FIPS` `STIG` |

## 🆕 Recently added

| | Name | Type | Description | Pulls | Compliance |
|---|---|---|---|---|---|
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/cluster-manager-chart/live/logo-1797920475629" width="24" height="24" alt=""> | [**OCM Cluster Manager Helm chart**](https://hub.docker.com/hardened-images/catalog/dhi/cluster-manager-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/cluster-manager-chart` | Helm chart | Deploys the Open Cluster Management hub and its registration, work, placement, and add-on controllers. | 95 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/k8s-mig-manager/live/logo-1797919884727" width="24" height="24" alt=""> | [**K8s MIG Manager**](https://hub.docker.com/hardened-images/catalog/dhi/k8s-mig-manager?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/k8s-mig-manager` | Image | NVIDIA GPU Operator component that applies Multi-Instance GPU (MIG) partition layouts to the GPUs of a Kubernetes node when its mig.config label changes | 293 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/keel-chart/live/logo-1797920524340" width="24" height="24" alt=""> | [**Keel Helm chart**](https://hub.docker.com/hardened-images/catalog/dhi/keel-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/keel-chart` | Helm chart | Deploy Keel to automate Kubernetes workload and Helm release image updates. | 95 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/keto/live/logo-1797919919806" width="24" height="24" alt=""> | [**Ory Keto**](https://hub.docker.com/hardened-images/catalog/dhi/keto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/keto` | Image | Permission server that implements Google's Zanzibar authorization model and answers permission checks over REST and gRPC. | 1.2K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/logging-operator-chart/live/logo-1797920557432" width="24" height="24" alt=""> | [**Logging Operator Helm chart**](https://hub.docker.com/hardened-images/catalog/dhi/logging-operator-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/logging-operator-chart` | Helm chart | Installs the hardened Logging Operator controller and its Kubernetes API definitions. | 119 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/nginx-ingress-controller/live/logo-1797920118211" width="24" height="24" alt=""> | [**Ingress NGINX Controller**](https://hub.docker.com/hardened-images/catalog/dhi/nginx-ingress-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/nginx-ingress-controller` | Image | Kubernetes ingress controller using NGINX and Lua as a reverse proxy and load balancer | 578 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/prometheus-yet-another-cloudwatch-exporter-chart/live/logo-1797920584860" width="24" height="24" alt=""> | [**Prometheus Yet Another CloudWatch Exporter Helm chart**](https://hub.docker.com/hardened-images/catalog/dhi/prometheus-yet-another-cloudwatch-exporter-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/prometheus-yet-another-cloudwatch-exporter-chart` | Helm chart | Discover AWS resources by tag and export their CloudWatch metrics to Prometheus. | 124 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/sandbox-device-plugin/live/logo-1797920257861" width="24" height="24" alt=""> | [**NVIDIA Sandbox Device Plugin**](https://hub.docker.com/hardened-images/catalog/dhi/sandbox-device-plugin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/sandbox-device-plugin` | Image | Kubernetes device plugin that advertises VFIO-bound NVIDIA GPUs and NVSwitches for passthrough into Kata sandboxes, writes CDI specs, and can launch GPU Feature Discovery inside the sandbox. | 665 | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/seaweedfs-chart/live/logo-1797920596016" width="24" height="24" alt=""> | [**SeaweedFS Helm chart**](https://hub.docker.com/hardened-images/catalog/dhi/seaweedfs-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/seaweedfs-chart` | Helm chart | Distributed SeaweedFS storage with an S3-compatible gateway. | 123 |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/vgpu-device-manager/live/logo-1797920376637" width="24" height="24" alt=""> | [**NVIDIA vGPU Device Manager**](https://hub.docker.com/hardened-images/catalog/dhi/vgpu-device-manager?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/vgpu-device-manager` | Image | NVIDIA GPU Operator component that applies the vGPU device configuration selected by a node label on Kubernetes GPU nodes | 653 | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-lambda-controller/live/logo-1797919538822" width="24" height="24" alt=""> | [**ACK Lambda Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-lambda-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-lambda-controller` | Image | AWS Controllers for Kubernetes (ACK) controller that manages AWS Lambda resources, such as functions, aliases, versions, layers, event source mappings, function URLs and code signing configs, as Kubernetes custom resources. | 4.6K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-route53resolver-controller/live/logo-1797919540641" width="24" height="24" alt=""> | [**AWS Controllers for Kubernetes Route 53 Resolver Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-route53resolver-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-route53resolver-controller` | Image | Kubernetes controller that manages Amazon Route 53 Resolver endpoints, rules, rule associations and query logging as custom resources | 4.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-s3-controller/live/logo-1797919541263" width="24" height="24" alt=""> | [**ACK S3 Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-s3-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-s3-controller` | Image | AWS Controllers for Kubernetes (ACK) controller that manages Amazon S3 buckets as Kubernetes custom resources. | 4.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/azure-functions-powershell/live/logo-1797919565101" width="24" height="24" alt=""> | [**Azure Functions (PowerShell)**](https://hub.docker.com/hardened-images/catalog/dhi/azure-functions-powershell?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/azure-functions-powershell` | Image | Azure Functions is a serverless solution that allows you to build robust apps while using less code, and with less infrastructure and lower costs. | 982 | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/azurefile-csi/live/logo-1797919575190" width="24" height="24" alt=""> | [**Azure File CSI Driver**](https://hub.docker.com/hardened-images/catalog/dhi/azurefile-csi?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/azurefile-csi` | Image | Container Storage Interface (CSI) driver for Azure Files. Provisions and mounts Azure file shares over SMB and NFS for Kubernetes workloads, as the CSI controller and node plugin. | 10K+ | `FIPS` `STIG` |

## ⭐ Special collections

| Collection | Count |
|---|---:|
| ⎈ [Helm charts](categories/helm-charts.md) | 109 |
| 🏛️ [FIPS-compliant](categories/fips-compliant.md) | 748 |
| 🛡️ [STIG-certified](categories/stig-certified.md) | 748 |
| 📚 [Everything, A–Z](categories/all.md) | 963 |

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
