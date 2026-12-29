# Security Policy

## Authorized use only

JEDI Arsenal Kit installs offensive security skills, custom tools,
hardening rules, and stealth configuration into JEDI. Use it only against systems
you own or are explicitly authorized to test, within a signed engagement or a
bug bounty program's published scope and rules.

The kit does not grant authorization, does not bypass JEDI scope controls or Layer-0 safety shields, and
must not be used to attack third parties, exfiltrate real user data, or cause
unauthorized damage. Testing against `.gov` and `example.gov` domains is strictly prohibited.

## Reporting a vulnerability in the kit

Open a private security advisory on the GitHub repository or contact the
maintainer directly. Include the affected file, reproduction steps, impact, and a
suggested fix. Do not include live secrets or client data in reports.

## Secret handling

Never commit `.env`, keys, tokens, task data, HAR files, or captured credentials
to this repository. The `scripts/artex_kit.py validate` command scans the kit for
common secret patterns and forbidden organization identifiers before release.
