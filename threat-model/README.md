# ARTEX Threat Model

## 1. Objective

This threat model identifies assets, threat actors, trust boundaries and plausible abuse scenarios for the ARTEX architecture. It is a working model to guide source review and controlled validation, not a declaration that each scenario is exploitable.

## 2. System under consideration

The system includes the operator UI and API, control-plane agents, worker/tool execution, Runner and Docker, egress controls, browser automation, LLM/search providers, database and filesystem persistence, traffic recording, evidence, reporting and optional integrations.

## 3. Security objectives

1. Only authenticated and authorised users can access application functions and task data.
2. A task cannot silently exceed its authorised target scope.
3. Untrusted model output and target content cannot bypass execution controls.
4. Compromise of a worker should not automatically grant host or cross-task access.
5. Privileged Runner operations are restricted to authenticated, authorised requests.
6. Outbound network access follows the configured scope and egress policy.
7. Secrets and sensitive target data are protected during processing, storage, export and notification.
8. Findings and evidence remain accurate, attributable and resistant to unauthorised modification.
9. Failures of security controls have documented and safe behaviour.

## 4. Method

The project uses an asset- and trust-boundary-led approach. For each threat, identify the actor, entry point, preconditions, affected assets, security impact, existing controls, evidence needed and residual uncertainty. Use STRIDE as a prompt for threat discovery, not as a substitute for understanding the application.

## 5. Related documents

- [`assets.md`](assets.md)
- [`threat-actors.md`](threat-actors.md)
- [`attack-surface.md`](attack-surface.md)
- [`threat-register.md`](threat-register.md)
- [`../docs/data-flow-and-trust-boundaries.md`](../docs/data-flow-and-trust-boundaries.md)
