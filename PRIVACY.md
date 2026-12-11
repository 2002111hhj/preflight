# Preflight Privacy Policy

Last updated: December 11, 2026

Preflight is a Forge app for Jira, built by AZU Labs. It simulates bulk changes that AI agents propose for Jira issues, scores their risk, and only executes them after a human approves.

## What data Preflight handles

- Issue data it reads through Jira APIs (issue keys, statuses, links, and fields needed to simulate a change) to produce a risk report.
- An audit trail of simulations, approvals, and executions. Audit records are stored in Forge app storage inside your own Atlassian site. They contain issue keys, plan hashes, timestamps, and outcomes.

## What Preflight does not do

- It does not send your data to any external server. All processing runs on Atlassian Forge infrastructure within your site.
- It does not collect analytics, advertising identifiers, or data for marketing.
- It does not store personal data such as names or email addresses.

## Data retention and deletion

Audit records remain in Forge app storage while the app is installed. Uninstalling Preflight removes its app storage according to Atlassian Forge platform behavior. Site administrators can also clear app data through Atlassian's app management tools.

## Permissions

Preflight requests only the Jira read/write permissions and Forge app storage it needs to simulate, approve, execute, and audit changes.

## Contact

Questions about this policy: reach out via X [@AZU_hanjun](https://x.com/AZU_hanjun).
