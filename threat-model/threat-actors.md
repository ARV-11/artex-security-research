# Threat Actors and Capabilities

| Actor | Motivation / context | Potential capabilities | Relevant boundaries |
|---|---|---|---|
| TA-01 External unauthenticated attacker | Gain access to the exposed application or services | Send crafted HTTP requests, probe exposed endpoints, exploit public vulnerabilities | Browser/API, reverse proxy, optional exposed services |
| TA-02 Authenticated low-privilege user | Access other users' tasks or privileged features | Use valid account, manipulate IDs and request parameters, upload content | API authorisation, tenant/task boundaries |
| TA-03 Malicious or compromised task target | Influence agent reasoning and tool output | Serve prompt-injection text, malicious HTML/files, redirects and crafted responses | Target-to-agent, browser and evidence boundaries |
| TA-04 Compromised worker process | Escape task restrictions or access adjacent resources | Execute commands within worker, inspect accessible mounts/network, exploit runtime weaknesses | Worker-to-Runner, worker-to-host, cross-task boundaries |
| TA-05 Compromised Runner | Abuse Docker authority and task lifecycle | Create/inspect/stop containers and networks within daemon authority | Runner-to-Docker host boundary |
| TA-06 Malicious LLM/provider | Influence plans or expose submitted context | Return adversarial content, retain prompts, redirect or mishandle data | Application-to-provider boundary |
| TA-07 Malicious integration endpoint | Abuse outbound calls or receive unintended data | Redirect, respond with crafted payloads, exploit webhook trust | Notification and third-party boundaries |
| TA-08 Malicious insider/operator | Access sensitive evidence or change scope | Use legitimate privileges to view/export data or alter configuration | Admin/API, storage, audit controls |
| TA-09 Supply-chain adversary | Compromise dependencies, images or build workflow | Publish malicious package/image, compromise action or build artifact | Build pipeline, dependencies, registries |
| TA-10 Host-level attacker | Compromise host or Docker daemon | Read volumes, inspect containers, alter networks/images and secrets | Host, Docker daemon, backups |

## Assumptions

- The attacker may control target content and some tool output.
- LLM output is not inherently trusted.
- Authenticated users may still be malicious or compromised.
- The host and Docker daemon are outside the normal worker trust domain but are critical to overall security.
- Actual actor capabilities depend on deployment and operator configuration.
