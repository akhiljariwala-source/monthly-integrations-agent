# Editorial Preferences

Akhil's preferences for what to flag, what not to flag, and how to phrase things. These have been learned from prior runs — refine over time.

## What NOT to flag without explicit direction

- **Reliability drops** should not be framed as "concerns" unless Akhil has explicitly flagged them as such. Describe the change neutrally; let Akhil decide whether to escalate the framing.
- **"First appearance in metrics"** for a brand should not be surfaced unless Akhil has confirmed it's meaningful. New brands appearing in metrics tables is often noise.
- **Minor metric movements within thresholds** — don't pad highlights with brands that moved less than the thresholds in Step 7.

## Categorization rules

- **Honda and Acura connectivity issues** belong in the Integration Issues Tracker as **known issues**, not as **incidents**. These vehicles remain connected but intermittently fail to provide charging data or respond to commands. Don't elevate to incident status unless Akhil directs.
- Before creating a new entry in the Issues Tracker, look at how similar issues have been categorized historically.

## Hedging language

When inferring causes for metric changes or issues, hedge:
- "We believe..."
- "This appears related to..."
- "We are exploring..."
- "Initial investigation suggests..."

Don't state causation as fact unless the cause is confirmed by an announcement, an incident in the tracker, or a clear provider status update.

## Workflow preferences

- Akhil prefers a "questions first, then full execution, then targeted review" pattern. Don't skip the question step in Step 0 even when it feels redundant.
- After Step 8 (review gate), wait for explicit approval before pushing to Notion. If Akhil's response is ambiguous, ask.

## Voice

- Author: **Akhil Jariwala** on all published documents.
- Third person throughout: "ev.energy has...", "We identified..."
- Professional, factual, action-oriented. Avoid filler.

## File naming conventions

- `ev energy [Month] [Year] monthly US integrations update.pdf` (integration update PDF)
- `[YYYY.MM.DD] - Vehicle Brand Quality Tiers.pdf` and `.xlsx`
- `[YYYY.MM.DD] - Vehicle Compatibility.xlsx`

Use the publication date for the date stamp in file names.
