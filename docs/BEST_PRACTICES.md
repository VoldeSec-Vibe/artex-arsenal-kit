# Configuration and Operational Best Practices

This guide covers secure, reliable JEDI configuration and engagement hygiene for authorized operations.

## 1. Secrets and Authentication

- Set strong PostgreSQL passwords and use secure random tokens.
- Maintain persistent, owner-only (`0700` directory, `0600` files) credential storage. Back them up separately from database dumps.
- Bind the JEDI control plane to `127.0.0.1:9997` by default. Behind a reverse proxy, restrict trusted proxies and terminate TLS at the proxy. Never expose `:9997` or `:9998` publicly.
- Use unique operator accounts and review active sessions and tokens periodically.

## 2. Layer-0 Safety Shields and Isolation

- **Layer-0 Immutable Shields**: Always ensure Layer-0 safety shields are active. These shields execute unconditionally ahead of all approval modes to block proxy bypasses (`--noproxy`), cloud metadata SSRF (`169.254.169.254`, `100.100.100.200`), `/logout` session revocation, DoS floods, destructive wipes, and persistence tampering.
- Keep untrusted boundary isolation enabled (`JEDI_UNTRUSTED_BOUNDARY=1`) so tool output is framed strictly as data, not instructions.
- Scope blocklists strictly forbid actions targeting `.gov` and `example.gov` domains.

## 3. Egress and MITM Proxy

- Route all external web traffic through JEDI's `:9998` MITM Proxy / Session Vault.
- Leverage client-hello capture, uTLS profile emulation, and smart session rotation for realistic traffic profiles.
- Adhere to Zero-Leak Wire Header OPSEC: never emit `X-Jedi-*` headers on outbound requests.
- Review egress audits and traffic flows after engagements.

## 4. Fingerprint and Noise Control

- Use `--profile stealth` or `balanced`: realistic `JEDI_TARGET_USER_AGENT`, `JEDI_NOISE_PROFILE=balanced`, `JEDI_UPDATE_CHECK=0`.
- Do not configure assessment labels or platform identifiers in request headers.
- Use the kit's custom tools and explicit tool User-Agent flags; avoid default scanner signatures.
- See [STEALTH.md](STEALTH.md) for the full checklist and limitations.
- Run `strip-fingerprints` to ensure assessment-label cleanups.
- Run `decoy_detect` before executing, importing, or deserializing target-provided artifacts and follow [OPSEC-DECOYS.md](OPSEC-DECOYS.md); see the `decoy-honeypot-detection` skill.

## 5. Vertex AI Gemini Routing

- JEDI communicates exclusively with Google Cloud Vertex AI Gemini (`internal/vertex/*`) via local `gcloud` ADC, GCE Metadata ADC, or AES-256-GCM encrypted UI Service Account / API Key credentials.
- Set token and turn budgets to bound runaway loops.
- Keep anti-poll/fail-loop settings (`JEDI_ANTIPOLL_REPEAT`, `JEDI_FAILLOOP_REPEAT`) at 3 unless instructed otherwise.

## 6. Backups and Archives

- Run backups on a regular schedule (excluding plaintext credentials and operator password hashes) and test restores.
- Keep backups protected with encryption and strict access controls.

## 7. Engagement Hygiene

- Define scope, constraints, goals, and credentials per mission; use mission templates for recurring workflows.
- Keep findings strictly evidence-backed: bind captured traffic, quote verbatim output, and avoid speculative findings.
- Mask secrets in reports, do not exfiltrate sensitive user data, and maintain a cleanup ledger for all state-changing actions.
- After the engagement, archive missions, rotate credentials used during testing, and review the egress audit.
