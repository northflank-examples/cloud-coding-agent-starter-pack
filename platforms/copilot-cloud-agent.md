# GitHub Copilot cloud agent: running coding agents in the cloud

Copilot's cloud agent (formerly 'coding agent') runs in an ephemeral GitHub Actions runner for at most 59 minutes per session, pushes to one copilot/ branch and opens a PR. Claude and Codex partner agents are in public preview.

<!-- BEGIN GENERATED: platform:copilot-cloud-agent -->
Last verified: **2026-12-15** · Official pricing: <https://docs.github.com/en/copilot/get-started/plans>

## At a glance

|  |  |
| --- | --- |
| Type | Vendor-hosted agent |
| Coding agents | Copilot; Claude and Codex agents (preview) |
| Environment / image | Cloud sandbox (default; GitHub-hosted Linux) or GitHub Actions runner (copilot-setup-steps.yml, larger/self-hosted runners, Windows) |
| Isolation | Isolated cloud sandbox per session, or ephemeral GitHub Actions runner |
| API / programmatic | Issues, PRs, agents panel, CLI, IDEs, Slack/Jira/Linear |
| Persistence | Cloud sandbox: snapshot kept while stopped, resumable; Actions: ephemeral, pushed commits kept |
| When idle | not published |
| Max session | 59 minutes on GitHub Actions (hard limit); none published for cloud sandboxes |
| Concurrency | No published limit; one branch and PR per task |
| Access | Session logs and PR on GitHub; no shell/SSH |
| Git integration | GitHub only; one copilot/ branch per task |
| Secrets | Repo/org 'Agents' secrets and variables |
| Network controls | Firewall with allowlist on by default |
| Run in your own cloud | Self-hosted Actions runners (firewall must be disabled) |
| Billing model | usage-based credits |
| Price (2 vCPU / 4 GiB) | Copilot plan + AI credits + Actions or cloud sandbox compute |
| Storage | Actions storage; cloud sandbox snapshots $0.005/GiB-month |
| Plan fee | Pro $10/mo; Pro+ $39/mo; Max $100/mo; Business $19/seat; Enterprise $39/seat |
| Free tier / credits | Not included on Copilot Free |

## Details

- **Coding agents:** Copilot; Claude and Codex agents (preview). Vendor docs: "You can use third-party coding agents alongside Copilot to work asynchronously on your development tasks." ([source](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents))
- **Environment / image:** Cloud sandbox (default; GitHub-hosted Linux) or GitHub Actions runner (copilot-setup-steps.yml, larger/self-hosted runners, Windows). Vendor docs: "Where you can choose between Cloud and Actions, Cloud is the default." ([source](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes))
- **Isolation:** Isolated cloud sandbox per session, or ephemeral GitHub Actions runner. Vendor docs: "A cloud sandbox is an isolated Linux environment that GitHub creates for a Copilot session." ([source](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes))
- **Persistence:** Cloud sandbox: snapshot kept while stopped, resumable; Actions: ephemeral, pushed commits kept. Vendor docs: "While a session is stopped, the cloud sandbox keeps a snapshot of its state so you can pick up where you left off." ([source](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes))
- **Max session:** 59 minutes on GitHub Actions (hard limit); none published for cloud sandboxes. Vendor docs: "Each Copilot session that runs on GitHub Actions has a maximum execution time of 59 minutes. This limit cannot be extended or bypassed." ([source](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github))

## Published pricing (verbatim)

- "Copilot Pro $10 USD 1,000 500 1,500 Copilot Pro+ $39 USD 3,900 3,100 7,000 Copilot Max $100 USD 10,000 10,000 20,000"
- "Copilot Business $19 USD 1,900 Copilot Enterprise $39 USD 3,900 These licenses contribute credits to a shared pool, and usage beyond the pool is charged at $0.01 USD per AI credit."

## Caveats

- Per-minute Actions rates depend on runner size. See GitHub Actions billing.
- Annual Pro/Pro+ subscribers on legacy billing are charged premium requests instead of AI credits.

## Sources

- <https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes>
- <https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents>
- <https://docs.github.com/en/copilot/concepts/agents/about-third-party-coding-agents>
- <https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing>
- <https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github>
- <https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes>
- <https://docs.github.com/en/copilot/get-started/plans>
- <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/configure-secrets-and-variables>
- <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment>
- <https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall>
<!-- END GENERATED: platform:copilot-cloud-agent -->

[← Back to the comparison](../README.md) · [Feature matrix](../comparisons/feature-matrix.md) · [Pricing](../comparisons/pricing.md)
