# 🤖 AI Agent Integration

[Theme Library, client assignments and copyable AI JSON](https://github.com/thakol/thakol-docs/blob/main/theme-library.md)


Integrate Thakol authentication into your app with the help of your AI coding assistant. The
[**thakol-ai-agents**](https://github.com/thakol/thakol-ai-agents) repository ships drop-in
agents/skills for the major AI tools. Each teaches your assistant the exact Thakol OIDC
endpoints, per-stack recipes, and security rules, so it can wire up login, logout, and token
validation correctly — and point you at the matching [`thakol-samples`](https://github.com/thakol/thakol-samples) starter.

> **One command, then just ask.** Install the agent for your tool, restart it, and say
> *"Add Thakol authentication to this app."*

## Pick your platform

1. Open a terminal in the project your assistant reads. Choose the command for **one** platform below.
2. [Review the installer](https://github.com/thakol/thakol-ai-agents/blob/main/install.sh). It replaces same-named files. If you have existing rules such as `AGENTS.md`, install into a temporary folder and merge the instructions manually. For example, run `git clone https://github.com/thakol/thakol-ai-agents` outside your project and merge `codex/AGENTS.md` from that clone.
3. Restart the assistant in your project. Ask it where to save a private Thakol design. It should point to **Settings & Theme → Appearance → Design (edits auto-save)**.

### Try a color change

> Use the Thakol skill. Inspect my app’s UI or screenshot and return only a version 1 Thakol theme JSON object. Match the colors, heading font and corner radius. Check text and link contrast. Omit images, URLs, client IDs and assignments. I will upload files and publish manually.

[See the appearance walkthrough](https://github.com/thakol/thakol-docs/blob/main/login-appearance.md). The skill supplies instructions only. Never share credentials. With browser access, sign in yourself. You can paste the JSON into Appearance and upload files manually.


| Platform | Installs | One-line install |
| :--- | :--- | :--- |
| [**Claude Code**](https://github.com/thakol/thakol-ai-agents/tree/main/claude) | `thakol-auth` skill + `thakol-auth-integrator` subagent under `.claude/` | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- claude` |
| [**GitHub Copilot**](https://github.com/thakol/thakol-ai-agents/tree/main/copilot) | `.github/copilot-instructions.md` + `/thakol-auth` prompt | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- copilot` |
| [**Codex / AGENTS.md**](https://github.com/thakol/thakol-ai-agents/tree/main/codex) | `AGENTS.md` at your project root | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- codex` |
| [**Cursor**](https://github.com/thakol/thakol-ai-agents/tree/main/cursor) | `.cursor/rules/thakol-auth.mdc` | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- cursor` |
| [**Windsurf**](https://github.com/thakol/thakol-ai-agents/tree/main/windsurf) | `.windsurf/rules/thakol-auth.md` | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- windsurf` |
| [**Gemini CLI**](https://github.com/thakol/thakol-ai-agents/tree/main/gemini) | `GEMINI.md` | `curl -fsSL https://raw.githubusercontent.com/thakol/thakol-ai-agents/main/install.sh \| sh -s -- gemini` |

## Manual install

Clone the repo outside your project. Merge matching files and copy any missing files into your project root — each folder mirrors the
exact paths the files need (`.github/`, `.cursor/`, `AGENTS.md`, and so on):

```sh
git clone https://github.com/thakol/thakol-ai-agents
cat thakol-ai-agents/codex/AGENTS.md   # Review and merge with existing instructions
```

## For application integration only

Skip this section for styling. When integrating an application, configure the following locally. Never paste a secret into an AI conversation.

- **Issuer** — `https://auth.thakol.io/realms/YOUR_REALM`
- **Client ID** — the OIDC client you register for the app
- **Client Secret** — confidential (server-side) clients only; never ship it to a browser
- **Redirect URI** — must exactly match a value registered on the client

## How it stays correct

Every platform file is generated from a single source of truth
(`shared/thakol-auth-agent.md`) in the [thakol-ai-agents](https://github.com/thakol/thakol-ai-agents)
repo, and CI fails if any file drifts — so the guidance is identical across all six tools.

For the full source, the security checklist, and contribution instructions, see the
[**thakol-ai-agents repository**](https://github.com/thakol/thakol-ai-agents).
