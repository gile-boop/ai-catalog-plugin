# AI Catalog plugin for Claude Code

Find, add and update AI assets (skills, prompts, tools, Claude Projects, Figma files, research) in Wix's AI Asset Catalog by talking to Claude.

## Install

In Claude Code:

```
/plugin marketplace add gile-boop/ai-catalog-plugin
/plugin install ai-catalog@ai-catalog
```

Then:

1. Sign in to Claude Code with your Wix Claude account, and make sure the **Google Sheets** connector is on for that account (it's how the skill reaches the catalog).
2. **Turn on auto-update** (it's off by default for marketplaces outside Anthropic's): run `/plugin` → **Marketplaces** → `ai-catalog` → **Enable auto-update**.
3. Restart Claude Code and say "hi AI Catalog".

This works in any Claude workspace: the plugin lives on your machine, not in a workspace.

## Updates

- **With auto-update on:** Claude Code checks once per session, a few minutes after your first message, and installs new versions in the background. They apply after `/reload-plugins` or on your next launch.
- **By hand:** run both commands, then `/reload-plugins`:

```
claude plugin marketplace update ai-catalog
```

```
claude plugin update ai-catalog@ai-catalog
```

The skill also tells you when a new version is out.

## Who to ask

- Gil Elnekave: builds the skill
- Inbar Golan: librarian, runs the catalog

The catalog Sheet opens only for wix.com accounts. This repo holds only the built skill. Source and docs live in a private repo. Don't send pull requests here, ask Gil instead.
