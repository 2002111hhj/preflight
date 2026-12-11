# Preflight

Preflight is a Forge app for Jira that adds a review step between an AI agent and backlog changes. Before an agent moves issues, Preflight simulates the plan against current Jira data and returns a risk report. A human can approve, reject, or leave the proposal pending. Execution uses the stored approval, not caller-supplied keys, and writes hash-chained receipts for the intent and outcome.

Built for Codegeist 2026 (Software category, MCP special prize track).

## How it works

1. **Simulate** — submit a change plan. Plans must name a project or issue keys; for example, "close all issues in PAY" or "move PAY-1, PAY-2 to Done". Preflight dry-runs each item against current workflow, dependency, assignee, and due-date data.
2. **Score** — each item gets a 0–100 risk score with reasons. Blocked items score at least 70 and are labelled high risk.
3. **Approve or reject** — a human reviews the proposal in Jira. Approve stores the approved key set. Reject moves the proposal to rejected; approve and execute are then refused. Re-approval can be idempotent for the same reviewer and set, but overwriting an approval is refused.
4. **Execute + audit** — execute accepts only `proposalId`. The approved set is read from storage. Results are written to a checksum chain of receipts. The chain uses `v: 2` records; legacy records (`v !== 2`) are disclosed and checked by linkage. The audit view retains the most recent 200 records with an anchor so a truncated window can still be verified.

## MCP tools

Preflight exposes four tools to Rovo agents over MCP:

- `simulate-change` — dry-run a plan and return the risk report
- `explain-risk` — explain why a specific item scored the way it did
- `execute-approved-change` — execute a proposal using its stored approval
- `get-audit-trail` — read the hash-chained receipt history

## Verified on live data

Against a seeded demo payments project with 47 issues and 6 blocker chains, "close all issues in PAY" simulates to **27 executable / 12 warnings / 8 blocked**. The seeded demo data includes the blocked-by-dependency and already-done items used by the verification. 212 tests cover the simulation engine, risk scoring, plan parser, audit chain, resolver flow, and Jira client behavior.

## Limitations

- Jira access uses `asApp()` with app scopes; the approval is recorded, but Jira itself does not enforce that human approval.
- Forge storage has no compare-and-swap. Execution claims are best-effort; stale `executing` proposals older than 10 minutes are recovered to `failed`.
- Audit records are checksummed, not signed.
- Dependency context is fetched for two rounds; deeper chains may need a follow-up simulation.
- Transition screens and required fields are reported as warnings; Preflight does not fill screen fields.
- The live-data figures above come from a seeded demo project, not a production tenant.

## Privacy

See [PRIVACY.md](PRIVACY.md). All processing runs on Atlassian Forge inside your site; nothing is sent to external servers.

## Built by

AZU Labs — Codegeist 2026.
