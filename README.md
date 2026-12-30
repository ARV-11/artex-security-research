# ARTEX Security Research

**Independent security architecture review and source-code audit of ARTEX**

This repository documents an independent, evidence-led review of ARTEX, a self-hosted, LLM-driven multi-agent penetration-testing platform. It is a research companion, not a fork, patch set, endorsement, certification, or claim of comprehensive security testing.

> **Assessment status:** Documentation and source-review project in progress. The presence of a control in source code or configuration is not, by itself, proof that the control is correctly deployed or effective in every environment. No vulnerability should be treated as confirmed unless a finding includes reproducible evidence.

## Scope and source baseline

The review is based on the ARTEX source archive supplied for this project. The archive contains the application source, configuration, documentation, tests, deployment files and web application. During initial lab setup, the source checkout was reported at commit `f2723d43a27d422cf73dfbbd9941fa08025d8bd3` (merge of PR #1238, dated 10 December 2026). Reconfirm this metadata against the actual checkout before publishing a release of this assessment; the supplied ZIP itself does not preserve Git history.

Primary upstream project: [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX). Consult upstream documentation and release notes for changes after the reviewed snapshot.

## What this project covers

- System architecture, component responsibilities and major data flows.
- Trust boundaries, privileged components and external dependencies.
- Threat modelling and attack-surface inventory.
- Source-code review of authentication, authorisation, execution isolation, egress controls, browser execution, evidence handling, persistence and integrations.
- Controlled validation of selected hypotheses in an isolated lab, where authorised and safe.
- Evidence-backed findings and practical remediation guidance.

## What this project does not claim

- That every code path, deployment mode, dependency or release has been audited.
- That the platform is secure or insecure as a whole.
- That a documented design guarantee is necessarily enforced in every deployment.
- That a potential weakness is exploitable without validation.
- That any third-party target was tested. Testing must be limited to owned or explicitly authorised systems.

## Repository guide

| Path | Purpose |
|---|---|
| `docs/` | Architecture, component descriptions and data-flow documentation |
| `threat-model/` | Assets, actors, trust boundaries, attack surfaces and threat register |
| `security-audit/` | Audit plan and component-specific review notes |
| `findings/` | Evidence-backed confirmed findings and unvalidated hypotheses |
| `methodology/` | Review method, evidence standard and references |
| `assets/` | Diagrams and supporting project visuals |

## Reading order

1. [`docs/architecture-overview.md`](docs/architecture-overview.md)
2. [`docs/component-catalogue.md`](docs/component-catalogue.md)
3. [`docs/data-flow-and-trust-boundaries.md`](docs/data-flow-and-trust-boundaries.md)
4. [`threat-model/README.md`](threat-model/README.md)
5. [`security-audit/audit-plan.md`](security-audit/audit-plan.md)
6. Component audit documents under `security-audit/`
7. Findings and methodology documents

## Evidence language

Every substantive statement should be labelled or written so its status is clear:

- **Source-confirmed:** directly supported by a specific source file, configuration or test.
- **Project-documented:** stated in upstream documentation; implementation still needs review where relevant.
- **Deployment-dependent:** depends on operator configuration, platform, network topology or optional services.
- **Hypothesis:** plausible risk that has not yet been demonstrated.
- **Validated finding:** supported by repeatable evidence under a documented test condition.

See [`methodology/evidence-standard.md`](methodology/evidence-standard.md).

## Safety and responsible use

ARTEX is an offensive-security platform. Review and validation must take place only against a local lab, systems you own, or targets covered by explicit written authorisation. Do not include credentials, tokens, customer data, unredacted traffic, or sensitive target information in this repository. Follow the upstream [Security Policy](https://github.com/BaaRai/ARTEX/blob/main/SECURITY.md) for reporting vulnerabilities to the maintainers.

## Disclaimer

This is an independent educational and research project. ARTEX and its associated marks and source remain the property of their respective owners. This repository does not imply affiliation with or approval by the upstream maintainers. See [`LICENSE`](LICENSE) and upstream licensing terms before redistributing any upstream material.
