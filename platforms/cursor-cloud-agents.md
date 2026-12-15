# Cursor Cloud Agents: running coding agents in the cloud

Cursor runs its own agent in per-agent Firecracker microVMs on AWS. Cloud agents need Cursor Premium ($30/mo) or higher; model usage is billed at API pricing, and the infrastructure is included.

<!-- BEGIN GENERATED: platform:cursor-cloud-agents -->
Last verified: **2026-12-15** · Official pricing: <https://cursor.com/pricing>

## At a glance

|  |  |
| --- | --- |
| Type | Vendor-hosted agent |
| Coding agents | Cursor agent only |
| Environment / image | Ubuntu VM from agent setup, snapshot or Dockerfile; resources not published |
| Isolation | Firecracker microVM per agent |
| API / programmatic | Web, desktop, Slack, GitHub, Linear, API |
| Persistence | Environment snapshots kept 30 days of inactivity |
| When idle | Hibernated, then deleted on timers (values not published) |
| Max session | not published |
| Concurrency | No published limit |
| Access | Web/desktop UI; take control of the agent's remote desktop; no direct machine access |
| Git integration | GitHub (Cloud and Enterprise Server), GitLab (Cloud and self-hosted), Bitbucket Cloud, Azure DevOps |
| Secrets | Env vars, redacted runtime secrets, build secrets, OIDC |
| Network controls | All / default + allowlist / allowlist only; Tailscale, PrivateLink |
| Run in your own cloud | Self-hosted machines for tool execution (pools on Enterprise) |
| Billing model | included in a subscription |
| Price (2 vCPU / 4 GiB) | Premium ($30/mo) or higher; usage from plan allowance |
| Storage | Included |
| Plan fee | Premium ($30/mo) or higher; Teams seats $30/$100/$200 per user/mo |
| Free tier / credits | None |

## Details

- **Coding agents:** Cursor agent only. Vendor docs: "Cloud Agents use a curated selection of models." ([source](https://cursor.com/docs/cloud-agent))
- **Isolation:** Firecracker microVM per agent. Vendor docs: "MicroVM isolation. Runtime workspaces run on Firecracker-based microVM infrastructure." ([source](https://cursor.com/docs/cloud-agent/security))
- **Persistence:** Environment snapshots kept 30 days of inactivity. Vendor docs: "Environment snapshots are stored for a maximum of 30 days of inactivity." ([source](https://cursor.com/docs/cloud-agent/security-network))
- **Concurrency:** No published limit. Vendor docs: "You can run as many agents as you want in parallel" ([source](https://cursor.com/docs/cloud-agent))
- **Access:** Web/desktop UI; take control of the agent's remote desktop; no direct machine access. Vendor docs: "Remote desktop control" ([source](https://cursor.com/docs/cloud-agent/capabilities))
- **Git integration:** GitHub (Cloud and Enterprise Server), GitLab (Cloud and self-hosted), Bitbucket Cloud, Azure DevOps. Vendor docs: "Set up GitHub Cloud and Enterprise Server, GitLab Cloud and self-hosted, Bitbucket Cloud, or Azure DevOps." ([source](https://cursor.com/docs/cloud-agent))

## Published pricing (verbatim)

- "Free $0 /month ... Plus $8 /month ... Premium $30 /month ... Super $100 /month ... Ultra $200 /month"
- "Cloud agents & automations not included not included included included included"
- "Third-party models in Grok Build are billed separately"

## Caveats

- Cursor's docs and pricing URLs now redirect to grok.com, where the product is called Grok Build; plan names (Free, Plus, Premium, Super, Ultra, Teams, Enterprise) and prices are unchanged, and cloud agents start at Premium.
- VM size, maximum run duration and idle timer values are not published.

## Sources

- <https://cursor.com/docs/cloud-agent>
- <https://cursor.com/docs/cloud-agent/capabilities>
- <https://cursor.com/docs/cloud-agent/security>
- <https://cursor.com/docs/cloud-agent/security-network>
- <https://cursor.com/docs/cloud-agent/security-network#network-access>
- <https://cursor.com/docs/cloud-agent/security-network#secret-protection>
- <https://cursor.com/docs/cloud-agent/self-hosted>
- <https://cursor.com/docs/cloud-agent/setup>
- <https://cursor.com/pricing>
<!-- END GENERATED: platform:cursor-cloud-agents -->

[← Back to the comparison](../README.md) · [Feature matrix](../comparisons/feature-matrix.md) · [Pricing](../comparisons/pricing.md)
