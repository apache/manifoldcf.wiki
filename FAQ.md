# Frequently Asked Questions (FAQ)

## End-user Questions

Currently empty - send your questions to user@manifoldcf.apache.org.

## Developer/Integrator Questions

Your questions/answers are currently located in the wiki, [here](https://cwiki.apache.org/confluence/display/CONNECTORS/FAQ).

## Modern Release FAQ (2.31 & 2.32-SNAPSHOT)

### What Java version does Apache ManifoldCF require?

Apache ManifoldCF 2.31+ requires **Java 25 (LTS) or higher** to leverage Project Loom Virtual Threads, modern TLS defaults, and Jetty 12.1 / Spring Boot 4.2.

### Does the new Spring Boot WAR and Modern Admin Console break backwards compatibility?

No. All existing deployments (`dist/example`, multi-process ZooKeeper/file setups), legacy JSP Crawler-UI (`/mcf-crawler-ui`), REST API v1 (`/mcf-api-service/json/*`), and Authority Service (`/mcf-authority-service/UserACLs`) remain fully supported and unchanged. The Spring Boot 4.2 WAR, Modern Admin Console (`/ui/`), and REST API v2 (`/api/v2/*`) are additive.

### Where can I explore the REST API v2 interactively?

When running the Spring Boot executable WAR, authenticate and open `/mcf-api-service/swagger-ui` (or download the OpenAPI 3 specification from `/api/v2/openapi` / `/api/v2/openapi.yaml`). See [REST API v2 & GitOps](REST-API-v2-and-GitOps).

### Which Docker image should I use?

Both variants are published under `apache/manifoldcf`. `apache/manifoldcf:<version>` (and `:latest`) is the **classic** Jetty distribution and remains the default for existing users and multi-process examples. Starting with `2.32`, `apache/manifoldcf:<version>-spring-boot` (and `:spring-boot`) is a smaller image running the Spring Boot WAR with the Modern Admin Console, REST API v2, and a built-in `HEALTHCHECK`. See [Docker Images](Docker-Images#choosing-a-variant).
