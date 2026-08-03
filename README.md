<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-ondark-fill.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-onlight-fill.svg">
  <img alt="Command Code" src="./assets/wordmark-onlight-fill.svg" width="440">
</picture>

<h1>Awesome Command Code</h1>

<p><strong>A curated list of the best mods, skills, agents, providers, and tools for <a href="https://commandcode.ai">Command Code</a></strong><br>
<em>The frontier coding agent that lives in your terminal and learns the way you code — until coding feels like thinking.</em></p>

<p>
  <a href="https://awesome.re"><img src="https://awesome.re/badge-flat2.svg" alt="Awesome"></a>
  <a href="https://commandcode.ai"><img src="https://img.shields.io/badge/Command_Code-⌘-000000?style=for-the-badge" alt="Command Code"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-2ea44f?style=for-the-badge" alt="PRs Welcome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC0-lightgrey?style=for-the-badge" alt="License: CC0"></a>
  <img src="https://img.shields.io/github/stars/vipulgupta2048/awesome-command-code?style=for-the-badge&color=black" alt="Stars">
</p>

<p>
  <a href="https://commandcode.ai"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://commandcode.ai/docs"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://commandcode.ai/skills"><b>Skills</b></a> &nbsp;·&nbsp;
  <a href="#mods"><b>Mods</b></a> &nbsp;·&nbsp;
  <a href="#providers--proxies"><b>Proxies</b></a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md"><b>Contribute</b></a>
</p>

</div>

---

**Command Code** (`cmd`) is a terminal-native AI coding agent with a native, hackable extension system — **skills** (portable workflows), **mods** (TypeScript packages that reshape almost any behavior), **agents**, **hooks**, and **slash commands**. This list collects the best community and official resources for extending it.

> [!NOTE]
> Community-maintained and **not affiliated** with Command Code / Langbase. Inclusion is not an endorsement — vet third-party proxies and mods before running them, especially anything that touches your account credentials.

<details>
<summary><b>Contents</b></summary>

- [Official](#official)
- [Getting Started](#getting-started)
- [Skills](#skills)
- [Mods](#mods)
- [Agents](#agents)
- [Providers &amp; Proxies](#providers--proxies)
- [Config &amp; Rules Sync](#config--rules-sync)
- [MCP](#mcp)
- [Built with Command Code](#built-with-command-code)
- [Articles &amp; Community](#articles--community)
- [Deals &amp; Pricing](#deals--pricing)
- [Tweets, Talks &amp; Press](#tweets-talks--press)
- [Reddit &amp; Community](#reddit--community)
- [Contributing](#contributing)

</details>

## Official

<table>
<tr><td>

- 🌐 [commandcode.ai](https://commandcode.ai) — Product homepage.
- 📚 [Docs](https://commandcode.ai/docs) — Official documentation ([Skills](https://commandcode.ai/docs/skills) · [Mods](https://commandcode.ai/docs/mods)).
- 🧩 [Skills directory](https://commandcode.ai/skills) — Browse **4,900+** installable skills from the open Agent Skills ecosystem.

</td><td>

- 📦 [CommandCodeAI/commandcode](https://github.com/CommandCodeAI/commandcode) — The Command Code monorepo.
- ⭐ [CommandCodeAI/agent-skills](https://github.com/CommandCodeAI/agent-skills) — Official curated skills & tools.
- 🖥️ [Desktop app](https://github.com/CommandCodeAI/desktop) · [VS Code extension](https://github.com/CommandCodeAI/vscode) · [Status](https://github.com/CommandCodeAI/commandcode-status)

</td></tr>
</table>

## Getting Started

Command Code installs as `cmd` (aliases: `cmdc` on Windows, `command-code`, `commandcode`).

**Skills** — portable `SKILL.md` workflows discovered from `.commandcode/skills/` (project), `~/.commandcode/skills/` (user), and `.agents/skills/`:

```bash
cmd skills add <owner/repo>                       # install every SKILL.md discovered in a repo
cmd skills add <owner/repo> -s <name> --global    # install one skill for all projects
cmd skills list                                   # project + user + bundled
cmd skills remove <name>
```

**Mods** — TypeScript packages that register slash commands, tools, lifecycle hooks, event observers, feed renderers, and model providers (no build step — jiti compiles at startup):

```bash
cmd mods add npm:<package>        # or: cmd mods add <owner/repo>
cmd mods list
cmd --mod ./local-mod.ts          # load a mod for one session, no install
```

Inside the TUI, `/skills` browses & toggles skills; `/mods` and the slash menu surface everything installed. See the [Skills](https://commandcode.ai/docs/skills) and [Mods](https://commandcode.ai/docs/mods) docs.

## Skills

Command Code implements the open **Agent Skills** standard, so cross-agent skill packs install natively with `cmd skills add <owner/repo>`.

### Skill packs

- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Production-grade, full-lifecycle engineering skills (spec → plan → build → review → ship) with a native Command Code integration.
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — The `npx skills` cross-agent installer and catalog; Command Code is a supported target.
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's reference skills (skill-creator, pdf, frontend-design), portable to Command Code.
- [kodustech/awesome-agent-skills](https://github.com/kodustech/awesome-agent-skills) — Curated Agent Skills for coding agents.
- [supabase/agent-skills](https://github.com/supabase/agent-skills) — Supabase / Postgres best-practice skills.

### Skills built for Command Code

- [GulajavaMinistudio/awesome-copilot-id](https://github.com/GulajavaMinistudio/awesome-copilot-id) — Ships `.commandcode/skills/` skills (`god-mode-dev`, `project-researcher`) alongside Copilot/Antigravity/OpenCode/Codex/Pi.
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — `ui-ux-pro-max`, featured in the Command Code skills directory.

## Mods

Mods are the native TypeScript plugin system — the most Command-Code-specific extension format.

- [dthyresson/erd-mod](https://github.com/dthyresson/erd-mod) — Parses SQL schema files into Entity-Relationship Diagrams, with schema query/inspection slash commands.
- [dthyresson/hex-color-swatch-mod](https://github.com/dthyresson/hex-color-swatch-mod) — Renders true-color ANSI swatches for hex colors, inline in input and model output.
- [dthyresson/spell-checker](https://github.com/dthyresson/spell-checker) — Spell-checker mod with a `/spell-test` command.
- [mdeloughry/cmd-threadline](https://github.com/mdeloughry/cmd-threadline) — Persistent orientation card (goal / just did / next / needs you) to cut cognitive load in long sessions; built with dyslexic developers in mind.
- [m4t0t0/cmd-mod-graphify](https://github.com/m4t0t0/cmd-mod-graphify) — Integrates Graphify for deterministic codebase knowledge-graph indexing and architecture exploration.
- [`cmd-mod-hi`](https://www.npmjs.com/package/cmd-mod-hi) — Demo mod that intercepts input and custom-renders a roast when you type "hi" (`cmd mods add npm:cmd-mod-hi -g`).

## Agents

- [GioAcupan/akasha-pkm-ref](https://github.com/GioAcupan/akasha-pkm-ref) — Example project-scoped agent under `.commandcode/agents/` (`akasha-query`).
- Bundled agents ship with Command Code (`design`, `agent-browser`, `mod-builder`, `skill-builder`) — see the [monorepo](https://github.com/CommandCodeAI/commandcode).

## Providers & Proxies

Community bridges that expose a Command Code subscription/API through OpenAI- or Anthropic-compatible endpoints, or plug it into other agents.

> [!WARNING]
> These run code against your Command Code account/credentials. Read the source before using.

| Project | ⭐ | What it does |
|---------|:--:|--------------|
| [MAXeaglet/commandcode-proxy](https://github.com/MAXeaglet/commandcode-proxy) | 117 | Command Code API → OpenAI-compatible reverse proxy. |
| [patlux/pi-commandcode-provider](https://github.com/patlux/pi-commandcode-provider) | 72 | Pi custom provider (18 models: Claude, GPT, DeepSeek, Kimi, GLM, MiniMax, Qwen…). |
| [dev2k6/command-code-proxy-server](https://github.com/dev2k6/command-code-proxy-server) | 54 | OpenAI-compatible proxy exposing `/v1/chat/completions` + `/v1/models`. |
| [brent-weatherall/opencode-commandcode-provider](https://github.com/brent-weatherall/opencode-commandcode-provider) | 38 | OpenCode provider for Command Code. |
| [yelixir-dev/commandcode-bridge](https://github.com/yelixir-dev/commandcode-bridge) | 31 | API bridge for the Command Code CLI. |
| [KilimcininKorOglu/CommandCodeBridge](https://github.com/KilimcininKorOglu/CommandCodeBridge) | 7 | Go reverse proxy with OpenAI- and Anthropic-compatible endpoints. |
| [thaolaptrinh/commandcode-api-proxy](https://github.com/thaolaptrinh/commandcode-api-proxy) | 5 | Use a Command Code Go subscription from OpenCode, Claude Code & more. |
| [Khip01/commandcode-bridge](https://github.com/Khip01/commandcode-bridge) | — | TUI usage dashboard + OpenAI/Anthropic proxy; syncs model pricing to CLI agents. |
| [MitoroMisaka/hermes-commandcode-provider](https://github.com/MitoroMisaka/hermes-commandcode-provider) | — | Use the Hermes agent with a Command Code subscription. |
| [TheMetalStorm/herdr-commandcode-plugin](https://github.com/TheMetalStorm/herdr-commandcode-plugin) | — | Integrates Command Code into Herdr. |
| [CATMIAOZHI/Rainytoken](https://github.com/CATMIAOZHI/Rainytoken) | — | Balance & usage-quota query app (Command Code + OpenCode + DeepSeek). |

## Config & Rules Sync

Write your rules once, sync them to Command Code alongside other agents.

- [saqibameen/agent-dotfiles](https://github.com/saqibameen/agent-dotfiles) — Write AI coding rules once, sync to Claude, Command Code, Cursor, Copilot, and Codex.
- [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) — Multi-agent installer with a Command Code variant.
- [comol/ai_rules_1c](https://github.com/comol/ai_rules_1c) — Rules with a `command-code.yaml` adapter.

## MCP

- [IMRAN104/commandcode-mcp](https://github.com/IMRAN104/commandcode-mcp) — Model Context Protocol server for Command Code.

## Built with Command Code

- [dthyresson/bourdain](https://github.com/dthyresson/bourdain) — Recipe explorer built with Command Code.
- [dthyresson/lantern-keeper-story](https://github.com/dthyresson/lantern-keeper-story) — Demo of the `goal` command + fal.ai MCP integration.

## Articles & Community

- [OpenAgents — Command Code teardown](https://github.com/OpenAgentsInc/openagents/blob/main/docs/teardowns/2026-07-16-command-code-teardown.md) — Technical teardown of the agent.
- [skillsllm.com — command-code](https://skillsllm.com/skill/command-code) — Third-party directory entry.

## Deals & Pricing

Command Code sells only through [commandcode.ai](https://commandcode.ai) — no resellers, no third-party lifetime deals. The real "deals" are rotating **model discounts** stacked on top of credits that never expire.

- 💳 [Pricing](https://commandcode.ai/pricing) — All plans **plus the live model deals** (e.g. DeepSeek V4 Pro "4× usage", free/near-free open models — offers change often).
- 🚀 [Go plan](https://commandcode.ai/docs/plans/go) — **$1/month** with $10 of pooled credits (stretches much further on discounted open models).
- ⚡ [Pro & Max plans](https://commandcode.ai/docs/plans/pro-max) — Higher credit tiers for heavy use.
- 📊 [Pricing & limits](https://commandcode.ai/docs/resources/pricing-limits) — How credits, rate limits, and model pricing work.

## Tweets, Talks & Press

- 🐦 [@MrAhmadAwais](https://x.com/MrAhmadAwais) — Founder & CEO; the best running feed of Command Code updates.
- 🐦 [Tweet: "Next week's gonna be crazy for all we've planned to launch at Command Code"](https://x.com/MrAhmadAwais/status/2083324382244663494).
- 📣 [Launch: "Introducing Command Code — Frontier AI Coding Agent with Taste"](https://commandcode.ai/launch).
- 💼 [$5M seed announcement](https://www.linkedin.com/posts/mrahmadawais_big-announcement-command-code-has-raised-activity-7432470533570723840-OGT2) — Led by Preston-Werner Ventures (GitHub co-founder Tom Preston-Werner).
- 🎥 [Talk: "Developing Taste in Coding Agents — Applied Meta Neuro-Symbolic RL"](https://www.youtube.com/watch?v=kWOQS3XPZ10) — Ahmad Awais on how `taste-1` works.

## Reddit & Community

Command Code is new (public launch early 2026), so there isn't a single canonical mega-thread yet — these live searches surface the newest discussion, and the subreddits are where it tends to come up.

- 🔎 [Reddit — all "commandcode.ai" mentions](https://www.reddit.com/search/?q=commandcode.ai&sort=top) · [broader "command code" agent search](https://www.reddit.com/search/?q=%22command%20code%22%20coding%20agent&sort=top)
- 💬 [r/ChatGPTCoding](https://www.reddit.com/r/ChatGPTCoding/) · [r/vibecoding](https://www.reddit.com/r/vibecoding/) · [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) — where terminal coding-agent threads land.

> Know a big thread that belongs here? [Open a PR](CONTRIBUTING.md) with the link.

## Contributing

Contributions are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a PR. Keep entries accurate, one line each, in the right section — and real (a working repo with a README), not placeholders. Found a broken link? PR the removal.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cmdsymbol-light.svg">
  <img alt="⌘" src="./assets/cmdsymbol-dark.svg" width="34">
</picture>

<sub>Built for the <a href="https://commandcode.ai">Command Code</a> community · Licensed <a href="LICENSE">CC0-1.0</a> (public domain)</sub>

</div>
