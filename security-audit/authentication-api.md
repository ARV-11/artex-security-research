# Authentication and API Authorisation Review

## 1. Objective

Determine whether application routes consistently authenticate callers, enforce role and object-level permissions, and protect sessions and sensitive operations.

## 2. Review scope

- Initial setup and bootstrap token flow.
- Login, password verification and rate limiting.
- JWT issuance, signing, expiry and validation.
- Session revocation and password-version invalidation.
- Route-level permission registration and middleware order.
- Object-level ownership checks for tasks, assets, findings, reports and evidence.
- Administrative and configuration endpoints.
- File upload, export and archive endpoints.
- CORS, CSRF and trusted-proxy assumptions where applicable.

## 3. Core questions

1. Does every non-public route pass through authentication middleware?
2. Are route permissions explicit and deny-by-default?
3. Does each handler verify access to the specific object requested?
4. Can task IDs, asset IDs or evidence IDs be substituted to cross user or tenant boundaries?
5. Are long-lived tokens invalidated after password change, logout or secret rotation?
6. Are setup and recovery endpoints protected against brute force and replay?
7. Are error messages and logs safe from credential disclosure?

## 4. Source locations

Start with `server/`, `server/perm/`, `cmd/artex/` and the authentication-related database migrations. Follow each route from registration through middleware to the handler and underlying data query. Inspect tests, but do not assume test coverage is complete.

## 5. Validation

Use two test accounts in a local environment with separate tasks and evidence. Verify unauthenticated access, low-privilege access, cross-account object access and post-revocation behaviour. Use synthetic data only.

## 6. Status

**Not yet fully reviewed.** This document defines the audit scope; it does not assert that an authentication or authorisation vulnerability exists.
