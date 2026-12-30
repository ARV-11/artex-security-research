# Controlled Validation Process

## 1. Preconditions

- Written authorisation for every target beyond the local lab.
- Disposable test environment with no production credentials or valuable host data.
- Snapshot/backup available before tests that alter state.
- Synthetic accounts, tasks, targets and evidence.
- Exact version and deployment configuration recorded.

## 2. Test design

Each test must state the hypothesis, security property, attacker capability, preconditions, test steps, expected result, actual result, evidence and cleanup. Use the least intrusive test capable of answering the question.

## 3. Validation categories

- Authentication and authorisation boundary tests.
- Task isolation and resource ownership checks.
- Proxy and network policy tests against controlled endpoints.
- Prompt-injection and tool-policy tests using synthetic content.
- File path and archive handling tests using harmless fixtures.
- Evidence integrity and access-control checks.
- Error handling, timeout and cleanup tests.

## 4. Stop conditions

Stop immediately if a test reaches an unintended external host, exposes real secrets, affects another user's data, risks host stability, causes unexpected resource exhaustion or exceeds the written authorisation.

## 5. Reporting outcomes

A blocked test is evidence only for the tested path and configuration. A successful bypass must be repeated and bounded before it is reported as a finding. Preserve a minimal reproduction and redact sensitive values.
