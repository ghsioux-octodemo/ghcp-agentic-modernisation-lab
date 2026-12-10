# Modernization Plan: Order Service

- **Plan name:** `cnav-workshop`
- **Status:** Planning only. No modernization tasks have been run.
- **Source of truth:** [`assessment/report.json`](../../../assessment/report.json) at commit `40381a596d0082efdcdb2ad2bd13a26b4a514da9`. Leave the report unchanged.

## Technical framework

The application under `app/Java - Spring Boot/Order Service/` targets Java 8 with Maven and Spring Boot 2.7.18. It uses Spring MVC, Spring Data JPA, Bean Validation, and seeded in-memory H2. React/Vite calls `/api/orders` through its existing development proxy. The final target is **Java 25 and Spring Boot 3.5.x** (Spring Framework 6.2), using a pinned maintenance release verified to support Java 25. Check the [Spring Boot 3.5 system requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html) and confirm patch availability and the [support policy](https://spring.io/support-policy/) before choosing the patch. Compatibility does not imply active OSS support.

## Overview

Remove or patch the known vulnerable dependencies before changing the compiler target or framework. Establish Java 17 as the Spring Boot 3 migration checkpoint, migrate Spring and Jakarta APIs there, then move the build and runtime to Java 25. Finish with configuration hardening and a fresh scan of the resolved dependency graph. Each gate must pass before work on the next stage.

| Stage | Action | Gate before proceeding |
|---|---|---|
| 0. Baseline | Record the Maven JVM, effective compiler settings, resolved dependencies, test count, and local API behavior. Keep the Java 8 compiler target and use the working JDK 21 environment for this baseline. | `mvn clean verify` passes, and the local smoke flow below works on the unmodified app. If not, record the discrepancy and stop rather than treating it as an upgrade regression. |
| 1. Known CVEs | Check usage before removing or updating Log4j Core and Commons Text. Patch the resolved H2 runtime without changing database type. Keep versions aligned with the dependency graph; don't assume the Spring Boot upgrade alone will override explicit pins. | The resolved graph no longer contains versions affected by the report's advisories. `mvn clean verify` passes, with seed data and JPA operations still working. |
| 2. Java 17 | Align the JDK Maven uses and all compiler overrides in `pom.xml` to release 17; leave Boot at 2.7.18 for this checkpoint. | `mvn -version` reports Java 17, the effective POM targets release 17 without stale Java 8 overrides, and `mvn clean verify` passes. |
| 3. Spring Boot 3.5 | Upgrade the parent and managed dependencies on JDK 17. Move persistence and validation imports from `javax` to `jakarta`, replace `WebMvcConfigurerAdapter` with `WebMvcConfigurer`, and adjust affected Spring/Hibernate configuration or tests only as needed. Follow the [Spring Boot 3 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide). | The effective POM resolves Boot 3.5.x and Framework 6.2.x; `mvn clean verify` passes. The app starts with H2, seeded data is visible, the API still meets the baseline, and affected sources no longer use the obsolete imports or MVC adapter. |
| 4. Java 25 | Set the build and compiler release to 25, updating build/test plugins only where needed. Launch the packaged application on Java 25. | `mvn -version` reports Java 25; `mvn clean verify` passes; `javap -verbose` reports major version 69 for an application class. The packaged JAR starts on Java 25 and the local smoke flow passes. |
| 5. Security closeout | Externalize datasource credentials, default the H2 console to disabled, and remove wildcard CORS in favor of the existing same-origin proxy. Scan the final resolved direct and transitive dependencies. | No report-listed vulnerable versions remain. No unresolved high or critical findings in the scanned graph; record scope and dispositions for other findings. Confirm no shared config stores credentials, the default app does not expose the H2 console, and unapproved origins are not granted CORS access. Re-run `mvn clean verify` and the local smoke flow. |

Stages 0-4 are checkpoints within `001-upgrade-order-service`; stage 5 is `002-security-closeout`, which depends on it. See [`tasks.json`](tasks.json) for the task graph.

**Local smoke flow:** Use a fresh local instance and disposable H2 data. Confirm the Vite UI lists seeded orders, creates an order (`201`), returns the customer's total (`200`), and updates its status (`200`). The API must still return `400` for invalid input and `404` for a missing order. The existing MVC, service, JPA, and frontend tests remain the regression suite. Run `npm test` and `npm run build` in `frontend/` for the final gate.

## Migration impact and risks

- **Dependencies:** The report's advisory floors are Log4j Core `2.25.4`, Commons Text `1.10.0`, and H2 `2.2.220` if retained. These floors cover the cited findings, not all current advisories; revalidate chosen versions against the actual Maven graph. The original scan was direct-only. If a safe H2 update breaks the Boot 2.7 checkpoint, record the incompatibility and stop for a sequencing decision rather than proceeding with the vulnerable version.
- **Behavior:** Preserve order routes, response status and payloads, validation behavior, seed data, and the Vite proxy. Hibernate changes can affect mappings and totals; use the existing JPA and MVC suites plus the smoke flow to catch regressions. CORS hardening is intentional and is not an authentication control.
- **Scope:** Keep in-memory H2 and the React frontend. No cloud provisioning, deployment, containerization, database replacement, API redesign, or separate integration suite. The assessment's Dockerfile, fixed loopback/localhost and Azure-specific port findings are deferred; the local loopback binding is retained.

## Open questions & questionnaire

- **Spring Boot target:** Confirmed 3.5.x, not 4.x.
- **Verification:** Confirmed existing tests and local smoke checks; no separate integration task or infrastructure.
- **Security:** In scope. Remediate reported dependencies early and validate the final dependency graph and configuration.

## Artifact handoff

These artifacts live under `.github/modernize/cnav-workshop/`. Execution requires separate authorization. The `$schema` name in `tasks.json` refers to `tasks-schema.json` from the modernization plugin; the schema is not vendored in this repo. The shipped schema closes both `allOf` branches independently, so each branch rejects fields the other requires. For artifact validation, combine the base and subtype properties and required fields for each task type, then reject keys outside that combined set. This checks the intended task contract without modifying the installed plugin.
