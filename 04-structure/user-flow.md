# User Flows (HolJár)

## Flow 1: Comparing Nearby Metro vs. Bus Before Walking to a Stop (Anna's Primary Flow)
**Goal:** Compare cabin conditions of nearby metro arrival slots and live surface buses within 10 seconds before choosing a stop.

```text
[Open holjar.hu on mobile]
       │
       ▼
[Map centers on user location; Nearby Comparison Sheet displays closest Metro train slots & surface Buses]
       │
       ├──► Option A: M3 Metro (~4 min train slot) — Status: "Packed • Hot / No AC (2m ago)"
       └──► Option B: Bus 9 (nearby GPS pin)       — Status: "Plenty seats • AC Working (1m ago)"
       │
       ▼
[Optional: Tap "Seats" quick-filter pill below search bar to highlight only vehicles with free seats]
       │
       ▼
[Tap Bus 9 in Nearby Comparison or on map to verify route direction & stop position]
       │
       ▼
[Walk directly to Bus 9 stop — avoids crowded M3 platform detour]
```

---

## Flow 2: Reporting Cabin Conditions One-Handed While Riding
**Goal:** Submit an accurate cabin report on a moving bus or metro train using one thumb in under 5 seconds.

```text
[Board vehicle & open holjar.hu]
       │
       ▼
[Entry Path A: Tap "Yes, report" on automatic Nearby Vehicle prompt (~89m)]
   OR
[Entry Path B: Tap current surface vehicle pin → "Report Condition" (or Metro Station → specific train slot → "Report Cabin")]
       │
       ▼
[Condition Report Drawer opens in thumb zone]
       │
       ▼
[Tap large ≥48×48 pt tile(s) across 3 groups: e.g., "AC Working" + "Seats left" + "Quiet / Peaceful"]
       │
       ▼
[Tap sticky yellow "Submit Report" button at bottom]
       │
       ▼
[Drawer closes; vehicle/train slot & map marker immediately reflect updated comfort badges + "Just now"]
```

## Edge Cases Handled
- **Underground metro train separation:** Because underground trains lack live GPS coordinates, reports attach to specific BKK FUTÁR arrival slots (e.g., `~7 min` vs. `~17 min` train) so consecutive trains do not overwrite each other.
- **Unreported vehicles:** Cards explicitly show *"No reports yet (Neutral)"* rather than guessing cabin conditions.