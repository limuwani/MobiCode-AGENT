# mobiCode Agent Skill

A portable, cross-agent skill that helps coding agents work with projects created in **mobiCode**, an on-device coding workspace for Android tablets.

## Supported agent environments

Designed for use with Codex, Claude Code, and Cursor. Skill discovery and installation steps can differ by product and version; follow each product's current documentation.

## What it helps with

- Understanding mobiCode's Android + Ubuntu/PRoot + code-server architecture.
- Setting up and navigating projects in mobiCode.
- Working with C++, Java, Python, and JavaScript projects.
- Using terminals, existing build tasks, and Git safely.
- Configuring mobiCode's optional AI provider.
- Troubleshooting common workspace issues.

## Important limitation

This is an instruction package, **not a live remote-control integration**. It does not automatically connect a desktop agent to mobiCode's private Android workspace. To work on a project, first make a copy accessible to the agent using mobiCode's available export/file-transfer workflow, or push the project to Git and clone it into the agent's accessible environment. The skill explains this boundary and avoids claiming access it does not have.

## Package contents

- `SKILL.md` — main skill instructions and safety rules.
- `references/mobicode-architecture.md` — architecture and security overview.
- `references/workspace-guide.md` — setup, projects, Git, AI provider, and troubleshooting.
- `references/agent-compatibility.md` — supported workflows and integration limits.
- `LICENSE` — licence for this skill package.

## mobiCode

Source project: https://github.com/limuwani/mobiCode

Releases: https://github.com/limuwani/mobiCode/releases

This skill is maintained separately and does not modify or redistribute the mobiCode Android application or its runtime components.
