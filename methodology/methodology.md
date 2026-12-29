# Research and Audit Methodology

## 1. Research principles

- **Evidence before conclusion:** every finding must point to source or reproducible evidence.
- **Least assumption:** distinguish implementation facts from inferred behaviour.
- **Configuration awareness:** record feature flags, deployment modes and environment assumptions.
- **Defensive scope:** test only owned or explicitly authorised systems.
- **Reproducibility:** another reviewer should be able to understand the source path and repeat an authorised validation.
- **Data minimisation:** do not retain or publish unnecessary secrets, personal data or target content.

## 2. Evidence hierarchy

1. Exact source at the recorded commit, with file and line references.
2. Tests that demonstrate intended and edge-case behaviour.
3. Deployment manifests and configuration documentation.
4. Runtime observations from a controlled lab.
5. Upstream prose documentation.
6. Inference or hypothesis, clearly labelled.

Tests and documentation are evidence of intended behaviour, not conclusive proof that every runtime path behaves as described.

## 3. Static review workflow

1. Identify entry points and callers.
2. Trace data from input to sensitive operation.
3. Identify validation, authentication, authorisation and confinement checks.
4. Check error paths, fallback paths and feature-flag branches.
5. Inspect tests, especially negative and boundary cases.
6. Search for alternate code paths that bypass the apparent control.
7. Record exact source references and unresolved questions.

## 4. Dynamic validation gate

Dynamic testing requires a written mini-plan containing:

- Objective and hypothesis
- Exact local assets and source revision
- Network isolation and target restrictions
- Test steps and expected safe outcome
- Stop conditions and rollback/cleanup
- Evidence to collect and redaction plan

Do not run ARTEX or start containers merely to satisfy curiosity. Static inspection is preferred until a specific hypothesis justifies controlled validation.

## 5. Finding quality bar

A high-quality finding should answer:

- What is wrong?
- Where is the relevant implementation?
- Under what conditions does it matter?
- What can an attacker realistically achieve?
- What evidence demonstrates the claim?
- What is not yet known?
- What exact change would reduce the risk?

## 6. Limitations

This project reviews a source snapshot, not every release or deployment. External dependencies may not be included in the archive. In particular, the Norma fork's implementation is external to the ARTEX source archive and requires separate dependency review. Configuration-dependent controls must be assessed in the exact deployment mode before drawing broad conclusions.
