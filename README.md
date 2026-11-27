# Bumpwise skills for AI coding agents

Two agent skills (`SKILL.md`) that tell a coding agent when to run Bumpwise on a Java or Kotlin project and what to
do with the answer:

- `dependency-upgrade`: before it changes a dependency version, or when it reviews a Dependabot or Renovate pull
  request, the agent checks which places in the project (file:line) the new version breaks. BOMs such as
  `compose-bom` and `spring-boot-dependencies` work too.
- `api-check`: after it changes the public API of a published library, the agent checks the build against the last
  release and says whether it breaks users and which version comes next.

The skills work with the `bumpwise` command, with `npx -y @gilware/bumpwise`, or with the Bumpwise MCP server when
one is connected. Bumpwise itself needs Java 17 or later and is free, also for commercial use.

## Install

With the [skills](https://github.com/vercel-labs/skills) installer, for Claude Code, Codex, Cursor, GitHub Copilot
and the other agents it supports:

```
npx skills add gilware/bumpwise-skills
```

Or copy the folders in `skills/` into your agent's skills folder, for example `.claude/skills/` or
`.agents/skills/` in a project.

Then install the Bumpwise command line: https://gilware.com/bumpwise/cli/ (or have Node.js 18+ and let the skills
use `npx -y @gilware/bumpwise`).

In Claude Code, the [Bumpwise plugin](https://github.com/gilware/claude-plugins) already includes these two skills
and the MCP server, so you do not need this repository.

## Use

Ask the agent something like "Can I upgrade Guava to 33.0?", "Review this Dependabot PR" or "Did my change break the
API of the last release?".

Documentation: https://gilware.com/bumpwise/cli/

## License

The skills are under the MIT license. The Bumpwise command line is free for any use under its own terms:
https://gilware.com/legal/cli-license/. Bumpwise runs on your computer and sends nothing to Gilware.
