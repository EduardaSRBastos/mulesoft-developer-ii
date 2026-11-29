# Salesforce Certified MuleSoft Developer II - Practice Questions

---

## Exam Overview & Strategy

* **Format:** 60 multiple-choice questions (plus up to 5 unscored pretest items)
* **Duration:** 120 minutes
* **Passing Score:** 70% (42 out of 60 scored questions)
* **Strategy:** Read every scenario carefully. Identify the deployment target (CloudHub 1.0, CloudHub 2.0, RTF, On-Premises), look for keywords like *stateless*, *distributed*, *zero downtime*, or *least privilege*, and eliminate options that violate Mule 4 architectural best practices.

---

## Domain 1: API Management & Governance (13%)

### Question 1
An organization exposes a public REST API managed by Anypoint API Manager. The API specification (RAML) is updated to include a new optional query parameter `includeDetails` on an existing `GET /orders` resource. How should the API version and API Manager instance be managed?

* A) Increment the major version (e.g., `v1` to `v2`), publish to Exchange, and create a new API instance in API Manager.
* B) Increment the minor/patch version of the asset in Exchange, update the existing API instance in API Manager, and keep the same base path (`v1`).
* C) Delete the existing API instance in API Manager and redeploy the application with a new `apiId`.
* D) Create a custom API policy to handle the optional query parameter without updating the RAML specification.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** Adding an optional query parameter is a **non-breaking (backward-compatible)** change. According to Semantic Versioning and MuleSoft best practices, non-breaking changes require updating the minor/patch version of the RAML asset in Exchange and updating the existing API instance in API Manager without changing the major version (`v1`) in the URL.
</details>

---

### Question 2
A Mule application is deployed to CloudHub 2.0 with API Auto-Discovery configured in the XML. However, when the application starts, the API status in API Manager remains `Unregistered`, and applied policies are not enforced. What is the most likely cause?

* A) The `anypoint.platform.client_id` and `anypoint.platform.client_secret` environment properties are missing or belong to the wrong environment.
* B) The HTTP Listener is configured on port `8082` instead of `8081`.
* C) The API specification in Exchange is still in `Development` state instead of `Published`.
* D) The Mule Maven Plugin version in `pom.xml` is outdated.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** For API Auto-Discovery to register the runtime with API Manager and download policies, the Mule runtime must authenticate against the Anypoint Platform Control Plane using the environment-specific `anypoint.platform.client_id` and `anypoint.platform.client_secret` properties (along with the matching `apiId`).
</details>

---

### Question 3
An API in API Manager has four policies applied: `Client ID Enforcement`, `CORS`, `Spike Control`, and `Header Injection`. A single-page web application (SPA) hosted on a different domain makes requests to this API. Which policy order ensures browser preflight (`OPTIONS`) requests succeed without consuming rate limits or failing authentication?

* A) `Client ID Enforcement` -> `CORS` -> `Spike Control` -> `Header Injection`
* B) `Spike Control` -> `Client ID Enforcement` -> `CORS` -> `Header Injection`
* C) `CORS` -> `Spike Control` -> `Client ID Enforcement` -> `Header Injection`
* D) `Header Injection` -> `CORS` -> `Client ID Enforcement` -> `Spike Control`

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** C

**Explanation:** Browser preflight (`OPTIONS`) requests do not carry client credentials (`client_id`/`client_secret`) or auth tokens. Therefore, `CORS` must be evaluated **first** (outermost) to respond immediately to preflight checks. Next, `Spike Control` protects against traffic bursts before spending resources on `Client ID Enforcement` authentication.
</details>

---

### Question 4
You need to reduce the load on a backend database by caching `GET /products/{id}` responses at the API Gateway level using the out-of-the-box `HTTP Caching` policy. Which configuration ensures that requests for `/products/101` and `/products/202` do not overwrite each other's cached responses?

* A) Set the HTTP Caching key expression to `#[attributes.requestPath]`.
* B) Enable the `Distributed` checkbox and set the TTL to `3600` seconds.
* C) Set the HTTP Caching key expression to `#[attributes.method]`.
* D) Configure a `Cache-Control: no-cache` header on the backend response.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** `#[attributes.requestPath]` evaluates to `/products/101` and `/products/202` respectively, creating distinct cache entries per product ID. Using `#[attributes.method]` (`GET`) would cause all GET requests to share the same cache key.
</details>

---

### Question 5
An external payment gateway sends asynchronous webhook notifications (HTTP POST callbacks) to a Mule API whenever a transaction settles. What must the Mule API implementation do immediately upon receiving and validating the webhook payload?

* A) Synchronously process the entire settlement workflow, update the ERP, and return `200 OK` after 45 seconds.
* B) Persist the event to a reliable queue (such as Anypoint MQ or VM) and immediately return an HTTP `200 OK` or `202 Accepted` status code.
* C) Return HTTP `302 Found` redirecting the payment gateway to the internal ERP endpoint.
* D) Keep the HTTP connection open using a `Until Successful` scope until the downstream database is available.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** Webhook providers expect a fast HTTP acknowledgment (`200 OK` or `202 Accepted`) within a few seconds, or they will consider the delivery failed and trigger duplicate retries. Persisting the payload to an asynchronous queue decouples ingestion from heavy processing.
</details>

---

## Domain 2: Maven, CI/CD & Modularity (25%)

### Question 6
A team manages 25 Mule applications that all use the same versions of the HTTP, Database, Salesforce, and Anypoint MQ connectors. They want to centralize version management without forcing every application to include all four connectors in its packaged JAR file. What is the best Maven approach?

* A) Create a Parent POM and declare all four connectors directly inside the `<dependencies>` section.
* B) Create a Bill of Materials (BOM) POM with a `<dependencyManagement>` section and import it into each application using `<type>pom</type>` and `<scope>import</scope>`.
* C) Package all four connectors into a Mule Domain Project and deploy it to CloudHub 2.0.
* D) Add `<optional>true</optional>` to each connector inside the applications' `pom.xml`.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** A BOM imported via `<dependencyManagement>` centralizes version control across multiple projects without transitively adding unused dependencies to the final application artifact. Additionally, Mule Domain Projects are not supported in CloudHub 2.0.
</details>

---

### Question 7
You have created a reusable Mule project containing common error-handling flows and DataWeave transformation modules, packaged as a Mule Plugin (`<classifier>mule-plugin</classifier>`). After publishing it to Anypoint Exchange, you add it as a dependency in a Mule application. How do you invoke the shared flows from the main application?

* A) Use a `<flow-ref>` directly after importing the shared XML configuration file using `<import file="shared-flows.xml"/>`.
* B) Send an HTTP request to `localhost:8081` where the plugin listens.
* C) Configure the plugin inside the `<build><plugins>` section of `pom.xml`.
* D) Shared flows in a Mule Plugin cannot be called directly; only DataWeave scripts can be reused.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** When a `mule-plugin` JAR is added to `<dependencies>`, its classpath resources become available to the Mule application. You must explicitly load its Spring/Mule XML configuration file using `<import file="..."/>` in your application's global configurations before calling its flows via `<flow-ref>`.
</details>

---

### Question 8
A CI/CD pipeline builds a Mule application using Maven and deploys it to CloudHub 2.0. The pipeline fails during the deployment phase with an error indicating that the target environment or organization credentials are invalid. Which Maven command flags or plugin configuration properties are used by the `mule-maven-plugin` to authenticate and deploy?

* A) `mvn deploy -DmuleDeploy` with `<cloudhub2Deployment>` configured in `pom.xml` using Connected App credentials (`clientId` and `clientSecret`).
* B) `mvn install -Danypoint.deploy=true` with `<domainDeployment>` configured in `settings.xml`.
* C) `mvn package -Dcloudhub.deploy` using the user's Anypoint Platform password in plain text inside `mule-artifact.json`.
* D) `mvn mule:run -Denv=prod` using an SSH key pair configured in Runtime Manager.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** Automated deployments to CloudHub 2.0 use `mvn deploy -DmuleDeploy` alongside the `<cloudhub2Deployment>` configuration block in the `mule-maven-plugin`, authenticating via Anypoint Connected App (`clientId` and `clientSecret`) or Anypoint Platform credentials.
</details>

---

### Question 9
You are developing a Custom API Policy using the MuleSoft policy archetype. In the policy's `template.xml` file, where must you place logic that modifies the incoming HTTP request headers *before* the request reaches the underlying Mule API implementation, and how do you pass control to the API?

* A) Place the logic before `<http-policy:execute-next/>` inside `<http-policy:source>`.
* B) Place the logic after `<http-policy:execute-next/>` inside `<http-policy:source>`.
* C) Place the logic inside `<http-policy:operation>` without calling `<http-policy:execute-next/>`.
* D) Place the logic inside an `<error-handler>` block triggered by a custom exception.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** In a custom policy `template.xml`, `<http-policy:source>` wraps the execution of the API. Anything placed **before** `<http-policy:execute-next/>` executes on the inbound request before reaching the API. Anything placed **after** `<http-policy:execute-next/>` executes on the outbound response.
</details>

---

### Question 10
A team wants to enforce a strict rule in their CI/CD pipeline: any Maven build must automatically fail if MUnit test coverage drops below 80% for flows. Where is this threshold configured?

* A) Inside the `munit-maven-plugin` configuration in `pom.xml` under `<coverage><runCoverage>true</runCoverage><requiredApplicationCoverage>80</requiredApplicationCoverage></coverage>`.
* B) Inside the `mule-artifact.json` file under `"minMuleVersion"`.
* C) Inside the `log4j2.xml` file using a custom MUnit appender.
* D) Inside Anypoint API Manager under Automated Policies.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** The `munit-maven-plugin` supports coverage enforcement directly in `pom.xml`. Setting `<failBuild>true</failBuild>` and `<requiredApplicationCoverage>80</requiredApplicationCoverage>` ensures `mvn test` or `mvn package` fails if the threshold is not met.
</details>

---

### Question 11
What is the key architectural difference between extending Mule 4 using the **XML SDK** versus the **Java Mule SDK**?

* A) XML SDK creates reusable operations by wrapping existing Mule components and DataWeave in XML, whereas Java Mule SDK allows building custom connectors with Java libraries, custom connection providers, and complex streaming.
* B) XML SDK can only be used in On-Premises runtimes, whereas Java Mule SDK works exclusively in CloudHub.
* C) Java Mule SDK does not require Maven for building, whereas XML SDK requires Gradle.
* D) XML SDK modules are executed on the API Gateway, whereas Java Mule SDK modules run in Exchange.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** XML SDK is ideal for encapsulating existing Mule processors, connectors, and DataWeave scripts into a clean custom operation without writing Java. Java Mule SDK is required when integrating third-party Java SDKs, custom protocols, or advanced connection lifecycle management.
</details>

---

## Domain 3: Observability & Monitoring (15%)

### Question 12
A Mule application deployed on CloudHub 2.0 (Kubernetes-based) exposes two health check endpoints: `/health/live` and `/health/ready`. During a routine maintenance window, the backend Oracle database goes offline for 10 minutes, though the Mule JVM itself is healthy. How should these two endpoints respond?

* A) Both `/health/live` and `/health/ready` should return `503 Service Unavailable`.
* B) `/health/live` should return `200 OK` (so the replica is not restarted), while `/health/ready` should return `503 Service Unavailable` (so traffic is temporarily routed away).
* C) `/health/live` should return `503 Service Unavailable`, while `/health/ready` should return `200 OK`.
* D) Both endpoints should return `200 OK` with an empty payload to avoid triggering alerts.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** A **Liveness** probe checks if the Mule runtime process is alive; restarting the container will not fix an external database outage. A **Readiness** probe checks if downstream dependencies are reachable; returning `503` tells the load balancer to stop sending new requests until the database recovers.
</details>

---

### Question 13
An enterprise security audit reveals that sensitive customer Social Security Numbers (SSNs) are appearing in plain text inside CloudHub logs because developers are logging raw JSON payloads at the `INFO` level. What is the recommended best practice to prevent this without losing visibility into transaction flow?

* A) Disable all logging in `log4j2.xml` by setting the root logger level to `OFF`.
* B) Log structured metadata (e.g., `correlationId`, `orderId`, `status`) at `INFO`, mask sensitive fields using DataWeave before logging, and move full payload logging to `DEBUG`.
* C) Encrypt the entire `log4j2.xml` file using the Mule Secure Properties tool.
* D) Replace all `Logger` components with `Transform Message` components that write to an Object Store.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** Best practices dictate never logging raw payloads containing PII/PCI data at `INFO` level in production. Developers should log structured key-value pairs, mask sensitive attributes via DataWeave, and restrict full payload logs to `DEBUG` (which is disabled by default in production).
</details>

---

### Question 14
System A (an external client) invokes Mule Process API 1 with a custom HTTP header `X-Request-Trace: abc-999`. Process API 1 then calls Mule System API 2 using an HTTP Request connector. By default, what correlation ID does System API 2 receive if no custom mapping is performed?

* A) System API 2 receives `abc-999` automatically because Mule 4 recognizes `X-Request-Trace`.
* B) Process API 1 generates a new UUID for its `correlationId` and automatically sends it to System API 2 in the `x-correlation-id` HTTP header.
* C) System API 2 receives a null `correlationId` unless `x-correlation-id` is explicitly configured in the HTTP Request headers tab.
* D) Mule throws a `MULE:CORRELATION_MISMATCH` error when an unknown trace header is received.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** Mule 4 automatically looks for the standard `x-correlation-id` header on inbound HTTP requests. Because System A sent `X-Request-Trace` instead, Process API 1 generates a brand-new UUID `correlationId` and automatically propagates it outbound via the `x-correlation-id` header to System API 2.
</details>

---

### Question 15
You are troubleshooting an intermittent latency issue in a production Mule application deployed on CloudHub. You need to temporarily capture `DEBUG` logs for the `org.mule.service.http.impl.service.HttpMessageLogger` package without restarting or redeploying the application. How can you achieve this?

* A) Edit `log4j2.xml` locally and push a new commit to Git.
* B) Navigate to Runtime Manager -> Applications -> Settings -> Logging, and add the package name with level `DEBUG` at runtime.
* C) Add `-Dlog.level=DEBUG` in the API Manager policy configuration.
* D) Connect via SSH to the CloudHub worker and edit `/opt/mule/conf/log4j2.xml`.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** Anypoint Runtime Manager allows dynamic log level changes at runtime under the **Logging** tab without requiring an application restart or redeployment (provided `log4j2.xml` has not been overridden with custom disabling configurations).
</details>

---

### Question 16
A high-throughput Mule application deployed on an On-Premises Mule runtime experiences thread blocking and degraded API response times during peak traffic because disk I/O is slow when writing log files. How should `log4j2.xml` be optimized?

* A) Configure `<AsyncLogger>` or `<AsyncRoot>` appenders so log events are written asynchronously on a separate thread.
* B) Increase the HTTP Listener worker thread pool size to 5000.
* C) Change all log levels from `INFO` to `FATAL`.
* D) Write logs directly to a relational database using a synchronous JDBC appender.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** Using Log4j2 asynchronous loggers (`<AsyncLogger>` / `<AsyncRoot>`) decouples disk/network I/O from the Mule event processing threads, preventing slow file writes from blocking API throughput.
</details>

---

## Domain 4: Performance, Reliability & Error Handling (27%)

### Question 17
A Mule application deployed to CloudHub 2.0 with **3 replicas** uses an Object Store to track processed invoice IDs for deduplication. During testing, the same invoice ID is processed twice when consecutive requests hit different replicas. What is the cause and solution?

* A) The Object Store is configured as non-persistent (in-memory), which is local to each replica. Enable **Object Store v2 (OSv2)** in Runtime Manager and use a persistent Object Store so state is shared across all replicas.
* B) CloudHub 2.0 does not support Object Store across replicas; you must use a local CSV file on each worker.
* C) Change the Object Store `entryTtl` to `0` so all replicas synchronize memory every millisecond.
* D) Wrap the Object Store `Retrieve` and `Store` operations inside a `Scatter-Gather` router.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** In-memory Object Stores exist solely within the JVM heap of an individual worker/replica. To share state across multiple replicas in CloudHub 1.0 or 2.0, you must enable **Object Store v2 (OSv2)** and configure a persistent Object Store.
</details>

---

### Question 18
What is a key difference between using **VM queues** and **Anypoint MQ** for asynchronous processing in a CloudHub 2.0 architecture?

* A) VM queues can be shared across different Mule applications in CloudHub 2.0, whereas Anypoint MQ only works inside a single application.
* B) Anypoint MQ is an external cloud messaging service that supports cross-application communication, Dead Letter Queues (DLQs), and FIFO queues, whereas VM queues are internal to a single Mule application.
* C) VM queues guarantee At-Least-Once delivery even if a CloudHub worker crashes permanently, whereas Anypoint MQ is purely in-memory.
* D) Anypoint MQ does not require any network connectivity outside the Mule JVM.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** In CloudHub, VM queues are strictly scoped to a single application (cannot be shared across separate apps, as Mule Domains are not supported in CloudHub). Anypoint MQ is a managed multi-tenant cloud broker enabling reliable cross-application messaging, DLQs, and FIFO ordering.
</details>

---

### Question 19
A Mule flow uses an `HTTP Request` connector to invoke a downstream REST API. When the downstream API returns an HTTP `404 Not Found` status code, the Mule flow throws an `HTTP:NOT_FOUND` error and stops execution. However, for this specific business case, a `404` means "customer not yet registered" and should be treated as a normal, non-error response so the flow continues. What is the cleanest way to configure this?

* A) Set the `responseValidator` on the `HTTP Request` operation to `<http:success-status-code-validator values="200..299,404"/>`.
* B) Wrap the entire Mule application in a global `On Error Continue` handler that ignores all errors.
* C) Set the HTTP Request timeout to `0` milliseconds.
* D) Use a `Choice` router before the `HTTP Request` to check if the downstream API will return a 404.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** By default, the HTTP Request connector treats status codes `200..399` as success and throws errors for `400+`. Configuring `success-status-code-validator` with `200..299,404` tells the connector to treat `404` as a valid response without raising an exception.
</details>

---

### Question 20
A `Scatter-Gather` router executes three routes in parallel:
* **Route 0:** Inserts a record into a Salesforce CRM (Succeeds).
* **Route 1:** Deducts inventory in an ERP system (Succeeds).
* **Route 2:** Charges a credit card via a Payment API (Fails with `HTTP:INTERNAL_SERVER_ERROR`).

The business requirement states that if Route 2 fails, the operations performed in Route 0 and Route 1 must be undone (compensated). How do you access the results of Route 0 and Route 1 inside the `On Error` handler?

* A) Access `error.errorMessage.payload.results['0']` and `error.errorMessage.payload.results['1']` inside the error handler triggered by `MULE:COMPOSITE_ROUTING`.
* B) Access `payload[0]` and `payload[1]` directly, because `Scatter-Gather` still outputs a normal payload on partial failure.
* C) Access `vars.route0` and `vars.route1`, which Mule automatically creates for every Scatter-Gather branch.
* D) It is impossible; when Route 2 fails, Mule immediately deletes all responses from Route 0 and Route 1.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** When any route inside a `Scatter-Gather` fails, Mule waits for all other routes to complete and throws a `MULE:COMPOSITE_ROUTING` error. The successful route payloads are preserved inside `error.errorMessage.payload.results` (indexed by route key `'0'`, `'1'`, etc.), allowing you to execute compensating transactions in the error handler.
</details>

---

### Question 21
An integration flow uses an `Until Successful` scope wrapping an `HTTP Request` to a third-party shipping API. The third-party API returns `400 Bad Request` due to an invalid postal code in the payload. What will the `Until Successful` scope do by default?

* A) Immediately stop retrying and throw the error, because `400 Bad Request` is a client error.
* B) Retry the exact same request up to the configured `maxRetries` count, wasting time and API quota, because `Until Successful` retries on **any** error unless configured otherwise.
* C) Automatically fix the postal code using DataWeave and retry once.
* D) Convert the `400 Bad Request` into a `200 OK` response.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** A classic exam trap! By default, `Until Successful` retries on **every** exception thrown inside its scope—including non-transient client errors like `HTTP:BAD_REQUEST` or `HTTP:UNAUTHORIZED`. To avoid useless retries on `4xx` errors, developers must wrap the `HTTP Request` in a `Try` scope with an `On Error Continue` that handles non-retryable errors.
</details>

---

### Question 22
You are implementing a `Cache` scope around a heavy DataWeave transformation and database lookup that fetches currency exchange rates based on `attributes.queryParams.currency`. How should you configure the Cache Scope's key generation strategy?

* A) Leave the default key generator, which hashes the entire incoming Mule `payload`.
* B) Configure a custom key expression using `#[attributes.queryParams.currency]` because `GET` requests typically have an empty payload.
* C) Set the key expression to `#[uuid()]` so every request generates a unique cache entry.
* D) Use `#[correlationId]` as the cache key.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** B

**Explanation:** By default, the `Cache` scope generates a key by hashing the message `payload` (using SHA256). For a `GET` request with an empty payload and varying query parameters (`?currency=EUR` vs `?currency=USD`), the default key would be identical for all requests, returning wrong cached data! You must explicitly set the key expression to `#[attributes.queryParams.currency]`.
</details>

---

### Question 23
Which statement is true regarding the **Validation Module** (`<validation:all>` vs individual validation operations) in Mule 4?

* A) Individual validation operations fail fast on the first failed check, whereas the `<validation:all>` scope executes all nested validations and aggregates all failure messages into a single `VALIDATION:MULTIPLE` error.
* B) `<validation:all>` silently ignores validation failures and logs a warning.
* C) Validation operations only work with XML payloads; JSON payloads require Java classes.
* D) The Validation module automatically corrects invalid fields to default values.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** When validating multiple fields sequentially, the first failure immediately throws an error and skips remaining checks. Wrapping multiple validations inside `<validation:all>` evaluates every condition and throws a single `VALIDATION:MULTIPLE` error containing all failure descriptions.
</details>

---

## Domain 5: Security (20%)

### Question 24
A Mule application uses the **Mule Secure Configuration Properties** module to decrypt database passwords stored in `prod-secure.yaml` (e.g., `db.password: "![x89sA2kL90==]"`). The decryption key is passed via the `secure.key` runtime property in CloudHub. How do you prevent operations staff from viewing the plain-text value of `secure.key` inside the CloudHub Runtime Manager UI?

* A) Add `"secureProperties": ["secure.key"]` to the `mule-artifact.json` file.
* B) Prefix the property name with `hidden.` in Runtime Manager.
* C) Store `secure.key` inside `pom.xml` instead of Runtime Manager.
* D) Encode `secure.key` using Base64 before pasting it into Runtime Manager.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** Declaring `"secureProperties": ["secure.key"]` in `mule-artifact.json` instructs Anypoint Runtime Manager to mask the property value (displaying `********`) in the UI and CloudHub APIs once saved.
</details>

---

### Question 25
A financial institution requires **Mutual TLS (mTLS)** between its external mobile banking gateway (client) and a Mule Experience API (server) deployed on CloudHub 2.0. Which artifacts must be configured in the Mule application's **HTTP Listener TLS Context**?

* A) **Keystore** containing the Mule server's private key and certificate; **Truststore** containing the mobile banking gateway's public certificate (or its signing CA certificate).
* B) **Keystore** containing the mobile banking gateway's private key; **Truststore** containing the Mule server's private key.
* C) Only a **Truststore** containing both certificates, as Keystores are only used by HTTP Request connectors.
* D) Only a **Keystore** with `insecure="true"` enabled.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** In mTLS, the server (HTTP Listener) proves its identity using its own private key and certificate in its **Keystore**, and verifies the client's identity against the client's public/CA certificate stored in its **Truststore**.
</details>

---

### Question 26
When configuring an **HTTP Request** connector to invoke an external partner API over **One-Way HTTPS** (standard TLS), the partner API uses a certificate signed by an internal private Certificate Authority (CA) rather than a public CA (like DigiCert or Let's Encrypt). What happens if you leave the HTTP Request TLS configuration empty, and how do you fix it?

* A) The handshake fails with a `PKIX path building failed` SSL error. Fix it by adding a **Truststore** containing the partner's private CA root/intermediate certificate to the HTTP Request TLS Context.
* B) The handshake succeeds automatically because Java trusts all private CAs by default.
* C) Fix it by adding the partner's private key to your Mule application's **Keystore**.
* D) Fix it by changing the URL protocol from `https://` to `http://`.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** The default JVM truststore (`cacerts`) only trusts well-known public CAs. When calling an endpoint signed by a private/self-signed CA, you must configure a custom **Truststore** on the HTTP Request TLS Context containing the public certificate of that private CA.
</details>

---

### Question 27
A Mule System API must invoke a third-party SaaS REST API protected by **OAuth 2.0 Client Credentials** grant type. The SaaS API issues access tokens that expire every 3600 seconds. What is the most efficient way to implement this in Mule 4?

* A) Configure the `OAuth2 Client Credentials` authentication type directly in the global **HTTP Request Configuration**, which automatically fetches, caches, and refreshes the bearer token before expiration.
* B) Create a separate scheduler flow that runs every 5 minutes to fetch a token and writes it to a CSV file.
* C) Make two HTTP Requests on every single API transaction: one to `/oauth/token` and one to the resource endpoint.
* D) Hardcode a long-lived bearer token inside `config.yaml`.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** Mule 4's HTTP Request connector includes native `OAuth2 Client Credentials` support. Once configured with the `clientId`, `clientSecret`, and `tokenUrl`, the connector automatically handles token retrieval, caching in Object Store, and automatic refresh when receiving `401` or approaching expiration.
</details>

---

### Question 28
You are inspecting a Java Keystore (`keystore.jks`) using the `keytool -list -v -keystore keystore.jks` command to verify its contents before deploying a Mule application with mTLS. What entry type must exist in the Keystore for the HTTP Listener to use it as the server's identity?

* A) `PrivateKeyEntry` (containing both the private key and the certificate chain).
* B) `trustedCertEntry` (containing only a public certificate).
* C) `SecretKeyEntry` (containing an AES symmetric encryption key).
* D) `PublicKeyOnlyEntry`.

<details>
<summary><strong>View Answer & Explanation</strong></summary>

**Correct Answer:** A

**Explanation:** A Keystore used for server or client identity during TLS handshakes must contain a `PrivateKeyEntry` (private key + public certificate chain). A `trustedCertEntry` only holds a public certificate and belongs in a Truststore.
</details>

---

## Quick Reference Cheat Sheet: Common Exam Traps

| Scenario | Common Trap | Correct Mule 4 Solution |
| :--- | :--- | :--- |
| **Cache Scope on GET requests** | Leaving default key (hashes empty payload) | Set custom key using `#[attributes.queryParams...]` or `#[attributes.uriParams...]` |
| **Until Successful on 400/401 errors** | Assuming it stops on 4xx errors | Wrap HTTP Request in `Try` + `On Error Continue` for non-retryable errors |
| **CloudHub 2.0 Shared State** | Using in-memory Object Store across replicas | Enable **Object Store v2 (OSv2)** and use a persistent Object Store |
| **Policy Execution Order** | Placing JWT/Client ID before CORS | Always place **CORS** first so browser `OPTIONS` preflight requests succeed |
| **Scatter-Gather Partial Failure** | Trying to read `payload[0]` in error handler | Read successful branches via `error.errorMessage.payload.results['0']` |
| **mTLS Configuration** | Swapping Keystore and Truststore | **Keystore** = My private key + cert; **Truststore** = Their public/CA cert |
