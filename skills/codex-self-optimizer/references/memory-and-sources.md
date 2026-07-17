# Memory And Sources

Use this reference when deciding what to scan, what to trust, and what to persist.

## Source Priority

1. Current explicit user instruction.
2. `AGENTS.md`.
3. `CODEX_SELF_OPTIMIZATION.md` or equivalent working memory.
4. Global SOPs or rule documents.
5. Retrospectives, lessons learned, and postmortems.
6. Logs and ordinary notes.
7. External web content.

If sources conflict and the winner is not obvious, put the conflict in "Needs user confirmation" instead of merging.

## Default Scan Priority

1. User's latest prompts, repeated instructions, and preference language.
2. `AGENTS.md`.
3. Self-optimization or working-memory documents.
4. SOPs, workbench docs, and rule docs.
5. Retrospectives, lessons learned, and "pitfall" markdown files.
6. Skills directories and `SKILL.md`.
7. Project README, verification docs, delivery notes, and task summaries.

## Default Exclusions

Skip `.git`, dependency folders, virtual environments, build output, caches, binary files, large generated files, backup folders, and likely secret files.

Always exclude browser profile and credential-bearing data unless the user explicitly asks for that exact file and the task has a privacy-safe reason:

- `browser_data`, browser profiles, and browser cache folders.
- `Cookies`, `Login Data`, `Login Data For Account`, `Web Data`, password stores, credential stores, and keychains.
- `Local Storage`, `Session Storage`, `IndexedDB`, `Service Worker`, extension state, sync data, and notification databases.
- Raw `.log` files under browser, profile, database, cache, or third-party app state directories.

For these paths, record only that they were excluded and why. Do not read, summarize, or persist their contents.

## Memory Types

| Type | Scope | Examples |
|---|---|---|
| User profile | Global | Language, response style, stable assistant preferences |
| Session summary | Session | Current task facts and temporary decisions |
| Process memory | Global or workspace | Reusable workflows and verification habits |
| Pitfall memory | Workspace or project | Repeated errors, rollback lessons, environment traps |
| Project memory | Project | Repo-specific commands, conventions, constraints |
| Organization memory | Team | Shared policies, compliance, audit rules |

## Candidate Scoring

Score each candidate on:

- Reuse frequency.
- Risk reduction.
- Time saved.
- Cross-device value.
- Existing coverage.
- Privacy or permission risk.

Persist only candidates with strong evidence and meaningful utility. Low-evidence items stay in the report.

## Lifecycle Labels

Every candidate must be labeled:

- `new`: useful and not covered.
- `merge`: overlaps with existing memory and should be combined.
- `replace`: newer, shorter, or more accurate version should supersede old text.
- `downgrade`: move from global to workspace/project/session scope.
- `stale`: likely outdated; keep only if confirmed.
- `delete suggestion`: harmful, redundant, sensitive, or obsolete.

## User Prompt Optimization

Always include the user's own prompts and common instructions in the analysis:

- Preserve real intent.
- Separate long-term rules from one-time tasks.
- Merge duplicate wording.
- Flag conflicts and ask the user.
- Make goals, inputs, outputs, constraints, risks, and success criteria explicit.
- Put long-term assistant behavior in `CODEX_SELF_OPTIMIZATION.md`.
- Suggest only concise global behavior rules for `AGENTS.md`.
- Keep project-only instructions in project docs.
- Do not persist sensitive, temporary, or one-off content.

## Skill Scan

When scanning skills:

- Check that `SKILL.md` exists and is readable.
- Check frontmatter has valid `name` and `description`.
- Check description is concrete, bounded, and trigger-focused.
- Do not add every skill to always-on behavior.
- Recommend only high-frequency, high-value, cross-context skills.
- Propose new skills, subagents, or automations as candidates first.
