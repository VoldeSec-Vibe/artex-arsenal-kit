# Installation guide (Windows, macOS, Linux)

## 1. Prerequisites

- A JEDI checkout (directory containing `go.mod`, `cmd/jedid/main.go` and `skills/`). Docker is optional; the kit only needs filesystem access plus the JEDI HTTP API (`:9997`) for API sync.
- Python 3.9 or newer (stdlib only). On Windows, install Python from python.org or use `py -3`.
- Optional: a JEDI operator JWT or API key (`JEDI_TOKEN`) for custom tools, intercept rules and skill visibility.

## 2. Get the kit

```bash
git clone https://github.com/VoldeSec-Vibe/artex-arsenal-kit.git
cd artex-arsenal-kit
```

## 3. Validate the kit

```bash
python3 scripts/artex_kit.py validate
```

Expected output: `kit valid: 19 skills, 29 custom tools, 0 MCP presets, 6 rules, 4 env profiles`.

## 4. Install

### macOS / Linux

```bash
./install.sh --jedi-dir /home/dt/JEDI-main --profile balanced
```

### Windows PowerShell

```powershell
.\install.ps1 --jedi-dir C:\JEDI --profile balanced
```

### Full install with API sync

Start JEDI first (`./jedid serve`), then obtain an operator JWT or credentials and run:

```bash
export JEDI_URL=http://127.0.0.1:9997
export JEDI_TOKEN='<operator-jwt>'
python3 scripts/artex_kit.py install --jedi-dir /home/dt/JEDI-main --profile stealth
```

Windows:

```powershell
$env:JEDI_URL = "http://127.0.0.1:9997"
$env:JEDI_TOKEN = "<operator-jwt>"
python scripts\artex_kit.py install --jedi-dir C:\JEDI --profile stealth
```

What happens:

1. The kit validates itself.
2. The env profile (`balanced`, `stealth`, `lab` or `opsec`) is merged into `<jedi>/.env` (existing values are preserved; a backup `.env.arsenal.bak-<timestamp>` is created when changed).
3. Kit skills are copied to `<jedi>/skills/`. Existing kit skills are updated; conflicting non-kit skills are skipped unless `--force` (then backed up under `<jedi>/.arsenal-backups/`).
4. With a token, custom tools are created/updated via `/api/v1/tools/custom`, rules via `/api/v1/intercept/rules`, and visibility via `/api/v1/agents/{key}/visibility`.
5. State is saved in `<jedi>/.jedi-arsenal-kit.json`.

## 5. Restart / apply

- **Native install:** restart `jedi.service` (`systemctl --user restart jedi.service`) or `./jedid serve` so skills and `.env` reload. Verify `curl -fsS http://127.0.0.1:9997/api/v1/health`.
- **Docker Compose:** `docker compose up -d --force-recreate jedi`.

## 6. Verify

```bash
python3 scripts/artex_kit.py doctor --jedi-dir /home/dt/JEDI-main
python3 scripts/artex_kit.py status --jedi-dir /home/dt/JEDI-main
python3 scripts/artex_kit.py audit  --jedi-dir /home/dt/JEDI-main
```

In the JEDI Console: navigate to **Settings → Skills** to inspect the 19 curated kit skills; verify **Arsenal** tools for custom script registration.

## 7. Troubleshooting

- `JEDI checkout not found`: pass `--jedi-dir` or set `JEDI_DIR`.
- `API token required`: set `JEDI_TOKEN`/`--token-file` or run offline (skills + env only).
- `HTTP 409` on tool sync: handled automatically by updating the existing custom tool.
- Docker env not updated: use `up -d --force-recreate`, not `restart`.
- Permission denied writing skills: run the installer with a user that can write `<jedi>/skills`.

## 8. Uninstall

```bash
./uninstall.sh --jedi-dir /home/dt/JEDI-main
```

Optional API cleanup:

```bash
python3 scripts/artex_kit.py uninstall --jedi-dir /home/dt/JEDI-main --tools --rules --token "$JEDI_TOKEN"
```
