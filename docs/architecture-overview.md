# ARTEX Architecture Overview

## 1. Purpose

This document records the current high-level architecture model derived from the reviewed source snapshot and upstream documentation. It is an orientation document, not a complete code-level specification.

## 2. System context

ARTEX is an AI-assisted penetration-testing platform. At a high level, an operator interacts with a web console and API. Orchestration components interpret goals and coordinate work. Agent workers use tools to perform tasks in controlled execution environments. Network controls mediate outbound activity. Traffic and evidence are retained for findings and reports.

## 3. Logical components

| Layer | Components | Main responsibility | Security significance |
|---|---|---|---|
| Operator interface | Web UI, API | Accept operator requests and expose task state | Authentication, authorisation, input validation, session security |
| Control plane | MainAgent, goals, Planner, task engine, PostgreSQL | Interpret goals, plan intents, schedule work and persist state | High-value orchestration data and control decisions |
| AI execution | Workers, Norma integration, tools, LLM providers | Decide and execute tool calls in response to task context | Prompt injection, tool authority, untrusted output and provider data exposure |
| Execution boundary | Runner, Docker/Kubernetes backends, worker containers | Create, execute, stop and remove task environments | Privilege separation, container escape, host access and cross-task isolation |
| Network boundary | Per-task egress proxy, optional egress guard, recording/intercept proxy | Mediate outbound connections and capture traffic | Scope enforcement, SSRF, DNS/rebinding, redirect handling and audit integrity |
| Browser execution | Chromium, CDP proxy, Playwright/MCP paths | Browser-based interaction with targets | Browser control-plane exposure and subresource network isolation |
| Evidence/reporting | Traffic snapshots, evidence store, findings and report packages | Preserve observations and present results | Integrity, confidentiality, provenance and access control |
| External services | LLMs, web search, notifications, approved targets, Docker daemon | Provide external capabilities or receive requests/data | Third-party trust, data disclosure and supply-chain risk |

## 4. High-level workflow

1. An operator submits a goal through the console/API.
2. The control plane stores task state and goals.
3. The Planner derives work intents and constraints.
4. The task engine makes ready work available to logical Workers.
5. Workers interact with tools and external models.
6. Execution requests are routed through the configured execution boundary.
7. Task network traffic is subject to the applicable proxy and network controls.
8. Traffic, evidence, facts and findings are persisted and made available for reporting.

This sequence is a conceptual workflow. Exact call paths, concurrency, persistence semantics and optional branches must be verified component by component.

## 5. Execution architecture observations

The reviewed `docker-compose.sandbox.yml` describes a separation in which the main `artex` service does not mount the Docker socket, while `artex-runner` is the service that mounts it. The panel communicates with the Runner over an internal `runner-net` and supplies a Bearer token. The Runner creates task-specific worker and egress-proxy containers on task networks described as isolated and internal.

This is an important architectural separation, but it does not by itself prove that the Runner API, token handling, Docker operations, task identifiers, mounts or network policies are free from weaknesses.

## 6. Logical Workers versus containers

A logical Worker is an orchestration/agent concept. It should not be assumed to map one-to-one to a dedicated container. The reviewed architecture notes indicate that the execution environment can be task-scoped. Audit documentation must state the actual isolation unit for each execution path rather than using “per-worker isolation” loosely.

## 7. Components requiring deeper source review

- MainAgent and Planner tool registration and permissions
- Worker lifecycle and task scheduling
- Norma fork behaviour and dependency provenance
- Runner request validation and Docker backend operations
- Worker mounts, capabilities, namespaces, resource limits and user identity
- Egress policy construction, proxy enforcement and audit log handling
- Shared-browser deployment and subresource enforcement
- Evidence access, retention, export and report generation
- Database access patterns and secret lifecycle

## 8. Architecture confidence

The high-level component map is useful for directing the audit. It is not a substitute for tracing the implementation. Any diagram should identify optional or deployment-dependent components and should not imply that every deployment enables every control.
