# How to run Grok Build CLI (formerly Cursor CLI) in the cloud

Grok Build's coding agent in the terminal (command: `grok`), which replaced the Cursor CLI (`agent`) after SpaceX acquired Cursor. This guide covers running it on a remote machine instead of your laptop: on Northflank Cloud Harness, on any Linux VM, or in a container. It shows how to install it, log in without a browser, run tasks headlessly with permission prompts off, and what to watch for. Every fact below is quoted from or linked to the vendor's own documentation.

<!-- BEGIN GENERATED: agent:cursor-cli -->
Last verified: **2026-12-15** · Docs: <https://docs.grok.com/build/overview>

## At a glance

|  |  |
| --- | --- |
| Made by | SpaceX (Grok Build, formerly Cursor / Anysphere) |
| Licence | Proprietary |
| Models | Grok models plus third-party and open-weight models (Anthropic, Google, OpenAI) depending on your plan; bring-your-own AWS Bedrock |
| Headless command | `grok -p "<task>"` |
| Skip permission prompts | `--always-approve` (alias `--yolo`); or allow/deny rules in `~/.grok/config.toml` |
| JSON output | `--output-format json` or `streaming-json` |
| Resume a session | `-r, --resume [id]`, `-c, --continue` |
| Choose a model | `-m, --model <model>` (`grok models` lists them) |
| Auth on a server | `XAI_API_KEY` |
| Instructions file | `AGENTS.md`, `CLAUDE.md`, `.grok/rules/*.md` |
| Config and credentials | `~/.grok/config.toml`; project `.grok/config.toml` |
| Built-in sandbox | Optional, off by default: Landlock on Linux, Seatbelt on macOS |
| MCP | Yes: `grok mcp add`, `[mcp_servers]` in `~/.grok/config.toml`; also reads `.cursor/mcp.json` |
| Northflank Cloud Harness | built in |
| Billing | Uses your Grok Build (SpaceXSI) account plan credits, or an xAI API key; the CLI docs don't list plans |

## Option 1: Run Grok Build CLI (formerly Cursor CLI) on Northflank Cloud Harness

Grok Build CLI (formerly Cursor CLI) is one of the agents Cloud Harness sets up for you: each harness is an isolated microVM with Grok Build CLI (formerly Cursor CLI) preinstalled, your repository cloned, a persistent workspace, a web terminal and SSH access.

1. In [Northflank](https://app.northflank.com), open a project → **Harnesses** → **Create harness**.
2. Choose **Cursor** as the agent, then pick Northflank's cloud or your own cloud account.
3. Authentication: a Cursor API key, or sign in with your Cursor account in the harness terminal.
4. Select the repository and branch, then **Create harness**. The terminal opens with the agent ready.

To start one harness per task from a script instead, use [`launch.sh`](../examples/northflank-parallel-harnesses/README.md) with `AGENT=cursor-cli`:

```bash
AGENT=cursor-cli AGENT_API_KEY=... NF_PROJECT=my-project \
REPO_URL=https://github.com/your-org/your-repo \
  ./launch.sh tasks.txt
```

Pause the harness when you're done: compute stops and the workspace is kept. See the [Cloud Harness tutorial](../tutorials/northflank-cloud-harness/README.md).

## Option 2: Run Grok Build CLI (formerly Cursor CLI) on any Linux VM or container

### 1. Install

**Install script**:

```bash
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

Check it worked: `grok --version`. Install docs: <https://docs.grok.com/build/overview>.

### 2. Authenticate without a browser

Cloud machines usually can't open a browser login, so use one of these:

| Method | Environment variables | How |
| --- | --- | --- |
| API key env var | `XAI_API_KEY` | export XAI_API_KEY=xai-... (or model.api_key in ~/.grok/config.toml). Whether a Cursor user API key (CURSOR_API_KEY) still works is not documented (the string is present in the 2.0.21 binary). ([source](https://docs.grok.com/build/enterprise)) |
| device-code login on headless | — | Run `grok login --device-auth`, open the printed URL on any machine with a browser and enter the code. ([source](https://docs.grok.com/build/enterprise)) |

### 3. Run a task headlessly

Work on a branch, let the agent finish without prompts, then commit and push for review:

```bash
git switch -c agent/my-task
grok -p "Fix the failing tests" --always-approve --output-format plain
git add -A && git commit -m "agent: my task" && git push -u origin HEAD
```

| Part | What it does |
| --- | --- |
| `-p` | Single-turn headless prompt: print the response and exit |
| `--always-approve` | Auto-approve tool calls (deny rules still apply; alias `--yolo`) |
| `--output-format plain` | Plain text output. Use `json` for one JSON object at the end |

- **Headless mode:** `-p, --single` sends one prompt, prints the response to stdout and exits. Default output format is plain; `json` gives one JSON object at the end, `streaming-json` NDJSON events. Exit-code behaviour not documented. Legacy Cursor flags (-p/--print, --force, --yolo, --trust, --output-format text) are still accepted by grok 2.0.21 as hidden aliases (parse-checked with --help), but only -f and a --trust hint are mentioned (changelog). Docs: "Use headless mode for scripts, bots, or other machine-friendly tasks." ([source](https://docs.grok.com/build/cli/headless-scripting))

- **Permissions:** The Cursor-docs conflict about print mode without --force no longer applies: the Grok docs page that described it is gone. Workspace trust in headless mode is not documented (grok accepts a hidden --trust flag). Docs: "`--always-approve` | Auto-approve all tool executions (alias `--yolo`)" ([source](https://docs.grok.com/build/cli/reference))

### 4. Or use this repo's container

[`examples/cloud-agent-runner`](../examples/cloud-agent-runner/README.md) builds an image with Grok Build CLI (formerly Cursor CLI) (and any other agents you list) and runs one task per container:

```bash
cd examples/cloud-agent-runner
docker build --build-arg AGENTS="cursor-cli" -t cloud-agent .
docker run --rm --env-file .env cloud-agent run-task.sh cursor-cli "Fix the failing tests"
```

## Gotchas when running in the cloud

- Cursor CLI is now Grok Build: the binary is `grok`; the installer also links `agent` (and `cursor-agent` if free) to it. Existing Cursor CLI installs switch with `cursor-agent update --channel grok`. ([source](https://docs.grok.com/build/whats-new))
- The installer links grok and agent (and cursor-agent if free) into ~/.local/bin and adds ~/.local/bin to PATH in your shell rc file (~/.zshrc, ~/.bashrc or ~/.bash_profile, fish config, else ~/.profile); open a new shell, or set PATH yourself in Dockerfiles and non-login shells. Linux needs glibc 2.28+; Alpine/musl isn't supported. ([source](https://docs.grok.com/build/overview))
- Auto-updates by default; pass --no-auto-update or set GROK_DISABLE_AUTOUPDATER in CI/containers. ([source](https://docs.grok.com/build/settings/reference))
- The sandbox is off by default; child-network blocking is enforced on Linux only. ([source](https://docs.grok.com/build/features/sandbox))
- Behind a firewall, allow cli-chat-proxy.grok.com and auth.x.ai (plus x.ai or storage.googleapis.com for install/update); HTTPS_PROXY/HTTP_PROXY/NO_PROXY are honoured. ([source](https://docs.grok.com/build/enterprise))
- Project rules: .cursor/rules/*.mdc are not loaded according to the AGENTS.md page (copy to .grok/rules/*.md or AGENTS.md); the 2.0.13 changelog says they load by frontmatter. ([source](https://docs.grok.com/build/features/project-rules))

## Sources

- <https://docs.grok.com/build/cli/headless-scripting>
- <https://docs.grok.com/build/cli/reference>
- <https://docs.grok.com/build/enterprise>
- <https://docs.grok.com/build/features/mcp-servers>
- <https://docs.grok.com/build/features/project-rules>
- <https://docs.grok.com/build/features/sandbox>
- <https://docs.grok.com/build/overview>
- <https://docs.grok.com/build/settings/reference>
- <https://docs.grok.com/build/whats-new>
- <https://grok.com/product/build/changelog>
<!-- END GENERATED: agent:cursor-cli -->

---

See all agents: [agent comparison](README.md) · [Run any agent in parallel on Northflank](../examples/northflank-parallel-harnesses/README.md) · [Running agents headlessly](../guides/running-agents-headless.md)
