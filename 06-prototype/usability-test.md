# Usability Testing & Validation

## Test Setup
* **Participants:** 3 daily Budapest (BKK) commuters (university students commuting via M3, Tram 4–6, and Bus 9).
* **Environment:** Interactive Figma Prototype (`02. Screens & Prototype`) + live web app (`holjar.hu`) on mobile devices.
* **Tasks Tested:**
  1. **Task 1 (Filter & Find):** Filter the live map to find an air-conditioned vehicle (`AC On`) or available seating (`Seats`) near your stop.
  2. **Task 2 (Log Cabin Comfort):** Inspect an incoming vehicle and submit a cabin comfort report (*Crowdedness*, *AC*, and *Atmosphere*) in under 15 seconds.

## Summary of Observations

| Participant | Task 1 (Filter & Find) | Task 2 (Submit Report) | Key Feedback |
| :--- | :--- | :--- | :--- |
| **P1 (Daily M3 & Tram 4–6 Rider)** | Completed in ~6s via side menu | Completed in ~11s | Loved the official BKK line colors and dark map contrast; suggested surfacing `AC On` and `Seats` directly on the main map view for faster one-handed access. |
| **P2 (Evening Bus 9 Commuter)** | Completed in ~8s | Completed in ~14s | Found the `Sketchy` / `Quiet / Peaceful` atmosphere tags very reassuring for late-night rides; noted that larger tap targets for crowdedness rows would help when standing on a moving bus. |
| **P3 (Occasional BKK Rider)** | Completed in ~5s | Completed in ~10s | Immediately understood the live map markers and relative timestamps (`Updated 2m ago`) without instructions. |

## Key Takeaways & Next Iterations
1. **Quick-Access Comfort Pills:** Promote top condition filters (`AC On`, `Seats`, `Quiet`) onto the main map header to eliminate an extra tap.
2. **Unified Tap Targets in Report Drawer:** Convert the *Crowdedness* radio list into 2-column touch cards matching the *AC / Temperature* and *Atmosphere* sections for effortless thumb reach while standing.