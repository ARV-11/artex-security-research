# Runner and Docker Security Review

## 1. Why this component is high priority

The Runner is a separate service that communicates with the Docker daemon through a mounted Unix socket. Access to a Docker daemon is a powerful capability and may allow control over containers, networks, mounts and other host resources, depending on daemon and host configuration. The Runner must therefore be treated as a privileged security boundary.

## 2. Source-confirmed deployment observations

From the supplied `docker-compose.yml`:

- The `artex` service joins the default network and `runner-net`.
- The `artex-runner` service joins `runner-net`.
- The Runner mounts the configured Docker socket at `/var/run/docker.sock`.
- The main `artex` service does not mount the Docker socket in this Compose definition.
- The main application is configured with `ARTEX_RUNNER_URL` and `ARTEX_RUNNER_TOKEN`.
- Worker and egress-proxy images are declared as build-only services; Runner provisions task resources.

From `sandbox/runner.go`, the registered routes include:

- `POST /v1/tasks/{id}/mcp`
- `GET /v1/health`
- `POST /v1/tasks/{id}/exec`
- `POST /v1/tasks/{id}/kill`
- `DELETE /v1/tasks/{id}`

The route registrations wrap these handlers with `withAuth`. This confirms an authentication wrapper is applied at route registration; it does not alone establish task-level authorisation or protection against every confused-deputy scenario.

## 3. Review questions

### Authentication and authorisation

- How is the Runner token generated, stored, rotated and compared?
- Are all routes protected, including health and future routes?
- Does the Runner validate that a caller may operate on the requested task ID?
- Can a valid but over-privileged application request affect another task?
- Are replay, token leakage and log exposure considered?

### Request validation

- Are task IDs validated and canonicalised?
- Are argv length, environment variables, working directories and timeouts bounded?
- Can MCP requests select arbitrary servers or methods?
- Are request bodies size-limited and decoded strictly?
- Are error responses free of secrets and host details?

### Docker configuration

- Which capabilities are dropped or retained?
- Is `no-new-privileges` set?
- Is the root filesystem read-only?
- Which host paths are mounted, and with what permissions?
- Are containers isolated by task, and can one task discover another task's resources?
- Are CPU, memory, process and disk limits enforced?
- Are images pinned or otherwise verified?

### Lifecycle and cleanup

- What happens when a task is cancelled, times out or crashes?
- Are containers, networks and volumes removed reliably?
- Can stale task resources be reused by a different task?
- Are cleanup failures audited and surfaced?

## 4. Existing review leads

The source-level configuration previously inspected for worker containers included a read-only root filesystem, dropping all Linux capabilities, `no-new-privileges`, process and resource limits, a task network, and a writable task workspace. Reconfirm these values in the exact current source before using them as final claims; they are configuration facts, not proof of complete isolation.

## 5. Validation plan

Use only a disposable local deployment. Begin with static review. Then, if approved, test authenticated versus unauthenticated Runner requests, invalid task IDs, cross-task access attempts, lifecycle cleanup and isolation properties using harmless fixtures. Do not attempt host escape or destructive Docker operations on a machine containing valuable data.

## 6. Evidence to collect

- Source path and symbol for each route and auth wrapper.
- Docker create options and all bind mounts.
- Runner and client request/response definitions.
- Tests covering authentication, task ownership and lifecycle.
- Exact Compose files and environment values used for validation.
- Sanitised logs and reproducible test results.

## 7. Current assessment status

**Review in progress.** The existence of an authenticated Runner API and separation of the Docker socket into the Runner service are positive architectural controls. Residual risk remains high if the Runner is compromised or if its API permits an authenticated caller to perform operations outside its intended task authority. No vulnerability is asserted by this document.
