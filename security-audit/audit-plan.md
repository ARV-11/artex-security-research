# Security Audit Plan

## Prioritisation method

Priorities are provisional and based on privilege, potential blast radius, exposure to untrusted inputs, dependency of other controls, and impact if compromised. They are not severity ratings and may change when source evidence is collected.

## Review sequence

| Order | Area | Why it is prioritised | Core questions |
|---:|---|---|---|
| 1 | Runner and Docker | Runner has Docker socket access and manages task containers | Are requests authenticated, task-bound and constrained? Can a Worker reach or abuse the Runner? Are container settings fixed and safe? |
| 2 | Egress and network controls | Scope enforcement is central to an offensive-security platform | Are DNS, redirects, IP resolution and browser subresources consistently constrained? |
| 3 | Authentication and API authorisation | API controls protect task data and management operations | Are routes fail-closed? Are resource-level permissions enforced? Are sessions revocable? |
| 4 | AI execution and Norma | LLM/tool boundary can turn untrusted content into actions | Can untrusted content influence privileged tools? Are background tasks and shell tools confined? |
| 5 | Browser execution | Browser is exposed to hostile pages and complex subresource behaviour | Is CDP protected? Are browser navigation and subresources policy-enforced? |
| 6 | Evidence and reporting | Evidence may contain sensitive target data and must be trustworthy | Who can read/export it? Are integrity and provenance protected? |
| 7 | Database and secrets | Persistent data and keys are high-value assets | Are keys isolated, encrypted, rotated and excluded from logs/process environments? |
| 8 | External integrations and supply chain | External providers and dependencies create indirect trust | What data is shared? Are dependencies and images pinned and verified? |

## Standard review loop

For each component:

1. Define the security objective.
2. Identify inputs, outputs, callers and trust assumptions.
3. Trace the source path from entry point to sensitive operation.
4. Record controls and their enforcement points.
5. Identify bypass paths and configuration-dependent behaviour.
6. Form a specific, falsifiable hypothesis.
7. Design the least-risk validation that can establish or reject it.
8. Record evidence, limitations and remediation.

## Runner/Docker first-pass checklist

- [ ] Map Runner startup, listener binding and network attachment.
- [ ] Trace authentication middleware for every endpoint.
- [ ] Trace task ID validation and task-to-container mapping.
- [ ] Trace `exec`, `kill`, `delete`, recovery and MCP request paths.
- [ ] Review Docker client initialisation and socket path configuration.
- [ ] Review image selection and image trust assumptions.
- [ ] Review mounts, bind paths, tmpfs and workspace root confinement.
- [ ] Review user/group, capabilities, privileged flag, devices and security options.
- [ ] Review network creation, aliases, connectivity and cleanup.
- [ ] Review resource limits and request/body/time limits.
- [ ] Review Runner token generation, delivery, storage, logging and rotation.
- [ ] Review error handling and information disclosure.
- [ ] Review tests for negative cases and task isolation.

## Safety constraints

Static inspection is the default. Do not run ARTEX, start Docker containers, execute payloads, or probe external targets as part of this review unless a separate lab plan is approved. Any dynamic validation must be local, isolated, reversible and documented.
