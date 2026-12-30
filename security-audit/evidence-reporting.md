# Evidence, Traffic Capture and Reporting Security Review

## 1. Objective

Assess whether captured traffic and other evidence remain confidential, intact, attributable to the correct task and finding, and safe to render or export.

## 2. Evidence lifecycle

A typical conceptual lifecycle is:

1. A tool or browser generates traffic or an artefact.
2. Recording components capture request/response data or other evidence.
3. Evidence objects and metadata are stored.
4. Findings reference relevant evidence or quotations.
5. The UI and report engine present or export the result.
6. Evidence may be archived, verified, backed up or deleted.

Confirm each step and its actual storage path in source.

## 3. Security properties

- **Confidentiality:** prevent unauthorised access to raw traffic, cookies, credentials and reports.
- **Integrity:** detect unauthorised changes to evidence content.
- **Authenticity/provenance:** establish who or what captured the evidence, when, for which task and target.
- **Availability:** protect evidence from accidental deletion, corruption or resource exhaustion.
- **Safe presentation:** escape untrusted content in UI and report formats.

A hash can support integrity verification but does not prove the evidence was captured from the claimed target or that its metadata is truthful.

## 4. Review areas

- Capture filters and secret redaction.
- Storage location, permissions and encryption.
- Evidence hash algorithm and metadata binding.
- Finding-to-evidence references and task ownership.
- Archive/export path handling and symlink behaviour.
- Verification command behaviour and failure reporting.
- Retention, deletion, backup and restore.
- HTML/Markdown/PDF rendering and stored XSS.
- Download authorisation and content-disposition handling.

## 5. Status

**Review in progress.** The upstream project documents traffic capture and evidence-linked findings. Confidentiality, provenance and complete lifecycle guarantees require separate verification.
