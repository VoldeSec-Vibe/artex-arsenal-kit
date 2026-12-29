# Skills

JEDI loads skills from `<jedi>/skills/` using standard skill definitions: one directory per skill with a `SKILL.md` containing YAML frontmatter (`name`, `description`, optional `license`/`compatibility`) followed by Markdown instructions.

## Kit Skills

The kit installs 19 curated offensive security skills organized across:
- **Web Application & API Security**
- **AI / LLM Red Teaming**
- **Cloud & Infrastructure**
- **Reverse Engineering & Mobile**
- **OPSEC & Evasion**

To keep agent turn context compact and efficient, the skills follow this pattern:
- `SKILL.md` is a concise workflow and decision guide (frontmatter `description` explains what the skill does and when to invoke it).
- Long checklists, payloads, and playbooks live in `references/` and are loaded on demand with file tools using `${SKILL_DIR}/references/...`.
- Cross-links point to companion skills and JEDI's built-in skills (`nowafpls`, `recon-and-methodology`, `apk-mobile-audit`, `rea`, `js-reverse`, `llm-app-pentest`).

## Adding a Skill

1. Create `skills/<name>/SKILL.md` (directory name matches frontmatter `name`; lowercase letters, digits, and hyphens, 1-64 chars).
2. Keep the description concise and include the trigger ("Invoke this skill when...").
3. Put references under `skills/<name>/references/`.
4. Add the skill name to `manifest.json`.
5. Run `python3 scripts/artex_kit.py validate`.

Example:

```markdown
---
name: my-playbook
description: "Invoke this skill for authorized testing of ..."
---

# My Playbook

1. Confirm scope and authorization (never scan `.gov` or `example.gov` domains).
2. Route external traffic through JEDI's `:9998` MITM proxy.
3. Read only the relevant section of `${SKILL_DIR}/references/checklist.md`.
4. Submit high-risk actions through JEDI PolicyGate and record findings with verified proof-of-concept evidence.
```

## Safety and Scope Governance

- Skills are guidance and tactical playbooks; JEDI Layer-0 Immutable Shields, PolicyGate approvals, and Scope Blocklists (`.gov`, `example.gov`) remain strictly authoritative.
- Never place credentials, client data, or organization-specific identifiers in skill files.
- Ensure all external HTTP traffic routes through `:9998` MITM Proxy / Session Vault.
- Adhere to Zero-Leak Wire Header OPSEC: never emit `X-Jedi-*` headers.
