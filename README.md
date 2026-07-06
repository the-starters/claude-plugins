# The Starters — Claude Code plugins

Claude Code plugin marketplace for The Starters team. Install once and the skills
work in **any** project, not just specific repo checkouts.

## Install

In any Claude Code session:

```
/plugin marketplace add the-starters/claude-plugins
/plugin install webflow-tools@the-starters
```

## Plugins

### webflow-tools `v0.1.0`

| Skill | What it does |
| --- | --- |
| `webflow-tools:webflow-attr-migration-debug` | Visual debug flow for Webflow custom-attribute migrations (e.g. wf-algolia → wf-xano, legacy → canonical `wf-xano-element`). Generates a scoped debug-CSS embed that outlines unmigrated elements red, migrated green, both-grammars amber, then verifies the live page from the browser. |

The skill also links a self-serve generator page (Claude Artifact) that produces the
debug embed + inventory snippet from presets — no agent session needed. Its source is
versioned at `plugins/webflow-tools/skills/webflow-attr-migration-debug/generator-artifact.html`.

## Contributing

- One folder per plugin under `plugins/`, manifest at `plugins/<name>/.claude-plugin/plugin.json`,
  skills under `plugins/<name>/skills/<skill-name>/SKILL.md`.
- Register new plugins in `.claude-plugin/marketplace.json`.
- Validate before pushing: `claude plugin validate .`
- Bump the plugin `version` when a skill changes; teammates pick up updates via
  `/plugin marketplace update the-starters`.
