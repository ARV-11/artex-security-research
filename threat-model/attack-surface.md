# Attack Surface Inventory

| Surface | Entry / mechanism | Untrusted input | Primary review questions |
|---|---|---|---|
| Web UI and API | HTTP routes, browser requests | Parameters, JSON, cookies, files | Authentication, authorisation, CSRF, XSS, validation |
| Authentication | Login, setup, token/session flows | Credentials, tokens, reset/setup inputs | Brute-force controls, token lifecycle, session revocation |
| Task and asset APIs | Task IDs, graph queries, findings | IDs, filters, content, ownership references | IDOR, tenant isolation, mass assignment |
| File and archive handling | Uploads, imports, task archives, scan output | Paths, filenames, archive entries, symlinks | Traversal, symlink races, decompression abuse |
| Agent prompts and tools | LLM requests and tool dispatch | User goals, target pages, tool output | Prompt injection, confused deputy, scope bypass |
| Runner API | Internal HTTP endpoints | Bearer token, task IDs, argv and MCP requests | Authentication, authorisation, task isolation, replay |
| Docker daemon | Unix socket | Runner-generated Docker API operations | Privilege boundary, socket exposure, container config |
| Worker container | Shell and tool execution | Commands, files, scanner output | Capabilities, mounts, rootfs, resource limits |
| Egress proxy | HTTP/SOCKS or supported proxy traffic | Hostnames, IPs, URLs, redirects | DNS rebinding, IP validation, bypass and protocol coverage |
| Browser/CDP | Browser automation and remote debugging | Page content, URLs, scripts, downloads | CDP access, subresource egress, cookies, downloads |
| LLM provider endpoints | Configurable provider URL and proxy | URL, prompts, provider response | SSRF, redirects, private endpoints, data disclosure |
| Traffic/evidence store | Captured traffic and evidence APIs | Request/response bodies, metadata, files | Redaction, access control, integrity, retention |
| Reports and exports | HTML/PDF/archive/report generation | Finding text, evidence, filenames | Stored XSS, path traversal, unsafe rendering |
| Notifications/webhooks | Outbound HTTP/email/chat calls | URLs, templates, event content | SSRF, signing, secrets, recipient control |
| Build and deployment | CI, images, dependencies, scripts | Dependencies, workflow inputs, artifacts | Pinning, provenance, permissions, secrets |

## Prioritisation

Initial review priority should consider privilege, blast radius, exposure, data sensitivity and control centrality. Runner/Docker, egress enforcement, API authorisation and file handling are high-priority because weaknesses can affect host authority, target scope or sensitive data. Priority is provisional and should change when evidence reveals a more important path.
