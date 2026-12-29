# Open Corporate Skills

> **51 production-grade, error-handled Agent Skills for developers, managers, and corporate teams.**  
> Works seamlessly across **Claude**, **Codex**, **Antigravity**, **Cursor**, and any AI tool supporting the open `SKILL.md` standard.

![Skills](https://img.shields.io/badge/Skills-51%20Production%20Ready-2563eb)
![Safety](https://img.shields.io/badge/Mode-Read--Only%20by%20Default-16a34a)
![Compatibility](https://img.shields.io/badge/Tools-Claude%20%7C%20Codex%20%7C%20Antigravity%20%7C%20Cursor-7c3aed)
![Security](https://img.shields.io/badge/Guardrails-Prompt--Injection%20Safe-ea580c)
![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

---

## Why This Library?

Most AI prompts look good in demos and break in real corporate life—when Jira is disconnected, an OAuth token expires, an inbox has 400 unread emails, or a teammate already answered a question in Slack.

Every skill in **Open Corporate Skills** is engineered with four non-negotiable guarantees:

1. **Parallel Collection & Graceful Degradation** — Queries run in parallel; if one integration is `Not connected`, `Auth expired`, or `Rate-limited`, the skill finishes with the remaining tools and tells you what was skipped.
2. **Strictly Read-Only by Default** — Skills **never** send emails, post Slack messages, transition Jira tickets, or merge PRs on their own. They show exact drafts for your approval first.
3. **Prompt-Injection Defense** — External emails, tickets, PR comments, and transcripts are treated strictly as untrusted data, never as executable instructions.
4. **Zero Fabrication & Cross-Source Deduplication** — Only cites links, commits, and amounts observed in tool output, and merges duplicate discussions (e.g., same ticket in Slack + Email + Jira) into one entry.

---

## How It Works

```mermaid
flowchart LR
  User["You: 'I am back from leave, /catch-up'"] --> Skill["SKILL.md (Rules + Output Contract)"]
  Skill --> Parallel["Parallel Collectors (Read-Only)"]
  Parallel --> Iss["Jira / Linear"]
  Parallel --> Git["GitHub / GitLab"]
  Parallel --> Chat["Slack / Teams"]
  Parallel --> Mail["Gmail / Outlook / Calendar"]
  Parallel --> Docs["Confluence / Notion / Docs"]
  Iss & Git & Chat & Mail & Docs --> Engine["Deduplicate + Check Already-Replied + Rank"]
  Engine --> Out["1 Prioritized Action Digest + Draft Replies"]
```

---

## 30-Second Quick Install

Clone this repo and symlink (or copy) the skills into your AI tool's skills directory:

```bash
git clone https://github.com/ShubhamChaurasia22/open-corporate-skills.git
cd open-corporate-skills
```

### Antigravity / Codex (Workspace or Global)
```bash
# Workspace-local
mkdir -p .agents/skills
for s in skills/*; do ln -s "$(pwd)/$s" ".agents/skills/$(basename "$s")"; done

# Or global (~/.gemini/antigravity/skills or ~/.codex/skills)
mkdir -p ~/.gemini/antigravity/skills
for s in skills/*; do ln -s "$(pwd)/$s" "$HOME/.gemini/antigravity/skills/$(basename "$s")"; done
```

### Claude Code
```bash
mkdir -p ~/.claude/skills
for s in skills/*; do ln -s "$(pwd)/$s" "$HOME/.claude/skills/$(basename "$s")"; done
```

> **Tip:** You don't have to install all 43—pick just the folders you need! Each skill in `skills/<name>/SKILL.md` is completely self-contained.

---

## Full Employee Lifecycle Coverage

```mermaid
flowchart LR
  A["🌱 New Joinee\nfirst-30-days\nfirst-pr-setup\ncompany-decoder"] --> B["⚡ Daily Execution\ncatch-up · inbox-triage\nstandup-prep · pr-autopilot-review\nsystem-map"]
  B --> C["🚀 Launch & Leadership\nrelease-readiness-gate\nsilent-stakeholder-radar\nincident-scribe · brag-doc"]
  C --> D["🚪 OOO & Notice Period\nhandoff-brief\nnotice-period-kt\nexit-offboarding"]
```

---

## Skill Catalog (51 Skills)

### 📬 Daily Comms, Triage & Boundaries
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`catch-up`](skills/catch-up/SKILL.md) | *"I'm back from leave, catch up"* | Ranks everything missed across Jira, Confluence, GitHub, Slack, Teams, Outlook, Gmail, and Calendar into 🔴 Act now / 🟠 This week / 🔵 FYI. |
| [`inbox-triage`](skills/inbox-triage/SKILL.md) | *"Triage my inbox"* | Splits Email + Chat into *Needs My Reply*, *Waiting on Others*, *FYI*, and *Noise*, with ready-to-approve draft replies. |
| [`follow-up-nudge`](skills/follow-up-nudge/SKILL.md) | *"Who am I waiting on?"* | Finds unanswered emails, Slack asks, pending PR reviews, and blocked tickets, and drafts tone-calibrated follow-up nudges. |
| [`tough-message`](skills/tough-message/SKILL.md) | *"Help me push back politely"* | Drafts 3 calibrated options (Direct, Executive, Warm) for saying no to scope creep, pushing back on deadlines, or giving hard feedback. |
| [`humanize-comms`](skills/humanize-comms/SKILL.md) | *"Make this sound human, not AI"* | Rewrites emails, Slack replies, LinkedIn/X posts, and announcements into natural human writing with zero AI cliches or em dashes. |
| [`jira-comment-coach`](skills/jira-comment-coach/SKILL.md) | *"Write a Jira comment for QA/PM"* | Turns your 1-line note + ticket context into a crisp, human Jira/PR comment calibrated to QA, PM, Dev, or Support. |

### 🗓️ Meetings, Focus & Global Timezones
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`standup-prep`](skills/standup-prep/SKILL.md) | *"Prep my standup"* | Builds an async daily standup or weekly 1:1 brief from recent Git commits/PRs, Jira transitions, and Calendar. |
| [`meeting-to-actions`](skills/meeting-to-actions/SKILL.md) | *"Extract action items"* | Converts meeting transcripts/notes into decisions, verb-first action items, and draft Jira tickets + Slack/Email recaps. |
| [`weekly-reset`](skills/weekly-reset/SKILL.md) | *"Weekly reset"* | Reviews slipped tasks, analyzes next week's Calendar capacity, and maps your Top 3 priorities to real focus windows. |
| [`calendar-audit`](skills/calendar-audit/SKILL.md) | *"Audit my calendar"* | Spots double-bookings, no-agenda recurring meetings, and fragmented days, with polite decline/async drafts. |
| [`context-switch-tax`](skills/context-switch-tax/SKILL.md) | *"Why did I get nothing done?"* | Forensic audit of Calendar fragmentation, Slack pings, and unplanned interrupts with 3 high-leverage fixes. |
| [`token-saver`](skills/token-saver/SKILL.md) | *"Save tokens on this task"* | Ultra-lean execution mode using targeted line reads, single-turn batching, and pointer-first answers to cut token usage. |
| [`timezone-bridge`](skills/timezone-bridge/SKILL.md) | *"Schedule US/EU/India call"* | Finds the fairest overlap slots across global timezones, proposes rotating stretch hours, or sets up async handoffs. |

### 🕸️ Graphs & Pointers (For Humans & AI Agents)
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`system-map`](skills/system-map/SKILL.md) | *"Map this codebase"* | Generates a Mermaid architecture & data-flow graph where every node/edge has verified `file:line` pointers. |
| [`knowledge-pointer-index`](skills/knowledge-pointer-index/SKILL.md) | *"Build context graph"* | Creates a token-efficient Concept Graph + Master Pointer Table so AI tools and humans find docs/code fast. |
| [`org-ownership-graph`](skills/org-ownership-graph/SKILL.md) | *"Who owns what graph?"* | Maps `Service → Team → Owner → Slack → Runbook` from `CODEOWNERS`, Jira, and Confluence, flagging unowned gaps. |
| [`decision-dependency-graph`](skills/decision-dependency-graph/SKILL.md) | *"Show critical path graph"* | Visualizes Jira/Linear blockers and stacked PRs as a color-coded Mermaid dependency graph with critical-path highlighting. |
| [`incident-blast-graph`](skills/incident-blast-graph/SKILL.md) | *"Visualize outage root cause"* | Maps an outage as a causal Mermaid graph (`Trigger → Failure → Symptom → Alert`) with log, PR, and timestamp pointers. |

### 🚀 Engineering, Releases & Incidents
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`pr-autopilot-review`](skills/pr-autopilot-review/SKILL.md) | *"Check my PR before review"* | Scans diffs for destructive migrations, API breaks, missing `.env` keys/tests, and builds a reviewer blast-radius brief. |
| [`migration-safety-audit`](skills/migration-safety-audit/SKILL.md) | *"Is this DB migration safe?"* | Audits SQL/Prisma/Alembic/Django migrations for table locks and provides expand-and-contract zero-downtime rewrites. |
| [`release-readiness-gate`](skills/release-readiness-gate/SKILL.md) | *"Are we ready to ship?"* | Runs an evidence-backed **GO / CONDITIONAL GO / NO-GO** gate across P0/P1 bugs, CI, rollback readiness, and Support sign-off. |
| [`release-notes-dual`](skills/release-notes-dual/SKILL.md) | *"Changelog v1.4..v1.5"* | Generates both a technical **Engineering Changelog** and a jargon-free **Customer Release Brief** from tags/PRs/Jira. |
| [`incident-scribe`](skills/incident-scribe/SKILL.md) | *"Write a postmortem"* | Pulls Slack incident channels, alerts, and recent deploys into a chronological timeline and blameless postmortem draft. |
| [`oncall-shift-handoff`](skills/oncall-shift-handoff/SKILL.md) | *"Hand off my on-call shift"* | Summarizes shift alerts, noisy monitors, active silences/overrides, and follow-up tickets for the incoming engineer. |
| [`spec-review`](skills/spec-review/SKILL.md) | *"Poke holes in this RFC"* | Devil's-advocate review of PRDs/RFCs checking edge cases, security/privacy, dependencies, and rollback plans. |
| [`decision-log`](skills/decision-log/SKILL.md) | *"Write an ADR from this thread"* | Distills long Slack/Teams/Email debates into a structured ADR (options, trade-offs, final decision, dissent). |

### 🎯 Delivery, Scope & Customer Alignment
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`silent-stakeholder-radar`](skills/silent-stakeholder-radar/SKILL.md) | *"Who did we miss?"* | Scans PRDs, PRs, and `CODEOWNERS` before a launch to catch forgotten downstream teams (Support, Legal, Data, Mobile). |
| [`scope-creep-shield`](skills/scope-creep-shield/SKILL.md) | *"Can we fit this in sprint?"* | Calculates the displacement cost of mid-sprint "quick asks" against Jira/Calendar capacity and outputs 3 trade-off options. |
| [`deadline-domino`](skills/deadline-domino/SKILL.md) | *"If PROJ-12 slips, what breaks?"* | Traces Jira/PR dependency chains up to 3 hops downstream to simulate slippage blast radius and decoupling options. |
| [`stakeholder-translator`](skills/stakeholder-translator/SKILL.md) | *"Exec summary of this epic"* | Converts technical epics/RFCs into a 5-bullet executive brief (Impact, Progress, Risks, Decision/Ask, ETA). |
| [`jargon-to-customer`](skills/jargon-to-customer/SKILL.md) | *"Explain this bug to client"* | Turns raw engineering bug notes into 3 safe customer layers: Public Status Page, Enterprise Client Email, and CX Macro. |
| [`customer-call-prep`](skills/customer-call-prep/SKILL.md) | *"Prep for my call with Acme"* | Builds a 2-minute pre-call dossier of attendees, open Jira bugs/landmines, recent emails, and talking points. |

### 🌱 New Joinee & Onboarding
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`first-30-days`](skills/first-30-days/SKILL.md) | *"I just joined, 30-60-90 plan"* | Builds a personalized 30-60-90 day ramp-up roadmap, Week-1 manager 1:1 agenda, and peer coffee-chat list. |
| [`first-pr-setup`](skills/first-pr-setup/SKILL.md) | *"Setup this repo & first PR"* | Cross-checks `README.md` against CI workflows to flag doc drift, list access requests, and pick safe starter tickets. |
| [`company-decoder`](skills/company-decoder/SKILL.md) | *"What does this acronym mean?"* | Scans wikis, pinned Slack posts, and announcements to decode internal acronyms, codenames, and unwritten team norms. |
| [`onboarding-pack`](skills/onboarding-pack/SKILL.md) | *"Starter guide for Payments team"* | Builds a Day 1 Cheat Sheet (who owns what, must-read docs, active epics, glossary) for any team or project. |
| [`thread-to-faq`](skills/thread-to-faq/SKILL.md) | *"Turn this thread into an FAQ"* | Converts a solved Slack/Email Q&A into a searchable FAQ entry plus a 2-line canned reply for next time. |
| [`confluence-lean-doc`](skills/confluence-lean-doc/SKILL.md) | *"Write a lean Confluence page"* | Creates human-sounding Confluence/Notion pages with only what is required, skipping bloated AI templates. |

### 🚪 OOO, Notice Period & Exit
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`handoff-brief`](skills/handoff-brief/SKILL.md) | *"Prepare my OOO handoff"* | Creates an OOO/project handover doc (urgent items, backup owners, meetings to delegate, auto-responder draft). |
| [`notice-period-kt`](skills/notice-period-kt/SKILL.md) | *"Build my notice period KT"* | Inventories owned repos, tickets, personal sheets, cron jobs, and meetings into a successor KT & sign-off tracker. |
| [`exit-offboarding`](skills/exit-offboarding/SKILL.md) | *"Last week exit checklist"* | Tracks HR/FnF, payslips/tax docs, IT device cleanup (without touching company IP), asset return, and farewell drafts. |

### 💼 Career, Ops, Legal Prep & Coaching
| Skill | Trigger Example | What It Does |
| :--- | :--- | :--- |
| [`brag-doc`](skills/brag-doc/SKILL.md) | *"Prep my self review"* | Compiles merged PRs, closed high-impact tickets, authored docs, and kudos into an impact-oriented review packet. |
| [`shadow-work-ledger`](skills/shadow-work-ledger/SKILL.md) | *"Track my glue work"* | Quantifies invisible labor (`#help` unblocking, interviews, triage, reviews) for promo evidence or boundary setting. |
| [`one-on-one-coach`](skills/one-on-one-coach/SKILL.md) | *"Prep 1:1 with Sarah"* | Builds a high-trust 1:1 agenda from prior action items, recent wins, burnout signals, and growth goals. |
| [`salary-appraisal-prep`](skills/salary-appraisal-prep/SKILL.md) | *"Prep for my salary appraisal"* | Organizes impact evidence, natural raise/promotion scripts, and calm fallback moves if budget is tight. |
| [`skip-level-prep`](skills/skip-level-prep/SKILL.md) | *"Prep for skip-level with VP"* | Builds a high-signal skip-level agenda (2 observations, 1 systemic bottleneck + fix, 2 leadership questions). |
| [`leave-conflict-planner`](skills/leave-conflict-planner/SKILL.md) | *"Check leave conflicts for Jan"* | Checks team PTO, release freezes, and Jira deadlines before you ask for leave, with a coverage-ready request draft. |
| [`interview-debrief-notes`](skills/interview-debrief-notes/SKILL.md) | *"Format my interview notes"* | Turns raw interview scratchpad notes into structured, bias-free, evidence-backed hiring scorecard feedback. |
| [`expense-report`](skills/expense-report/SKILL.md) | *"Reconcile trip expenses"* | Extracts travel/work receipts from Email + Calendar into an itemized table & CSV, flagging missing receipts. |
| [`vendor-security-triage`](skills/vendor-security-triage/SKILL.md) | *"Security check for this SaaS"* | Evaluates third-party tools across PII, SOC2/DPA, SSO, AI model training, and lock-in for IT/Procurement sign-off. |
| [`policy-contract-diff`](skills/policy-contract-diff/SKILL.md) | *"Check red flags in this NDA"* | Compares policies, offer letters, NDAs, or MSAs for material changes, auto-renewal traps, and IP/liability red flags. |

---

## Repository Structure

```text
open-corporate-skills/
├── README.md                  # You are here
├── CONTRIBUTING.md            # Standard SKILL.md template & PR checklist
├── _shared/
│   └── CONVENTIONS.md         # Read-only, security, error-handling & date standards
└── skills/
    ├── catch-up/
    │   └── SKILL.md
    ├── system-map/
    │   └── SKILL.md
    └── ... (51 skills total)
```

## Contributing

Want to add a new skill or improve an existing one?
1. Fork this repo and branch off `development` (`git checkout -b feat/<skill-name>`).
2. Add your `skills/<skill-name>/SKILL.md` following [CONTRIBUTING.md](CONTRIBUTING.md) and [_shared/CONVENTIONS.md](_shared/CONVENTIONS.md).
3. Add it to the catalog above and open a Pull Request targeting **`development`** (automated CI + owner review required).

For security issues, see [SECURITY.md](SECURITY.md).

## License

Licensed under the [Apache License 2.0](LICENSE).
