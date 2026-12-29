# Initial Threat Register

Status values: `Open` = not yet investigated; `Under review` = source review underway; `Not substantiated` = evidence did not support the hypothesis; `Validated` = reproduced in an authorised lab; `Accepted risk` = documented decision by the responsible owner.

| ID | Scenario | Assets | Existing/documented controls to verify | Status |
|---|---|---|---|---|
| T-01 | A compromised Worker reaches the Runner and invokes task-management operations | A-01, A-02, A-06 | Internal network placement, Bearer auth, task ID validation, task ownership checks | Open |
| T-02 | Runner request handling permits an authenticated caller to affect another task | A-01, A-06 | Task identifier validation and backend task binding | Open |
| T-03 | Runner creates a container with unsafe mounts or privileges due to insufficient validation | A-01, A-06 | Fixed image/configuration, mount construction, capabilities, privilege flags | Open |
| T-04 | Worker compromises host or another task through an isolation weakness | A-01, A-06 | Non-root execution, dropped capabilities, read-only rootfs, namespaces, mounts and network isolation | Open |
| T-05 | Worker bypasses target scope through DNS rebinding, redirects or address translation | A-08, A-09 | Proxy policy, DNS checks/pinning, redirect checks, dial-time checks | Open |
| T-06 | Shared browser makes disallowed subresource requests | A-08, A-10 | Browser proxy and egress-guard enforcement configuration | Open |
| T-07 | Target content or prompt injection causes unauthorised tool use or scope expansion | A-08, A-11 | Untrusted-output boundaries, tool permissions, goal/target gates | Open |
| T-08 | Sensitive data is sent to an LLM/search/notification provider unexpectedly | A-03, A-07, A-11 | Provider selection, prompt construction, redaction and configuration | Open |
| T-09 | Evidence or audit logs are modified or disclosed | A-07, A-09, A-12 | Hashes, filesystem permissions, access checks, append/retention semantics | Open |
| T-10 | File path or symlink race redirects privileged file operations outside intended workspace | A-06, A-07, A-13 | Path confinement, os.Root use, symlink/hard-link checks, safe archive handling | Open |
| T-11 | Dependency or image compromise introduces malicious code into privileged components | A-13, A-01 | Version pinning, checksums, image digests, SBOM and provenance | Open |
| T-12 | API authentication is valid but resource-level authorisation is missing | A-04, A-05, A-12 | Route permission middleware and per-resource ownership checks | Open |

This register is a hypothesis backlog. No scenario in this table is a confirmed vulnerability.
