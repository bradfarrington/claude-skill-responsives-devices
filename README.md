# Digital Craft — Claude Code plugins

A personal [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
hosting reusable skills, so they can be installed on any machine instead of copied by hand.

Marketplace name: **`digicraft`**

## Install on a new machine

In Claude Code (CLI or VS Code extension):

```
/plugin marketplace add bradfarrington/claude-plugins
/plugin install responsive-breakpoints@digicraft
```

Update later with `/plugin marketplace update digicraft`.

## Plugins

| Plugin | What it does |
|---|---|
| **responsive-breakpoints** | Device-tested phone/tablet/desktop breakpoint system + real device widths and rules for building and reviewing responsive web layouts. |

## Repo layout

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json                     # the marketplace catalogue
└── plugins/
    └── responsive-breakpoints/
        ├── .claude-plugin/plugin.json       # plugin manifest
        └── skills/
            └── responsive-breakpoints/
                └── SKILL.md                 # the skill itself
```

Add a new skill by creating `plugins/<name>/` with its own `plugin.json` + `skills/`,
then add an entry to `marketplace.json`.

## Licence

MIT
