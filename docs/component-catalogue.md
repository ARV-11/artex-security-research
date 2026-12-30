# Component Catalogue

This catalogue is a navigation aid. It identifies major source areas and the questions they raise; it is not a complete package-by-package code walkthrough.

| Component / area | Main responsibility | Source locations to inspect | Security focus |
|---|---|---|---|
| Web UI | Operator interaction and task presentation | `web/` | XSS, session handling, API assumptions, sensitive data exposure |
| Go API/server | HTTP routes and application services | `server/`, `cmd/artex/` | Authentication, authorisation, input validation, SSRF, file handling |
| MainAgent | Agent/session orchestration | `agent/mainagent.go`, `agent/assembly.go`, `agent/session.go` | Prompt boundaries, tool permissions, context isolation |
| Planner / goals | Goal evaluation and intent planning | `agent/` | Untrusted state, over-scoping, unsafe planning, budget enforcement |
| Workers | Execute assigned intents | `agent/`, `sandbox/` | Tool abuse, task isolation, command construction, secret access |
| Guard / intercept / target gate | Control or approve tool actions | `guard/`, `intercept/`, `agent/` | Bypass, incomplete mediation, race conditions, policy consistency |
| Runner | Docker-backed task lifecycle and execution API | `sandbox/runner.go`, `cmd/artex-runner/`, `Dockerfile.runner` | Docker socket privilege, auth, task-ID isolation, request validation |
| Worker container | Executes task tools in a container | `Dockerfile.worker`, `sandbox/` | Capabilities, mounts, rootfs, resource limits, namespace isolation |
| Task egress proxy | Mediates worker outbound traffic | `egress/`, `cmd/artex-egress-proxy/`, `Dockerfile.egress-proxy` | DNS rebinding, redirects, IP validation, protocol coverage |
| Host egress guard | Optional host-level browser/egress enforcement | `egress-guard/`, `docker-compose.egress.yml` | Enforcement mode, bypass paths, host routing, fail-open behaviour |
| Browser execution | Browser automation and authenticated browsing | `extension/`, browser/MCP code | Subresource routing, CDP access, cookie/session exposure |
| Traffic recording | Captures HTTP traffic | `traffic/`, `llmrec/` | TLS handling, sensitive payload retention, integrity and access |
| Evidence | Evidence objects and verification | `evidence/`, `cmd/artex-evidence-verify/` | Hash validation, provenance, access control, export handling |
| Reporting | Finding/evidence presentation and exports | `report/` | Stored XSS, data leakage, export integrity, access control |
| Persistence | Relational and graph-backed state | `db/`, `db/migrations/` | SQL access, tenant boundaries, migrations, backup exposure |
| Secret management | Encryption and secret lifecycle | `config/`, `server/`, key-related code | Key storage, rotation, encryption scope, logging |
| Notifications | Outbound messages and webhooks | `notify/` | SSRF, template injection, credential leakage, recipient control |
| Ghidra integration | Optional reverse-engineering integration | `ghidra/`, `docker-compose.ghidra.yml` | Service exposure, authentication, artifact handling |
| Chat bridge | External chat interface | `chatbridge/` | Identity mapping, command authorisation, data disclosure |
| Knowledge and skills | Knowledge packs and agent skill content | `knowledge/`, `skills/` | Prompt injection, supply chain, unsafe instructions, licensing |

## Interpretation notes

- Package names indicate likely responsibility, not necessarily the full runtime boundary.
- A feature can span multiple packages and services.
- Tests are useful evidence of intended behaviour, but a passing test suite does not prove the absence of vulnerabilities.
- Optional integrations should be reviewed only in the configurations in which they are enabled, while documenting the risks of enabling them.
