# claude-skills-personal

> ## ⚠️ Requires the Gmail connector
> `personal:subscription-audit` reads your Gmail through Claude's **Gmail connector**. It does not work with Outlook or other providers, and it does nothing without the connector. Connect Gmail in Claude (Settings > Connectors) before installing.

Personal admin skills for [Claude Code](https://code.claude.com). Installs as the `personal` plugin, so skills show up as `personal:<skill>`.

## Skills

| Skill | What it does |
|---|---|
| `personal:subscription-audit` | **Requires Gmail.** Scans the last month of Gmail for subscriptions, recurring payments and failed charges you may have forgotten, groups them, and walks through them with you. Read-only: it never cancels, replies to, or labels anything. |

## Install

In Claude Code:

```
/plugin marketplace add royalkitsune/claude-skills-personal
/plugin install personal@claude-skills-personal
```

Or from a terminal:

```bash
claude plugin marketplace add royalkitsune/claude-skills-personal
claude plugin install personal@claude-skills-personal
```

To pin a release (recommended: releases are immutable, so a pinned version can never change under you):

```
/plugin marketplace add royalkitsune/claude-skills-personal#v1.0.0
```

Then run a skill by name, for example `/personal:subscription-audit`, or just describe the task and Claude will pick it up.

To use a skill in Claude.ai instead of Claude Code, upload the skill's folder from `plugins/personal/skills/` as a custom skill.

## Setup notes

Optionally keep a "Known handled" list (in Claude's memory or at the bottom of the SKILL.md) so later runs skip services you've already dealt with.

## Layout

```
.claude-plugin/marketplace.json   marketplace with one plugin
plugins/personal/.claude-plugin/plugin.json
plugins/personal/skills/<skill>/SKILL.md
```

## Related

Each skill group is its own repo so you install only what you want: [dev](https://github.com/royalkitsune/claude-skills-dev), [replit](https://github.com/royalkitsune/claude-skills-replit), [personal](https://github.com/royalkitsune/claude-skills-personal), [jobhunt](https://github.com/royalkitsune/claude-skills-jobhunt).

## Security

See [SECURITY.md](SECURITY.md). Report security problems privately through **Security > Report a vulnerability**, not in a public issue.

## License

[MIT](LICENSE)
