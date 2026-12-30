# Deployment Topology and Runtime Boundaries

## 1. Scope

This document describes the deployment topology visible in the supplied Compose files. It is not a statement that every operator uses this exact topology.

## 2. Services in the base Compose definition

| Service | Role | Network / exposure visible in configuration | Notable privileges or mounts |
|---|---|---|---|
| `postgres` | PostgreSQL database | Default Compose network; no host port mapping shown in the reviewed file | Persistent `pgdata` volume |
| `artex` | Main Go application and UI | Default network and `runner-net`; ports 8787 and 8788 bound to loopback by default | `./data`, `./keys`, `./skills`; no Docker socket mount shown |
| `artex-runner` | Task container lifecycle and execution API | `runner-net` only in the base Compose definition | Docker socket; task workspace and egress-audit mounts |
| `artex-worker` | Worker image build target | `build-only` profile | Image built for Runner-created task containers |
| `artex-egress-proxy` | Task egress proxy image build target | `build-only` profile | Image built for Runner-created proxy containers |

The Compose file defines `runner-net` as an internal network. It defines a separate `egress-net` bridge network. The exact per-task network arrangement is created by Runner code and should be reviewed alongside the Compose definition.

## 3. Runner boundary

The Compose comments and mounts identify `artex-runner` as the only base-Compose service mounting `/var/run/docker.sock`. The Runner therefore represents a high-value privileged component. The main application calls it over the internal Runner network using a configured token.

The presence of an internal Docker network reduces direct external reachability but is not a substitute for authentication, request authorisation, host hardening or protection of the Docker socket.

## 4. Optional deployment overlays

The repository contains additional Compose definitions, including:

- `docker-compose.desktop.yml` — Docker Desktop-specific adjustments.
- `docker-compose.egress.yml` — optional host-level egress guard integration.
- `docker-compose.ghidra.yml` — optional Ghidra service integration.
- `docker-compose.selinux.yml` — SELinux-related adjustments.
- `docker-compose.ghcr.yml` — published-image deployment variant.

Each overlay can alter runtime behaviour. A meaningful assessment should record the exact Compose files, environment variables, image digests and host platform used during validation.

## 5. Configuration-dependent security

At minimum, record these deployment inputs before testing:

- Docker Engine / Docker Desktop / rootless Podman and version.
- Host operating system and kernel.
- Exact Compose command and overlay files.
- Image tags and immutable digests.
- `ARTEX_SANDBOX` and any explicit unisolated override.
- Runner URL and token provisioning method.
- Egress mode and network settings.
- Browser proxy and host egress-guard configuration.
- LLM provider, base URL, proxy and private endpoint allow-list.
- Bind address, reverse proxy and trusted-proxy settings.
- Persistent volume and host directory permissions.

## 6. Security review caution

A secure-looking Compose file can be undermined by host socket permissions, an exposed Docker API, permissive host routing, mounted host directories, a reverse proxy with incorrect trust settings, or environment variables that disable intended controls. Record effective runtime configuration, not only repository defaults.
