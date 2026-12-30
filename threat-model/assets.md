# Assets and Security Objectives

| ID | Asset | Examples | Confidentiality | Integrity | Availability |
|---|---|---|---|---|---|
| A-01 | User identity and sessions | Password-derived records, JWTs, session state | High | High | Medium |
| A-02 | Application secrets | LLM keys, DB credentials, Runner token, encryption keys | Critical | Critical | High |
| A-03 | Task scope and approvals | Allowed targets, deny rules, approval decisions | Medium | Critical | High |
| A-04 | Execution authority | Runner API, Docker daemon access, worker lifecycle | High | Critical | Critical |
| A-05 | Target data | Hostnames, IPs, endpoints, service details, responses | High | High | Medium |
| A-06 | Agent context and transcripts | Prompts, plans, tool output, model responses | High | High | Medium |
| A-07 | Evidence and traffic | HTTP bodies, headers, cookies, screenshots, files | Critical | Critical | High |
| A-08 | Findings and reports | Vulnerability details, PoCs, exports | High | High | Medium |
| A-09 | Asset/exploration graph | Assets, facts, intents, findings and links | Medium | High | High |
| A-10 | Audit and operational logs | Runner, egress, application and security events | Medium–High | High | High |
| A-11 | Integration credentials | Webhook, email, chat and provider tokens | Critical | High | Medium |
| A-12 | Host and deployment environment | Docker host, filesystem, network and backups | Critical | Critical | Critical |

## Notes

- Classification is a proposed assessment baseline, not an upstream classification scheme.
- Traffic evidence can contain authentication cookies, bearer tokens, personal data or other secrets. Treat it as highly sensitive even when the associated finding is low severity.
- The Docker socket and host environment are critical because they can provide authority beyond the application container.
- Availability matters: loss of the database, task workspace or evidence store can destroy task state and auditability.
