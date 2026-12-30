# Security Audit Plan

## 1. Objective

Perform a structured, source-led security review of ARTEX and validate selected security hypotheses in an isolated, authorised environment. The objective is to understand security boundaries and assess whether implemented controls support the documented design.

## 2. Review principles

- **Source first:** map code paths before running components or tools.
- **Least-risk validation:** use local fixtures and disposable lab resources.
- **No unauthorised targets:** never test public third-party systems without written permission.
- **Evidence over assumptions:** record exact file paths, symbols, configuration and test results.
- **Separate design from implementation:** documentation is evidence of intent, not proof of enforcement.
- **Avoid false positives:** identify preconditions, mitigations and deployment dependencies.
- **Reproducibility:** record versions, commands, environment and expected/actual outcomes.

## 3. Scope

### In scope

- Authentication, session handling and API authorisation.
- Runner authentication and Docker-backed execution.
- Worker isolation and filesystem boundaries.
- Egress proxy, DNS/IP validation and network topology.
- Browser automation and browser-originated network paths.
- Agent/tool policy, prompt-injection boundaries and approvals.
- LLM provider endpoints and data disclosure.
- Evidence capture, storage, verification and reporting.
- Database, secrets, notifications and external integrations.
- Build/deployment configuration relevant to runtime security.

### Out of scope unless separately authorised

- Testing third-party targets or external provider infrastructure.
- Destructive testing against production deployments.
- Denial-of-service or high-volume scanning.
- Social engineering, credential phishing or physical testing.
- Claims about releases other than the reviewed snapshot without revalidation.

## 4. Prioritised workstreams

| Priority | Workstream | Reason |
|---|---|---|
| 1 | Runner and Docker boundary | High privilege and potentially large host-level blast radius |
| 2 | Egress proxy and network controls | Core target-scope and SSRF boundary |
| 3 | Authentication and API authorisation | Protects all user/task data and privileged operations |
| 4 | AI execution, guard and tool policy | Model/target content can influence real actions |
| 5 | Browser execution | Cookies and subresource traffic create complex network paths |
| 6 | File handling and archives | Path and symlink issues can cross privilege boundaries |
| 7 | Evidence, traffic and reporting | Sensitive data, integrity and provenance |
| 8 | Database, secrets and integrations | Credential protection and external data flows |
| 9 | Build and supply chain | Dependency and artifact trust |

## 5. Workflow for each component

1. Identify entry points, callers and trust level.
2. Read implementation and adjacent tests.
3. Trace input from source to security-sensitive sink.
4. Identify policy checks and whether they are mandatory, centralised and complete.
5. Review error paths, timeouts, redirects, concurrency and cleanup.
6. Compare code with documentation and deployment files.
7. Write hypotheses with explicit preconditions.
8. Design a safe, minimal validation test.
9. Record evidence and assess impact.
10. Draft remediation and regression-test suggestions.

## 6. Deliverables

- Architecture and data-flow documentation.
- Threat model and attack-surface inventory.
- Component audit notes.
- Reproducible confirmed findings, if any.
- A separate list of unvalidated hypotheses and observations.
- Executive summary and remediation priorities after the review is complete.

## 7. Completion criteria

A workstream is not complete merely because its document exists. It is complete when relevant code paths, deployment assumptions, tests, failure modes and residual uncertainties are documented. Any confirmed finding must meet the evidence standard in `../methodology/evidence-standard.md`.
