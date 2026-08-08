<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-ondark-fill.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-onlight-fill.svg">
  <img alt="Command Code" src="./assets/wordmark-onlight-fill.svg" width="400">
</picture>

# Awesome Command Code

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

**A curated list of high-quality skills, mods, agents, and tools for Command Code — the frontier coding agent that lives in your terminal and learns the way you code.**

</div>

---

[Command Code](https://commandcode.ai) (`cmd`) is a terminal-native AI coding agent with a hackable extension system — **skills** (portable workflows), **mods** (TypeScript packages that reshape almost any behavior), **agents**, **hooks**, and **slash commands**. This list collects the best community and official resources for extending it.

> [!NOTE]
> Community-maintained and **not affiliated** with Command Code / Langbase. Inclusion is not an endorsement — read the source of third-party mods and skills before running them.

## Contents

- [Official](#official)
- [Getting Started](#getting-started)
- [Skills](#skills)
- [Mods](#mods)
- [Agents](#agents)
- [Config & Rules Sync](#config--rules-sync)
- [MCP](#mcp)
- [Built with Command Code](#built-with-command-code)
- [Articles, Talks & Press](#articles-talks--press)

## Official

- [Documentation](https://commandcode.ai/docs) - Official docs for skills, mods, agents, hooks, and slash commands.
- [Skills directory](https://commandcode.ai/skills) - Browse 4,900+ installable skills from the open Agent Skills ecosystem.
- [Pricing](https://commandcode.ai/pricing) - Plans, never-expiring credits, and rotating model discounts.
- [commandcode](https://github.com/CommandCodeAI/commandcode) - The Command Code monorepo.
- [agent-skills](https://github.com/CommandCodeAI/agent-skills) - Official curated skills and tools.
- [Desktop app](https://github.com/CommandCodeAI/desktop) - Native desktop app.
- [VS Code extension](https://github.com/CommandCodeAI/vscode) - Official VS Code integration.
- [Status](https://github.com/CommandCodeAI/commandcode-status) - Live service status.

## Getting Started

Command Code installs as `cmd` (aliases: `cmdc` on Windows, `command-code`, `commandcode`).

**Skills** are portable `SKILL.md` workflows discovered from `.commandcode/skills/` (project), `~/.commandcode/skills/` (user), and `.agents/skills/`:

```bash
cmd skills add <owner/repo>                       # install every SKILL.md discovered in a repo
cmd skills add <owner/repo> -s <name> --global    # install one skill for all projects
cmd skills list                                   # project + user + bundled
cmd skills remove <name>
```

**Mods** are TypeScript packages that register slash commands, tools, lifecycle hooks, event observers, feed renderers, and model providers (no build step — jiti compiles at startup):

```bash
cmd mods add npm:<package>        # or: cmd mods add <owner/repo>
cmd mods list
cmd --mod ./local-mod.ts          # load a mod for one session, no install
```

Inside the TUI, `/skills` browses and toggles skills; `/mods` and the slash menu surface everything installed. See the [Skills](https://commandcode.ai/docs/skills) and [Mods](https://commandcode.ai/docs/mods) docs.

## Skills

Command Code implements the open Agent Skills standard, so cross-agent skill packs install natively with `cmd skills add <owner/repo>`.

### Skill packs

- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) - Production-grade, full-lifecycle engineering skills (spec, plan, build, review, ship) with native Command Code integration.
- [vercel-labs/skills](https://github.com/vercel-labs/skills) - The `npx skills` cross-agent installer and catalog with Command Code as a supported target.
- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic's reference skills (skill-creator, pdf, frontend-design), portable to Command Code.
- [kodustech/awesome-agent-skills](https://github.com/kodustech/awesome-agent-skills) - Curated Agent Skills for coding agents.
- [Supabase Agent Skills](https://github.com/supabase/agent-skills) - Best-practice skills for Supabase and PostgreSQL.

### Skills built for Command Code

- [awesome-copilot-id](https://github.com/GulajavaMinistudio/awesome-copilot-id) - Ships `.commandcode/skills/` skills (`god-mode-dev`, `project-researcher`) alongside other agent formats.
- [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - UI/UX design skill featured in the Command Code skills directory.

## Mods

Mods are the native TypeScript plugin system — the most Command-Code-specific extension format.

- [cmd-prompt-suggester](https://github.com/burningportra/cmd-prompt-suggester) - A pi-prompt-suggester port that suggests your likely next prompt after each response, via the Command Code Provider API, with `/j` to accept.
- [erd-mod](https://github.com/dthyresson/erd-mod) - Parses SQL schema files into Entity-Relationship Diagrams, with schema inspection slash commands.
- [hex-color-swatch-mod](https://github.com/dthyresson/hex-color-swatch-mod) - Renders true-color ANSI swatches for hex colors, inline in input and output.
- [spell-checker](https://github.com/dthyresson/spell-checker) - Checks spelling as you work, with a `/spell-test` command.
- [cmd-threadline](https://github.com/mdeloughry/cmd-threadline) - Persistent orientation card (goal, just did, next, needs you) that cuts cognitive load in long sessions.
- [cmd-mod-graphify](https://github.com/m4t0t0/cmd-mod-graphify) - Deterministic codebase knowledge-graph indexing and architecture exploration via Graphify.
- [command-code-mods](https://github.com/dthyresson/command-code-mods) - Collection of minimal, readable example mods (`hooku`, `clock`, `tamagotchi`, `weather`) demonstrating most of the mod API.
- [cmd-mod-hi](https://www.npmjs.com/package/cmd-mod-hi) - Demo mod that intercepts input and custom-renders a roast when you type "hi".

## Agents

Command Code ships with bundled agents (`design`, `agent-browser`, `mod-builder`, `skill-builder`); the community adds project-scoped ones.

- [akasha-pkm-ref](https://github.com/GioAcupan/akasha-pkm-ref) - Example project-scoped agent (`akasha-query`) under `.commandcode/agents/`.

## Config & Rules Sync

Write your rules once, sync them to Command Code alongside other agents.

- [agent-dotfiles](https://github.com/saqibameen/agent-dotfiles) - Write AI coding rules once, sync to Claude, Command Code, Cursor, Copilot, and Codex.
- [oh-my-agent](https://github.com/first-fluke/oh-my-agent) - Multi-agent installer with a Command Code variant.
- [ai_rules_1c](https://github.com/comol/ai_rules_1c) - Rules with a `command-code.yaml` adapter.

## MCP

- [commandcode-mcp](https://github.com/IMRAN104/commandcode-mcp) - Model Context Protocol server for Command Code.

## Built with Command Code

- [bourdain](https://github.com/dthyresson/bourdain) - Recipe explorer built with Command Code.
- [lantern-keeper-story](https://github.com/dthyresson/lantern-keeper-story) - Demo of the `goal` command and fal.ai MCP integration.

## Articles, Talks & Press

- [Introducing Command Code](https://commandcode.ai/launch) - The official launch announcement.
- [Developing Taste in Coding Agents](https://www.youtube.com/watch?v=kWOQS3XPZ10) - Ahmad Awais on how `taste-1` works, via applied meta neuro-symbolic RL.
- [Command Code teardown](https://github.com/OpenAgentsInc/openagents/blob/main/docs/teardowns/2026-07-16-command-code-teardown.md) - Technical teardown of the agent by OpenAgents.
- [$5M seed announcement](https://www.linkedin.com/posts/mrahmadawais_big-announcement-command-code-has-raised-activity-7432470533570723840-OGT2) - Led by Preston-Werner Ventures.
- [@MrAhmadAwais](https://x.com/MrAhmadAwais) - Founder and CEO, and the best running feed of Command Code updates.

## Contributing

Contributions are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md), then open a PR. Keep entries accurate, one line each, in the right section — and real (a working repo with a README), not placeholders. Found a broken link? PR the removal.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cmdsymbol-light.svg">
  <img alt="⌘" src="./assets/cmdsymbol-dark.svg" width="30">
</picture>

<sub>Built for the <a href="https://commandcode.ai">Command Code</a> community · Licensed <a href="LICENSE">CC0-1.0</a> (public domain)</sub>

</div>
