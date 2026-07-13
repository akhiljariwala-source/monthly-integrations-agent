# Reference IDs

All Notion page IDs, Slack channel IDs, Drive folder IDs, and Hex project IDs needed for the monthly update.

## Notion

| Resource | ID |
|---|---|
| Parent page: "ev.energy Monthly Integrations Update (US)" | `1e44f85a-13de-80f0-8868-c25b743b26a2` |
| Integration Issues Tracker (database page) | `2214f85a-13de-8015-aca9-ea4e18354506` |
| Integration Issues Tracker (data source ID, for `notion-create-pages`) | `2214f85a-13de-805d-b305-000b1552582b` |
| Vehicle Brand Quality Tiers page | `2074f85a-13de-80b59165efd17cd5d274` |

**Historical reference pages** (useful for duplication source or style reference):
- February 2026 update: `3024f85a-13de-80ff-8398-c0499a654bb2`
- April 2026 update: `33c4f85a-13de-8150-a431-e1fdf1157dd0`

When you need the most recent prior update, fetch the parent page and find the latest entry in its tracking table — don't hardcode the ID. The historical pages above are only for fallback or reference.

## Slack channels

| Channel | ID | Role |
|---|---|---|
| `#hardware-announcements` | `C0AE3B105A9` | Primary source for official announcements |
| `#epd-hardware-and-compatibility` | `C09FQJC19HA` | Compatibility discussions |
| `#hardware-connectivity` | `C073JJC92E4` | General team channel |
| `#hardware-connectivity-support` | `C04SNLZ6F1P` | Support requests / themes |
| `#hardware-connectivity-status` | `C093HAMFH9N` | Provider status (Smartcar, Enode) |

There is also a Rivian-specific channel worth checking if Rivian comes up — find it via `slack_search_channels` with query "rivian".

## Google Drive

| Resource | ID |
|---|---|
| Parent integrations folder | `1qrN8DbzOacloTf4mvaA7uWRxU_Wu-KZl` |
| April 2026 folder (reference) | `1chWq1JlXYOe-URwlQH9z2yYxlzgfhHHH` |
| March 2026 folder (reference) | `1dPaZXLWeIqb1rIjWi8TTNIdjcYLEtW2Y` |

Granola meeting minutes live in a "Granola meeting minutes" folder in Akhil's Drive — search by name.

## Hex

| Resource | ID / URL |
|---|---|
| Vehicle Reliability Scoring project | `8401a960-7617-478f-bbd4-db946313e6b7` |
| App URL | `https://eu.hex.tech/ev-energy/app/Vehicle-Reliability-Scoring-415kHecl3LUyrMa1vJbFUF/latest` |

## Integration providers (for reference, not IDs)

- **Smartcar** — Primary provider for most North American brands
- **Enode** — Honda, Acura, Volvo, and historically Chevrolet/GMC/Cadillac
- **Tesla Fleet API / Tesla Fleet Telemetry** — Direct Tesla integrations
- **Volteras** — Newer provider, EU/UK live, US Stellantis planned

## Key collaborator

- **Emma** — Point of contact for Smartcar and related incident updates
