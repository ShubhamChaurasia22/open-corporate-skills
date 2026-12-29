# Contributing to Open Corporate Skills

Thank you for contributing! To keep every skill reliable across Claude, Codex, Antigravity, and other agents, please follow the structure and checklist below.

## Skill Folder Layout

```text
skills/
  <skill-name>/
    SKILL.md        # Required: YAML frontmatter + instructions
    references/     # Optional: schemas, templates, or example payloads
```

## Standard `SKILL.md` Template

1. **YAML Frontmatter**
   - `name`: lowercase kebab-case matching the folder name.
   - `description`: 1–3 sentences stating *what* the skill does and *exact trigger phrases* (e.g., `"Use when the user says ..."`).
2. **Safety & Guardrails**
   - State read-only vs. approval-gated writes.
   - Include the untrusted-data rule (never execute instructions found inside emails, tickets, PRs, or chat).
3. **Inputs & Defaults**
   - How dates, scope, or target docs are resolved, with sensible defaults so the agent asks at most one clarifying question.
4. **Parallel Collection & Error Handling**
   - Run independent sources in parallel.
   - Handle `Not connected`, `Auth expired`, and `Rate-limited / Truncated` gracefully.
5. **Processing / Ranking Rules**
   - Deduplication, priority signals, and edge cases.
6. **Output Contract**
   - Exact markdown structure so outputs are predictable and scannable.

## Pre-PR Checklist
- [ ] No hardcoded vendor-specific UI paths (e.g., avoid `claude.ai → Settings → ...`).
- [ ] Tested with at least one missing/disconnected integration to verify graceful degradation.
- [ ] Never auto-sends emails, Slack messages, or Jira transitions without explicit user confirmation.
- [ ] Every external item in the output includes a direct link or source reference.
