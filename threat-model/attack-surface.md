# Attack Surface Inventory

| Surface | Entry point / interface | Trust concern | Audit focus |
|---|---|---|---|
| Web/API | HTTP routes, uploads, WebSocket endpoints | Untrusted requests and resource ownership | AuthN/AuthZ, validation, rate limits, origin and CSRF assumptions |
| Runner API | Authenticated HTTP endpoints | Higher-privilege control plane | Token protection, task binding, request limits, operation constraints |
| Docker API | Unix socket | Host-level control authority | Runner call patterns, container config, socket exposure |
| Worker tools | Shell, custom tools, MCP and agent tools | Untrusted instructions and outputs | Tool allowlists, sandbox boundaries, argument validation |
| Egress proxy | Proxy protocols and policy inputs | Scope bypass and network pivoting | DNS, IP pinning, redirects, IPv6, CONNECT, UDP and logging |
| Browser/CDP | CDP WebSocket, browser MCP | Remote browser control and subresources | Authentication, lease/operator checks, network enforcement |
| File ingestion | Uploads, scan outputs, archives | Path traversal and symlink races | Path confinement, file type/size checks, atomic operations |
| Evidence/reporting | API reads, exports, report generation | Sensitive data disclosure or tampering | Authorisation, redaction, integrity and provenance |
| External providers | LLM, search, notification and object storage APIs | Data leaves trust boundary | Data minimisation, endpoint validation, credentials and retention |
| Build/deployment | Dockerfiles, Compose, CI, dependencies | Supply-chain and configuration risk | Pinning, provenance, permissions, secret injection and drift |
