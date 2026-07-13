---
name: monthly-integrations-update
description: Generate the ev.energy Monthly US Integrations Update — a recurring document published in Notion at the start of each month covering vehicle compatibility changes, charger updates, integration incidents, quality tier movements, and quality metrics for utility partners. Use this skill whenever Akhil says "generate the monthly update," "run the monthly integrations update," "start the [month] integrations update," "do the US integrations update," or similar phrasing referencing the monthly cycle. Also trigger when Akhil mentions it's the beginning of a new month and references the integrations update, or asks for help drafting the next edition. The skill orchestrates pulling data from Slack channels (#hardware-announcements and others), the Notion Integration Issues Tracker, the Vehicle Brand Quality Tiers page, Granola meeting minutes in Google Drive, and quality metrics from Hex, then assembles a draft for Akhil's review before publishing to Notion.
---

# Monthly US Integrations Update

This skill drafts ev.energy's recurring Monthly US Integrations Update for utility partners. It covers the previous calendar month and is typically run in the first few days of the new month. Author attribution is **Akhil Jariwala** on all output.

## Operating principles

Akhil's preferred workflow: **ask clarifying questions first, then execute the full pipeline, then pause for review before anything lands in Notion.** Don't skip the question step even if it feels redundant — the verbal context Akhil provides shapes the editorial framing.

Default destination for any local files: `~/Documents/monthly-integrations-update-[YYYY-MM]/` (where `[YYYY-MM]` is the *target month*, not the run date). Create this directory at the start of the run and tell Akhil where it is.

When you reach the **review gate** in Step 8, stop and wait for Akhil's approval before pushing to Notion. Do not proceed past the gate on your own.

## Reference files

Read these as you reach the relevant steps — they're kept separate to keep this file short.

- `references/ids.md` — All Notion page IDs, Slack channel IDs, Hex project IDs, Drive folder IDs. Read at the start of any run.
- `references/document-template.md` — The exact Notion page structure the assembled draft must follow. Read before Step 8.
- `references/standing-caveats.md` — Persistent caveats that always carry forward (Toyota/Lexus/Subaru underreporting; Rivian/Mercedes passive-only). Read before Step 7.
- `references/editorial-preferences.md` — Akhil's learned editorial preferences — what to flag, what not to flag, how to phrase things, Honda/Acura as known issue not incident, hedging language, etc. Read before Step 7 and Step 8.
- `references/tool-quirks.md` — Known quirks with the Notion, Drive, and Slack tools (duplicated page filter staleness, `update_content` vs `update_properties`, Drive write permissions, etc.). Read at the start of any run and consult whenever a tool behaves unexpectedly.

## Step 0 — Ask clarifying questions

Before doing anything else, post this checklist to Akhil and wait for a reply. Adapt the month/year to the target month (the previous calendar month).

> **Before I start generating the [Month Year] monthly integrations update, I need a few things from you:**
>
> **1. Hex Quality Metrics Data**
> I need the three quality metrics tables from Hex. Please:
> - Open the Vehicle Reliability Scoring dashboard: https://eu.hex.tech/ev-energy/app/Vehicle-Reliability-Scoring-415kHecl3LUyrMa1vJbFUF/latest
> - Run/refresh the app
> - Paste these three tables into the chat:
>   - **Reliable Charging Session Percentage** (Brand, Integration Path, current and previous month columns)
>   - **Median Session Energy Fulfillment Rate** (Brand, Integration Path, Active Supported?, current and previous month columns)
>   - **Support Case Rate** (Brand, Integration Path, current and previous month columns)
>
> **2. Any additional context** (optional)
> Anything noteworthy from the past month that I might not find in Slack or Notion? For example:
> - Ongoing investigations or caveats to carry forward
> - Changes you're planning to announce but haven't posted yet
> - Anything that should be highlighted for utility partners specifically

If Akhil can't provide the Hex data right now, proceed and mark the quality metrics sections as `[PENDING — Hex data needed]`. Don't block the rest of the workflow on it.

## Step 1 — Determine the target month

The target month is the previous calendar month. If today is June 3, 2026, target = **May 2026**.

Create the local working directory:
```
~/Documents/monthly-integrations-update-[YYYY-MM]/
```
and tell Akhil the path.

## Step 2 — Duplicate the previous month's Notion page

Read `references/ids.md` for the parent page ID and the most recent prior update's page ID.

1. Fetch the parent page ("ev.energy Monthly Integrations Update (US)") to find the most recent monthly update.
2. Duplicate it with `notion-duplicate-page`. Note that duplication is asynchronous — wait briefly, then re-fetch the new page.
3. Update the new page's title to: `ev.energy [Month Year] monthly US integrations update`.
4. Update the intro sentence to: `This document provides an update on ev.energy's integrations for our US partners as of the beginning of **[Month]** **[Year]**.`
5. Update the "Published" date to today.

For title changes, prefer `update_content` with `old_str`/`new_str` over `update_properties` — see `references/tool-quirks.md`.

**Flag for Akhil:** The duplicated page carries over inline database view filters from the previous month. These can't be updated programmatically and need manual verification in the Notion UI after publish. Note this in the final summary.

## Step 3 — Pull vehicle & charger updates from Slack and Granola

Read `references/ids.md` for the channel IDs. Use `slack_read_channel` with `oldest` and `latest` set to the first and last day of the target month.

Source channels and what to look for:

| Channel | Role | What to look for |
|---|---|---|
| `#hardware-announcements` | **Primary source** | Official announcements: model releases, removals, renames, provider migrations, new partners, incidents. Posts titled "[Month] Vehicle Models Release Announcement" are the canonical model-release source. |
| `#epd-hardware-and-compatibility` | Compatibility discussions | Compatibility decisions, integration roadmap updates, configuration changes. |
| `#hardware-connectivity` | General team channel | Context on ongoing work and decisions. |
| `#hardware-connectivity-support` | Support requests | Recurring themes or escalations indicating systemic brand-level issues. |
| `#hardware-connectivity-status` | Provider status updates | Smartcar / Enode outages, degraded performance, provider-side issues. |

Also check Akhil's "Granola meeting minutes" folder in Google Drive for any meeting notes from the target month mentioning vehicle additions/removals or integration issues.

**What to extract:**
- New vehicle model releases
- Vehicle removals (with reason)
- Vehicle renames / compatibility list corrections
- Integration provider changes (e.g., Enode → Smartcar migrations)
- New integration partners
- Charger additions, removals, or provider changes
- Integration incidents announced to the org
- Recurring support themes indicating systemic issues
- Provider status issues (Smartcar/Enode outages)
- Compatibility decisions and roadmap updates

Hold these findings in memory — don't write them to Notion yet. They feed into Step 8.

**Writing style for bullets (used in Step 8):**

Each bullet has a **bold lead-in** followed by 2–4 sentences explaining what changed, why, the impact, and any next steps. Examples:

- `**New integration provider Volteras** - ev.energy has integrated with a new technology partner, Volteras, and added to our set of integration providers. We've launched integrations with them in the EU and the UK and plan to introduce OEM-supported integrations in the US with the Stellantis family.`
- `**Subaru Crosstrek Hybrid removal** - The Subaru Crosstrek Hybrid has been removed from our supported vehicles list after we identified that our integration provider does not provide the EV charging status or State of Charge data required for managed charging.`
- `**Moving GMC and Cadillac to SmartCar** - New onboards or re-auths for these makes will integrate through SmartCar instead of Enode in the US and Canada, aligning the rest of the GM makes after we moved Chevrolet to SmartCar.`

If nothing changed for vehicles or chargers, the section should read: `*There are no vehicle compatibility updates for [Month Year].*` (or the charger equivalent).

## Step 4 — Pull incidents from the Integration Issues Tracker

Read `references/ids.md` for the tracker database ID.

Query the **Integration Issues Tracker** Notion database for:

**Active Incidents:** `Issue Status` ∈ {Active, Fix Deployed - Pending Verification, Potential}, split by `Integration Type` (Vehicles vs Chargers).

**Resolved Incidents:** `Issue Status` = Resolved AND `Issue Resolution Date` within the target month, split by `Integration Type`.

Empty sections should read: `*No active vehicle incidents*` / `*No active charger incidents*` / `*No resolved vehicle incidents*` / `*No resolved charger incidents*`.

**Editorial note:** Before logging anything new as an incident, check `references/editorial-preferences.md` — some recurring issues (e.g. Honda/Acura connectivity) belong as *known issues*, not incidents.

## Step 5 — Check Vehicle Quality Tier changes

Read `references/ids.md` for the Vehicle Brand Quality Tiers page ID.

Fetch the page and check its **Changelog** table for entries dated in the target month. Summarize as bullet points under "Vehicle Quality Tiers > Updates". If none: `*There are no quality tier updates for [Month Year].*`

## Step 6 — Fold in Hex quality metrics

If Akhil provided the three Hex tables in Step 0, format them into the document template structure (see `references/document-template.md` for the exact table columns).

If Akhil couldn't provide them, optionally try the Hex MCP tools to query the Vehicle Reliability Scoring project (ID in `references/ids.md`). If that fails or isn't available, mark the metrics sections as `[PENDING — Hex data needed]` and continue. Don't get stuck here.

## Step 7 — Generate metrics highlights

Read `references/editorial-preferences.md` and `references/standing-caveats.md` first.

Analyze the metrics tables and flag brands where:
- Reliable Charging Session % changed by more than 3% month-over-month
- Median Session Energy Fulfillment changed by more than 5%
- Support Case Rate changed by more than 1.0 tickets/100 vehicles
- A brand crossed a benchmark threshold (e.g., reliability dropping below 80%, support rate rising above 1/100)

For each flagged metric, **infer the cause** by cross-referencing:
1. Integration Incidents (Step 4)
2. Slack announcements (Step 3, #hardware-announcements)
3. Provider status (Step 3, #hardware-connectivity-status)
4. Support themes (Step 3, #hardware-connectivity-support)
5. The previous month's update — fetch it from the parent page and check for ongoing issues
6. Standing caveats — always carry forward known structural issues per `references/standing-caveats.md`

**Writing style for highlights:**
- Bold brand name as lead-in
- 2–3 sentences explaining what changed and the inferred cause
- Hedge when inferring: "We believe...", "This appears related to...", "We are exploring..."

**Important editorial guidance** (from `references/editorial-preferences.md`):
- Don't surface a metric drop as a *concern* unless Akhil has flagged it as one
- Don't surface items like "first appearance in metrics" without confirming they're meaningful
- Apply the Toyota/Lexus/Subaru and Rivian/Mercedes caveats per `references/standing-caveats.md`

## Step 8 — Assemble the draft and pause for review

Read `references/document-template.md` for the exact structure.

Write the full assembled draft to a local markdown file:
```
~/Documents/monthly-integrations-update-[YYYY-MM]/draft.md
```

The markdown should contain every section that will go into Notion, in the same order, with the same headings and content. Tables can stay as markdown tables; callouts can be represented as blockquotes or `> 📌` lines.

**STOP HERE.** Tell Akhil:
1. The path to the draft markdown file
2. A short summary of what's in it (counts: how many vehicle updates, charger updates, active/resolved incidents, quality tier changes, highlighted metric movements)
3. Anything that was incomplete or needs his attention (e.g., `[PENDING — Hex data needed]`, the stale-database-view-filter flag from Step 2)

Wait for explicit approval — phrases like "looks good", "go ahead", "publish it", "push to Notion" — before continuing. If Akhil gives feedback, incorporate it, update the markdown file, and re-confirm before proceeding.

## Step 9 — Push the draft into Notion

Once approved, push the markdown content into the duplicated Notion page from Step 2. Use the existing page structure (don't recreate it) — fill in section bodies, swap in updated tables, and update bullet lists.

For text edits, prefer `update_content` with `old_str`/`new_str` over `update_properties` (see `references/tool-quirks.md`).

## Step 10 — Build Excel exports

Build two Excel files in the local working directory:
- `[YYYY.MM.DD] - Vehicle Brand Quality Tiers.xlsx`
- `[YYYY.MM.DD] - Vehicle Compatibility.xlsx`

Reconstruct the data from the Notion source pages rather than parsing any binary files — this is more reliable (see `references/tool-quirks.md`).

## Step 11 — Update the parent tracking table

Read `references/ids.md` for the parent page ID.

Add a new row to the monthly integrations tracking table:
- **Edition:** [Month Year]
- **Notion Link:** URL of the new page from Step 2
- **Status:** Draft

## Step 12 — Final summary to Akhil

Tell Akhil:
1. The Notion page URL
2. The local working directory path and the files in it (`draft.md`, the two `.xlsx` files)
3. **Manual follow-ups** required:
   - Inline database view filters in the new Notion page need manual verification in the Notion UI (carry-over from duplication)
   - Two PDFs need to be produced via Notion page exports — these can't be generated programmatically (the integration update PDF and the brand quality tiers PDF)
   - Upload the Excel files and PDFs to the target month's Google Drive folder (Drive write access has historically been rejected from the skill's tools — this is a known limitation)
4. Anything still marked `[PENDING]` that needs to be filled in later
