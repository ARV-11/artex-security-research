# Runner and Docker Security Review

**Status:** Initial architecture/source observations recorded; detailed audit not yet complete.

## 1. Security objective

A compromised task Worker must not be able to control the Docker daemon, escape into the host, access another task's data, or invoke Runner operations beyond its own authorised task. The Runner itself should expose a narrowly scoped interface and should not accept arbitrary Docker configuration from untrusted callers.

## 2. Source locations to inspect

| File | Review purpose |
|---|---|
| `docker-compose.sandbox.yml` | Service separation, socket mount, networks, volumes and environment |
| `cmd/artex-runner/main.go` | Runner startup, socket/client setup and listener configuration |
| `sandbox/runner.go` | HTTP routes, authentication, request parsing and backend dispatch |
| `sandbox/docker.go` | Docker backend, container creation, exec, lifecycle and mounts |
| `sandbox/runner_test.go` and related tests | Expected request and lifecycle behaviour; identify untested negative cases |
| `Dockerfile.runner` | Runner image user, packages, build and runtime surface |
| `Dockerfile.worker` | Worker image and runtime defaults |
| `docs/SANDBOX.md` | Upstream-documented isolation model and deployment assumptions |

## 3. Initial source-confirmed observations

- `docker-compose.sandbox.yml` describes `artex` as not mounting `docker.sock` and `artex-runner` as the only service mounting it in this overlay.
- The same Compose file describes the Runner as listening on port 8789 on `runner-net`, with a required `ARTEX_RUNNER_TOKEN` Bearer credential.
- `sandbox/runner.go` refuses to construct a Runner server with an empty token.
- The Runner registers authenticated handlers for health, task execution, task kill, task deletion and MCP operations.
- The authentication wrapper requires an `Authorization: Bearer` header and compares the token using `subtle.ConstantTimeCompare`.
- The execution handler validates the task ID before decoding an execution request, and limits the JSON request body read to 1 MiB in the reviewed code path.
- The Docker worker configuration has been observed to include a read-only root filesystem, dropped Linux capabilities, `no-new-privileges`, process/memory/CPU limits and a writable task workspace mount. Exact values and all conditional branches must be rechecked at the line level before final publication.

## 4. What these observations do not prove

- A shared Bearer token is not, by itself, proof of per-task authorisation.
- An internal Docker network is not proof that a compromised Worker cannot reach the Runner through another route.
- A non-root or hardened container configuration does not eliminate kernel or runtime escape risk.
- A read-only root filesystem does not make writable bind mounts safe automatically.
- Constant-time token comparison does not establish secure token generation, storage, delivery or rotation.
- An authenticated endpoint is not necessarily safe if its request parameters permit unsafe backend operations.

## 5. Audit questions

### Authentication and caller identity

- How is `ARTEX_RUNNER_TOKEN` generated and distributed?
- Is the token exposed to Worker containers, logs, diagnostics or environment dumps?
- Is there one shared Runner token or a narrower per-task credential?
- Does the Runner authenticate the service only, or also authorise the caller for a specific task?
- Is the Runner listener reachable only from the intended service network in every supported deployment?

### Task binding

- How is a task ID mapped to its container, workspace and network?
- Can an authenticated caller supply another task's ID?
- Does the backend verify that the task exists and is in an allowed lifecycle state?
- Are task IDs canonicalised and validated consistently across all endpoints?

### Docker operations

- Are image names fixed or caller-controlled?
- Can requests influence mounts, capabilities, devices, network mode, entrypoint or privileged settings?
- Are host paths derived only from a confined workspace root?
- Are stale or pre-existing containers validated before reuse/recovery?
- Is cleanup safe against path and identifier confusion?

### Worker isolation

- What user runs inside the Worker?
- Which mounts are writable, and what host paths do they map to?
- Are Docker socket, host devices, host PID/network namespaces or sensitive host paths absent?
- Are seccomp/AppArmor/SELinux profiles applied, and are they deployment-dependent?
- Can one task reach another task's worker or proxy network?

### Availability and observability

- Are command duration, output, concurrency and process limits enforced?
- Are logs sufficient to attribute actions without leaking secrets?
- Can a task exhaust Runner or Docker resources?
- Are failed creation and cleanup operations handled safely?

## 6. Current assessment

The architecture separates the main panel from the Docker-privileged Runner, which is a meaningful reduction in direct Docker exposure for the panel. The Runner remains a high-value trust boundary. No vulnerability conclusion should be drawn until request authorisation, Docker operation constraints, token exposure and Worker-to-Runner reachability have been traced end to end.
