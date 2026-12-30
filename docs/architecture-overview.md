# ARTEX System Architecture Overview

## 1. Purpose of this document

This document explains the major architectural areas of ARTEX, the responsibilities attributed to each area, and the relationships between them. It is intended to orient a technical reader before the component-level source review.

The diagram is a **simplified system-level model**, not a complete execution trace, deployment blueprint or guarantee that every installation enables every component.

![ARTEX System Architecture v2](assets/artex-system-architecture-v2.webp)

*Figure 1 — ARTEX system architecture v2. The diagram is a high-level interpretation of the reviewed source and project documentation. Individual connections and security guarantees are subject to source and deployment verification.*

## 2. Product context

ARTEX describes itself as a self-hosted, LLM-driven penetration-testing platform. Its documented operating model combines goal decomposition, planning, worker-based tool execution, asset and exploration knowledge, captured HTTP traffic, findings and reporting. It is designed to coordinate offensive-security tasks while applying scope rules, approval mechanisms, execution budgets and network controls.

The system is more than a user interface that forwards prompts to a language model. The upstream README describes a multi-stage workflow in which a planner dispatches work, workers execute tools, and observations are written back into linked knowledge structures.

## 3. Architectural layers

### 3.1 Client and API entry

**Primary responsibility:** provide the operator-facing interface and the server-side API boundary.

The web interface is served by the Go application. The documented deployment exposes the application on port `8787` (default loopback binding in the Compose configuration) and the traffic-recording service on `8788` (loopback-bound in the supplied Compose file). Requests from the user interface reach server-side handlers; the browser is not intended to invoke internal agent components directly.

Security questions:
- Which routes require authentication, and how are sessions invalidated?
- How are route permissions registered and enforced?
- Are object-level permissions checked for each task, finding and asset?
- Which endpoints accept URLs, files, archives or other attacker-influenced input?

### 3.2 Control plane

**Primary responsibility:** coordinate task state, goals, planning and work assignment.

The upstream README identifies a MainAgent, Goals agent, Planner and Task Engine. PostgreSQL is used for durable application state. The documented model includes an exploration graph for per-task reasoning/progress and a shared asset graph for target entities. Anchors associate exploration nodes with assets.

At a conceptual level:
- The MainAgent provides the primary agent/session orchestration context.
- The Goals agent manages goals and task planning context.
- The Planner evaluates progress and dispatches intents.
- The Task Engine assigns work to workers and handles results.
- PostgreSQL persists application records and graph-related state.

Exact call order, concurrency behaviour and transaction boundaries must be established from the relevant implementation, not inferred from the diagram.

### 3.3 AI execution layer

**Primary responsibility:** use LLM-backed agents and tools to perform assigned work.

The source tree includes agent orchestration, LLM policy and pool packages, transcript/recording functionality, tool integrations, interception and guard components. Workers execute assigned intents and can invoke tools such as shell, HTTP, browser and security utilities, subject to the configured execution model and controls.

The upstream documentation describes prompt-injection framing for tool output, scope and deny gates, human approvals, command-prefix rules and hierarchical budgets. These should be treated as documented design controls until their enforcement paths and bypass conditions have been reviewed.

### 3.4 Command execution boundary

**Primary responsibility:** execute task commands in disposable worker environments and mediate their network access.

The supplied Compose configuration separates the main `artex` service from `artex-runner`. The main application service does not mount the Docker socket in the reviewed Compose file. The Runner service does mount the Docker socket and is connected to an internal `runner-net`. The Compose comments describe the Runner as the only service mounting that socket in this deployment definition.

The Runner provisions task worker containers and associated egress proxy containers/networks. The worker image and egress proxy image are declared as build-only services in the Compose configuration and are instantiated by the Runner for tasks.

This is a critical trust boundary: compromise of a component with Docker-daemon access can have materially greater impact than compromise of an ordinary task worker. The exact blast radius depends on daemon permissions, host configuration, mounts and runtime controls.

### 3.5 Browser execution

**Primary responsibility:** support browser-driven interaction with web applications.

The architecture diagram separates browser execution from command-line worker execution. The source tree includes browser-related integration, extension and proxy components. The diagram represents Playwright/MCP automation, a CDP proxy, a shared browser and optional host-level egress guard.

The diagram's browser routing and isolation annotations must be checked against deployment configuration. In particular, a browser process may make network requests for page resources, redirects, WebSockets, downloads and other subresources; verifying only the initial navigation URL is insufficient to establish complete network isolation.

### 3.6 Evidence and reporting

**Primary responsibility:** preserve traffic and supporting evidence, associate it with findings, and present results.

The upstream README describes a recording MITM proxy, browser-extension capture, traffic snapshots, evidence, findings and report generation. The source tree includes `traffic/`, `evidence/`, `report/` and `archivestore/` packages, as well as evidence-verification command code.

A key distinction for the audit is that **integrity, provenance, availability and confidentiality are separate properties**. A cryptographic hash can help detect changes to an evidence object, but it does not by itself prevent unauthorised disclosure, deletion, substitution of metadata or loss of chain-of-custody context.

### 3.7 External services and trust boundaries

**Primary responsibility:** provide model inference, search, target connectivity and optional integrations outside the core application.

The upstream README documents support for external LLM providers and local/self-hosted model endpoints. The source tree also contains notification integrations, web-search functionality and other connectors. External services may receive prompts, task context, target-derived information, tool outputs or findings depending on configuration and the data sent by each call path.

The external-services area should therefore be treated as a data-egress boundary, not merely as a list of optional integrations.

## 4. High-level operational lifecycle

The following is a conceptual lifecycle, not a strict sequence for every code path:

1. An operator creates or selects a task through the web interface.
2. The API authenticates the request and applies applicable authorisation checks.
3. The control plane establishes task context and goal state.
4. The planner determines whether additional work is required and dispatches one or more intents.
5. A worker claims an intent and gathers relevant task/asset context.
6. The worker invokes tools through the available guard, interception and execution mechanisms.
7. Where sandbox execution is enabled and required, the application sends execution requests to the Runner, which provisions or manages task-scoped worker resources.
8. Network traffic may pass through task egress controls and/or recording components, depending on tool path and deployment.
9. Observations, assets, facts, findings and traffic evidence are persisted and linked.
10. Updated graph state can trigger further planning, or the task can be considered complete when the goal is satisfied.
11. Findings and evidence are made available through the application and reporting functions.

## 5. Architectural properties to validate

| Property | Why it matters | Evidence required |
|---|---|---|
| API authentication and authorisation | Prevents unauthorised use and cross-task access | Route registration, middleware, permission checks, tests |
| Runner isolation | Limits impact of task-worker compromise | Runner API, Docker create options, mounts, namespaces, privileges |
| Egress enforcement | Restricts outbound access to approved destinations | Proxy implementation, DNS/IP validation, network topology, deployment flags |
| Browser isolation | Prevents browser subresources bypassing policy | Browser launch config, proxy wiring, CDP path, guard deployment |
| LLM data governance | Controls disclosure to model providers | Provider call paths, prompt construction, redaction and configuration |
| Evidence integrity and access | Preserves trustworthy and confidential records | Hashing, storage permissions, export verification, access control |
| Secret protection | Reduces credential exposure | Key storage, encryption, environment propagation, logs and backups |

## 6. Known limits of this overview

- The diagram compresses multiple execution and network paths into one visual model.
- Deployment overlays and environment variables can materially change network topology and isolation.
- Optional services may be absent in a particular deployment.
- The source archive is a snapshot; findings may not apply to later releases.
- A source-level control does not establish that the operator has deployed the intended configuration.

## 7. Source map

Initial source locations for deeper review:

- Product and workflow description: `README.md`
- Security policy and documented security limitations: `SECURITY.md`
- Core deployment: `docker-compose.yml`, `docker-compose.sandbox.yml`, `docker-compose.egress.yml`, `docker-compose.desktop.yml`
- Agent orchestration: `agent/`
- API and authentication: `server/`, `server/perm/`, `cmd/artex/`
- Runner and sandbox: `sandbox/`, `cmd/artex-runner/`, `Dockerfile.runner`, `Dockerfile.worker`
- Egress: `egress/`, `egress-guard/`, `cmd/artex-egress-proxy/`, `Dockerfile.egress-proxy`
- Traffic/evidence/reporting: `traffic/`, `evidence/`, `report/`, `archivestore/`
- LLM policy and recording: `llmpolicy/`, `llmpool/`, `llmrec/`
- Browser and integrations: `extension/`, `chatbridge/`, `notify/`, relevant browser/MCP code under `agent/` and `cmd/`
