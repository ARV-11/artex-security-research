# Threat Actors

| Actor | Capability / motivation | Relevant paths |
|---|---|---|
| Malicious or compromised target | Returns hostile HTML, files, HTTP responses or protocol data to influence tools/agents | Worker tools, browser, parsers, traffic ingestion |
| Prompt-injection content author | Places instructions in pages, documents, code or tool output to influence an LLM | MainAgent, Planner, Worker context and tool calls |
| Malicious authenticated operator | Uses legitimate access to exceed assigned scope or access another task's data | API, task identifiers, Runner API, exports |
| Compromised Worker process | Executes arbitrary commands within a task environment | Workspace mounts, task network, Runner reachability, kernel interfaces |
| Compromised Runner process | Controls a service with Docker socket access | Docker daemon, task containers, mounted host directories |
| External service/provider | Receives submitted data or returns untrusted responses; may be compromised or misconfigured | LLM, web search, notifications, model endpoints |
| Supply-chain attacker | Compromises a dependency, image, build action or downloaded binary | Build pipeline, Norma fork, container images, release artifacts |
| Host/local attacker | Has access to the host or Docker environment | Socket, filesystem, environment, logs, secrets |

Threat actors are modelling categories, not claims that an attack has occurred.
