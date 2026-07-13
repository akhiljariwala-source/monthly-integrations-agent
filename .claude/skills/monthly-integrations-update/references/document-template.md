# Notion Document Template

The exact structure the assembled monthly update follows. The duplicated page from Step 2 should already match this — your job is to update the contents of each section, not rebuild the structure.

```
Last updated by: Akhil Jariwala
Published: [today's date]

📌 CONFIDENTIAL callout

Table of Contents (toggle)

"This document provides an update on ev.energy's integrations for our US partners as of the beginning of **[Month]** **[Year]**."

# Compatibility List
Link to https://www.ev.energy/en-us/drivers/integrations

## Vehicle Updates
[Bullet points with bold lead-ins — see writing style in SKILL.md Step 3.
If empty: *There are no vehicle compatibility updates for [Month Year].*]

## Charger Updates
[Bullet points with bold lead-ins.
If empty: *There are no charger compatibility updates for [Month Year].*]

# Vehicle Quality Tiers
Link to Vehicle Brand Quality Tiers page (see references/ids.md)

## Updates
[Bullet points summarizing changelog entries within target month.
If empty: *There are no quality tier updates for [Month Year].*]

# Integration Incidents

## Active Incidents
### Vehicles
[Inline database view filtered to active vehicle incidents,
or *No active vehicle incidents* if empty]

### Chargers
[Inline database view filtered to active charger incidents,
or *No active charger incidents* if empty]

## Resolved Incidents
### Vehicles
[Inline database view filtered to vehicle incidents resolved within target month,
or *No resolved vehicle incidents* if empty]

### Chargers
[Inline database view filtered to charger incidents resolved within target month,
or *No resolved charger incidents* if empty]

## Monthly Quality Metrics

### Highlights
[Bullet points with bold brand lead-ins analyzing notable metric changes.
See SKILL.md Step 7 for what to flag and how to phrase.]

### Reliable Charging Session Percentage {toggle}
Table columns: Brand | Integration Path | [Current Month] | [Previous Month] | % change
Definition callout: "Measures % of reliable sessions over 90 days"
Benchmarks: Excellent >80%, Good 55–80%, Fair <55%

### Median Session Energy Fulfillment Rate {toggle}
Table columns: Brand | Integration Path | Active Supported? | [Current Month] | [Previous Month] | % change
Definition callout: "Median energy fulfillment for active sessions over 90 days"
Benchmarks: Excellent >95%, Good 70–95%, Fair <70%
Note: For Rivian and Mercedes-Benz, strike through the row or mark "Passive" — see references/standing-caveats.md.

### Support Case Rate {toggle}
Table columns: Brand | Integration Path | [Current Month] | [Previous Month] | Change
Definition callout: "Support cases per 100 active connected vehicles"
Benchmarks: Excellent <1, Good 1–5, Fair >5
```

## Tone and style

- **Audience**: Utility program managers and internal stakeholders. Professional, clear, factual.
- **Voice**: Third person — "ev.energy has...", "We identified..."
- **Precision**: Specific numbers, brand names, dates. Don't generalize.
- **Hedging when inferring causes**: "We believe", "This appears related to", "We are exploring". Don't state causation as fact unless confirmed.
- **Action-orientation**: When flagging issues, include what's being done or what the reader should do.
- **Formatting**: Bold lead-ins for bullets. 2–4 sentences per bullet. Italics for "no updates" messages.
