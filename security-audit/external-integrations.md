# External Integrations and Supply-Chain Security Review

## 1. Objective

Assess risks introduced by LLM providers, web-search endpoints, notification channels, chat bridges, Ghidra and other optional integrations, as well as dependencies and build artefacts.

## 2. Integration review checklist

For each integration, document:

- Whether it is enabled by default or optional.
- The process and trust level making the outbound request.
- Configurable endpoint, proxy and redirect behaviour.
- Data sent and secrets attached to the request.
- Authentication and signing mechanisms.
- Response parsing and untrusted-content handling.
- Timeouts, response-size limits and retry behaviour.
- Audit logging, retention and error redaction.
- Network policy and SSRF protections.

## 3. Supply-chain review

Inspect Go module dependencies, JavaScript lockfiles, container base images, downloaded binaries, GitHub Actions, build scripts and release artefacts. Record whether versions are pinned, hashes are verified, workflow permissions are minimal, provenance/SBOM information is produced, and secrets are isolated from untrusted pull-request workflows.

## 4. Important distinction

A dependency being pinned or checksummed improves reproducibility and tamper detection; it does not prove that the dependency is benign or free of vulnerabilities. An SBOM improves visibility; it does not itself remediate risk.

## 5. Status

**Review in progress.** No supply-chain compromise is asserted.
