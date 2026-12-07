# Case Study: HolJár — Real-Time Cabin Comfort for Budapest Transit

## 1. The Problem
Budapest's official BKK FUTÁR app accurately predicts *when* a vehicle will arrive, but tells commuters nothing about *what awaits inside*—whether a bus has working air conditioning during summer heatwaves, whether seats are open, or whether a night vehicle feels safe and calm.

## 2. Research & Insights
Through desk research, comparative analysis (BKK FUTÁR, Google Maps, Waze, Moovit), and commuter interviews in Budapest (`01-discover`, `02-research`), three core pain points emerged:
* **Thermal & Crowding Uncertainty:** Riders frequently let packed or uncooled vehicles pass if they know a better option is 2–3 minutes behind.
* **Subterranean Blind Spots:** Underground metro transfers (e.g., M3 at Nyugati / Kálvin tér) lack live surface-level comfort visibility.
* **Zero-Friction Reporting:** Commuters standing on moving trams will only submit reports if the interaction takes under 15 seconds with one thumb.

## 3. Solution: HolJár (`holjar.hu`)
HolJár pairs live BKK GPS vehicle tracking with lightweight, crowdsourced cabin condition reporting:
* **Color-Coded Live Map:** Uses official BKK transit colors (`#0072CE` Bus, `#FFD800` Tram, `#E41F18` Trolley/M2, `#009B3A` HÉV) over a high-contrast `#121212` dark canvas for instant outdoor legibility.
* **15-Second One-Handed Report Drawer:** Structured tap tiles for *AC / Temperature*, *Crowdedness*, and *Cleanliness & Atmosphere* (`Quiet / Peaceful`, `Sketchy`), stamped with live freshness indicators (`Updated 2m ago`).

## 4. Outcomes & Artifacts
* **Live Production Web App:** [holjar.hu](https://holjar.hu)
* **Interactive Prototype & UI Kit:** Documented in Figma (`01. UI Kit` & `02. Screens & Prototype`) and validated via usability testing with Budapest commuters.