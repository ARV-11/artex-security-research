# References and Source Register

## Primary target

- ARTEX upstream repository: https://github.com/BaaRai/ARTEX
- Upstream security policy (review current version before disclosure): https://github.com/BaaRai/ARTEX/blob/main/SECURITY.md

## Source snapshot used for the initial baseline

- Commit recorded from the local checkout: `f2723d43a27d422cf73dfbbd9941fa08025d8bd3`
- Recorded commit date: `2026-12-10 21:15:25 +0100`
- Important files reviewed for initial observations:
  - `go.mod`
  - `docker-compose.sandbox.yml`
  - `sandbox/runner.go`
  - `sandbox/docker.go`
  - `cmd/artex-runner/main.go`
  - `docs/SANDBOX.md`
  - `SECURITY.md`

## External dependency note

The reviewed `go.mod` declares `github.com/Autumn-27/norma v0.4.11` and replaces it with `github.com/BaaRai/Norma v0.4.13`. The fork's source is not included in the supplied ARTEX source archive. Claims about Norma internals must therefore remain provisional until that dependency is separately reviewed at the exact resolved revision.

## Citation convention

In audit documents, cite repository-relative file paths and line ranges, for example `sandbox/runner.go:25–55`. Verify line numbers against the exact source revision before publishing. Where line numbers may shift, include the commit hash alongside the path.
