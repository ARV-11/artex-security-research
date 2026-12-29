# ARTEX Security Research

**Independent architecture review, threat modelling and source-code security assessment**

> Status: Research baseline established · Technical audit and validation in progress

This repository documents an independent, evidence-led security study of [ARTEX](https://github.com/BaaRai/ARTEX), an AI-assisted penetration-testing platform. The work examines how the system is structured, where trust boundaries exist, how security controls are implemented, and whether those controls support the security properties the architecture appears to require.

This is a research and learning project. It is **not** an official ARTEX audit, endorsement, certification, or statement that the upstream project is vulnerable or secure.

## Research objectives

1. Build an accurate model of ARTEX's components, data flows and trust boundaries.
2. Identify assets, threat actors, attack surfaces and security assumptions.
3. Review security-relevant implementation paths in source code.
4. Distinguish documented controls, source-confirmed behaviour, hypotheses and validated findings.
5. Validate candidate weaknesses only in an isolated, authorised lab.
6. Produce reproducible, actionable remediation guidance where evidence supports it.

## Assessment snapshot

| Item | Baseline |
|---|---|
| Research target | BaaRai/ARTEX |
| Source snapshot | `f2723d43a27d422cf73dfbbd9941fa08025d8bd3` |
| Snapshot date recorded in prior local checkout | 10 December 2026 |
| Primary implementation language | Go |
| Runtime/security technologies in scope | Docker, task containers, network egress controls, PostgreSQL, browser automation, LLM integrations |
| Method | Static source review first; controlled validation only after planning and authorisation |
| Current finding status | No independently validated vulnerabilities recorded in this baseline |

The repository archive used for the initial review was supplied separately and is not redistributed here. Re-check the commit and file contents against the upstream repository before treating any observation as current.

## Scope

### In scope

- Architecture and data-flow analysis
- API authentication and authorisation
- Runner and Docker privilege boundaries
- Worker-container isolation and task separation
- Egress proxy and network policy enforcement
- AI-agent tool execution and untrusted-content handling
- Browser/CDP isolation
- Evidence, findings, reporting and auditability
- Database, secrets and external integrations
- Deployment-dependent security assumptions

### Out of scope unless separately authorised

- Testing third-party targets
- Testing production deployments not owned or explicitly authorised by the researcher
- Denial-of-service or destructive testing
- Credential attacks against real accounts
- Publishing sensitive evidence, secrets or exploit details that could endanger users

All runtime validation must use a controlled local lab and systems owned by the researcher or explicitly authorised in writing.

## How to read this repository

| Document | Purpose |
|---|---|
| [`docs/architecture-overview.md`](docs/architecture-overview.md) | Components and high-level system structure |
| [`docs/data-flow-and-trust-boundaries.md`](docs/data-flow-and-trust-boundaries.md) | Data flows and boundary crossings |
| [`threat-model/README.md`](threat-model/README.md) | Threat-modelling method and current model |
| [`threat-model/threat-register.md`](threat-model/threat-register.md) | Initial threat scenarios and questions |
| [`security-audit/audit-plan.md`](security-audit/audit-plan.md) | Risk-based review sequence |
| [`security-audit/runner-docker.md`](security-audit/runner-docker.md) | Runner/Docker review plan and current observations |
| [`findings/README.md`](findings/README.md) | Evidence and finding classification rules |
| [`methodology/methodology.md`](methodology/methodology.md) | Research method, evidence standards and limitations |

## Evidence labels

Every substantive statement in the audit should be labelled as one of:

- **Source-confirmed:** directly supported by a specific source file and location.
- **Documented by upstream:** stated in upstream documentation or security policy; not necessarily independently verified in runtime.
- **Inference:** a reasoned interpretation of source or architecture, with assumptions stated.
- **Hypothesis:** a possible weakness requiring further investigation.
- **Validated finding:** reproduced under a documented, authorised test procedure.

A suspicious design is not automatically a vulnerability. A security control present in code is not automatically effective in every deployment.

## Research progress

- [x] Initial architecture walkthrough
- [x] Initial component and trust-boundary inventory
- [x] Initial risk-based audit plan
- [ ] Formal threat model and threat-register review
- [ ] Runner and Docker source audit
- [ ] Egress and network-control audit
- [ ] API authentication and authorisation audit
- [ ] AI execution and tool-boundary audit
- [ ] Browser isolation audit
- [ ] Evidence, reporting, database and secrets audit
- [ ] Controlled validation of selected hypotheses
- [ ] Final assessment and remediation summary

## Responsible disclosure

If a potential vulnerability appears to affect upstream ARTEX, do not publish exploit details or open a public issue before following the upstream project's current security-reporting process. The upstream `SECURITY.md` in the reviewed snapshot directs researchers to use GitHub's private vulnerability reporting channel and to include version/commit, environment, reproduction details and redacted evidence. Re-check the current policy before reporting.

## Disclaimer

This repository contains independent research notes. Findings, if any, apply only to the exact source revision and configuration conditions documented. They should not be generalised to other versions or deployments without verification.
