# Output Templates

Use these templates for reports, confirmation, rollback, and self-test communication.

## Optimization Report

```markdown
## Optimization Report

- User profile:
- Device/environment:
- Evidence found:
- Missing evidence:
- Risks:
- Recommended changes:
- Requires confirmation:
- No-action items:
```

## Proposed Changes

```markdown
## Proposed Changes

- Scan mode:
- Files to modify:
- Files to back up:
- Backup directory:
- Risk level:
- Expected result:
- Items needing confirmation:
```

## Restore Plan

```markdown
## Restore Plan

- Backup directory:
- Modified files:
- Restore steps:
- Verification steps:
```

## CODEX_SELF_OPTIMIZATION.md Structure

```markdown
# CODEX_SELF_OPTIMIZATION

## User Profile
## Device Environment
## Work Preferences
## Prompt Optimization
## Skill Strategy
## Workspace And Project Rules
## Repeated Pitfalls
## Privacy And Safety
## Verification And Delivery
## Needs User Confirmation
## Source Index
```

## Candidate List

```markdown
## Candidate Optimizations

| Candidate | Evidence | Frequency/Confidence | Scope | Lifecycle | Recommendation | Reason |
|---|---|---|---|---|---|---|
```

## Self-Test Notice

Before self-testing, say exactly:

```text
I am going to run a self-check.
```

Also state whether the self-check will write files. Suggested scenarios:

1. Rebuild working memory on a current or new device.
2. Update strategy after a new skill appears.
3. Resolve conflicting `AGENTS.md` files by asking the user.
4. Run analysis only with no writes.
5. Roll back after a system-level issue.
6. Initialize from a blank environment without Workspace.
7. Guide a non-technical user through path selection.
8. Preserve team/enterprise rules without overwriting them.
