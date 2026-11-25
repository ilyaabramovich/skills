# Agent Skills

Reusable skills for AI agents. They follow the open [Agent Skills](https://agentskills.io) format, which is a folder with a `SKILL.md` file. Claude, Gemini, OpenAI Codex, Cursor, and other agents that support skills can load them. The skills name the kind of tool they need (a maps lookup, a calendar) rather than a specific vendor, so they work with whatever connectors the agent has.

## Layout

```text
skills/<skill-name>/SKILL.md     # one folder per skill
_template/my-new-skill/SKILL.md  # starting point for a new skill
.github/workflows/validate-skills.yml
```

## Skills

| Skill | What it does |
|-------|--------------|
| [`location-aware-scheduler`](skills/location-aware-scheduler/SKILL.md) | Looks up a place with a maps tool before creating a calendar event or task. It asks the user to choose when the match is ambiguous. |

## Install

Copy or link a skill folder to the place your agent reads skills from:

| Agent | Location |
|-------|----------|
| Claude Code | `~/.claude/skills/` (personal) or `.claude/skills/` (project) |
| Claude.ai / Claude Desktop | Zip the skill folder (the folder must be the zip's root), then *Customize → Skills → + → Create skill → Upload a skill* |
| Gemini CLI | `~/.gemini/skills/` or `.gemini/skills/` (`~/.agents/skills/` also works) |
| Antigravity CLI | `~/.gemini/config/skills/` (personal, shared with the Antigravity app) or `.agents/skills/` (project) |
| Gemini app (web) | *Customize → Skills → Create → Upload*, then pick the `SKILL.md`, the folder, or a zip |
| OpenAI Codex | `~/.agents/skills/` (personal) or `.agents/skills/` (repo) |
| Other agents | See your agent's docs, or run `npx skills add <this-repo-url>` |

For example: `cp -r skills/location-aware-scheduler ~/.claude/skills/`

Turn on the connectors the skill needs, such as maps, calendar, or tasks. Then test it in a new chat. Try once by invoking the skill by name and once by asking in plain words.

## Add a skill

1. `cp -r _template/my-new-skill skills/<skill-name>`
2. Use lowercase hyphen-case for the folder name, and make the frontmatter `name` match the folder name exactly.
3. Write the `description` so it says what the skill does and when to use it, in 200 characters or fewer (Claude.ai's limit). Agents read only this field to decide whether to load the skill.
4. Describe tools by what they do ("a calendar tool"), not by vendor, unless the skill really only works with one service.
5. Open a PR. CI checks the frontmatter.
