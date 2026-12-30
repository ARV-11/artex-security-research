# Threat Register

This register records plausible scenarios for investigation. Status is **Open / Hypothesis** unless evidence is added. Severity is intentionally not assigned before validation.

| ID | Threat scenario | Affected assets | Existing / documented controls to inspect | Validation focus | Status |
|---|---|---|---|---|---|
| T-01 | A user accesses another user's task or evidence by changing an object identifier | A-01, A-05, A-07, A-08, A-09 | Route permissions and object-level ownership checks | Test cross-user access in isolated multi-user lab | Open |
| T-02 | A compromised worker accesses host or adjacent task resources | A-04, A-05, A-12 | Container isolation, mounts, UID/GID drop, capabilities, network isolation | Inspect Docker config and safely test only disposable lab | Open |
| T-03 | A compromised Runner abuses Docker daemon authority | A-02, A-04, A-12 | Runner token, internal network, endpoint auth | Review auth, task binding, socket exposure, host permissions | Open |
| T-04 | DNS rebinding or redirect behaviour bypasses destination restrictions | A-03, A-05, A-12 | Egress proxy destination validation and audit | Review resolution/dial/redirect validation and controlled tests | Open |
| T-05 | Browser subresources bypass the intended egress policy | A-03, A-05, A-06 | Browser proxy and optional host egress guard | Trace all browser network paths in a lab | Open |
| T-06 | Target content injects instructions that cause unsafe tool use | A-03, A-04, A-06 | Untrusted-output boundary, guard, target gate, approvals | Review prompt framing and policy enforcement across tools | Open |
| T-07 | LLM prompts or tool outputs disclose sensitive target data externally | A-02, A-05, A-06, A-08 | Provider configuration, optional recordings and redaction | Map payloads, provider selection, storage and retention | Open |
| T-08 | Symlink/path race redirects privileged file operations | A-05, A-07, A-12 | Path confinement and hardened staging | Review every root file operation and race window | Open |
| T-09 | Evidence is modified, substituted, deleted or disclosed | A-07, A-08, A-10 | Hashing, verification, filesystem/DB access controls | Verify object-to-metadata binding, access and retention | Open |
| T-10 | Webhook or provider URL causes SSRF or leaks credentials | A-02, A-11, A-12 | URL validation, redirect/dial checks, signing | Inspect each outbound client separately | Open |
| T-11 | Malicious dependency or build artifact compromises deployment | A-02, A-12 | Lockfiles, hashes, image digests, CI controls | Review workflow permissions, provenance and dependency changes | Open |
| T-12 | Report rendering interprets attacker-controlled finding content | A-07, A-08 | Escaping and sanitisation | Review HTML/PDF generation and UI rendering | Open |

## Updating this register

When a scenario is investigated, add source references, test conditions, result, residual risk and a link to a finding or audit note. Do not change a row to confirmed merely because a code smell or missing test was found.
