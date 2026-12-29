# Stealth and fingerprint checklist

Authorized engagements only. This checklist reduces obvious tool/default-client fingerprints. It does not provide anonymity: TLS/JA3/JA4, TCP/IP stack, egress IP, timing and browser fingerprints remain observable.

## 1. JEDI environment baseline

Apply the kit `stealth` profile (`artex_kit.py apply-env --profile stealth`):

- `JEDI_TARGET_USER_AGENT` — realistic Chrome/Edge/Safari UA consistent with the tested client.
- `JEDI_NOISE_PROFILE=balanced` (or `quiet` for stricter pacing) with low concurrency.
- `JEDI_UPDATE_CHECK=0` — no update-check traffic from the control plane.
- `JEDI_UNTRUSTED_BOUNDARY=1` — keep tool output framed as data.
- `JEDI_SHARED_BROWSER=false` unless the engagement needs operator take-over.
- `JEDI_SANDBOX=required`, `JEDI_LANDLOCK=enforce`.

## 2. JEDI Wire OPSEC & Zero-Leak Headers

- **Zero-Leak Wire Header OPSEC**: Never emit `X-Jedi-*` headers on any outbound request or synthetic response. `X-Man-Debug` is the sole non-standard header allowed, and ONLY on outbound requests when Attributable Mode is explicitly ON (stripped whenever OFF).
- Do not configure assessment labels in `config.json` unless the program explicitly requires an assessment label.
- Avoid engagement names, organization names, ticket IDs or personal references in headers, payloads, filenames and user-agents.
- Keep the recording proxy and capture settings intentional: captured requests stay local in Session Vault / :9998 wire captures, but exported HARs and archives may contain identifying metadata. Sanitize before sharing.

## 3. Tool-specific overrides

| Tool | Default risk | Override |
| --- | --- | --- |
| curl | `curl/<version>` | `-A "<realistic UA>"` or `-H "User-Agent: ..."` |
| httpx | projectdiscovery UA | `-H "User-Agent: <ua>"` (kit custom tool does this) |
| nuclei | nuclei UA/templates | `-H "User-Agent: <ua>" -duc`, avoid default template headers |
| ffuf | FUZZ default UA | `-H "User-Agent: <ua>"`, `-rate`, `-p` delay |
| sqlmap | sqlmap UA | `--user-agent "<ua>" --random-agent` (only if allowed) |
| bbot | bbot UA | configure user-agent per scan; passive mode where scanners are banned |
| Playwright/browser | headless markers | use browser with consistent locale/timezone/viewport; avoid `HeadlessChrome` UA |

Use the kit's custom tools (`http_probe`, `httpx_probe`, `nuclei_scan`, `ffuf_fuzz`, `sqlmap_test`, `cors_check`, `graphql_introspect`) which apply a realistic User-Agent and conservative defaults.

## 4. Network path, Scope, and Pacing

- Route all target traffic through JEDI MITM Proxy (:9998); honor task DNS and scope.
- Never use `--noproxy` or bypass the proxy.
- Strictly adhere to JEDI scope blocklists (`.gov`, `example.gov`).
- Prefer `quiet` or `balanced` noise profiles; add jitter/delay for noisy scanners; avoid mass parallel requests.
- Never attempt automated CAPTCHA solving (request human pre-warming on :9998).

## 5. Verification

- Send a request to an authorized local receiver and inspect the exact headers (`User-Agent`, `Accept`, `Accept-Language`, `Referer`, cookies, custom headers).
- Confirm no scanner-specific header, `X-Jedi-*` header, or version banner appears.
- Re-run `artex_kit.py audit` to confirm the environment profile is active.
