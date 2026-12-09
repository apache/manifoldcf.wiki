# Developer Resources

## Source Code

The source files are stored using Subversion (see [http://subversion.tigris.org/](http://subversion.tigris.org/) and [http://svnbook.red-bean.com/](http://svnbook.red-bean.com/))

`svn checkout http://svn.apache.org/repos/asf/manifoldcf/trunk mcf-trunk`

A read-only Git hub is also available for those who use Git. The URL for Git is:

`git://git.apache.org/manifoldcf.git`

## Debugging Connections

Sooner or later, you will encounter a repository that should be supported, but doesn't seem to want to connect properly to ManifoldCF. When that happens, you will need all the help you can get. Start [here](https://cwiki.apache.org/confluence/display/CONNECTORS/Debugging+Connections), and if you find a new hint, technique, or trick, don't forget to add it to the page!

## Changes List

Current changes list (as of the most recent nightly build) is available [here](http://svn.apache.org/repos/asf/manifoldcf/trunk/CHANGES.txt).

## Reporting a Bug, Problem, or Feature Request

If you think you've found a problem, or you just have a good idea for an improvement, you can create a JIRA ticket [here](https://issues.apache.org/jira/browse/CONNECTORS/). You may need to create yourself an account.

Please make every effort to search through the current issues list before creating a new ticket. Your problem might already have been logged!

## Making a Contribution

ManifoldCF is always looking for contributions. See the [Wiki](http://cwiki.apache.org/confluence/display/CONNECTORS/HowToContribute) for details on contributing.

We're also looking for logo ideas. Here are the [guidelines](http://cwiki.apache.org/confluence/display/CONNECTORS/Logo+Criteria).

## Connector Authoring Guides

- [Apache ManifoldCF SDK](ManifoldCF-SDK) — Maven & Docker SDK for developing, packaging, and debugging custom connectors
- [Writing Repository Connectors](Writing-Repository-Connectors)
- [Writing Output Connectors](Writing-Output-Connectors)
- [Writing Authority Connectors](Writing-Authority-Connectors)
- [Writing Mapping Connectors](Writing-Mapping-Connectors)
- [Writing Transformation Connectors](Writing-Transformation-Connectors)

## Modern Trunk Build & Test Tooling (`2.32-SNAPSHOT`)

- **JDK Baseline:** Java 25 LTS (`--enable-preview` for preview features where enabled).
- **Build Tools:** Apache Ant 1.10+ (`ant clean build`, `ant build-spring-boot-app`, `ant test-spring-boot-app`) and Apache Maven 3.8+ (`mvn clean install`).
- **Test Suite Prerequisite (Docker):** A running **Docker** daemon is required to execute the test suite on both **Apache Ant** (`ant test`) and **Apache Maven** (`mvn test` / `mvn clean install`), as connector tests (e.g., MongoDB and GridFS) use Testcontainers to start containerized services during test execution.
- **Browser E2E Testing:** Selenium `4.54.0` (ChromeDriver + Selenium Manager) via `ModernAdminUiBrowserEndToEndTest` — see [Spring Boot & Modern Admin Console](Spring-Boot-and-Modern-Admin-Console#browser-end-to-end-testing-selenium-4540).
- **Distribution & Docker E2E Script (`src/test/e2e/e2e_test.py`):** Zero-dependency Python 3 black-box E2E runner supporting `--mode legacy` and `--mode spring-boot` against live local `dist/` examples or Docker containers — see [Spring Boot & Modern Admin Console](Spring-Boot-and-Modern-Admin-Console#black-box-distribution--docker-e2e-script-srcteste2ee2e_testpy) and [Docker Images](Docker-Images#end-to-end-validation-of-locally-built-images).
- **Continuous Integration (`.github/workflows/ci.yml`):** On tag pushes, published/prereleased releases, and manual `workflow_dispatch` — `ant make-core-deps make-deps build test`, `ant test-spring-boot-app`, `docker build` of both `Dockerfile` and `Dockerfile.spring-boot`, and a live Spring Boot container smoke test.
- **Docker Images:** Classic (`apache/manifoldcf:<ver>`) and Spring Boot (`apache/manifoldcf:<ver>-spring-boot`) variants — keep `Dockerfile` ↔ `src/main/docker/JDK-25/Dockerfile` and `Dockerfile.spring-boot` ↔ `src/main/docker/spring-boot/Dockerfile` in sync. See [Docker Images](Docker-Images).
- **Dependency Maintenance (`.github/dependabot.yml`):** Weekly grouped Maven and GitHub Actions update PRs are enabled. When updating dependencies, keep `pom.xml` / connector `pom.xml` files in sync with `build.xml` and connector `build.xml` files so both Maven and Ant builds stay aligned.
- **Javadocs:** See [Release Documentation & Javadocs](Release-Documentation).
