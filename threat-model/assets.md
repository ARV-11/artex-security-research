# Asset Inventory

| ID | Asset | Why it matters | Security properties |
|---|---|---|---|
| A-01 | Docker daemon and host | Controls container lifecycle and may expose host resources | Integrity, availability, privilege containment |
| A-02 | Runner token | Authenticates calls to a Docker-privileged service | Confidentiality, integrity, rotation |
| A-03 | LLM/API credentials | Permit use of paid or private external services | Confidentiality, integrity, abuse prevention |
| A-04 | JWT signing key and sessions | Protect operator identity and sessions | Confidentiality, integrity, revocation |
| A-05 | PostgreSQL data | Stores tasks, goals, findings and other application state | Confidentiality, integrity, availability |
| A-06 | Task workspaces and uploads | May contain target data, scripts and tool output | Isolation, confidentiality, integrity |
| A-07 | Evidence and traffic captures | May contain secrets, personal data or exploitable details | Integrity, confidentiality, provenance |
| A-08 | Target-scope configuration | Defines authorised testing boundaries | Integrity, auditability |
| A-09 | Egress policy and audit logs | Constrain and record outbound activity | Integrity, enforcement, availability |
| A-10 | Browser session/CDP credentials | Control browser state and remote interaction | Confidentiality, integrity, isolation |
| A-11 | Agent transcripts and prompts | May contain target details, credentials or sensitive findings | Confidentiality, integrity |
| A-12 | Reports and exports | Package findings and evidence for users | Confidentiality, integrity, access control |
| A-13 | Dependency and build provenance | Determines code executed in privileged components | Integrity, authenticity |

This is an initial inventory. Add assets discovered during source review, especially mounted host paths, temporary files, caches, backups and operational logs.
