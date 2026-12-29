# Data Flows and Trust Boundaries

## 1. Purpose

A trust boundary is a point where data or control crosses between components with different privileges, ownership, or trust assumptions. These crossings deserve explicit validation and monitoring.

## 2. Principal flows

| Flow | Data/control crossing | Main questions |
|---|---|---|
| Operator → Web/API | Credentials, goals, task configuration, uploaded content | Are identity, permissions, CSRF/origin assumptions and input validation correct? |
| API → Control plane | Task state, goals, constraints, intents | Can a caller modify or read another task's state? |
| Control plane → LLM provider | Prompts, context, target information, tool output, findings (depending on configuration) | What data leaves the deployment? Is it minimised and governed? |
| Worker → Runner | Task identifier, command arguments, execution requests | Is the caller authenticated and authorised for that task? Can a worker reach the Runner? |
| Runner → Docker daemon | Container lifecycle and execution operations | Can the Runner be induced to create unsafe containers or expose host resources? |
| Worker → Egress proxy | HTTP/SOCKS or other supported outbound traffic | Are destinations, redirects and resolved addresses checked consistently? |
| Browser → Target | Navigation and subresource requests | Does policy cover all browser-originated requests, not only top-level navigation? |
| Traffic/evidence → Storage | Request/response data, snapshots, evidence, metadata | Are sensitive values redacted, access-controlled and integrity-protected? |
| ARTEX → Notifications | Finding/task summaries and potentially sensitive metadata | What is sent to third-party messaging/email services? |
| Scanner output → Asset graph | Discovered hosts, scope metadata, findings | Is scanner-supplied scope trusted, revalidated or constrained by task allow-lists? |

## 3. Important trust boundaries

### TB-01: Operator to API

Authentication and authorisation must be enforced on every protected route. Route registration and permission mapping need to fail closed. Resource-level ownership checks are separate from login authentication.

### TB-02: AI context to tool execution

Target content, web pages, tool output and model-generated instructions are untrusted. The system must not let untrusted content silently expand scope or obtain authority beyond the operator-approved task.

### TB-03: Worker to Runner

The Worker is a lower-trust execution environment. The Runner is a higher-privilege service with Docker access. Network reachability, token secrecy, request validation and task-level authorisation are central questions.

### TB-04: Runner to Docker daemon

The Docker socket grants the Runner a powerful control interface. The audit must determine whether the Runner exposes only narrowly scoped operations and validates every request before invoking Docker.

### TB-05: Worker to outbound network

A task-specific egress proxy and any host-level egress guard are distinct enforcement layers. The audit must establish which paths are mandatory, bypass-resistant and active in each supported deployment mode.

### TB-06: Shared browser to network

Top-level URL validation does not necessarily constrain subresources, redirects, WebSockets, service workers or browser-initiated fetches. Deployment documentation states that full shared-browser subresource isolation depends on the egress-guard enforcement configuration; this must be checked against the exact revision and deployment.

### TB-07: Application to external providers

LLM, search and notification providers are external trust domains. The data sent, retention expectations and configuration options must be documented.

### TB-08: Application to persistent storage

Database rows, evidence blobs, traffic snapshots, logs and exported reports can contain sensitive information. Integrity and confidentiality are separate properties.

## 4. Data classification proposal

| Class | Examples | Handling expectation |
|---|---|---|
| Public | Public documentation, non-sensitive project metadata | May be published when licence permits |
| Internal | Architecture notes, task metadata, operational logs | Limit access and redact before sharing |
| Sensitive | Credentials, tokens, private keys, raw traffic, target details, LLM transcripts | Never commit; minimise, encrypt where appropriate and restrict access |
| High impact | Host credentials, Docker socket access, database keys, evidence of exploitable third-party weaknesses | Strictly protect; disclose only through authorised channels |

## 5. Diagram guidance

The maintained architecture diagram should visually distinguish:

- Main application from the Docker-privileged Runner.
- Worker container from egress proxy container.
- Task egress proxy from traffic-recording/intercept proxy.
- Shared-browser path from worker execution path.
- Optional host egress guard from mandatory components.
- External providers and approved targets from internal services.

Use solid lines for source-confirmed flows and dashed lines for optional, inferred or deployment-dependent flows. Add a legend and annotate sensitive data flows to external providers.
