# Architecture: how the kit hooks into JEDI

The kit is intentionally non-invasive: it does not patch JEDI source code. It uses documented extension points and modular skill / tool directories.

## Filesystem

- **Skills**: copied into `<jedi>/skills/<name>/` and loaded by JEDI's native agent engine (`internal/jediengine`). `SKILL.md` instructions are injected when an agent requests a specialized offensive playbook; `references/` files are read on demand by file tools. `${SKILL_DIR}` is substituted with the skill's absolute directory.
- **`.env`**: the installer writes a managed block between `# >>> jedi-arsenal-kit >>>` and `# <<< jedi-arsenal-kit <<<`. Existing active keys are preserved unless `--force-env`; backups are `.env.arsenal.bak-<timestamp>`.
- **State**: `<jedi>/.jedi-arsenal-kit.json` tracks installed skills, env profile, kit version and timestamps so uninstall removes only kit-owned items.

## JEDI Control Plane and Architecture

JEDI (`module jedi`) is a pure-native Google Cloud Vertex AI Gemini autonomous offensive security platform operating on:
- **`:9997`** (Web UI & REST API control plane under `/api/v1/*`)
- **`:9998`** (MITM Proxy & Session Vault with TLS client-hello fingerprinting, uTLS, smart rotation, and Layer-0 OPSEC guards)

All HTTP interactions use standard token authorization with redirects disabled so bearer credentials are never forwarded across origins.

## Security & Governance Integration

- **Layer-0 Immutable Shields**: All playbook actions are subject to JEDI's Layer-0 shields (`internal/policy/gate/approval_modes.go`, `internal/policy/shellast/guard.go`, and `internal/network/mitm/mitm_opsec_guards.go`). These shields execute unconditionally ahead of all approval modes to block proxy bypasses (`--noproxy`), cloud metadata SSRF (`169.254.169.254`, `100.100.100.200`), `/logout` session revocation, DoS floods, destructive wipes, and persistence tampering.
- **Scope Blocklists**: Strict blocklist enforcement prevents scanning or executing actions against `.gov` and `example.gov` domains.
- **Zero-Leak Wire Header OPSEC**: Outbound requests never emit `X-Jedi-*` headers. All external web traffic routes through the `:9998` MITM egress proxy.
- **MCP Presets Removed**: Third-party MCP presets have been removed from this kit to preserve strict OPSEC and prevent external runtime telemetry or supply chain exposure. JEDI uses its own native Go HTTP MCP client (`internal/tooling/mcphttp/`) when configured by operators.

## Additional Kit Modules

- `presets/env/opsec.env` + `strip-fingerprints` — strict OPSEC env profile and removal of assessment-label fingerprints.
- `custom-tools/decoy_detect.json` + `decoy-honeypot-detection` skill — static inspection of URLs/workspace artifacts for honeypots, canary tokens (`jedicanary-`, `artexcanary-`), and decoy traps; never executes artifacts.

## Why Non-Invasive Additions

Keeping the kit additive means upstream JEDI updates do not conflict, rollback is a simple uninstall, and the installer works cleanly across Linux, macOS, and container environments.
