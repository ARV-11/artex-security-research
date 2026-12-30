# Database and Secret Management Review

## 1. Objective

Review the protection of database records, encryption keys, credentials, transcripts and other sensitive configuration across runtime, storage, logs, backups and rotation.

## 2. Review areas

### Database
- DSN construction and escaping.
- Database user privileges and network exposure.
- Query parameterisation and transaction boundaries.
- Task/user ownership constraints in queries.
- Migration safety and rollback behaviour.
- Backup and restore confidentiality.

### Secrets
- Key generation and filesystem permissions.
- Separation of JWT signing and data-encryption keys.
- Encryption algorithm, nonce generation and associated data.
- Which fields are encrypted and which sensitive values remain plaintext.
- Key rotation, re-encryption and session invalidation.
- Secret exposure in environment variables, process arguments, logs, crash dumps and diagnostics.

### LLM recordings and transcripts

Determine whether raw prompts, provider responses, target context and tool outputs are recorded. Identify the storage schema, access controls, encryption coverage, retention policy and redaction behaviour. Do not assume that encryption of configured provider credentials automatically covers recorded conversations or traffic.

## 3. Source locations

Start with `db/`, `db/migrations/`, `config/`, `llmrec/`, `llmpool/`, `llmpolicy/`, key-management code and `scripts/rotate-secrets.sh` if present in the reviewed snapshot.

## 4. Status

**Review in progress.** The upstream security documentation describes key rotation and encrypted database secrets. Confirm implementation scope and identify any sensitive data classes outside that scope.
