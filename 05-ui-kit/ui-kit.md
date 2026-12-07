# UI Kit & Design System (`holjar.hu`)

The HolJár interface is built around a high-contrast dark mode optimized for outdoor legibility on mobile screens, paired with official Budapest (BKK) transit line color coding.

## 1. Color Palette

| Token | Hex | Usage |
| :--- | :--- | :--- |
| **Background Dark** | `#121212` | Base dark map canvas and primary viewport background |
| **Card / Sheet Surface** | `#1E1E1E` | Bottom drawers, side filter menus, and vehicle inspection cards |
| **Primary CTA Yellow** | `#F5B800` | Primary actions (`Report Condition`, `Submit Report`) and brand accent |
| **Primary Text** | `#FFFFFF` | Primary headings, stop names, and active controls |
| **BKK Bus** | `#0072CE` | Official BKK blue bus route pins and badges |
| **BKK Tram** | `#FFD800` | Official BKK yellow tram route pins and badges |
| **BKK Trolley / M2** | `#E41F18` | Official BKK red trolleybus and M2 line indicators |
| **BKK HÉV Rail** | `#009B3A` | Official BKK green suburban rail indicators |

## 2. Typography
* **Font Family:** Native System UI Stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`) for zero network latency and crisp rendering on mobile devices.
* **Heading (Bold, 18px):** Route numbers and destination names (e.g., `9 Kőbánya alsó vasútállomás`).
* **Body (Regular, 14px):** Cabin comfort attributes and vehicle metadata (`Plenty seats · AC Working · Clean`).
* **Section Label / Caption (SemiBold Uppercase / Medium, 11–12px):** Filter group headers (`WHAT SHOULD THE MAP SHOW?`) and relative timestamps (`Updated 2m ago`).

## 3. Core Components
* **High-Contrast Yellow CTA Pill (`#F5B800`):** Full-width bottom action buttons with dark text for high outdoor contrast.
* **Color-Coded Transit Pins & Badges:** Live map markers displaying line numbers (`9`, `4-6`, `M3`) in official BKK colors.
* **Comfort Filter & Condition Tiles:** Dark surface (`#1E1E1E`) toggle rows and cards for transit modes (`Tram`, `Bus`, `Trolley`, `Metro`, `HÉV`) and cabin attributes (`AC Working`, `Hot / No AC`, `Quiet / Peaceful`).