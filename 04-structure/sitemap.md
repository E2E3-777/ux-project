# Information Architecture & Sitemap (HolJár)

HolJár preserves its single-page map architecture while reorganizing controls by frequency of use and thumb reachability.

```text
HolJár Web App (holjar.hu)
│
├── 1. Primary Map Workspace (Default View)
│   ├── Top Search & Quick-Filter Header
│   │   ├── Search Bar ("Search for a line or stop" + Hamburger Menu trigger)
│   │   └── Quick Condition Filter Pills (All | AC On | Seats | Quiet) [Surfaced from menu]
│   ├── Interactive BKK Live Map
│   │   ├── Live Surface Vehicle Markers (Bus, Tram, Trolley — GPS pin + route badge + reported comfort badge)
│   │   ├── Underground Station Markers (M1, M2, M3, HÉV)
│   │   └── Map Controls (User Location, Zoom, Map Style)
│   └── Nearby Comparison & Prompt Card (Floating card on desktop / Bottom sheet on mobile)
│       ├── Nearby Alternatives Comparison (Closest surface GPS vehicles vs. Metro arrival time slots + Cabin Tags + Timestamp)
│       └── Contextual Boarding Prompt ("Riding 4-6 (~89m)? [Yes, report | No]")
│
├── 2. Vehicle & Station Inspection Popups / Sheets
│   ├── Surface Vehicle Detail Card (Bus / Tram / Trolley — GPS-tracked pins)
│   │   ├── Route Badge & Headsign
│   │   ├── Active Comfort Badges + Freshness Timestamp (or "No reports yet")
│   │   └── Primary CTA: "Report Condition" (Yellow pill button)
│   └── Underground Station Detail Card (Metro / HÉV — Differentiated by arrival time slots)
│       ├── Station Name & "Station Condition" Report CTA
│       └── Live Arrivals List (Headsign + ~min arrival slot to distinguish individual trains + Cabin Status + "Report Cabin")
│
├── 3. Condition Report Drawer / Modal
│   ├── Header: Route / Station + Train Slot Badge + Close (×)
│   ├── Section A — AC / Temperature (2-column large tiles: AC Working | Hot / No AC)
│   ├── Section B — Crowdedness (Upgraded 2-column grid of large ≥48×48 pt tap tiles: Plenty seats | Seats left | Standing only | Packed | Crush load)
│   ├── Section C — Cleanliness & Cabin Atmosphere (2×2 large tiles: Clean / Tidy | Strong odor / Messy | Noisy / Loud | Quiet / Peaceful)
│   └── Sticky Bottom CTA: "Submit Report" (Full-width high-contrast yellow button)
│
└── 4. Secondary Navigation Drawer (Hamburger Menu)
    ├── Vehicle Type Filters (All, Tram, Bus, Trolley, Metro, HÉV)
    ├── Display Preferences (Refresh, Theme: Dark/Light, Map Style, Language: EN/HU)
    └── Project Info ("How does it work?", "Privacy", "Buy Me a Coffee")
```