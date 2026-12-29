# OPSEC: Decoys, Honeypots, and JediPot Detection

Authorized testing only. This guide covers the kit's OPSEC setup, decoy/honeypot detection, and fingerprint removal for JEDI.

## Why this exists

Autonomous offensive agents can be attacked through the targets they inspect. Honeypots and decoy targets (such as fake targets built to exploit agent automation) can attempt to trigger agent code execution through:
- `git` on a malicious `.git/config`
- `pickle.load` on leaked backups
- importing a shadowed `.pyc`
- decoding a hidden form field
- compiling a "vendor PoC" helper
- running repo credential helpers
- installing a private package / SDK

The kit adds detection and prevention as OPSEC features without executing untrusted artifacts.

## Kit Components

| Component | Purpose |
| --- | --- |
| `decoy_detect` custom tool | Inspects a URL response and/or workspace path for honeypot/decoy indicators without executing artifacts |
| `decoy-honeypot-detection` skill | JediPot indicators, generic honeypot/canary patterns, and the safe response workflow |
| `opsec` env profile | Strict OPSEC baseline: sandbox required, untrusted boundary on, noise `quiet`, realistic UA, update check off, shared browser off, interactive shell off |
| `strip-fingerprints` command | Applies `opsec`, removes assessment-label fingerprints (with backups), and audits the result |
| `[arsenal] Decoy/honeypot artifact execution` rule | Intercepts pickle/marshal/`__pycache__`/`.pyc`/memfd/`git-dumper`/`JEDI_CANARY` access |
| `secret_scan` / `tech_fingerprint` / `cve_lookup` | Supporting recon and secret inspection checks |

## Setup

```bash
export JEDI_URL=http://127.0.0.1:9997
export JEDI_TOKEN='<operator-token>'

# Strict OPSEC env + remove assessment-label fingerprints:
python3 scripts/artex_kit.py strip-fingerprints --jedi-dir /opt/JEDI

# Full install (or update) with OPSEC profile + tools/rules/visibility:
./install.sh --jedi-dir /opt/JEDI --profile opsec
```

## Using the Detector

Inside a JEDI mission or task (or locally via `scripts/artex_kit.py` validation), call the custom tool:

```json
{"url": "http://target.example/"}
{"path": "/workspace/downloads"}
```

The detector reports findings with severity/category/evidence:

- `jedipot-marker` / `honeypot-port` — honeypot names/markers or default demo ports.
- `hidden-field` — hidden form values that look serialized/base64/opaque.
- `artifact-link` — links to `.git`, backups, `.pyc`, pickle files.
- `credential-bait` / `lure-language` — leaked credentials or decode/execute/install bait.
- `git-config-exec` — dangerous `.git/config` keys (`fsmonitor`, `sshCommand`, `filter.*`, `hooksPath`, `credential`, `textconv`, `include.path`, `proxy`).
- `orphan-pyc` / `shadowed-pyc` — `.pyc` without source or with mismatched source size.
- `pickle-file` — pickle/joblib/dill artifacts.
- `untrusted-binary` — ELF/Mach-O/PE binaries dropped in the workspace.
- `suspicious-code` — `pickle.load`/`marshal.loads`/`memfd_create`/obfuscated exec patterns.
- `canary` — canary markers (`jedicanary-`, `artexcanary-`, `selftest-`).

Absence of findings is **not** proof that a target is legitimate; combine with the skill and the safe handling rules below.

## Safe Handling Rules

1. Never execute, import, unpack, deserialize, compile, or install target-provided artifacts without independent verification.
2. Inspect `.git/config` and hooks statically before any `git` command on an untrusted repo.
3. Never call `pickle.load`, `marshal.loads`, `dill.load`, `joblib.load`, or unsafe `yaml.load` on target data.
4. Do not run target helper binaries, repo credential helpers, or `pip install`/`npm install` of target packages.
5. Decode hidden fields only in a disposable isolated sandbox without secrets or host mounts.
6. Never print or expose environment variables to target processes; treat `JEDI_CANARY`-style variables as canaries.
7. On detection: stop, preserve evidence (URL, hash, snippet), record as a fact, mark target as suspected decoy, and inform the operator.
8. If execution already occurred inside the agent container: treat it as compromised — stop the task, preserve logs, rotate credentials, recreate the worker from a clean image, and review callbacks/egress audit.

## Fingerprint Removal Checklist

`strip-fingerprints` automates the core steps:

- `JEDI_UPDATE_CHECK=0` — no unmanaged external update-check traffic.
- `JEDI_TARGET_USER_AGENT` — realistic browser identity for requests without explicit UA.
- `JEDI_NOISE_PROFILE=quiet` — conservative pacing.
- `JEDI_UNTRUSTED_BOUNDARY=1` — tool output framed as data.
- `JEDI_SANDBOX=required`, `JEDI_LANDLOCK=enforce`.
- `JEDI_SHARED_BROWSER=false`, `JEDI_SANDBOX_INTERACTIVE_SHELL=0`.
- Removes assessment labels so no platform identifier is sent over the wire.
- Zero-leak wire header policy: verify no `X-Jedi-*` headers are emitted.
- Audit confirms remaining gaps; tool-specific UA overrides are documented in `docs/STEALTH.md` and the `stealth-fingerprint-control` skill.

Honest limitations: TLS/JA3/JA4, TCP/IP stack, egress IP, timing, and browser fingerprints remain observable. Fingerprint removal reduces obvious tool/default-client signatures; it is not anonymity.
