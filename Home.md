<p align="center">
  <img src="images/ManifoldCF-logo.png" alt="Apache ManifoldCF" width="257" height="128">
</p>

# Apache ManifoldCF™ Technical Wiki

[![Apache ManifoldCF Release](https://img.shields.io/badge/Release-2.31-0052CC?logo=apache&logoColor=D22128)](Downloads)
[![Java 25+](https://img.shields.io/badge/Java-25%2B-ED8B00?logo=openjdk&logoColor=white)](https://jdk.java.net/25/)
[![Virtual Threads](https://img.shields.io/badge/Concurrency-Virtual_Threads_(Loom)-43A047?logo=openjdk&logoColor=white)](https://openjdk.org/projects/loom/)
[![Jetty 12.1](https://img.shields.io/badge/Embedded-Jetty_12.1-005C8A)](https://eclipse.dev/jetty/)
[![Spring Boot 4.2](https://img.shields.io/badge/Spring_Boot-4.2_(trunk)-6DB33F?logo=springboot&logoColor=white)](Spring-Boot-and-Modern-Admin-Console)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?logo=apache&logoColor=white)](https://www.apache.org/licenses/LICENSE-2.0)
[![Docker Pulls](https://img.shields.io/docker/pulls/apache/manifoldcf?logo=docker&logoColor=white&color=099CEC)](https://hub.docker.com/r/apache/manifoldcf)
[![JIRA](https://img.shields.io/badge/JIRA-CONNECTORS-0052CC?logo=jira&logoColor=white)](https://issues.apache.org/jira/projects/CONNECTORS)

**Apache ManifoldCF™** is an open-source enterprise content integration framework for crawling, transforming, and indexing content from heterogeneous repositories (SharePoint, CMIS, Amazon S3, Google Drive, Confluence, Jira, File Systems, JDBC, Windows Shares, Web, RSS, and more) into target search engines and data sinks (**Apache Solr**, **Elasticsearch**, **OpenSearch**, **Kafka**, **HDFS**, **MongoDB**), while preserving native document **Access Control Lists (ACLs)** and enforcing source-repository security policies.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Sources["Content Repositories"]
        R1["SharePoint / CMIS / Alfresco"]
        R2["S3 / Google Drive / Dropbox"]
        R3["File System / Web / JDBC / Jira"]
    end

    subgraph MCF["Apache ManifoldCF (Java 25 + Virtual Threads)"]
        Repo["Repository Connectors"] --> Trans["Transformation Pipeline<br/>(Tika, Metadata, Filter, OpenNLP)"]
        Trans --> Out["Output Connectors"]
        Auth["Authority & User Mapping<br/>(AD, LDAP, Native Auth)"] -. "ACLs / Access Tokens" .-> Repo
        Auth -. "UserACLs API" .-> Search
        Notif["Notification Connectors<br/>(Email, Slack, Rocket.Chat)"]
    end

    subgraph Search["Target Indexes & Sinks"]
        S1["Apache Solr"]
        S2["Elasticsearch / OpenSearch"]
        S3["Kafka / HDFS / MongoDB"]
    end

    Sources --> Repo
    Out --> Search
```

---

## Documentation Map

| Area | Wiki Pages |
|---|---|
| **Architecture & Security** | [Concepts & Architecture](Concepts-and-Architecture) · [Document Security Model](Document-Security-Model) · [Security Policy](Security-Policy) · [FAQ](FAQ) |
| **Build, Deploy & Operate** | [How to Build and Deploy](How-to-Build-and-Deploy) · [Spring Boot & Modern Admin Console](Spring-Boot-and-Modern-Admin-Console) · [Docker Images](Docker-Images) · [Performance Tuning](Performance-Tuning) |
| **End-User & Connectors** | [End-User Guide](End-User-Guide) · [Included Connectors](Included-Connectors) · [Repository Connectors](Repository-Connectors) · [Output Connectors](Output-Connectors) · [Transformation Connectors](Transformation-Connectors) · [Authority Connectors](Authority-Connectors) · [User Mapping Connectors](User-Mapping-Connectors) · [Notification Connectors](Notification-Connectors) |
| **APIs & Automation** | [REST API v2 & GitOps](REST-API-v2-and-GitOps) · [Programmatic Operation (REST API v1)](Programmatic-Operation-REST-API-v1) · [Scripting Language](Scripting-Language) |
| **Developer Guides** | [ManifoldCF SDK](ManifoldCF-SDK) · [Developer Resources](Developer-Resources) · [Writing Repository Connectors](Writing-Repository-Connectors) · [Writing Output Connectors](Writing-Output-Connectors) · [Writing Authority Connectors](Writing-Authority-Connectors) · [Writing Mapping Connectors](Writing-Mapping-Connectors) · [Writing Transformation Connectors](Writing-Transformation-Connectors) |
| **Releases & References** | [Downloads](Downloads) · [Verifying Releases](Verifying-Releases) · [Release Documentation & Javadocs](Release-Documentation) · [Books & Presentations](Books-and-Presentations) · [Mailing Lists & Community](Mailing-Lists) · [Who We Are](Who-We-Are) |

---

## Quick Start

### Option 1 — Docker

Classic Jetty image (`latest`):

```bash
docker pull apache/manifoldcf:2.31
docker run -d -p 8345:8345 --name manifoldcf apache/manifoldcf:2.31
```

Open `http://localhost:8345/mcf-crawler-ui` (default credentials: `admin` / `admin` — change immediately before any non-local deployment; see [Security Policy](Security-Policy)).

Spring Boot image (`2.32+`, Modern Admin Console + REST API v2 + Actuator health checks):

```bash
docker pull apache/manifoldcf:2.32-spring-boot
docker run -d -p 8345:8345 --name manifoldcf-spring-boot apache/manifoldcf:2.32-spring-boot
```

Open `http://localhost:8345/ui/`. See [Docker Images](Docker-Images) for tags, configuration, and how to choose a variant.

### Option 2 — Spring Boot 4.2 Executable WAR (`trunk` / `2.32-SNAPSHOT`)

```bash
ant clean build
cd dist/example-spring-boot
./start.sh
```

- **Modern Admin Console:** `http://localhost:8345/ui/`
- **Swagger UI (OpenAPI 3.x):** `http://localhost:8345/mcf-api-service/swagger-ui`
- **Classic Crawler-UI:** `http://localhost:8345/mcf-crawler-ui`

### Option 3 — Classic Single-Process Jetty 12.1 Example

```bash
ant clean build
cd dist/example
java --enable-preview -jar start.jar
```

---

## Platform Overview & Runtime Baseline

| Component | Current Release (`2.31`) | Development (`trunk` / `2.32-SNAPSHOT`) |
|---|---|---|
| **Java Baseline** | Java 25 LTS (`--enable-preview`) | Java 25 LTS (`--enable-preview`) |
| **Concurrency** | Project Loom Virtual Threads (`CrawlerAgent`, `AgentsDaemon`, `UserACLServlet`) | Project Loom Virtual Threads (`spring.threads.virtual.enabled=true`) |
| **Embedded Web Stack** | Jetty 12.1 | Jetty 12.1 + Spring Boot 4.2 executable WAR (Tomcat 11) |
| **Admin UI** | Classic JSP Crawler-UI (`/mcf-crawler-ui`) | Modern Admin Console (`/ui/`) + Classic Crawler-UI (`/mcf-crawler-ui`) |
| **REST APIs** | REST API v1 (`/mcf-api-service/json/*`) + Authority Service (`/UserACLs`) | REST API v2 (`/api/v2/*`, OpenAPI 3, Swagger UI, GitOps YAML/JSON) + v1 + Authority Service |
| **Docker Images** | `apache/manifoldcf:2.31` / `:latest` (classic Jetty) | `apache/manifoldcf:<ver>` (classic Jetty) + `apache/manifoldcf:<ver>-spring-boot` (Spring Boot WAR, `HEALTHCHECK`) |
| **Extension SDK** | [Apache ManifoldCF SDK 1.0.2](https://github.com/apache/manifoldcf-sdk/releases) | [Apache ManifoldCF SDK](https://github.com/apache/manifoldcf-sdk) |

### Third-Party Connector Dependencies

Some connectors interface with proprietary or externally licensed repositories. Under ASF guidelines, connector source is distributed via clean-room implementations, conditional compilation, or build stubs where third-party client libraries must be supplied at build time. See [How to Build and Deploy](How-to-Build-and-Deploy) and [Included Connectors](Included-Connectors) for build prerequisites.

---

## Recent Release Summary

- **`2.32-SNAPSHOT` (`trunk`):** Spring Boot 4.2 executable WAR, Modern Admin Console (`/ui/`), REST API v2 (`/api/v2/*`) with OpenAPI 3 / Swagger UI & Configuration-as-Code GitOps, dynamic connector UI bridge, Selenium `4.54.0` browser E2E suite, and a second official Docker image variant (`apache/manifoldcf:<ver>-spring-boot`) validated in CI — see [Docker Images](Docker-Images).
- **`2.31` (2026-07-30):** Core Modernization ([CONNECTORS-1784](https://issues.apache.org/jira/browse/CONNECTORS-1784)) — Java 25 LTS, Project Loom Virtual Threads, embedded Jetty 12.1, ~88K lines of unmaintained legacy connectors removed, Log4j/SLF4J startup cleanup, and automated Docker integration test suite.
- **`2.30` (2026-04-11):** Java 25 upgrade ([CONNECTORS-1779](https://issues.apache.org/jira/browse/CONNECTORS-1779)), `RepriorizationTracker` NPE fix ([CONNECTORS-1720](https://issues.apache.org/jira/browse/CONNECTORS-1720)), duplicate pipeline connector UI fix ([CONNECTORS-1773](https://issues.apache.org/jira/browse/CONNECTORS-1773)), MariaDB/MySQL rollback fix ([CONNECTORS-1781](https://issues.apache.org/jira/browse/CONNECTORS-1781)), and Maven/Ant dependency alignment ([CONNECTORS-1718](https://issues.apache.org/jira/browse/CONNECTORS-1718)).
- **`2.28` (2025-01-15):** Solr 9 Ingester connector ([CONNECTORS-1752](https://issues.apache.org/jira/browse/CONNECTORS-1752)), Google Drive API upgrade ([CONNECTORS-1758](https://issues.apache.org/jira/browse/CONNECTORS-1758)), JSON Generic Authority connector ([CONNECTORS-1759](https://issues.apache.org/jira/browse/CONNECTORS-1759)), Active Directory Groups management ([CONNECTORS-1761](https://issues.apache.org/jira/browse/CONNECTORS-1761)), PostgreSQL JDBC driver upgrade ([CONNECTORS-1763](https://issues.apache.org/jira/browse/CONNECTORS-1763)).
- **`2.27` (2024-09-26):** Official Docker images ([CONNECTORS-1492](https://issues.apache.org/jira/browse/CONNECTORS-1492)), ManifoldCF SDK ([CONNECTORS-1706](https://issues.apache.org/jira/browse/CONNECTORS-1706)), GitHub Actions CI & release workflows ([CONNECTORS-1744](https://issues.apache.org/jira/browse/CONNECTORS-1744), [CONNECTORS-1754](https://issues.apache.org/jira/browse/CONNECTORS-1754)).

For archive downloads and checksums across all releases, see [Downloads](Downloads) and [Verifying Releases](Verifying-Releases).
