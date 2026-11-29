# Benchmark

- **Main task tested:** Check real-time cabin comfort (crowding, seat availability, temperature, cleanliness, and noise) of an incoming transit vehicle before boarding.
- **Device and width:** Mobile phone (390 px width, Chrome DevTools device mode).

## Comparison Table

| Criteria | Google Maps | BudapestGO | Apple Maps |
| :--- | :--- | :--- | :--- |
| **Taps to goal** | 4 taps (Search stop $\rightarrow$ Select line $\rightarrow$ Scroll to crowding) | N/A — 4 taps to line view, task impossible | N/A — 3 taps to stop/line view, task impossible |
| **What works** | - Familiar map interface<br>- Basic crowding level indicator<br>- Simple crowding feedback option on some lines | - Official BKK live vehicle positions<br>- Clear line colors and arrival countdown<br>- High reliability for schedules | - Clean, high-contrast typography<br>- Uncluttered bottom-sheet card layout<br>- Easy to read at a glance |
| **What fails** | - Crowding is mostly historical or line-level, not specific to the exact arriving vehicle<br>- Zero info on cabin temperature, AC/heating, noise, or cleanliness<br>- Cannot compare comfort across two alternative routes easily | - No live cabin crowding data at all<br>- No temperature, air quality, or noise info<br>- No way for passengers to report cabin conditions | - No live crowding indicators in Budapest<br>- No cabin temperature, air quality, or noise data<br>- No community reporting feature |
| **User review quote** | *"Popular times are totally off when an event happens or a tram is delayed you still get crushed."* | *"Shows when the bus comes, not that three packed buses already passed with broken AC in July."* | *"Looks clean for directions, but gives zero insight into how packed or hot the tram actually is."* |

## Patterns to reuse
1. **Map-first vehicle selection** (from BudapestGO & Apple Maps) so commuters immediately see approaching vehicles on their line.
2. **Simple visual level indicators with clear icons** (from Google Maps crowding bars) paired with explicit text labels so meaning never relies on color alone.

## Gaps nobody solves
- **No mainstream transit app provides live, vehicle-specific cabin comfort data (seat availability, temperature/AC, air quality, and noise) reported by actual passengers on board.** Google Maps is the only mainstream tool offering basic crowding hints, which remain too generic and lack thermal/environmental comfort metrics.