# Ona (formerly Gitpod): running coding agents in the cloud

VM-based dev environments with a built-in Codex agent, on Ona Cloud or on Enterprise runners in your AWS/GCP account. New customer signups and new Core subscriptions are closed.

<!-- BEGIN GENERATED: platform:ona -->
Last verified: **2026-12-15** · Official pricing: <https://ona.com/docs/ona/billing/usage>

## At a glance

|  |  |
| --- | --- |
| Type | Cloud dev environment |
| Coding agents | Codex agent built in; Claude Code etc. inside environments |
| Environment / image | Dev Container config; environment classes defined per runner (sizes not published) |
| Isolation | VM per environment |
| API / programmatic | Ona CLI and API |
| Persistence | Yes; stopped environments archived after 3 days by default (Enterprise configurable 1–30 days) |
| When idle | Auto-stop after 30 min (configurable) |
| Max session | No published limit |
| Concurrency | not published |
| Access | Browser VS Code, VS Code, Cursor, JetBrains, SSH |
| Git integration | GitHub, GitLab, Bitbucket, Azure DevOps |
| Secrets | Org/project/user secrets |
| Network controls | Full control in your VPC (PrivateLink, internal LB, VPN) |
| Run in your own cloud | Required: Enterprise runners in your AWS or GCP account |
| Billing model | usage-based credits |
| Price (2 vCPU / 4 GiB) | Enterprise via sales (credits); own AWS/GCP |
| Storage | Your cloud provider |
| Plan fee | Contact sales |
| Free tier / credits | None (new signups closed) |

## Details

- **Coding agents:** Codex agent built in; Claude Code etc. inside environments. Vendor docs: "Codex Agent runs the open-source Codex harness in an Ona environment with your project context, environment isolation, integrations, and guardrails." ([source](https://ona.com/docs/ona/agents/codex))
- **Environment / image:** Dev Container config; environment classes defined per runner (sizes not published). Vendor docs: "Each runner supports multiple environment classes with different compute specs." ([source](https://ona.com/docs/ona/runners/overview))
- **Isolation:** VM per environment. Vendor docs: "Environment provisioning: creates isolated VMs from your Dev Container configuration" ([source](https://ona.com/docs/ona/runners/overview))
- **Persistence:** Yes; stopped environments archived after 3 days by default (Enterprise configurable 1–30 days). Vendor docs: "Enterprise environments archive after 3 days by default, or after the organization policy period." ([source](https://ona.com/docs/ona/environments/archive-auto-delete))
- **Network controls:** Full control in your VPC (PrivateLink, internal LB, VPN). Vendor docs: "Private networking with AWS PrivateLink" ([source](https://ona.com/docs/ona/runners/overview))
- **Run in your own cloud:** Required: Enterprise runners in your AWS or GCP account. Vendor docs: "In an existing organization, run Ona in your own VPC on AWS or GCP." ([source](https://ona.com/docs/ona/getting-started))

## Published pricing (verbatim)

- "Cost & Budgets is available for Enterprise organizations. The Free and Core usage page has been retired following the Ona Cloud shutdown."
- "Organizations with credit billing see credit usage and user budgets. Organizations that bring their own provider keys (BYOK) see AI cost usage and user budgets."

## Caveats

- The site header says 'Ona part of OpenAI', and the docs point new users to Codex. The terms and timing aren't documented on the pages checked.
- No prices are published; Enterprise is sold through sales and billed in credits.

## Sources

- <https://ona.com/docs/ona/agents/codex>
- <https://ona.com/docs/ona/automations/plans-and-limits>
- <https://ona.com/docs/ona/billing/usage>
- <https://ona.com/docs/ona/configuration/secrets/overview>
- <https://ona.com/docs/ona/editors/overview>
- <https://ona.com/docs/ona/environments/agent-environments>
- <https://ona.com/docs/ona/environments/archive-auto-delete>
- <https://ona.com/docs/ona/getting-started>
- <https://ona.com/docs/ona/organizations/policies/environment-timeout>
- <https://ona.com/docs/ona/runners/ona-cloud>
- <https://ona.com/docs/ona/runners/overview>
- <https://ona.com/docs/ona/source-control/overview>
<!-- END GENERATED: platform:ona -->

[← Back to the comparison](../README.md) · [Feature matrix](../comparisons/feature-matrix.md) · [Pricing](../comparisons/pricing.md)
