# User And Environment

Use this reference to adapt the optimization to the current user, device, and evidence maturity.

## First Questions

Ask one question at a time. Stop asking when the current goal is clear enough to act safely.

1. What should this run do: analysis only, memory update, AGENTS optimization, skill scan, workspace setup, or full self-optimization?
2. What user group fits this run: personal efficiency, developer, non-technical, team/enterprise, privacy-sensitive, or multi-device/migration?
3. What scan mode is appropriate: quick incremental, full deep, or user-specified scope?
4. Is writing allowed? If yes, confirm backup and rollback behavior.
5. If no Workspace is found, does the user want one? Explain benefits and let the user choose the path.

## Environment Maturity

| Maturity | Signals | Default strategy |
|---|---|---|
| Blank | No AGENTS, Workspace, retrospectives, or skills | Build an initial plan from current goal and readable files |
| Basic | Some AGENTS or a few rules | Check conflicts, gaps, and reusable memories |
| Mature | Workspace, SOPs, retrospectives, skills | Do incremental refinement, dedupe, and lifecycle updates |
| Team | Shared rules, permissions, audit needs | Suggest first, confirm every write |

## User Group Strategy

| User group | Optimize for | Extra caution |
|---|---|---|
| Personal efficiency | Less repeated explaining, stable preferences, assistant behavior | Avoid storing one-off emotions or temporary context |
| Developer | Project rules, tests, verification, skills, retrospectives | Do not move source layout or override unconfirmed changes |
| Non-technical | Simple explanations and clear choices | Do not require path or config expertise |
| Team/enterprise | Admin policy, team rules, audit summary | Treat shared rules as read-only until confirmed |
| Privacy-sensitive | Local-first minimal scan | Skip secrets, account data, customer data |
| Multi-device/migration | Portable rules and device-local differences | Avoid absolute path lock-in |

## Path Discovery

Discover paths dynamically in this order:

1. Current workspace or repository root.
2. Current directory and parent `AGENTS.md` files.
3. `CODEX_HOME`.
4. Platform default Codex home such as `%USERPROFILE%\.codex` or `~/.codex`.
5. User-provided paths.

Never assume a fixed drive, username, operating system, Workspace path, or Codex installation path.

## Workspace Missing

If no Workspace is found:

1. Explain that a Workspace gives the user one place for projects, SOPs, retrospectives, lessons learned, skills notes, and recovery context.
2. On Windows, recommend a non-system disk when available, such as `D:\Workspace` or `E:\Workspace`; on macOS/Linux, suggest `~/Workspace`.
3. Let the user choose the path.
4. Do not create a Workspace before confirmation.
5. If the user declines, continue with current project-level optimization.

## Low Network Or No Network

The skill must still work offline. Use local files first. Treat network, sandbox, permission, or runtime failures as environment issues rather than rule failures. Ask before using network sources or external tools.
