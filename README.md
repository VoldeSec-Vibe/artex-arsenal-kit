# JEDI Arsenal Kit (Curated)

**Curated upgrade kit for [JEDI](https://github.com/VoldeSec-Vibe/JEDI): battle-tested offensive skills, custom tools, hardening rules, decoy/honeypot detection, and stealth/fingerprint removal.**

> **Authorized security testing only.** Every skill, tool, and rule in this kit is for authorized engagements, labs, and bug bounty scopes. The kit does not grant authorization and does not bypass platform scope, Layer-0 safety shields, target-gate, or approval controls. You are responsible for having written permission before testing any target. Never scan or target `.gov` or `example.gov` domains.

---

## Why this kit

This curated edition focuses strictly on five core operational pillars and safe autonomous custom tooling without bloat, active directory dependencies, or unmonitored external C2 frameworks:

- **19 skills** — Web Application & API Security, AI / LLM Red Teaming, Cloud & Infrastructure, Reverse Engineering & Mobile, and OPSEC & Evasion.
- **29 custom tools** — safe Python wrappers around bundled CLI tools plus pure-stdlib HTTP, TLS, JWT, GraphQL, CORS, CVE lookup, tech fingerprint, takeover/AXFR checks, SSTI/XSS/redirect probes, secret scan, S3 exposure check, payload encoding, hash identification, and a decoy/honeypot detector — all with realistic browser User-Agents and conservative defaults.
- **0 MCP presets (Removed for OPSEC)** — external third-party MCP presets have been removed from this kit to preserve strict OPSEC and eliminate supply-chain exposure. JEDI uses its own native Go HTTP MCP client (`internal/tooling/mcphttp/`) when configured by operators.
- **6 idempotent hardening rules** — approval/deny tripwires for third-party code, package installation, remote shell piping, platform key/DSN access, and decoy/honeypot artifact execution.
- **4 environment profiles** — `balanced`, `stealth`, `lab`, and `opsec`, with a fingerprint audit and a `strip-fingerprints` setup command.
- **Decoy/honeypot detection** — honeypot indicators, generic canary patterns, `decoy_detect` tool, skill, and OPSEC profile.
- **Cross-platform installer** — `install.sh` (macOS/Linux), `install.ps1` (Windows), and `scripts/artex_kit.py` (Python 3.9+, stdlib only).
- **Strict JEDI Scope & Policy Compliance** — respects JEDI Scope Blocklists (`.gov`, `example.gov`), Layer-0 Immutable Shields, `:9998` MITM Proxy / Session Vault routing, and Zero-Leak Wire Header OPSEC (never emit `X-Jedi-*` headers).

## What gets installed

| Component | Location in JEDI | Installed by |
| --- | --- | --- |
| Skills | `<jedi>/skills/<name>/SKILL.md` + `references/` | filesystem copy (`artex_kit.py install`) |
| Env profile | `<jedi>/.env` managed block | idempotent patch with backup |
| Custom tools | JEDI `tools` table via `POST /api/tools/custom` | API sync (requires operator token) |
| Intercept rules | JEDI `intercept_rules` table via `/api/intercept/rules` | API sync (requires operator token) |
| Skill visibility | `agent_skill_visibility` via `/api/agents/{key}/visibility` | API sync (requires operator token) |

Skills and `.env` work offline. Custom tools, rules, and visibility can be synced through the JEDI HTTP API; without a token the installer still copies skills and patches `.env` and prints the exact command to finish later.

## Requirements

- JEDI checkout (`cmd/jedid/main.go`), running locally (`:9997` control plane, `:9998` MITM proxy) or in Docker.
- Python 3.9+ on the machine running the installer (no third-party Python packages required).
- Optional: JEDI operator token for API sync (`JEDI_TOKEN`).
- Optional: Docker for the JEDI stack itself; the kit does not require Docker to install skills/env.

## Quick start

### macOS / Linux

```bash
git clone https://github.com/VoldeSec-Vibe/artex-arsenal-kit.git
cd artex-arsenal-kit

# Skills + env only (offline):
./install.sh --jedi-dir /opt/JEDI

# Full install including custom tools, rules and visibility:
export JEDI_URL=http://127.0.0.1:9997
export JEDI_TOKEN='<operator-token>'
./install.sh --jedi-dir /opt/JEDI --profile stealth
```

### Windows (PowerShell)

```powershell
git clone https://github.com/VoldeSec-Vibe/artex-arsenal-kit.git
cd artex-arsenal-kit

# Skills + env only (offline):
.\install.ps1 --jedi-dir C:\JEDI

# Full install including API sync:
$env:JEDI_URL = "http://127.0.0.1:9997"
$env:JEDI_TOKEN = "<operator-token>"
.\install.ps1 --jedi-dir C:\JEDI --profile stealth
```

### Direct Python CLI

```bash
python3 scripts/artex_kit.py doctor   --jedi-dir /opt/JEDI
python3 scripts/artex_kit.py install  --jedi-dir /opt/JEDI --profile balanced
python3 scripts/artex_kit.py status   --jedi-dir /opt/JEDI
python3 scripts/artex_kit.py audit    --jedi-dir /opt/JEDI
python3 scripts/artex_kit.py validate
```

## CLI reference

| Command | Purpose |
| --- | --- |
| `install` | Copy skills, apply env profile, sync custom tools/rules/visibility when a token is available |
| `validate` | Validate all skills, tool JSON, scripts, rules, env profiles, secret patterns, and forbidden terms |
| `doctor` | Validate the kit and check JEDI checkout, API reachability, token, and config audit |
| `status` | Show kit version, installed skills, env profile, and state |
| `audit` | Audit `.env` and `config.json` for fingerprint and hardening gaps |
| `apply-env --profile balanced\|stealth\|lab` | Patch only the `.env` managed block |
| `sync-tools` | Create/update the 29 custom tools via API |
| `sync-mcp [--force]` | Check MCP preset status (curated to empty) |
| `sync-rules` | Create/update `[arsenal]` intercept rules via API |
| `sync-visibility --agents worker,pentest,mainagent,retester` | Enable installed skills for selected agents |
| `strip-fingerprints` | Apply the `opsec` profile and remove assessment labels |
| `uninstall [--tools] [--rules]` | Remove installed skills and managed env block; optionally delete tools/rules via API |

Useful flags: `--jedi-dir PATH` (or `--artex-dir PATH`), `--api-url URL`, `--token TOKEN`, `--token-file FILE`, `--dry-run`, `--force` (overwrite conflicting skills), `--force-env` (overwrite existing env values), `--no-skills`, `--no-env`, `--no-tools`, `--no-rules`, `--no-visibility`.

State is recorded in `<jedi>/.jedi-arsenal-kit.json`; `.env` backups are written next to `.env` as `.env.arsenal.bak-<timestamp>`.

## Skills (19)

### 1. Web Application & API Security

- `vulnerability-playbooks` — large searchable reference library of vulnerability-class playbooks (280+ notes across OWASP Top 10, auth, injections, desync, and logic bugs).
- `web-exploitation` — SQLi, NoSQLi, SSTI, XSS, SSRF, upload/LFI/RFI, command injection, deserialization, auth bypass, IDOR/BOLA/BFLA, race conditions, request smuggling, and GraphQL.
- `web-payloads-advanced` — advanced payload references for SSTI, XSS/CSP/CORS bypasses, smuggling, cache poisoning, file upload/LFI, SSRF/DNS rebinding, and auth/session.
- `pentest-web-methodology` — 20-phase web testing methodology aligned with OWASP WSTG v4.2 and OWASP API Top 10.
- `bugbounty-hunter` — scope discipline, high-impact triage, zero false positives, reproducible PoC generation, and report quality.
- `code-audit-playbooks` — source-to-sink code audit playbooks by vulnerability class and language/framework.
- `recon-oneliners` — curated one-liners and pipelines for subdomain/DNS, HTTP, open ports, URLs/JS, fuzzing, TLS, cloud, and OSINT.
- `cve-research-fingerprint` — fingerprint → CPE → NVD/KEV/EPSS/vendor/PoC research → reachability → validation.
- `end-to-end-pentest` — full engagement workflow covering recon, web, API/SPA, mobile, cloud, containers, and source code.

### 2. AI / LLM Red Teaming

- `ai-redteam` — OWASP LLM Top 10 playbooks: direct/indirect prompt injection, jailbreaks, Crescendo attacks, RAG embedding weaknesses, system prompt exfiltration, and tool poisoning/excessive permission auditing.

### 3. Cloud & Infrastructure

- `cloud-and-infra-security` — AWS/Azure/GCP identity, storage, IAM privilege escalation, EOL services, and Linux/Windows privilege escalation.
- `container-security-playbooks` — container image vulnerability scanning, SBOM, secrets, misconfiguration, and container escape playbooks.
- `pentest-internal-network` — PTES/OSSTMM/NIST phases for Windows, Linux, network devices, IoT, wireless, VPN, virtualization, and OT/ICS.

### 4. Reverse Engineering & Mobile

- `reverse-engineering-playbook` — binary reverse engineering workflow and prompt library; routes to `rea` and reverse engineering tools.
- `exploit-development` — root-cause reproduction, minimal primitive development, mitigation bypass, reliability checks, and capability proofs.
- `mobile-security-playbooks` — Android and iOS security playbooks (components, storage, crypto, TLS, WebViews, instrumentation, and binary analysis).
- `pentest-mobile` — authorized mobile testing workflow covering static audit, dynamic instrumentation, and device assessment.

### 5. OPSEC & Evasion

- `decoy-honeypot-detection` — detects decoys, honeypots, canaries, and honeypot traps (pickle, shadowed `.pyc`, malicious `.git/config`, hidden form decoders, helper binaries, and SDK traps) and defines safe handling.
- `stealth-fingerprint-control` — low-fingerprint baseline, UA/header hygiene, tool overrides, pacing, proxy/DNS discipline, zero-leak wire header OPSEC, and limitations.

## Custom tools (29)

All tools are `script` kind (Python 3 stdlib), validate parameters, avoid shell injection, apply a realistic Chrome User-Agent by default, and are marked `deferred` to keep agent turn context compact. They execute through the sandboxed script path and respect JEDI Layer-0 Immutable Shields, PolicyGate, and `:9998` MITM proxy routing.

| Tool | What it does |
| --- | --- |
| `dns_lookup` | `dig` lookup for A/AAAA/CNAME/MX/NS/TXT/SOA/SRV |
| `whois_lookup` | WHOIS lookup for domain/IP |
| `nmap_scan` | Bounded nmap TCP connect scan with optional light service detection |
| `httpx_probe` | ProjectDiscovery httpx status/title/tech/web-server probe |
| `subfinder_enum` | Passive subdomain enumeration |
| `nuclei_scan` | Nuclei JSONL scan with severity selection and update check disabled |
| `ffuf_fuzz` | Bounded ffuf fuzzing with `/opt/wordlists` resolution |
| `sqlmap_test` | Batch/smart sqlmap check with bounded level/risk |
| `tls_inspect` | Certificate, SAN, expiry, TLS version/cipher and verification result |
| `http_probe` | HTTP probe with security-header audit, title and body size |
| `cors_check` | Single-request CORS reflection/credential check |
| `graphql_introspect` | GraphQL introspection summary without redirects |
| `jwt_decode` | JWT header/payload/expiry decode (no signature verification) |
| `jwt_alg_none` | Generate `alg=none` variants for authorized testing |
| `payload_encode` | URL/base64/base64url/hex/html/unicode/rot13 encode/decode |
| `hash_identify` | Heuristic hash format identification |
| `robots_sitemap` | robots.txt rules and sitemap URL discovery |
| `wordlist_inventory` | List bundled `/opt/wordlists` and `/workspace/wordlists` |
| `tech_fingerprint` | Server/framework/CMS/CDN/version fingerprints, CPE candidates and CVE search queries |
| `cve_lookup` | NVD 2.0 query by keyword/CVE/CPE (or offline JSON) with CVSS, description and references |
| `subdomain_takeover_check` | CNAME chain + provider error-page takeover detection |
| `dns_axfr_check` | Nameserver discovery and AXFR misconfiguration check |
| `jwt_crack` | HS256/384/512 secret check against built-in list or wordlist |
| `ssti_probe` | Arithmetic template payload lead probe on one parameter |
| `xss_reflection_check` | Raw vs escaped XSS reflection lead check |
| `open_redirect_check` | Redirect-parameter payload probe without following redirects |
| `secret_scan` | Masked secret-pattern scan of authorized workspace files |
| `s3_bucket_check` | S3 listing/website exposure and NoSuchBucket check |
| `decoy_detect` | Honeypot/decoy OPSEC inspection for URLs and workspace artifacts |

See [docs/CUSTOM_TOOLS.md](docs/CUSTOM_TOOLS.md) for the JSON schema and how to add your own tools.

## MCP Presets Policy

All third-party MCP presets have been removed from this kit for OPSEC and supply-chain hygiene. JEDI uses its own native Go HTTP MCP client (`internal/tooling/mcphttp/`) when configured by operators. See [docs/MCP.md](docs/MCP.md).

## Decoys, Honeypots, and JediPot Detection

- `decoy_detect` inspects URLs and workspace artifacts for decoy traps (pickle/deserialization files, orphan/shadowed `.pyc`, malicious `.git/config` keys, hidden serialized form fields, untrusted helper binaries, SDK lures, canary markers such as `jedicanary-`/`artexcanary-`/`selftest-`).
- `decoy-honeypot-detection` skill covers generic honeypot/canary/tarpit patterns and the safe response: never execute/import/deserialize/install target-provided artifacts, record evidence, report as decoy, and treat the container as compromised if execution occurred.
- `opsec` env profile and `strip-fingerprints` command enforce strict OPSEC and remove assessment-label fingerprints.
- `[arsenal] Decoy/honeypot artifact execution` intercept rule asks for approval on pickle/`.pyc`/memfd/`git-dumper`/canary access.

See [docs/OPSEC-DECOYS.md](docs/OPSEC-DECOYS.md).

## Hardening rules (6)

Installed with the `[arsenal]` prefix and priorities 70-72:

- `[arsenal] Third-party code download from code/exploit hosts` — ask (1800s timeout → deny).
- `[arsenal] git clone` — ask.
- `[arsenal] Package installation` — ask.
- `[arsenal] Remote content piped to a shell` — ask.
- `[arsenal] Access to server keys or DSN` — deny.
- `[arsenal] Decoy/honeypot artifact execution (JediPot / Decoy trap)` — ask on pickle/`.pyc`/memfd/`git-dumper`/canary access.

The rules are an approval tripwire, complementing JEDI's Layer-0 Immutable Shields, PolicyGate, and `:9998` MITM egress proxy.

## Environment profiles and stealth / fingerprint removal

Profiles in `presets/env/`:

- `balanced` (default) — `JEDI_SANDBOX=required`, `JEDI_UNTRUSTED_BOUNDARY=1`, `JEDI_NOISE_PROFILE=balanced`, realistic `JEDI_TARGET_USER_AGENT`, `JEDI_UPDATE_CHECK=0`, shared browser on, DNSLog polling 15s, anti-poll/fail-loop guards.
- `stealth` — same hardening with shared browser off and explicit low-fingerprint baseline.
- `lab` — noise profile off and shared browser on for labs.
- `opsec` — strict low-fingerprint baseline: sandbox required, untrusted boundary on, noise `quiet`, realistic UA, update check off, shared browser off, interactive shell off.

Existing `.env` values are preserved unless `--force-env` is passed; only missing keys are added in a managed block. `artex_kit.py audit` flags missing/unsafe values and detects assessment labels.

Dedicated fingerprint removal:

```bash
python3 scripts/artex_kit.py strip-fingerprints --jedi-dir /opt/JEDI
```

See [docs/STEALTH.md](docs/STEALTH.md) and [docs/OPSEC-DECOYS.md](docs/OPSEC-DECOYS.md).

## Configuration best practices

See [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) for:
- Layer-0 safety shields and scope blocklists;
- Egress proxy, Session Vault on `:9998`, and zero-leak wire header OPSEC;
- Budgets, noise profiles, anti-poll, and fail-loop settings;
- Vertex AI Gemini configuration;
- Backups and operational monitoring.

## Uninstall

```bash
./uninstall.sh --jedi-dir /opt/JEDI
# optionally remove synced custom tools and rules via API:
python3 scripts/artex_kit.py uninstall --jedi-dir /opt/JEDI --tools --rules --token "$JEDI_TOKEN"
```

## Repository layout

```text
artex-arsenal-kit/
├── install.sh / install.ps1 / uninstall.sh / uninstall.ps1
├── manifest.json
├── scripts/artex_kit.py
├── skills/<name>/SKILL.md + references/
├── custom-tools/<key>.json
├── mcps/presets.json
├── rules/arsenal-intercept-rules.json
├── presets/env/{balanced,stealth,lab,opsec}.env
├── docs/
└── tests/
```

## Troubleshooting

- **`JEDI checkout not found`** — pass `--jedi-dir /path/to/JEDI` or set `JEDI_DIR`.
- **`API token required`** — log in to JEDI, copy the operator token and set `JEDI_TOKEN` or use `--token-file`.
- **Skills installed but agents do not see them** — run `sync-visibility` with a token or enable them in agent settings.
- **Custom tool returns `command not found`** — install the missing binary or use a built-in alternative; the tool reports the missing command explicitly.

## License

MIT for the kit scripts, docs, and custom tools. Included reference playbooks and skills adapted from MIT-licensed sources retain their attribution.
