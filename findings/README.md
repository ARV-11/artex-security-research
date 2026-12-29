# Findings Ledger

This directory is reserved for evidence-backed security findings. The current baseline contains no independently validated vulnerabilities.

## Classification

- **Confirmed:** a weakness has been reproduced or otherwise demonstrated with sufficient evidence under a documented, authorised procedure.
- **Potential:** source or configuration suggests a weakness, but exploitability or impact is not yet established.
- **Observation:** a design/control fact worth recording; not necessarily a weakness.
- **Not substantiated:** investigation did not support the hypothesis under the tested conditions.

## Severity

Use CVSS 4.0 only when enough information exists to score the actual vulnerability. Record the rationale and assumptions. Do not assign a severity merely because a component is important or privileged.

## Finding template

Copy [`finding-template.md`](finding-template.md) for each finding. Include exact source revision, file/line references, deployment conditions, evidence, impact, prerequisites, validation method and remediation. Redact credentials, personal information and third-party target data.
