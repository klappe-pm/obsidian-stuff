<h1 align="center">Obsidian Stuff</h1>

<p align="center">
  Rules, guard hooks and agent instructions for an Obsidian vault.
</p>

<p align="center">
  <a href="https://github.com/klappe-pm/obsidian-stuff/blob/main/LICENSE"><img src="https://img.shields.io/github/license/klappe-pm/obsidian-stuff?style=flat-square&color=3ddc84&labelColor=162233&label=license" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#whats-inside">What's Inside</a> ·
  <a href="#license">License</a>
</p>

---

Coding agents write into an Obsidian vault, and each session needs the same house rules: heading and frontmatter style, no em dashes, no agent attribution and no secrets in notes. Writing those rules into every prompt drifts over time.

This repository holds the rules as Markdown, the hooks that enforce them in Claude Code and Codex, and the instruction files each agent reads. The vault notes themselves are not in this repository.

## What's Inside

| Path | What it holds |
| --- | --- |
| `.claude/rules/` | 29 rule files covering heading and frontmatter style, naming, vault writes, secret handling and attribution |
| `.claude/hooks/` | Guard hooks for Claude Code that check attribution, environment dumps, em dashes and hard wraps |
| `.claude/settings.json` | Wires the Claude Code hooks into the session |
| `.codex/` | Hook wiring and the em dash and hard wrap hooks for Codex |
| `.github/attribution-check/` | Script for the server-side attribution check |
| `AGENTS.md`, `CODEX.md`, `GEMINI.md` | The same agent instructions, one copy per agent |
| `CLAUDE.md` | Instructions for Claude Code |

## License

Obsidian Stuff is released under the [MIT License](LICENSE).
