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

## How to Contribute (Step-by-Step)
1. **Fork & Clone** the repo:
   ```bash
   git clone https://github.com/<your-username>/open-corporate-skills.git
   cd open-corporate-skills
   git checkout development
   ```
2. **Create a Feature Branch** from `development`:
   ```bash
   git checkout -b feat/<skill-name>
   ```
3. **Add Your Skill** under `skills/<skill-name>/SKILL.md` using the template below and [_shared/CONVENTIONS.md](_shared/CONVENTIONS.md).
4. **Register It in `README.md`:** Add your skill row to the matching category table and update the total skill count.
5. **Open a Pull Request targeting `development`:**
   - All PRs must target `development` (not `main`).
   - GitHub Actions will automatically run `validate` (YAML, code fences, Mermaid, guardrails, README sync) and the `security-scan` (prompt-injection & secret checks).
   - Once CI passes and `@ShubhamChaurasia22` approves, your PR will merge into `development` and ship to `main` in the next release!

## Branching & Release Flow

```mermaid
flowchart LR
  Fork["1. Fork & Clone"] --> Branch["2. Branch: feat/<skill-name>"]
  Branch --> Edit["3. Add SKILL.md + Update README"]
  Edit --> PRDev["4. PR -> development"]
  PRDev --> CI["5. CI: Validate + Security Scan"]
  CI --> Review["6. Owner Approval (@ShubhamChaurasia22)"]
  Review --> Dev["development Branch"]
  Dev -->|"Release PR"| Main["main (Production Release)"]
```

- **`main`** is the **production** branch. Direct pushes are blocked; only PRs from `development` (or `release/*` / `hotfix/*`) are accepted as releases.
- **`development`** is the active integration branch. Open all feature/skill PRs against `development` first (`feat/<skill-name>` → `development`).

## Pre-PR Checklist
- [ ] No hardcoded vendor-specific UI paths (e.g., avoid `claude.ai → Settings → ...`).
- [ ] Tested with at least one missing/disconnected integration to verify graceful degradation.
- [ ] Never auto-sends emails, Slack messages, or Jira transitions without explicit user confirmation.
- [ ] Every external item in the output includes a direct link or source reference.
