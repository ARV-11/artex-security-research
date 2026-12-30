# Evidence Standard and Finding Classification

## 1. Evidence hierarchy

1. **Direct implementation evidence:** source code, configuration or runtime behaviour tied to a specific version.
2. **Reproducible test evidence:** a controlled test with clear preconditions and repeatable results.
3. **Automated test evidence:** tests that demonstrate intended behaviour for the cases they cover.
4. **Project documentation:** design descriptions, security policy and operational guidance.
5. **Inference:** a reasoned conclusion based on available evidence; must be labelled as inference.

No single category automatically proves the whole system is secure or vulnerable.

## 2. Classification

| Classification | Meaning | Permitted wording |
|---|---|---|
| Source-confirmed control | Implementation/configuration contains a specific control | “The reviewed code configures…” |
| Documented control | Upstream documentation describes a control | “The project documentation states…” |
| Security observation | Relevant behaviour or design characteristic, not necessarily a weakness | “This creates a boundary worth reviewing…” |
| Potential issue / hypothesis | Plausible weakness with incomplete exploitability evidence | “This may permit… under the following conditions…” |
| Confirmed finding | Reproducible evidence demonstrates a security impact | State exact conditions and impact |
| Not reproduced | Attempted validation did not demonstrate the issue | Do not claim the issue is disproved in all configurations |

## 3. Minimum requirements for a confirmed finding

- Specific affected component and version/snapshot.
- Clear security property violated.
- Concrete attacker capability and preconditions.
- Reproducible evidence or equivalent direct proof.
- Demonstrated impact, not merely theoretical possibility.
- Consideration of existing mitigations and deployment dependencies.
- Practical remediation and regression test.

## 4. Source citation format

Use repository-relative paths and symbols, for example:

` sandbox/runner.go — route registration for POST /v1/tasks/{id}/exec `

Where practical, include line ranges from the exact reviewed commit. Line numbers may change; always include the commit or snapshot identifier. Link to upstream source rather than copying large code blocks.

## 5. Sensitive evidence handling

Redact tokens, passwords, cookies, personal data, private IPs where disclosure is not necessary, customer identifiers and live target details. Do not commit raw PCAPs, unredacted HTTP bodies, database dumps, `.env` files, private keys or real exploit artefacts.
