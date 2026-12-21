<div align="center">

# 🛡️ Awesome Docker Hardened Images

**A categorized, searchable index of every [Docker Hardened Image](https://hub.docker.com/hardened-images/catalog?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) on Docker Hub.**

Minimal, near-zero-CVE, distroless-style images with SBOMs, provenance, and signed attestations. Free to use, Apache 2.0.

![Repositories](https://img.shields.io/badge/repositories-953-2496ED?logo=docker&logoColor=white)
![Images](https://img.shields.io/badge/images-846-2496ED?logo=docker&logoColor=white)
![Helm charts](https://img.shields.io/badge/helm%20charts-104-0F1689?logo=helm&logoColor=white)
![FIPS](https://img.shields.io/badge/FIPS-741-success)
![STIG](https://img.shields.io/badge/STIG-741-success)
![Updated](https://img.shields.io/badge/updated-2026--12--21-informational)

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
| 🛠️ [**Developer tools**](categories/developer-tools.md) | 208 | 187 | 21 | [DHI Build](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PHP](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [kubectl](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🚀 [**Integration & delivery**](categories/integration-delivery.md) | 183 | 169 | 14 | [Argo executor](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Argo CD Helm Chart](https://hub.docker.com/hardened-images/catalog/dhi/argocd-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Airflow](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📈 [**Monitoring & observability**](categories/monitoring-observability.md) | 181 | 145 | 36 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Grafana](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🗄️ [**Databases & storage**](categories/databases-storage.md) | 175 | 156 | 19 | [PostgreSQL](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Redis](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Fluentd Kubernetes Daemonset](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🔐 [**Security**](categories/security.md) | 141 | 122 | 19 | [Cert-Manager Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [External Secrets Operator Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [cert-manager-acmesolver](https://hub.docker.com/hardened-images/catalog/dhi/cert-manager-acmesolver?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🌐 [**Networking**](categories/networking.md) | 122 | 103 | 19 | [Envoy](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [HAProxy](https://hub.docker.com/hardened-images/catalog/dhi/haproxy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [ExternalDNS](https://hub.docker.com/hardened-images/catalog/dhi/external-dns?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🤖 [**Machine learning & AI**](categories/machine-learning-ai.md) | 72 | 71 | 1 | [Langfuse](https://hub.docker.com/hardened-images/catalog/dhi/langfuse?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [PyTorch](https://hub.docker.com/hardened-images/catalog/dhi/pytorch?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Langfuse Worker](https://hub.docker.com/hardened-images/catalog/dhi/langfuse-worker?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 💻 [**Languages & frameworks**](categories/languages-frameworks.md) | 35 | 35 | 0 | [Python](https://hub.docker.com/hardened-images/catalog/dhi/python?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Node.js](https://hub.docker.com/hardened-images/catalog/dhi/node?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Eclipse Temurin](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-temurin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📨 [**Message queues**](categories/message-queues.md) | 21 | 17 | 4 | [Redis](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Valkey](https://hub.docker.com/hardened-images/catalog/dhi/valkey?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Kafka](https://hub.docker.com/hardened-images/catalog/dhi/kafka?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🖥️ [**Web servers**](categories/web-servers.md) | 20 | 19 | 1 | [Tomcat](https://hub.docker.com/hardened-images/catalog/dhi/tomcat?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Nginx](https://hub.docker.com/hardened-images/catalog/dhi/nginx?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Traefik](https://hub.docker.com/hardened-images/catalog/dhi/traefik?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📊 [**Data science**](categories/data-science.md) | 17 | 16 | 1 | [Airflow](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [DataHub Ingestion](https://hub.docker.com/hardened-images/catalog/dhi/datahub-ingestion?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Apache Druid](https://hub.docker.com/hardened-images/catalog/dhi/druid?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🔌 [**API management**](categories/api-management.md) | 16 | 13 | 3 | [External Secrets Operator Helm chart](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets-chart?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [External Secrets Operator](https://hub.docker.com/hardened-images/catalog/dhi/external-secrets?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Vault](https://hub.docker.com/hardened-images/catalog/dhi/vault?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📝 [**Content management system**](categories/content-management-system.md) | 7 | 7 | 0 | [WordPress](https://hub.docker.com/hardened-images/catalog/dhi/wordpress?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [MediaWiki](https://hub.docker.com/hardened-images/catalog/dhi/mediawiki?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Nextcloud](https://hub.docker.com/hardened-images/catalog/dhi/nextcloud?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 🐧 [**Operating systems**](categories/operating-systems.md) | 4 | 4 | 0 | [Virt Export Proxy](https://hub.docker.com/hardened-images/catalog/dhi/virt-exportproxy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Virt Export Server](https://hub.docker.com/hardened-images/catalog/dhi/virt-exportserver?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [kubernetes-pause](https://hub.docker.com/hardened-images/catalog/dhi/kubernetes-pause?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📉 [**Web analytics**](categories/web-analytics.md) | 3 | 3 | 0 | [Matomo](https://hub.docker.com/hardened-images/catalog/dhi/matomo?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Apache Superset](https://hub.docker.com/hardened-images/catalog/dhi/superset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog), [Metabase](https://hub.docker.com/hardened-images/catalog/dhi/metabase?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |
| 📡 [**Internet of things**](categories/internet-of-things.md) | 1 | 1 | 0 | [Eclipse Mosquitto](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-mosquitto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog) |

## 🔥 Most popular images

| | Name | Description | Pulls | Compliance |
|---|---|---|---|---|
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/python/live/logo-1797833658695" width="24" height="24" alt=""> | [**Python**](https://hub.docker.com/hardened-images/catalog/dhi/python?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/python` | Python is an interpreted, interactive, object-oriented, open-source programming language. | 50M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/node/live/logo-1797833597953" width="24" height="24" alt=""> | [**Node.js**](https://hub.docker.com/hardened-images/catalog/dhi/node?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/node` | Node.js is a JavaScript-based platform for server-side and networking applications. | 10M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/build/live/logo-1797833278374" width="24" height="24" alt=""> | [**DHI Build**](https://hub.docker.com/hardened-images/catalog/dhi/build?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/build` | Buildkit frontend for building Docker Hardened Images | 10M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/tomcat/live/logo-1797833725102" width="24" height="24" alt=""> | [**Tomcat**](https://hub.docker.com/hardened-images/catalog/dhi/tomcat?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/tomcat` | Apache Tomcat is an open source implementation of the Java Servlet and JavaServer Pages technologies | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/eclipse-temurin/live/logo-1797833374875" width="24" height="24" alt=""> | [**Eclipse Temurin**](https://hub.docker.com/hardened-images/catalog/dhi/eclipse-temurin?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/eclipse-temurin` | The Eclipse Temurin project provides code and processes that support the building of runtime binaries and associated technologies that are high performance, enterprise-caliber, cross-platform, open-source licensed, and Java SE TCK-tested for general use across the Java ecosystem. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/envoy/live/logo-1797833377322" width="24" height="24" alt=""> | [**Envoy**](https://hub.docker.com/hardened-images/catalog/dhi/envoy?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/envoy` | Envoy is a high-performance L7 proxy and communication bus that enables observability, advanced load balancing, and service mesh capabilities across modern cloud-native architectures. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/postgres/live/logo-1797833644848" width="24" height="24" alt=""> | [**PostgreSQL**](https://hub.docker.com/hardened-images/catalog/dhi/postgres?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/postgres` | The PostgreSQL object-relational database system provides reliability and data integrity. | 10M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/nginx/live/logo-1797833594209" width="24" height="24" alt=""> | [**Nginx**](https://hub.docker.com/hardened-images/catalog/dhi/nginx?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/nginx` | nginx ("engine x") is an HTTP web server, reverse proxy, content cache, load balancer, TCP/UDP proxy server, and mail proxy server. | 10M+ | `FIPS` `STIG` `ELS` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/golang/live/logo-1797833423314" width="24" height="24" alt=""> | [**Go (golang)**](https://hub.docker.com/hardened-images/catalog/dhi/golang?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/golang` | Go (golang) is a general purpose, higher-level, imperative programming language. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/amazoncorretto/live/logo-1797833224855" width="24" height="24" alt=""> | [**Amazon Corretto**](https://hub.docker.com/hardened-images/catalog/dhi/amazoncorretto?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/amazoncorretto` | The Amazon Corretto OpenJDK. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/php/live/logo-1797833637217" width="24" height="24" alt=""> | [**PHP**](https://hub.docker.com/hardened-images/catalog/dhi/php?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/php` | A popular general-purpose scripting language that is especially suited to web development. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubectl/live/logo-1797833522685" width="24" height="24" alt=""> | [**kubectl**](https://hub.docker.com/hardened-images/catalog/dhi/kubectl?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubectl` | Kubernetes provides a command line tool for communicating with a Kubernetes cluster's control plane, using the Kubernetes API. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/redis/live/logo-1797833666223" width="24" height="24" alt=""> | [**Redis**](https://hub.docker.com/hardened-images/catalog/dhi/redis?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/redis` | Redis is the world's fastest data platform for caching, vector search, and NoSQL databases. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/fluentd-kubernetes-daemonset/live/logo-1797833390750" width="24" height="24" alt=""> | [**Fluentd Kubernetes Daemonset**](https://hub.docker.com/hardened-images/catalog/dhi/fluentd-kubernetes-daemonset?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/fluentd-kubernetes-daemonset` | Fluentd DaemonSet for collecting, enriching, and shipping Kubernetes node and container logs. | 5M+ |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/argoexec/live/logo-1797833239845" width="24" height="24" alt=""> | [**Argo executor**](https://hub.docker.com/hardened-images/catalog/dhi/argoexec?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/argoexec` | Argoexec manages the execution of tasks in workflow pods. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/grafana/live/logo-1797833426507" width="24" height="24" alt=""> | [**Grafana**](https://hub.docker.com/hardened-images/catalog/dhi/grafana?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/grafana` | Query, visualize, alert on, and explore your metrics, logs, and traces wherever they are stored. | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/wordpress/live/logo-1797833763646" width="24" height="24" alt=""> | [**WordPress**](https://hub.docker.com/hardened-images/catalog/dhi/wordpress?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/wordpress` | Open-source content management system with PHP runtime and extensions | 5M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/valkey/live/logo-1797833733214" width="24" height="24" alt=""> | [**Valkey**](https://hub.docker.com/hardened-images/catalog/dhi/valkey?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/valkey` | Valkey is a high-performance key/value datastore that supports a variety of workloads such as caching, message queues, and can act as a primary database. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/ruby/live/logo-1797833674811" width="24" height="24" alt=""> | [**Ruby**](https://hub.docker.com/hardened-images/catalog/dhi/ruby?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/ruby` | The Ruby programming language | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/composer/live/logo-1797833327412" width="24" height="24" alt=""> | [**Composer**](https://hub.docker.com/hardened-images/catalog/dhi/composer?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/composer` | A dependency manager for PHP | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/dotnet/live/logo-1797833368253" width="24" height="24" alt=""> | [**.NET**](https://hub.docker.com/hardened-images/catalog/dhi/dotnet?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/dotnet` | .NET is the free, open-source, cross-platform framework for building modern apps and powerful cloud services. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/temporalio-server/live/logo-1797833717901" width="24" height="24" alt=""> | [**Temporal Server**](https://hub.docker.com/hardened-images/catalog/dhi/temporalio-server?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/temporalio-server` | Temporal is a durable execution platform that enables developers to build scalable applications without sacrificing productivity or reliability. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aspnetcore/live/logo-1797833241729" width="24" height="24" alt=""> | [**ASP.NET Core**](https://hub.docker.com/hardened-images/catalog/dhi/aspnetcore?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aspnetcore` | ASP.NET Core, an open-source web development framework. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/airflow/live/logo-1797833216734" width="24" height="24" alt=""> | [**Airflow**](https://hub.docker.com/hardened-images/catalog/dhi/airflow?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/airflow` | Apache Airflow is a platform created by the community to programmatically author, schedule and monitor workflows. | 1M+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/traefik/live/logo-1797833725814" width="24" height="24" alt=""> | [**Traefik**](https://hub.docker.com/hardened-images/catalog/dhi/traefik?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/traefik` | Traefik, The Cloud Native Edge Router | 1M+ | `FIPS` `STIG` |

## 🆕 Recently added

| | Name | Type | Description | Pulls | Compliance |
|---|---|---|---|---|---|
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-lambda-controller/live/logo-1797833249081" width="24" height="24" alt=""> | [**ACK Lambda Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-lambda-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-lambda-controller` | Image | AWS Controllers for Kubernetes (ACK) controller that manages AWS Lambda resources, such as functions, aliases, versions, layers, event source mappings, function URLs and code signing configs, as Kubernetes custom resources. | 3.6K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-route53resolver-controller/live/logo-1797833251259" width="24" height="24" alt=""> | [**AWS Controllers for Kubernetes Route 53 Resolver Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-route53resolver-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-route53resolver-controller` | Image | Kubernetes controller that manages Amazon Route 53 Resolver endpoints, rules, rule associations and query logging as custom resources | 3.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/aws-controllers-k8s-s3-controller/live/logo-1797833251852" width="24" height="24" alt=""> | [**ACK S3 Controller**](https://hub.docker.com/hardened-images/catalog/dhi/aws-controllers-k8s-s3-controller?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/aws-controllers-k8s-s3-controller` | Image | AWS Controllers for Kubernetes (ACK) controller that manages Amazon S3 buckets as Kubernetes custom resources. | 3.6K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/azure-functions-powershell/live/logo-1797833267420" width="24" height="24" alt=""> | [**Azure Functions (PowerShell)**](https://hub.docker.com/hardened-images/catalog/dhi/azure-functions-powershell?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/azure-functions-powershell` | Image | Azure Functions is a serverless solution that allows you to build robust apps while using less code, and with less infrastructure and lower costs. | 634 | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/azurefile-csi/live/logo-1797833273150" width="24" height="24" alt=""> | [**Azure File CSI Driver**](https://hub.docker.com/hardened-images/catalog/dhi/azurefile-csi?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/azurefile-csi` | Image | Container Storage Interface (CSI) driver for Azure Files. Provisions and mounts Azure file shares over SMB and NFS for Kubernetes workloads, as the CSI controller and node plugin. | 7.9K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/chaos-mesh/live/logo-1797833306999" width="24" height="24" alt=""> | [**Chaos Mesh**](https://hub.docker.com/hardened-images/catalog/dhi/chaos-mesh?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/chaos-mesh` | Image | Chaos Mesh controller manager, the Kubernetes operator and admission webhooks that run chaos experiments such as pod, network and stress faults declared as custom resources. | 4.1K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/cloudwatch-exporter/live/logo-1797833323063" width="24" height="24" alt=""> | [**Prometheus CloudWatch Exporter**](https://hub.docker.com/hardened-images/catalog/dhi/cloudwatch-exporter?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/cloudwatch-exporter` | Image | The Prometheus CloudWatch Exporter exposes Amazon CloudWatch metrics in the Prometheus format. | 1.1K |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/datahub-ai-service/live/logo-1797833354722" width="24" height="24" alt=""> | [**DataHub AI Service**](https://hub.docker.com/hardened-images/catalog/dhi/datahub-ai-service?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/datahub-ai-service` | Image | Serves DataHub's MCP tools over streamable HTTP so AI agents can search and manage metadata in a DataHub instance, acting as each caller with their own token when DataHub authentication is on. | 1.3K |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/hcp-terraform-operator/live/logo-1797833440138" width="24" height="24" alt=""> | [**HCP Terraform Operator**](https://hub.docker.com/hardened-images/catalog/dhi/hcp-terraform-operator?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/hcp-terraform-operator` | Image | Kubernetes operator that manages HCP Terraform and Terraform Enterprise agent pools, modules, projects and workspaces as custom resources | 3.7K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/imagemagick/live/logo-1797833452464" width="24" height="24" alt=""> | [**ImageMagick**](https://hub.docker.com/hardened-images/catalog/dhi/imagemagick?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/imagemagick` | Image | ImageMagick is a suite for creating, converting and editing raster images. This image runs the magick command-line tool. | 1.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kai-scheduler-scalingpod/live/logo-1797833492110" width="24" height="24" alt=""> | [**KAI Scheduler Scaling Pod**](https://hub.docker.com/hardened-images/catalog/dhi/kai-scheduler-scalingpod?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kai-scheduler-scalingpod` | Image | Placeholder pod image that KAI Scheduler's Node Scale Adjuster runs to hold a GPU request so the cluster autoscaler adds nodes for pending fractional-GPU workloads. | 10K+ | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kserve-models-web-app/live/logo-1797833513468" width="24" height="24" alt=""> | [**KServe Models Web App**](https://hub.docker.com/hardened-images/catalog/dhi/kserve-models-web-app?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kserve-models-web-app` | Image | Web app and API for creating, inspecting and deleting KServe InferenceServices and InferenceGraphs in Kubernetes namespaces. | 2.4K |  |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubeflow-jupyter-web-app/live/logo-1797833525461" width="24" height="24" alt=""> | [**Kubeflow Jupyter Web App**](https://hub.docker.com/hardened-images/catalog/dhi/kubeflow-jupyter-web-app?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubeflow-jupyter-web-app` | Image | Web UI and REST backend for creating, listing and deleting Kubeflow Notebook servers in a user's namespace. | 4.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/kubernetes-dynamic-reclaimable-pvc-controllers/live/logo-1797833539756" width="24" height="24" alt=""> | [**Kubernetes Dynamic Reclaimable PVC Controllers**](https://hub.docker.com/hardened-images/catalog/dhi/kubernetes-dynamic-reclaimable-pvc-controllers?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/kubernetes-dynamic-reclaimable-pvc-controllers` | Image | Kubernetes controllers that make released Retain PersistentVolumes Available again and provision PersistentVolumeClaims from pod annotations. | 3.5K | `FIPS` `STIG` |
| <img src="https://djeqr6to3dedg.cloudfront.net/repo-logos/dhi/local-volume-node-cleanup/live/logo-1797833561147" width="24" height="24" alt=""> | [**Local Volume Node Cleanup Controller**](https://hub.docker.com/hardened-images/catalog/dhi/local-volume-node-cleanup?utm_source=github&utm_medium=referral&utm_campaign=dhi-catalog)<br>`dhi/local-volume-node-cleanup` | Image | Kubernetes controller that deletes local PersistentVolumes and their claims when the node that held them is removed from the cluster. | 1.7K | `FIPS` `STIG` |

## ⭐ Special collections

| Collection | Count |
|---|---:|
| ⎈ [Helm charts](categories/helm-charts.md) | 104 |
| 🏛️ [FIPS-compliant](categories/fips-compliant.md) | 741 |
| 🛡️ [STIG-certified](categories/stig-certified.md) | 741 |
| 📚 [Everything, A–Z](categories/all.md) | 953 |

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
