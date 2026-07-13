# Tool Quirks

Known quirks and workarounds when working with the tools this skill uses. Consult this when a tool behaves unexpectedly or before using a tool in a way you haven't used it before.

## Notion

### `update_content` is more reliable than `update_properties` for title changes
For text changes (including page titles), prefer `update_content` with `old_str` / `new_str` over `update_properties`. The `update_properties` path has been observed to fail silently or apply changes inconsistently.

### Duplicated pages carry over inline database view filters
When you duplicate a previous month's page, the inline database views (active incidents, resolved incidents) carry over the *previous month's* filters — most importantly the date range filter for resolved incidents. These filters cannot be updated programmatically through the Notion API. They must be updated manually in the Notion UI after publish.

**Always flag this in the final summary so Akhil knows to verify the views.**

### Duplication is asynchronous
After calling `notion-duplicate-page`, the new page is not immediately ready. Wait briefly and re-fetch before trying to update properties or content.

### New issues in the Issues Tracker
Create new issue entries with `notion-create-pages` using the tracker's **data source ID** (in `references/ids.md`), not the page ID.

## Google Drive

### Searching by `parentId` is denied
Direct searches by `parentId` have been rejected. Search by title keyword instead — e.g., search for "April 2026" or "Vehicle Brand Quality Tiers" rather than trying to list contents of a folder by ID.

### Write access (`create_file`) has been rejected historically
Uploads to Drive have been rejected from this skill's tools. **Do not attempt to upload Excel files or PDFs to Drive.** The skill is scoped to save files locally to `~/Documents/monthly-integrations-update-[YYYY-MM]/` and let Akhil upload them manually. Note this in the final summary as an expected manual follow-up.

If Drive write access is later resolved and Akhil asks to upload directly, that's fine — but don't try it by default.

## Excel reconstruction

When building the two Excel files (Vehicle Brand Quality Tiers, Vehicle Compatibility), **reconstruct the data from the Notion source pages**, not from any downloaded binary files from Drive. Reconstruction from structured Notion content is more reliable than parsing binary `.xlsx` files.

## PDFs

The two PDFs (integration update and brand quality tiers) **cannot be generated programmatically.** They must be exported from Notion via the UI ("Export → PDF"). Always flag this in the final summary as a required manual step.

## Hex

Querying Hex via the MCP tools requires Editor-level access in Hex. If Akhil's account is at Viewer level, the query will fail. The skill is designed to work primarily from data Akhil pastes into the chat in Step 0 — the Hex tool is a fallback, not the primary path.

## Slack

When reading channels for the target month, set `oldest` to the first second of the first day of the month and `latest` to the last second of the last day. Channels can be busy — pagination may be needed for high-volume channels (especially `#hardware-connectivity-support`).
