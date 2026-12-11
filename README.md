# Preflight

**AI agents propose. Humans approve. Nothing moves without a preflight.**

Preflight is a Forge app for Jira that puts a governance layer between an AI agent and your backlog. Before an agent bulk-updates issues, Preflight simulates the whole plan against live Jira data — workflow transitions, blocker chains, assignees, due dates — and returns a red/yellow/green risk report. A human approves, edits, or rejects. Only then does anything execute, and every step lands in a hash-chained audit trail.

Built for Codegeist 2026 (Software category, MCP special prize track).

## How it works

1. **Simulate** — an agent (or a person) submits a change plan, e.g. "close all issues in PAY". Preflight dry-runs every item: Is the transition legal from the current status? Is the issue blocked by an open dependency? Is it already done?
2. **Score** — each item gets a 0–100 risk score with a plain-language explanation, not a black box.
3. **Approve** — a human reviews the report in Jira and approves the safe subset.
4. **Execute + audit** — approved changes run, and the simulation, approval, and execution are written to a tamper-evident audit log.

## MCP tools

Preflight exposes four tools to Rovo agents over MCP:

- `simulate-change` — dry-run a plan, get the risk report
- `explain-risk` — why a specific item scored the way it did
- `execute-approved-change` — run an approved plan
- `get-audit-trail` — read the hash-chained audit history

## Verified on live data

Against a seeded 47-issue payments project with 6 blocker chains, "close all issues in PAY" simulates to **27 executable / 12 warnings / 8 blocked** — the 6 blocked-by-dependency items and 2 already-done items are caught before anything moves. 84 unit tests cover the simulation engine, risk scoring, plan parser, and audit chain.

## Privacy

See [PRIVACY.md](PRIVACY.md). All processing runs on Atlassian Forge inside your site; nothing is sent to external servers.

## Built by

AZU Labs — Codegeist 2026.
