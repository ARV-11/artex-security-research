# Egress Proxy and Network Security Review

## 1. Objective

Assess whether worker, browser and application-originated network requests are constrained to their intended destinations, and whether the enforcement model remains effective across DNS resolution, redirects, alternate protocols and deployment variants.

## 2. Components to distinguish

Do not treat these as interchangeable:

1. **Task egress proxy:** per-task proxy intended to mediate worker outbound traffic.
2. **Recording proxy:** captures HTTP traffic and supports evidence collection; recording is not automatically equivalent to destination enforcement.
3. **Browser proxy:** route used by browser automation and browser-originated traffic.
4. **Host egress guard:** optional host-level enforcement component represented in the architecture diagram and Compose overlay.

The exact interaction among these paths must be established from code and runtime topology.

## 3. Review areas

- Destination hostname parsing and canonicalisation.
- DNS resolution, multiple A/AAAA answers and rebinding resistance.
- IP range classification, including loopback, private, link-local and metadata ranges.
- Validation at connection time, not only before DNS resolution.
- Redirect handling and validation at each hop.
- Proxy authentication and task binding.
- CONNECT tunnelling and TLS behaviour.
- UDP, QUIC, WebSocket and non-HTTP traffic coverage.
- DNS leakage and direct network bypass.
- Fail-open versus fail-closed behaviour.
- Per-task network separation and cross-task reachability.
- Audit-log integrity, retention and sensitive-data handling.

## 4. Documented deployment details

The base Compose definition creates an internal `runner-net` and a separate bridge `egress-net`. The Runner receives configuration for the egress network name and task network prefix. A separate `docker-compose.egress.yml` defines an optional `egress-guard` service using host networking and an `EGRESS_MODE` environment setting.

These are configuration observations. They do not establish that every request path is forced through enforcement in all deployment modes.

## 5. Important validation scenarios

Only in an isolated lab with controlled endpoints:

- DNS name resolving to an allowed and then disallowed address.
- A hostname whose DNS answer changes between validation and connection.
- Redirect from an allowed endpoint to a prohibited endpoint.
- IPv4 and IPv6 destination variants.
- Direct connection attempts that bypass the proxy.
- Browser page with subresources, WebSockets and redirects to controlled destinations.
- Proxy unavailable or policy service unavailable.

## 6. Evidence standard

Record request URL, resolved addresses, selected proxy, enforcement decision, actual destination socket, redirect chain, task identity and audit event. Redact credentials and sensitive payloads. A blocked test in one path does not prove all other protocols and execution paths are covered.

## 7. Current status

**Review in progress.** No egress bypass is asserted. The main unresolved question is completeness and consistency of enforcement across worker, browser and application-originated network paths.
