# db-design

An Agent Skill: Design database schemas that stay correct as data grows. Use when modelling tables, relations, indexes, migrations or fixing slow and inconsistent data.

Part of the 99-skill locked one-stop kit at aruntito/skills, built around the mistakes everyone makes with AI.

## Install: per AI, not one global process

The skill content is the same everywhere. Installation is not: each AI has its own skills folder, upload flow or invocation style. Follow the route for your AI in [PORTABILITY.md](PORTABILITY.md): Muse, OpenAI Dots, Grok Bot and Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot / VS Code, Gemini CLI, messaging-platform bots, other Agent Skills agents, and a paste-in fallback for any AI without skills support.

For agents supported by the `npx skills` CLI, install this dedicated repo with your agent's flag, for example:

```bash
npx skills add aruntito/db-design -a claude-code
npx skills add aruntito/db-design -a codex
npx skills add aruntito/db-design -a cursor
```

Plain Markdown with YAML frontmatter, no dependencies.

## Complete kit

This skill is part of [aruntito/skills](https://github.com/aruntito/skills), the complete kit and source of truth: foundation skills that help beginners avoid common AI mistakes and work like advanced operators, plus operator skills for releases, web accounts and inbox batches. This dedicated repo mirrors the same `SKILL.md` and references.

## License

MIT. See [LICENSE](LICENSE).

Design database schemas that stay correct as data grows. Use when modelling tables, relations, indexes, migrations or fixing slow and inconsistent data. Covers: model entities and relations from real questions the app must answer; constraints in the database, not only app code; index for actual query patterns; migrations reversible, backfills batched, never lock big tables. For founders, builders, creators and teams using Muse, ChatGPT, Codex, Cursor, Grok Bot or any AI agent who want the result done right first time, without the common mistakes, rework, lost trust or wasted money.
