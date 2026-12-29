# Threat Model

## Objective

Identify what ARTEX must protect, where trust changes, who may attack it, and which security properties must hold. The model is preliminary and will be updated as source paths are traced.

## System assumptions

- ARTEX is an offensive-security platform and can execute tools against targets.
- Target systems and their content are untrusted unless explicitly controlled by the operator.
- LLM outputs and retrieved web content are untrusted inputs, not authority.
- The Runner has a higher privilege level than task workers because it controls Docker.
- Deployment options can change the active security boundary; conclusions must name the configuration.
- Research is performed against the supplied source snapshot and a controlled lab only.

## Assets

See [`assets.md`](assets.md).

## Threat actors

See [`threat-actors.md`](threat-actors.md).

## Attack surface

See [`attack-surface.md`](attack-surface.md).

## Threat register

See [`threat-register.md`](threat-register.md).

## Security objectives

1. Only authenticated and authorised operators can access protected resources.
2. A task cannot exceed its approved target scope.
3. Compromise of a Worker should not grant control of the Runner, Docker host, other tasks or sensitive application services.
4. The Runner should expose only the operations required to manage task environments.
5. Network egress should enforce the configured scope consistently, including DNS resolution, redirects and browser subresources where promised.
6. Untrusted target/model content must not grant itself new authority.
7. Secrets and sensitive task data should not be disclosed to unauthorised users or external providers.
8. Evidence and audit records should be protected against unauthorised modification and disclosure.
9. Security-relevant actions should be attributable and sufficiently durable for investigation.

## Modelling method

Use STRIDE as a prompt, not as a substitute for understanding the code: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege. For each scenario, record preconditions, affected assets, existing controls, evidence, residual uncertainty and validation status.
