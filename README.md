# monthly-integrations-agent

Home for the **`monthly-integrations-update`** Claude Skill — used to generate
ev.energy's recurring **Monthly US Integrations Update** for utility partners.

## What it does

Once a month, the skill orchestrates a full drafting pipeline:

1. Asks clarifying questions (including for the Hex quality-metrics tables).
2. Duplicates the previous month's Notion page as a starting point.
3. Pulls vehicle & charger changes from Slack (`#hardware-announcements` et al.)
   and Granola meeting notes in Google Drive.
4. Pulls incidents from the Notion Integration Issues Tracker.
5. Checks Vehicle Quality Tier changelog entries.
6. Folds in Hex quality metrics and generates highlights.
7. Assembles a draft, **pauses for review**, then publishes to Notion and
   builds the Excel exports.

## How to use it

From a Claude Code session that has this repo as a source, just ask:

> "Run the monthly integrations update"
> "Start the July integrations update"

or invoke it directly:

```
/monthly-integrations-update
```

The skill lives in [`.claude/skills/monthly-integrations-update/`](.claude/skills/monthly-integrations-update/),
so it is auto-discovered in any Claude Code session opened against this repo.

## Layout

```
.claude/skills/monthly-integrations-update/
├── SKILL.md                       # Orchestration steps (0–12)
└── references/
    ├── ids.md                     # Notion / Slack / Drive / Hex IDs
    ├── document-template.md       # Exact Notion page structure
    ├── standing-caveats.md        # Persistent caveats to carry forward
    ├── editorial-preferences.md   # Learned editorial preferences
    └── tool-quirks.md             # Known tool workarounds
```

## ⚠️ Keep this repository private

`references/ids.md` contains real internal Notion page IDs, Slack channel IDs,
a Hex project ID, and Google Drive folder IDs. Do not make this repository
public.
