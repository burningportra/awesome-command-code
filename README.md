# Awesome Command Code [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome mods, skills, agents, providers, and tools for [**Command Code**](https://commandcode.ai) — the frontier coding agent that lives in your terminal and continuously learns your coding taste.

[Command Code](https://commandcode.ai) (`cmd`) is a terminal-native AI coding agent with a native, hackable extension system: **skills** (portable workflows), **mods** (TypeScript packages that reshape almost any behavior), **agents**, **hooks**, and **slash commands**. This list collects the best community and official resources for extending it.

*Not affiliated with Command Code / Langbase. Community-maintained. Inclusion is not an endorsement — vet third-party proxies and mods before running them.*

## Contents

- [Official](#official)
- [Getting Started](#getting-started)
- [Skills](#skills)
- [Mods](#mods)
- [Agents](#agents)
- [Providers & Proxies](#providers--proxies)
- [Config & Rules Sync](#config--rules-sync)
- [MCP](#mcp)
- [Built with Command Code](#built-with-command-code)
- [Articles & Community](#articles--community)
- [Contributing](#contributing)

## Official

- [commandcode.ai](https://commandcode.ai) — Product homepage.
- [Docs](https://commandcode.ai/docs) — Official documentation ([Skills](https://commandcode.ai/docs/skills), [Mods](https://commandcode.ai/docs/mods)).
- [Skills directory](https://commandcode.ai/skills) — Browse 4,900+ installable skills from the open Agent Skills ecosystem.
- [CommandCodeAI/commandcode](https://github.com/CommandCodeAI/commandcode) — The Command Code monorepo.
- [CommandCodeAI/agent-skills](https://github.com/CommandCodeAI/agent-skills) — Official curated skills, resources, and tools for coding-agent workflows.
- [Desktop app](https://github.com/CommandCodeAI/desktop) — Command Code desktop application.
- [VS Code extension](https://github.com/CommandCodeAI/vscode) — Command Code for VS Code.
- [Status](https://github.com/CommandCodeAI/commandcode-status) — Service status.

## Getting Started

Command Code installs as `cmd` (aliases: `cmdc` on Windows, `command-code`, `commandcode`).

**Skills** — portable `SKILL.md` workflows, discovered from `.commandcode/skills/` (project) and `~/.commandcode/skills/` (user), plus `.agents/skills/`:

```bash
cmd skills add <owner/repo>        # install every SKILL.md discovered in a GitHub repo
cmd skills add <owner/repo> -s <name> --global   # install one skill for all projects
cmd skills list                    # list installed skills (project + user + bundled)
cmd skills remove <name>           # remove a skill
```

Inside the TUI, `/skills` browses and toggles skills; installed skills appear in the slash menu tagged `[skill]`.

**Mods** — TypeScript packages that can register slash commands, tools, lifecycle hooks, event observers, feed renderers, and model providers. No build step (jiti compiles at startup):

```bash
cmd mods add npm:<package>         # or: cmd mods add <owner/repo>
cmd mods list
cmd --mod ./local-mod.ts           # load a mod for one session, no install
```

Mods load from `~/.commandcode/mods/*.ts`, `~/.commandcode/mods/<dir>/`, and project `.commandcode/mods/` (trust-gated). See the [mods docs](https://commandcode.ai/docs/mods).

## Skills

Command Code implements the open **Agent Skills** standard, so cross-agent skill packs work natively (`cmd skills add <owner/repo>`).

### Skill packs

- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Production-grade, full-lifecycle engineering skills (spec → plan → build → review → ship) with a native Command Code integration.
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — The `npx skills` cross-agent installer and skill catalog; Command Code is a supported target.
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's reference skills (skill-creator, pdf, frontend-design) — portable to Command Code.
- [kodustech/awesome-agent-skills](https://github.com/kodustech/awesome-agent-skills) — Curated Agent Skills for coding agents.
- [supabase/agent-skills](https://github.com/supabase/agent-skills) — Supabase / Postgres best-practice skills.

### Individual skills built for Command Code

- [GulajavaMinistudio/awesome-copilot-id](https://github.com/GulajavaMinistudio/awesome-copilot-id) — Ships `.commandcode/skills/` skills (`god-mode-dev`, `project-researcher`) alongside Copilot/Antigravity/OpenCode/Codex/Pi.
- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — `ui-ux-pro-max`, featured in the Command Code skills directory.

## Mods

Mods are the native TypeScript plugin system — the most Command-Code-specific extension format.

- [dthyresson/erd-mod](https://github.com/dthyresson/erd-mod) — Parses SQL schema files into Entity-Relationship Diagrams, plus schema query/inspection slash commands.
- [dthyresson/hex-color-swatch-mod](https://github.com/dthyresson/hex-color-swatch-mod) — Renders true-color ANSI swatches for hex colors, inline in input and in model output.
- [dthyresson/spell-checker](https://github.com/dthyresson/spell-checker) — Spell-checker mod with a `/spell-test` command.
- [mdeloughry/cmd-threadline](https://github.com/mdeloughry/cmd-threadline) — Persistent orientation card (goal / just did / next / needs you) to reduce cognitive load in long sessions; built for dyslexic developers.
- [m4t0t0/cmd-mod-graphify](https://github.com/m4t0t0/cmd-mod-graphify) — Integrates Graphify for deterministic codebase knowledge-graph indexing and architecture exploration.
- [`cmd-mod-hi`](https://www.npmjs.com/package/cmd-mod-hi) (npm) — Demo mod that intercepts typed input and custom-renders a roast when you type "hi" (`cmd mods add npm:cmd-mod-hi -g`).

## Agents

- [GioAcupan/akasha-pkm-ref](https://github.com/GioAcupan/akasha-pkm-ref) — Example project-scoped agent under `.commandcode/agents/` (`akasha-query`).
- Bundled agents ship with Command Code (e.g. `design`, `agent-browser`, `mod-builder`, `skill-builder`) — see the [monorepo](https://github.com/CommandCodeAI/commandcode).

## Providers & Proxies

Community bridges that expose a Command Code subscription/API through OpenAI- or Anthropic-compatible endpoints, or plug it into other agents. *Third-party — review before use.*

- [MAXeaglet/commandcode-proxy](https://github.com/MAXeaglet/commandcode-proxy) ⭐117 — Command Code API → OpenAI-compatible reverse proxy.
- [patlux/pi-commandcode-provider](https://github.com/patlux/pi-commandcode-provider) ⭐72 — Pi custom provider for the Command Code API (18 models: Claude, GPT, DeepSeek, Kimi, GLM, MiniMax, Qwen…).
- [dev2k6/command-code-proxy-server](https://github.com/dev2k6/command-code-proxy-server) ⭐54 — OpenAI-compatible proxy exposing `/v1/chat/completions` and `/v1/models`.
- [brent-weatherall/opencode-commandcode-provider](https://github.com/brent-weatherall/opencode-commandcode-provider) ⭐38 — OpenCode provider for Command Code.
- [yelixir-dev/commandcode-bridge](https://github.com/yelixir-dev/commandcode-bridge) ⭐31 — API bridge for the Command Code CLI.
- [KilimcininKorOglu/CommandCodeBridge](https://github.com/KilimcininKorOglu/CommandCodeBridge) ⭐7 — Go reverse proxy with OpenAI- and Anthropic-compatible endpoints.
- [thaolaptrinh/commandcode-api-proxy](https://github.com/thaolaptrinh/commandcode-api-proxy) ⭐5 — Use a Command Code Go subscription from OpenCode, Claude Code, and more.
- [Khip01/commandcode-bridge](https://github.com/Khip01/commandcode-bridge) — TUI usage dashboard + OpenAI/Anthropic-compatible proxy; syncs model pricing to CLI agents.
- [MitoroMisaka/hermes-commandcode-provider](https://github.com/MitoroMisaka/hermes-commandcode-provider) — Use the Hermes agent with a Command Code subscription.
- [TheMetalStorm/herdr-commandcode-plugin](https://github.com/TheMetalStorm/herdr-commandcode-plugin) — Integrates Command Code into Herdr.
- [CATMIAOZHI/Rainytoken](https://github.com/CATMIAOZHI/Rainytoken) — Balance & usage-quota query app supporting Command Code (and OpenCode / DeepSeek).

## Config & Rules Sync

Tools that write your rules/instructions once and sync them to Command Code alongside other agents.

- [saqibameen/agent-dotfiles](https://github.com/saqibameen/agent-dotfiles) — Write AI coding rules once, sync to Claude, Command Code, Cursor, Copilot, and Codex.
- [first-fluke/oh-my-agent](https://github.com/first-fluke/oh-my-agent) — Multi-agent installer with a Command Code variant (`.agents/agents/variants/commandcode.json`).
- [comol/ai_rules_1c](https://github.com/comol/ai_rules_1c) — Rules with a `command-code.yaml` adapter.

## MCP

- [IMRAN104/commandcode-mcp](https://github.com/IMRAN104/commandcode-mcp) — Model Context Protocol server for Command Code.

## Built with Command Code

- [dthyresson/bourdain](https://github.com/dthyresson/bourdain) — Recipe explorer built with Command Code.
- [dthyresson/lantern-keeper-story](https://github.com/dthyresson/lantern-keeper-story) — Demo of the `goal` command + fal.ai MCP integration.

## Articles & Community

- [OpenAgents — Command Code teardown](https://github.com/OpenAgentsInc/openagents/blob/main/docs/teardowns/2026-07-16-command-code-teardown.md) — Technical teardown of the agent.
- [skillsllm.com — command-code](https://skillsllm.com/skill/command-code) — Third-party directory entry.

## Contributing

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md). Open a PR to add a resource — keep entries accurate, one line each, and grouped in the right section. Prefer resources that are actually usable (real repo, clear README), not placeholders.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this work.
