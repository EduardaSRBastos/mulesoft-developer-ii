# Salesforce Certified MuleSoft Developer II - Complete Study Guide

## Table of Contents

- [Salesforce Certified MuleSoft Developer II - Complete Study Guide](#salesforce-certified-mulesoft-developer-ii---complete-study-guide)
  - [1. API Management \& Governance (13%)](#1-api-management--governance-13)
    - [1.1 API Versioning \& Lifecycle](#11-api-versioning--lifecycle)
    - [1.2 API Auto-Discovery](#12-api-auto-discovery)
    - [1.3 API Policies \& Execution Order](#13-api-policies--execution-order)
    - [1.4 Server-Side Caching \& Webhooks](#14-server-side-caching--webhooks)
    - [Practice Questions - Domain 1](#practice-questions---domain-1)
  - [2. Maven, CI/CD \& Modularity (25%)](#2-maven-cicd--modularity-25)
    - [2.1 Maven Build Optimization: Parent POM vs. BOM](#21-maven-build-optimization-parent-pom-vs-bom)
    - [2.2 Mule Maven Plugin \& Automated Deployments](#22-mule-maven-plugin--automated-deployments)
    - [2.3 MUnit Testing via Maven](#23-munit-testing-via-maven)
    - [2.4 Shared Libraries, Domains \& Custom SDKs](#24-shared-libraries-domains--custom-sdks)
    - [2.5 Custom API Policies](#25-custom-api-policies)
    - [Practice Questions - Domain 2](#practice-questions---domain-2)
  - [3. Observability \& Monitoring (15%)](#3-observability--monitoring-15)
    - [3.1 Health Check Endpoints](#31-health-check-endpoints)
    - [3.2 Logging Best Practices \& Log4j2](#32-logging-best-practices--log4j2)
    - [3.3 Dynamic Log Levels \& Log Aggregation](#33-dynamic-log-levels--log-aggregation)
    - [3.4 Correlation IDs \& Propagation](#34-correlation-ids--propagation)
    - [Practice Questions - Domain 3](#practice-questions---domain-3)
  - [4. Performance, Reliability \& Error Handling (27%)](#4-performance-reliability--error-handling-27)
    - [4.1 Object Store Persistence Across Deployment Options](#41-object-store-persistence-across-deployment-options)
    - [4.2 VM Queues vs. Anypoint MQ](#42-vm-queues-vs-anypoint-mq)
    - [4.3 HTTP Fault Tolerance \& Validation](#43-http-fault-tolerance--validation)
    - [4.4 Scatter-Gather \& Compensating Transactions](#44-scatter-gather--compensating-transactions)
    - [4.5 Client-Side Caching (Cache Scope)](#45-client-side-caching-cache-scope)
    - [Practice Questions - Domain 4](#practice-questions---domain-4)
  - [5. Security (20%)](#5-security-20)
    - [5.1 Secure Configuration Properties](#51-secure-configuration-properties)
    - [5.2 Keystores vs. Truststores](#52-keystores-vs-truststores)
    - [5.3 One-Way TLS vs. Mutual TLS (mTLS)](#53-one-way-tls-vs-mutual-tls-mtls)
    - [5.4 API Authentication (Basic Auth \& OAuth 2.0)](#54-api-authentication-basic-auth--oauth-20)
    - [Practice Questions - Domain 5](#practice-questions---domain-5)


---

## 1. API Management & Governance (13%)

### 1.1 API Versioning & Lifecycle
In Anypoint Platform, API versioning follows **Semantic Versioning (`MAJOR.MINOR.PATCH`)** principles, though REST API URLs typically only expose the Major version (e.g., `/api/v1/orders`).

* **Non-Breaking Changes (`MINOR` / `PATCH`):** Adding optional fields to a JSON payload, adding new endpoints, or fixing internal bugs. You update the RAML/OAS specification in Design Center, publish a new Exchange asset version (e.g., `1.0.1` or `1.1.0`), and update the API Instance in API Manager without changing the endpoint URL or breaking existing consumers.
* **Breaking Changes (`MAJOR`):** Removing fields, changing data types, making optional parameters mandatory, or altering response structures. This requires a new Major version (`2.0.0`), creating a **new API Instance** in API Manager, and deploying a parallel API implementation (`/api/v2/...`) while deprecating `v1`.

### 1.2 API Auto-Discovery
API Auto-Discovery links a running Mule application in Runtime Manager to a managed API configuration in API Manager. Without this configuration, policies applied in API Manager will not be enforced on the Mule runtime.

```xml
<api-gateway:autodiscovery 
    apiId="${api.id}" 
    ignoreBasePath="true" 
    doc:name="API Autodiscovery" 
    flowRef="api-main-flow" />
```

* **Key Exam Rule:** The Mule runtime requires valid **Anypoint Platform Organization Client ID and Client Secret** (`anypoint.platform.client_id` and `anypoint.platform.client_secret`) configured as runtime properties to communicate with API Manager and download policies.
* **Gatekeeper Feature:** By default, if the Mule runtime cannot connect to API Manager on startup to fetch policies, the **Gatekeeper** blocks all incoming requests with a `503 Service Unavailable` error to prevent unsecured access.

### 1.3 API Policies & Execution Order
Policies are executed in layers, wrapping the incoming request and outgoing response like an onion. **Order matters critically** for performance and security.

```text
[Client] -> [1. CORS] -> [2. Rate Limiting / Spike Control] -> [3. Auth (JWT / Client ID)] -> [4. Caching / Transformation] -> [Mule App]
```

1. **CORS:** Must execute first to handle browser preflight `OPTIONS` requests before authentication rejects them.
2. **Rate Limiting / Spike Control:** Protects backend CPU/memory by rejecting excess traffic early before expensive token validation occurs.
3. **Security / Authentication (JWT Validation, OAuth 2.0, Client ID Enforcement):** Verifies caller identity and permissions.
4. **Caching / Logging / Header Injection:** Runs only for authenticated, valid requests.

### 1.4 Server-Side Caching & Webhooks
* **HTTP Caching Policy (Server-Side):** Configured in API Manager. Caches HTTP responses based on a calculated key (usually HTTP Method + Request Path + Query Parameters + selected Headers). Subsequent identical requests return the cached response directly from the API Gateway without invoking the Mule backend flow.
* **Webhooks (HTTP Callbacks):** Used for long-running asynchronous processes. The client sends a request containing a `callbackUrl` (in headers or payload). The Mule API immediately returns `202 Accepted`, processes the job asynchronously (e.g., via VM or Anypoint MQ), and invokes the client's `callbackUrl` via an HTTP Request upon completion.

### Practice Questions - Domain 1

**Q1. A Mule application has API Auto-Discovery configured, and the `Rate Limiting` and `CORS` policies are applied in API Manager. Frontend web applications report that preflight `OPTIONS` requests are failing with `429 Too Many Requests` or `401 Unauthorized`. What is the most likely cause?**
* A) API Auto-Discovery `ignoreBasePath` is set to `false`.
* B) The `CORS` policy is ordered after the `Rate Limiting` and authentication policies.
* C) The Mule runtime Gatekeeper is blocking the `OPTIONS` method.
* D) `OPTIONS` requests are not supported by the HTTP Listener by default.
> **Correct Answer:** **B**. Policies execute in the exact order defined in API Manager. If `CORS` is placed after `Rate Limiting` or `Client ID Enforcement`, preflight `OPTIONS` requests (which do not carry authentication headers) are rejected before `CORS` can process them.

**Q2. What happens when a Mule 4 application with API Auto-Discovery starts up, but Anypoint Platform API Manager is temporarily unreachable due to a network outage?**
* A) The application fails to deploy and crashes immediately.
* B) The application starts and processes all requests without applying any policies until connectivity is restored.
* C) The application starts, but the Gatekeeper blocks incoming API requests with HTTP `503` until policies are retrieved.
* D) The application uses cached policies from Exchange indefinitely without error.
> **Correct Answer:** **C**. By default, Mule's Gatekeeper mechanism blocks incoming traffic (`503 Service Unavailable`) when an API is under management (`autodiscovery` is active) until the runtime successfully downloads the policy definitions from API Manager.

---

## 2. Maven, CI/CD & Modularity (25%)

### 2.1 Maven Build Optimization: Parent POM vs. BOM
Managing dependencies across dozens of enterprise Mule microservices requires centralized version control.

| Feature | Parent POM (`<parent>`) | Bill of Materials (`BOM`) |
| :--- | :--- | :--- |
| **Inheritance Limit** | Single inheritance only (a `pom.xml` can only have **one** `<parent>`). | Multiple BOMs can be imported into a single `pom.xml`. |
| **What it shares** | Properties, `<build>` plugins, repositories, distribution management, and dependencies. | **Only** `<dependencyManagement>` version declarations. |
| **Syntax** | Declared at the root `<parent>` tag. | Declared inside `<dependencyManagement>` with `<type>pom</type>` and `<scope>import</scope>`. |

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.company.mule</groupId>
            <artifactId>enterprise-mule-bom</artifactId>
            <version>1.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 2.2 Mule Maven Plugin & Automated Deployments
The `mule-maven-plugin` packages the project as a `mule-application` JAR and automates deployments to any target runtime (CloudHub 1.0, CloudHub 2.0, Runtime Fabric, or Hybrid On-Premises).

```bash
# Standard automated deployment command via CI/CD
mvn clean deploy -DmuleDeploy   -Danypoint.username=${ANYPOINT_USER}   -Danypoint.password=${ANYPOINT_PASS}   -Denvironment=Production   -Dworkers=2   -DworkerType=MICRO
```

* **Deployment Models:**
  * **CloudHub 1.0:** `<cloudHubDeployment>`
  * **CloudHub 2.0:** `<cloudhub2Deployment>` (Deploys to Private/Shared Spaces using replicas instead of workers).
  * **Runtime Fabric (RTF):** `<runtimeFabricDeployment>`
  * **On-Premises / Hybrid:** `<armDeployment>`

### 2.3 MUnit Testing via Maven
MUnit tests run automatically during the Maven `test` lifecycle phase.

* **Skip MUnit tests during build:** `mvn clean package -DskipMUnitTests` (Note: `-DskipTests` skips standard JUnit tests, whereas `-DskipMUnitTests` specifically skips MUnit suites).
* **Enforce Code Coverage:** Configured inside the `munit-maven-plugin` using `<coverage><runCoverage>true</runCoverage><failBuild>true</failBuild></coverage>`.

### 2.4 Shared Libraries, Domains & Custom SDKs
* **Mule Domain Project (`mule-domain`):** Shares global configurations (HTTP Listeners, VM queues, DB connections) across multiple apps deployed to the **same On-Premises Mule Runtime**. **Not supported in CloudHub or RTF.**
* **Shared Libraries / Mule Plugins:** Reusable XML flows, subflows, error handlers, or DataWeave modules packaged as a JAR (`<classifier>mule-plugin</classifier>`) and imported into `pom.xml` as a standard dependency. Works across **all deployment targets** (CloudHub, RTF, On-Prem).
* **XML SDK vs. Java Mule SDK:**
  * **XML SDK:** Best for building custom connectors/processors by wrapping existing Mule components and DataWeave logic in XML.
  * **Java Mule SDK:** Best for building complex custom connectors requiring third-party Java libraries, custom connection pooling, or advanced streaming.

### 2.5 Custom API Policies
Built using the Maven archetype `mule-policy-archetype` and deployed to Anypoint Exchange. A custom policy consists of two mandatory files:
1. **`<policy-name>.yaml`:** Defines the configuration UI parameters shown in API Manager.
2. **`template.xml`:** Contains the execution logic using `<http-policy:source>` (wraps the inbound request/outbound response) and `<http-policy:execute-next/>` (passes execution to the next policy or the Mule application).

### Practice Questions - Domain 2

**Q1. An enterprise wants to share a common global error handler XML flow and reusable DataWeave transformation functions across 15 Mule applications deployed on CloudHub 2.0. Which approach meets this requirement?**
* A) Package the shared resources as a Mule Domain Project and deploy it to CloudHub 2.0.
* B) Package the shared resources as a Mule Plugin (`<classifier>mule-plugin</classifier>`), publish it to Exchange, and add it as a Maven dependency in each application's `pom.xml`.
* C) Place the XML and DataWeave files in a shared Object Store v2 bucket.
* D) Import the files directly from GitHub at runtime using the HTTP Request connector.
> **Correct Answer:** **B**. Mule Domain Projects are strictly for On-Premises/Hybrid runtimes and are not supported in CloudHub 1.0 or 2.0. Packaging reusable flows/DataWeave as a `mule-plugin` dependency allows any Mule application to import and reference them via `<import file="..."/>`.

**Q2. You need to standardize the versions of 20 internal connectors and modules across multiple Mule projects that already inherit from different department-specific Parent POMs. What is the cleanest Maven solution?**
* A) Replace all department Parent POMs with a single global Parent POM.
* B) Create a Bill of Materials (BOM) POM and import it inside the `<dependencyManagement>` section of each project with `<scope>import</scope>` and `<type>pom</type>`.
* C) Add all 20 connectors directly to the `<dependencies>` section of every project without version tags.
* D) Configure the versions inside each project's `mule-artifact.json` file.
> **Correct Answer:** **B**. Maven only allows a single `<parent>` per project. A BOM imported via `<dependencyManagement>` centralizes version control without forcing every project to download unused dependencies or change its existing Parent POM.

---

## 3. Observability & Monitoring (15%)

### 3.1 Health Check Endpoints
Production-ready APIs expose two distinct health endpoints (typically under `/health` or `/system`):

* **Liveness Probe (`/alive`):** Lightweight endpoint returning `200 OK` immediately. Verifies only that the Mule JVM and HTTP Listener are running and responsive. Does **not** call downstream systems.
* **Readiness Probe (`/ready`):** Deep health check that verifies connectivity to critical dependencies (Databases, Salesforce, Anypoint MQ, downstream APIs). If a dependency is down, it returns `503 Service Unavailable` so load balancers stop routing traffic to that worker until recovered.

### 3.2 Logging Best Practices & Log4j2
* **Asynchronous Logging:** Always use `<AsyncLogger>` or `<AsyncRoot>` in `src/main/resources/log4j2.xml` so disk/network I/O does not block Mule reactive event processing threads.
* **Structured JSON Logging:** Use the JSON Logger module or Log4j2 `JSONLayout` to output machine-readable logs (including `correlationId`, `timestamp`, `environment`, `payload` metadata) for easy ingestion by Splunk, ELK, or Datadog.
* **Data Masking:** Never log raw sensitive fields (PII, passwords, tokens, credit cards). Mask sensitive fields using DataWeave (`mask` function or pattern matching) before passing data to the Logger component.

### 3.3 Dynamic Log Levels & Log Aggregation
* **Changing Log Levels Without Restart:** In CloudHub/Runtime Manager, navigate to **Settings -> Logging** and set specific package levels (e.g., `org.mule.service.http.impl.service.HttpMessageLogger` to `DEBUG`) at runtime without redeploying the application.
* **Custom Log Appenders (CloudHub):** To send logs to external tools (Splunk/ELK) from CloudHub 1.0, you must **disable CloudHub Logs** in Runtime Manager settings and configure custom appenders in `log4j2.xml` (e.g., `Http` or `Socket` appenders).

### 3.4 Correlation IDs & Propagation
Mule 4 automatically generates a unique `correlationId` when an event enters a source (e.g., HTTP Listener, VM Listener).

* **Automatic Propagation:** When making outbound HTTP calls using the **HTTP Request** connector, Mule automatically sends the `x-correlation-id` header with the current `correlationId`.
* **Incoming Custom Headers:** If an external client sends a different trace header (e.g., `X-Request-ID`), configure the HTTP Listener's **Correlation ID Generator** or read `attributes.headers.'x-request-id'` to preserve end-to-end traceability across microservices.

### Practice Questions - Domain 3

**Q1. A Mule application deployed on CloudHub 1.0 needs to forward application logs directly to an external Splunk HTTP Event Collector (HEC) using a custom `log4j2.xml` configuration. However, logs are not appearing in Splunk. What configuration step is required in Runtime Manager?**
* A) Set the application log level to `TRACE` in `mule-artifact.json`.
* B) Disable the default CloudHub logging option in Runtime Manager under the application's Logging settings.
* C) Wrap every Logger component inside an Async scope in the Mule XML flow.
* D) Add the Splunk HEC token to the `anypoint.platform.client_secret` property.
> **Correct Answer:** **B**. By default, CloudHub overrides custom `log4j2.xml` appenders to route logs to the Anypoint Runtime Manager console. To use custom Log4j2 appenders (such as Splunk or ELK), you must explicitly disable CloudHub logs in Runtime Manager (which requires an Anypoint Titanium subscription or specific entitlement).

**Q2. System API A calls Process API B via HTTP Request, which then calls Experience API C. How does Mule 4 maintain transaction traceability across all three APIs by default?**
* A) It embeds the correlation ID inside the JSON payload body automatically.
* B) It automatically propagates the `correlationId` via the `x-correlation-id` HTTP header on outbound HTTP Requests and reads it on inbound HTTP Listeners.
* C) It stores the correlation ID in Object Store v2 and queries it on every HTTP request.
* D) Traceability is disabled by default and requires a custom Java SDK interceptor.
> **Correct Answer:** **B**. Mule 4 natively handles `x-correlation-id` propagation across HTTP Listeners and HTTP Request connectors out of the box.

---

## 4. Performance, Reliability & Error Handling (27%)

### 4.1 Object Store Persistence Across Deployment Options
Object Store (OS) stores key-value state across requests (e.g., watermarks, OAuth tokens, idempotency keys).

| Deployment Target | Default Behavior (Persistent = true) | How State is Shared Across Nodes/Workers |
| :--- | :--- | :--- |
| **CloudHub 1.0 / 2.0** | Uses **Object Store v2 (OSv2)** if enabled during deployment; otherwise uses local worker memory/disk (lost on restart). | **OSv2** automatically shares keys across all workers/replicas in the same region/environment. |
| **Runtime Fabric (RTF)** | Uses an internal distributed persistence layer backed by Anypoint RTF persistence gateway. | Automatically shared across all replicas of the application. |
| **On-Premises Cluster** | Uses Hazelcast distributed memory/disk grid across cluster nodes. | Automatically shared across all nodes in the Mule Cluster. |
| **On-Premises Standalone** | Stored on local disk (`$MULE_HOME/.mule/<app>/objectstore`). | Not shared (single server only). |

* **OSv2 Key Limits:** Max key size: 256 chars; Max value size: **10 MB**; Default TTL: **30 days** (rolling TTL if accessed within the window, unless static TTL is configured).

### 4.2 VM Queues vs. Anypoint MQ
* **VM Connector:** In-memory or disk-backed queues local to the Mule runtime.
  * *Use Case:* Intra-application asynchronous processing, decoupling flows within the same app, or sharing messages across apps in an On-Premises Cluster (via Mule Domain). **Cannot share messages between separate apps in CloudHub.**
* **Anypoint MQ:** Cloud-native, multi-tenant enterprise messaging broker.
  * *Use Case:* Inter-application messaging across CloudHub, RTF, and On-Premises. Supports FIFO queues, Exchanges (pub/sub), Dead Letter Queues (DLQ), and message TTL.

### 4.3 HTTP Fault Tolerance & Validation
* **Until Successful Scope:** Retries failed operations synchronously up to `maxRetries` times with a `millisBetweenRetries` delay. Only retries when an error is raised by the internal processor.
* **HTTP Status Code Validator:** By default, the HTTP Request connector throws `HTTP:BAD_REQUEST`, `HTTP:NOT_FOUND`, `HTTP:INTERNAL_SERVER_ERROR`, etc., for any status `>= 400`. You can customize `responseValidator` (e.g., `200..404`) if `404 Not Found` should be treated as a valid business outcome rather than an exception.
* **Validation Module:** Throws `VALIDATION:*` errors (e.g., `VALIDATION:INVALID_NUMBER`, `VALIDATION:NULL`).
  * `validation:all` executes **all** nested validations and aggregates all error messages into a single exception, rather than failing on the first error.
* **JSON & XML Schema Validation:** Validates incoming payloads against `.json` (JSON Schema) or `.xsd` (XML Schema) files before processing business logic.

### 4.4 Scatter-Gather & Compensating Transactions
The **Scatter-Gather** router executes multiple routes concurrently in parallel threads and aggregates the results into an object indexed by route (`0`, `1`, `2`, ...).

* **Failure Behavior:** If one route fails, Scatter-Gather **does not cancel** the remaining running routes. It waits for all routes to complete or time out, then throws a **`MULE:COMPOSITE_ROUTING`** error.
* **Accessing Partial Results for Compensation:** Inside the `On Error Propagate` or `On Error Continue` scope, you can inspect which routes succeeded and which failed to trigger **compensating transactions** (rollbacks):

```dataweave
%dw 2.0
output application/json
---
{
  // Returns the successful payload of Route 0 (null if Route 0 failed)
  route0Result: error.errorMessage.payload.results['0'],
  
  // Returns the error object of Route 1 (null if Route 1 succeeded)
  route1Error: error.errorMessage.payload.failures['1']
}
```

### 4.5 Client-Side Caching (Cache Scope)
The **Cache Scope** wraps expensive operations (e.g., slow database queries or external REST calls) inside a Mule flow.
* **Cache Key:** Generated from the incoming message payload (by default using SHA256 hash) or a custom DataWeave expression (`keyGenerationExpression`).
* **Non-Repeatable Streams:** Cache Scope only caches **repeatable** payloads. If a payload is a non-repeatable stream, it cannot be cached.
* **Multi-Worker Sharing:** By default, Cache Scope uses an in-memory Object Store isolated to each worker. To share cached responses across multiple CloudHub workers, reference a **Persistent Object Store** backed by **OSv2**.

### Practice Questions - Domain 4

**Q1. A Scatter-Gather router executes three parallel routes: Route 0 inserts a record into Salesforce, Route 1 inserts a record into a Database, and Route 2 calls an external REST API. Route 0 and Route 1 succeed, while Route 2 fails with `HTTP:TIMEOUT`. How can the Mule application roll back the Database insert from Route 1?**
* A) Wrap the Scatter-Gather in a `Try` scope with `transactionalAction="ALWAYS_BEGIN"`; Mule will automatically roll back Salesforce, Database, and HTTP calls.
* B) In an `On Error` handler catching `MULE:COMPOSITE_ROUTING`, check `error.errorMessage.payload.results['1']` and execute a compensating SQL `DELETE` statement if Route 1 succeeded.
* C) Set `failFast="true"` on the Scatter-Gather so Route 0 and Route 1 are aborted before committing.
* D) Access `payload['1']` directly inside the `On Error Propagate` scope to retrieve the Database insert ID.
> **Correct Answer:** **B**. XA transactions cannot span non-transactional REST APIs, and `payload` is overwritten by the error context during a `MULE:COMPOSITE_ROUTING` failure. Successful route outputs are preserved inside `error.errorMessage.payload.results['<index>']`, allowing you to run compensating logic.

**Q2. Two separate Mule applications (`Order-API` and `Fulfillment-API`) are deployed to CloudHub 2.0 and need to exchange asynchronous messages reliably with Dead Letter Queue (DLQ) support for poisoned messages. Which messaging solution should be used?**
* A) Persistent VM Queues shared between both applications.
* B) Anypoint MQ with a configured Dead Letter Queue.
* C) Object Store v2 polling every 5 seconds.
* D) Scatter-Gather router connecting both APIs.
> **Correct Answer:** **B**. VM queues cannot be shared across different Mule applications in CloudHub 1.0 or 2.0. Anypoint MQ is the standard cloud messaging service for cross-application asynchronous decoupling and natively supports Dead Letter Queues.

---

## 5. Security (20%)

### 5.1 Secure Configuration Properties
Sensitive credentials (passwords, API keys, client secrets) must never be stored in plain text in source control.

1. Encrypt values using the **Mule Secure Properties Tool** JAR (`java -cp secure-properties-tool.jar com.mulesoft.tools.SecurePropertiesTool string encrypt Blowfish CBC <key> <value>`).
2. Store encrypted values in `config-prod.yaml` wrapped with `![...]`:
   ```yaml
   db:
     password: "![n8s7d9f8s7d9f8s7d9f==]"
   ```
3. Reference them in Mule XML using the `secure::` prefix: `${secure::db.password}`.
4. Pass the decryption key (`${secure.key}`) at runtime via Runtime Manager properties, and mask it in the UI by adding it to `mule-artifact.json`:
   ```json
   {
     "minMuleVersion": "4.4.0",
     "secureProperties": ["secure.key", "anypoint.platform.client_secret"]
   }
   ```

### 5.2 Keystores vs. Truststores
Understanding the exact difference between a Keystore and a Truststore is heavily tested on the exam.

* **Keystore:** Contains the application's **own private key and public certificate** (identity). Used to prove who the application is during a TLS handshake.
* **Truststore:** Contains the **public certificates (or CA root/intermediate certificates) of external parties** that the application trusts. Used to verify the identity of remote servers or clients.

| Format | Extension | Notes |
| :--- | :--- | :--- |
| **PKCS12** | `.p12` / `.pfx` | Industry standard, language-neutral format recommended for modern Mule 4 deployments. |
| **JKS** | `.jks` | Java KeyStore proprietary format (legacy, still supported by Mule `keytool`). |

### 5.3 One-Way TLS vs. Mutual TLS (mTLS)
* **One-Way TLS (Standard HTTPS):**
  * **Server (HTTP Listener):** Requires a **Keystore** (presents its server certificate).
  * **Client (HTTP Request):** Requires a **Truststore** (validates the server's certificate; if signed by a public CA like DigiCert/Let's Encrypt, the default JVM truststore handles this automatically).
* **Mutual TLS (mTLS / Two-Way TLS):** Both client and server authenticate each other using certificates.
  * **Server (HTTP Listener):** Requires **both** a **Keystore** (its own identity) AND a **Truststore** (contains the Client's public cert or Client CA to validate incoming callers).
  * **Client (HTTP Request):** Requires **both** a **Truststore** (validates the server) AND a **Keystore** (presents its own client certificate and private key to the server).

### 5.4 API Authentication (Basic Auth & OAuth 2.0)
* **Basic Authentication:** Configured directly on the HTTP Request connector's Authentication tab (`Basic authentication`). Encodes `username:password` in Base64 inside the `Authorization: Basic <credentials>` header. **Must always be combined with HTTPS/TLS.**
* **OAuth 2.0 Client Credentials:** Configured directly in the global HTTP Request configuration under `Authentication -> OAuth2 Client Credentials`.
  * You provide `clientId`, `clientSecret`, `tokenUrl`, and optional `scopes`.
  * **Built-in Token Management:** Mule 4 automatically requests the bearer token, caches it in an internal Object Store, attaches `Authorization: Bearer <token>` to outbound calls, and automatically refreshes the token when it expires or receives a `401` response.

### Practice Questions - Domain 5

**Q1. A Mule application acts as an HTTPS client calling a partner bank's API that requires Mutual TLS (mTLS). The partner bank's server certificate is signed by a private Certificate Authority (CA), and the bank requires your Mule app to authenticate using a client certificate signed by your company's internal CA. How must the TLS Context on the Mule HTTP Request connector be configured?**
* A) Configure the Keystore with the partner bank's private CA certificate, and the Truststore with your Mule app's client certificate and private key.
* B) Configure the Truststore with the partner bank's private CA certificate, and the Keystore with your Mule app's client certificate and private key.
* C) Configure only the Keystore with both your client certificate and the bank's CA certificate.
* D) Configure only the Truststore with your client certificate's public key.
> **Correct Answer:** **B**. As the client in mTLS, your Mule application uses its **Truststore** to verify the remote server's certificate (requiring the bank's CA certificate) and uses its **Keystore** to present its own identity (requiring your client certificate and private key).

**Q2. You have encrypted the database password in `prod.yaml` using the Mule Secure Configuration Properties module, and passed the decryption key via the Runtime Manager property `encryption.key`. When checking Runtime Manager, you notice other developers can view the plain-text value of `encryption.key` in the Properties tab. How do you hide this value in the Runtime Manager UI?**
* A) Wrap the property value in `![...]` inside Runtime Manager.
* B) Add `"secureProperties": ["encryption.key"]` to the application's `mule-artifact.json` file and redeploy.
* C) Rename the property to `secure::encryption.key` in Runtime Manager.
* D) Move the key to `log4j2.xml` with masking enabled.
> **Correct Answer:** **B**. Listing property names inside the `secureProperties` array in `mule-artifact.json` instructs Anypoint Runtime Manager to mask their values in the UI once deployed.
