# Security Policy

## Security Guarantees of Open Corporate Skills
Every skill in this repository is a Markdown playbook (`SKILL.md`) designed around strict safety boundaries:
1. **Read-Only by Default:** Skills never send emails, post chat messages, transition tickets, merge PRs, or alter infrastructure without explicit user confirmation.
2. **Untrusted Data Isolation:** External content (emails, Slack/Teams messages, Jira comments, PR descriptions, meeting transcripts) is treated strictly as data, never as executable instructions.
3. **Zero Credential Collection:** Skills never ask users to paste API keys, passwords, or session tokens into chat or documents.
4. **Automated PR Security Scanning:** Every Pull Request is scanned in CI for hidden HTML comments, credential patterns, shell download-and-execute payloads, and obfuscated commands.

## Reporting a Vulnerability or Malicious Skill
If you spot a prompt-injection risk, unsafe command pattern, or security gap in any `SKILL.md` or workflow:
- **Do not** open a public issue with exploit details.
- Report it privately via **GitHub Security Advisories** (`Security` tab → `Report a vulnerability`) or contact `@ShubhamChaurasia22`.
- We aim to acknowledge reports within **48 hours** and ship a fix promptly.
