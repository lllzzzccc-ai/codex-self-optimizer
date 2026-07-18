# Codex Self Optimizer Skill

`codex-self-optimizer` is a Codex skill for rebuilding and improving Codex working memory, AGENTS.md rules, skill strategy, workspace setup, prompt rules, and personal-assistant behavior.

It is designed for user-adaptive, privacy-aware, portable self-optimization across different devices, workspaces, and user groups.

## Quick Start

For a first-time or non-technical user:

1. Install the skill.
2. Ask Codex: `Use $codex-self-optimizer to set up my Codex working memory and rules.`
3. Review the proposed changes, backup plan, and rollback steps before approving any writes.

No other custom skills are required for the first run.

## Install

Run from the repository root:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/install.ps1
```

```bash
bash scripts/install.sh
```

The installer backs up an existing `codex-self-optimizer` skill before replacing it.

## Usage

```text
Use $codex-self-optimizer to optimize my Codex memory, AGENTS rules, and skill strategy.
```

## Version

Current version: `0.2.0`

See `CHANGELOG.md` for release notes.
