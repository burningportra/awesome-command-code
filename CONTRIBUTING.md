# Contributing to Awesome Command Code

Thanks for helping build the Command Code ecosystem list!

## What belongs here

Resources for extending or integrating [Command Code](https://commandcode.ai): mods, skills, agents, hooks, slash commands, config-sync tools, MCP servers, example projects, and quality articles.

## What doesn't belong here

Anything that violates the [Command Code Terms of Service](https://commandcode.ai/terms) is not accepted — in particular reverse proxies, API bridges, unofficial model providers, or any tool that resells or exposes a Command Code subscription outside the official product. PRs adding these will be closed.

## Guidelines

- **One entry per line**, in the format: `` - [name](url) - Short description. `` (plain hyphen separator, description starts with a capital letter and ends with a period).
- **Every link appears once.** Don't add an entry whose URL is already linked elsewhere in the README.
- Put the entry in the **right section**. If it's a native TypeScript **mod**, it goes under Mods — not Skills.
- CI runs [awesome-lint](https://github.com/sindresorhus/awesome-lint) on every PR; run `npx awesome-lint` locally before submitting.
- **It must be real and usable.** A working repo with a README that a reader can actually install or learn from. No placeholders, empty repos, or "coming soon".
- **Be accurate.** Describe what the resource does, not what it aspires to. Don't inflate.
- **Alphabetical or by usefulness** within a section; keep the most useful near the top.
- **No affiliate links, no self-promotion spam.** One entry per distinct project.
- Third-party mods and skills run code on your machine — add a note if a resource needs credentials or elevated trust.

## How to submit

1. Fork and edit `README.md`.
2. Keep the change focused (ideally one resource per PR).
3. In the PR description, say what the resource is and why it's worth listing (a link to it in use, stars, or docs helps).

## Removing entries

If a resource is abandoned, broken, or was never real, open a PR removing it with a one-line reason. Link rot is a bug.
