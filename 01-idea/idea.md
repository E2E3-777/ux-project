# Project Idea: HolJár

## 1. Origin & Inspiration
The idea started late one night after coming across a local Hungarian transit app called **Leszálló** on Instagram. Seeing a lightweight, Budapest-focused transit concept sparked a simple thought: if I built a web app of my own around a problem that genuinely helps everyday commuters, it could make a real difference.

Coming right out of the hot summer months in Budapest, one recurring frustration stood out immediately from my own daily rides and observations of other passengers: getting onto a tram or bus only to realize the air conditioning was broken, the cabin was stifling, or the vehicle was packed while a much more comfortable vehicle arrived just two minutes behind it. After brainstorming the concept with AI, gathering data on the BKK FUTÁR API, and iterating on the build for nearly two months, I launched the initial functional version at [holjar.hu](https://holjar.hu).

For the name, I wanted a short, memorable Hungarian phrase that locals would immediately relate to and that would also fit cleanly into a compact app icon. **"Hol jár?"** (Hungarian for *"Where is it going / running?"*) captured both the real-time tracking focus and the everyday question commuters ask at a stop, while working naturally with the "H" route-pin logo mark.

## 2. Problem Statement
Existing Budapest public transit apps (such as BudapestGO and Google Maps) accurately show **when** a bus, tram, or trolleybus will arrive, but tell passengers nothing about **what is happening inside the cabin**.

In Budapest, two consecutive vehicles on the same line can offer completely different conditions for example, an older non-air-conditioned Ganz tram versus a modern low-floor CAF tram during warm weather, or an overcrowded 4–6 tram followed two minutes later by a half-empty vehicle. Commuters only discover broken A/C, extreme crowding, noise, or cleanliness issues after the doors open, when it is too late to choose a better option.

## 3. The Solution
**HolJár** is a responsive web application (mobile-first for commuters at stops, with desktop support) that pairs real-time BKK FUTÁR vehicle tracking with live, crowdsourced cabin comfort reports.

Before boarding, commuters can see fresh passenger-submitted tags for:
- **Crowding & Seat Availability** (empty seats, standing room, packed)
- **Cabin Temperature & Air Quality** (cool/A/C working, warm, stuffy/hot)
- **Cleanliness & Comfort** (clean, dirty/trash, noisy)

While riding, passengers can submit or confirm a vehicle's condition in **two taps without typing**, keeping data fresh for people waiting at upcoming stops.

## 4. Target Users
- **Daily University & Work Commuters:** Students and workers traveling across central hubs (e.g., Deák Ferenc tér, Kálvin tér, Nyugati tér, Infopark) who want to decide in seconds whether to board the arriving vehicle or wait 2–3 minutes for the next one.
- **Heat- and Crowd-Sensitive Passengers:** Commuters who prioritize working air conditioning, fresh air, or a guaranteed seat for longer rides.
- **Older Adults & Accessibility-Focused Riders:** Passengers who need clear, high-contrast, large-tap-target information rather than dense timetable tables.

## 5. Why This UX Iteration (Learnings from Live v1)
Although the live version at [holjar.hu](https://holjar.hu) proved that real-time vehicle tracking and crowdsourced reporting work technically, informal feedback from friends and fellow students revealed clear UX bottlenecks:
- **Cluttered Top Navigation:** The early HTML-style top bar took up valuable screen space on mobile devices.
- **Low Readability at Stops:** Small text and low visual hierarchy made it difficult to scan vehicle status quickly while standing outdoors or holding bags.
- **Unclear Report Freshness:** Users wanted to immediately see *when* a cabin report was submitted (e.g., "2 mins ago") to trust whether it still reflects the current ride.

Rather than starting from scratch, this UX project refines the existing HolJár interface improving layout hierarchy, readability, and reporting speed based on user research.

## 6. UX Goals & Scope
- **Fast Glanceability (< 5 seconds):** A commuter waiting at a stop should identify the incoming vehicle's line, arrival time, and cabin condition within 5 seconds.
- **Frictionless Two-Tap Reporting:** Submitting a condition report on a moving vehicle must require zero text input and work comfortably one-handed in the thumb zone.
- **Trust & Recency:** Every report displays clear timestamps and confirmation counts so outdated conditions do not mislead riders.
- **Out of Scope:** Ticket purchasing, turn-by-turn multimodal route planning (already solved well by BudapestGO), and user social profiles.