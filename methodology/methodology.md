# Audit Methodology

## 1. Approach

This project uses a structured, source-led security review supported by threat modelling and controlled validation. It is designed to produce a traceable assessment rather than a list of speculative issues.

## 2. Stages

### Stage A — Establish the baseline

Record source snapshot, commit, release, dependencies, build inputs and deployment configuration. Identify what is and is not included in the assessment.

### Stage B — Understand architecture

Map components, responsibilities, data flows, trust boundaries, privileged processes and external services. Compare the diagram with source and deployment definitions.

### Stage C — Threat model

Identify assets, actors, entry points, abuse cases and security objectives. Prioritise based on privilege, exposure, impact and likelihood.

### Stage D — Static source review

Trace untrusted inputs through parsing, validation, authorisation and security-sensitive sinks. Review error paths, concurrency, cleanup and tests.

### Stage E — Controlled validation

Use a local disposable lab and synthetic data. Validate only hypotheses for which a safe, bounded test can be designed. Record exact environment and expected/actual results.

### Stage F — Findings and remediation

Write findings only when evidence meets the required standard. Explain root cause, impact, preconditions, affected versions, reproduction, remediation and regression tests.

### Stage G — Final assessment

Summarise confirmed findings, positive controls, unresolved risks, limitations and recommendations. Avoid broad security claims unsupported by the review.

## 3. Risk prioritisation

Use a recognised severity framework such as CVSS where sufficient information exists, but do not mechanically assign a score from a code smell. Consider attack vector, required privileges, user interaction, scope, confidentiality, integrity, availability, affected deployment modes and compensating controls. State uncertainty.

## 4. Reproducibility record

For each review or test, record:

- Source commit/release and file path.
- Function, route, configuration key or line range.
- Host OS, runtime, Docker/Podman version and deployment overlays.
- Relevant environment variables (redact secret values).
- Test data and preconditions.
- Commands or request details, sanitised as necessary.
- Expected and actual result.
- Logs, screenshots or other evidence references.
- Cleanup performed and residual uncertainty.

## 5. Safety

No tests against third-party systems without written authorisation. No destructive tests against production. Avoid exploit payloads that can damage the host or disclose real data. Keep all credentials and sensitive evidence out of Git.
