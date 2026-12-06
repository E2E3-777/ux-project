# Product Concept: HolJár UX Redesign

## 1. Core Concept & Design Direction
The redesigned HolJár builds directly on the existing live `holjar.hu` map-first architecture, refining its information hierarchy, mode comparison, and one-handed reporting flows based on user research findings (P1, P2, P3) and Persona Anna.

Instead of adding bloat or changing the dark-mode transit radar identity, the redesign solves Anna's core problem—**comparing nearby bus and metro cabin conditions before committing to a stop**—by surfacing existing condition filters, adding side-by-side nearby comparison, and converting small list targets into thumb-friendly tap tiles.

## 2. How It Answers the Chosen HMW
> **HMW:** *How might we help Anna compare the live cabin comfort of nearby bus and metro options before she chooses which stop to walk to?*

Currently on `holjar.hu`, surface vehicles (bus, tram, trolley) appear as individual live GPS pins without arrival countdowns, while underground metro trains are differentiated by scheduled/live arrival time slots (`~7 min`, `~17 min`) inside station cards due to underground GPS limitations. Because users must inspect metro station lists and surface vehicle pins separately, comparing a nearby metro train against an approaching bus requires switching between views.

The redesigned HolJár introduces a **Unified Nearby Comparison Card** that brings both nearby surface vehicles and underground metro arrival slots into one glanceable view before the user commits to a stop or platform.

## 3. Targeted UX Improvements Over Current `holjar.hu`
1. **Inline Quick-Filter Pills (Surfaced from Side Drawer):**
   - Moves the existing condition filters (`All`, `AC On`, `Seats`, `Quiet`) from the hidden hamburger drawer directly below the top search bar as horizontal scrollable pills, eliminating extra taps while walking or holding a bag (addresses **Insight 1 & 3**).
2. **Unified Nearby Comparison Card (Metro vs. Bus):**
   - Expands the existing *"Nearby Station / Vehicle"* card into a glanceable comparison view (adaptive floating card on desktop / bottom sheet on mobile) showing nearby surface vehicles alongside closest metro arrival slots, with active comfort tags (`Seats left`, `AC Working`, `Quiet`) and relative report timestamps (`2m ago`) (addresses **Insight 1 & Chosen HMW**).
3. **Glanceable Map Pin Comfort Indicators:**
   - Enhances existing surface route pins (`9`, `4-6`) with subtle secondary status badges (seat/AC/crowd indicator when reported) so users can scan map conditions without tapping every vehicle individually (addresses **Insight 2**).
4. **Thumb-Friendly Condition Report Sheet:**
   - Keeps the existing 3-category reporting structure (**AC / Temperature**, **Crowdedness**, **Cleanliness & Cabin Atmosphere**) and sticky yellow **Submit Report** CTA, but upgrades the 5 *Crowdedness* radio-style rows (*Plenty seats, Seats left, Standing only, Packed, Crush load*) into large (≥ 48×48 pt) high-contrast tap tiles matching the AC and Atmosphere cards for effortless one-handed use (addresses **Insight 2 & 3**).