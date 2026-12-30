# Data Flow and Trust Boundaries

## 1. Objective

This document identifies important information flows and the points where data crosses a privilege, process, network, storage or organisational boundary. It is a threat-modelling aid; validate each path against implementation and deployment before treating it as complete.

## 2. Data classes

| Data class | Examples | Security properties to protect |
|---|---|---|
| Identity and session data | User identity, JWT/session state, password-derived data | Confidentiality, integrity, expiry and revocation |
| Configuration and secrets | LLM keys, database credentials, signing/encryption keys, Runner token | Confidentiality, controlled rotation, least privilege |
| Task instructions | Goals, scope, allow/deny rules, approvals | Integrity, authorisation, provenance |
| Target-derived data | Domains, IPs, endpoints, banners, responses, files | Confidentiality, integrity, retention control |
| Agent context | Prompts, plans, tool results, transcripts | Confidentiality, prompt integrity, tenant/task isolation |
| Execution requests | Task IDs, argv, environment, tool arguments | Integrity, authorisation, injection resistance |
| Traffic evidence | HTTP requests/responses, headers, bodies, cookies | Confidentiality, integrity, provenance, retention |
| Findings and reports | Vulnerability descriptions, proof, severity, exports | Integrity, access control, confidentiality |
| Operational telemetry | Logs, audit events, errors, metrics | Avoid secret leakage; preserve investigation value |

## 3. Principal flows

### F1 — Operator to application

**Flow:** Browser UI → Go API → authentication and route-level authorisation → application handlers.

**Assets:** credentials, sessions, task data, findings and configuration.

**Threats:** session theft, broken access control, CSRF where applicable, injection, unsafe file upload, IDOR and information leakage.

**Review evidence:** route registration, middleware order, permission registry, object ownership checks, UI/API contract and tests.

### F2 — Control plane to persistence

**Flow:** MainAgent/planner/task services ↔ PostgreSQL and filesystem-backed runtime data.

**Assets:** goals, intents, graph nodes, findings, transcripts, secrets and task metadata.

**Threats:** cross-task access, SQL injection, unsafe deserialisation, inconsistent transactions, backup exposure and privilege confusion between the application and agent executor.

**Review evidence:** query construction, DB roles/DSN, migrations, transaction boundaries, file permissions and archive/restore paths.

### F3 — Agent to tools

**Flow:** Agent reasoning and tool selection → guard/intercept/target gate → tool execution path.

**Assets:** task scope, command arguments, credentials, target data and tool output.

**Threats:** prompt injection, confused deputy, scope bypass, unsafe command construction, tool permission escalation and policy gaps between tool types.

**Review evidence:** tool registration, permission mode, policy checks, approval flow, argv handling, untrusted-output framing and tests.

### F4 — Application to Runner

**Flow:** Main application → authenticated Runner HTTP API over internal runner network → Docker-backed task lifecycle.

**Assets:** Runner token, Docker daemon authority, task identity, workspace mounts and execution requests.

**Threats:** Runner token compromise, unauthorised task manipulation, task-ID confusion, request replay, command abuse and Docker daemon compromise.

**Source-confirmed deployment fact:** the supplied Compose definition places `artex-runner` on `runner-net`, mounts the Docker socket there, and configures the main `artex` service on both the application/default network and `runner-net`. The main `artex` service does not mount the Docker socket in that file.

**Review evidence:** `docker-compose.yml`, `sandbox/runner.go`, Runner client, authentication middleware, Docker create options and host socket permissions.

### F5 — Worker to target network

**Flow:** Worker tool → task network / task egress proxy → approved destination (as configured).

**Assets:** target data, scope policy, DNS results, proxy credentials and audit records.

**Threats:** SSRF, DNS rebinding, redirect abuse, IP-range bypass, protocol gaps, proxy bypass and cross-task network reachability.

**Review evidence:** proxy request parsing, DNS resolution, redirect handling, destination validation, network creation, firewall rules and deployment overlays.

### F6 — Browser to web application

**Flow:** Browser automation / CDP → browser process → target and subresource network requests, potentially through browser proxy and host egress guard.

**Assets:** cookies, session tokens, page content, downloaded files and target responses.

**Threats:** browser-to-local-network pivot, subresource bypass, WebSocket bypass, cookie disclosure, malicious downloads and CDP exposure.

**Review evidence:** browser launch arguments, proxy configuration, CDP authentication, host guard mode, network routes and real browser traffic tests in an owned lab.

### F7 — Application to LLM/search providers

**Flow:** Agent/planner/worker or model-list endpoint → configured LLM provider, local model endpoint or search provider.

**Assets:** prompts, task context, target information, tool outputs and possibly findings.

**Threats:** sensitive-data disclosure, malicious provider response, SSRF through configurable endpoints, redirect abuse and retention by external providers.

**Review evidence:** provider client, prompt construction, endpoint validation, proxy configuration, redaction, provider settings and privacy disclosures.

### F8 — Traffic and evidence to storage/reporting

**Flow:** Recording components → traffic snapshots/evidence storage → database findings and report/export functions → operator.

**Assets:** raw request/response bodies, cookies, credentials, proof-of-concept details and report files.

**Threats:** unauthorised read, tampering, evidence substitution, stored XSS, unsafe export paths, retention failures and metadata/content mismatch.

**Review evidence:** capture filters, redaction, storage permissions, hashes, verification commands, export paths, access checks and report rendering.

### F9 — Notifications and third-party integrations

**Flow:** Application events/findings → notification channels, webhooks or connected services.

**Assets:** finding summaries, target identifiers, report links, tokens and integration credentials.

**Threats:** SSRF, webhook abuse, credential leakage, untrusted template content and unintended disclosure to recipients.

**Review evidence:** destination validation, signing, secret storage, template escaping, recipient authorisation and outbound network policy.

## 4. Trust-boundary inventory

| Boundary | From → to | Why it is important |
|---|---|---|
| TB-01 | Operator browser → API | Public-facing application boundary |
| TB-02 | API/control plane → database and filesystem | Application data and secret persistence |
| TB-03 | Agent reasoning → tool execution | Untrusted model output can cause actions |
| TB-04 | Main application → Runner | Cross-service call into Docker-capable component |
| TB-05 | Runner → Docker daemon | Privileged host control boundary |
| TB-06 | Worker → egress proxy / target network | Network scope enforcement boundary |
| TB-07 | Browser → target and subresources | Browser-originated network access boundary |
| TB-08 | Application → LLM/search provider | External data disclosure boundary |
| TB-09 | Capture/evidence → storage/report | Sensitive evidence lifecycle boundary |
| TB-10 | Application → notification/third party | Outbound data and credential boundary |

## 5. Questions that remain open

1. Are all task-specific objects checked against the authenticated user's ownership or access rights?
2. Can a compromised worker influence Runner operations beyond its own task identifier?
3. Does every worker network path require the task egress proxy, including DNS, UDP and alternate protocols?
4. Does the browser's entire network stack use the expected proxy/guard path?
5. Which captured request/response fields are redacted before persistence, and which remain available to privileged operators?
6. Are transcript and LLM request/response recordings encrypted and access-controlled to the same standard as application secrets?
7. Can report generation or archive extraction follow attacker-controlled paths or render attacker-controlled HTML?
8. What happens when a proxy, guard, policy service or approval mechanism is unavailable: fail closed or fail open?

## 6. Diagram interpretation

The architecture diagram uses broad arrows for request/data movement and dashed or highlighted paths for optional, feedback or privileged flows. Do not infer exact protocol, directionality, synchronisation or enforcement solely from arrow placement. The implementation and deployment configuration take precedence.
