# CASAN Queue v6

Interactive, mobile-first prototype of CASAN's motorbike charging queue and on-site charging flow.

**Live demo:** https://casanmgt.github.io/casan-queue-demo/

## What it covers

- Station discovery with per-station waiting counts and socket availability
- Per-station last ticket, last-called number, and queue-open timestamp, including the next ticket forecast
- Station detail with photo overlay (availability and distance), a prominent join card, device list (POSO/ROSO and device ID), tariff and operating hours
- Perimeter location status with a radius visual (inside or outside the station) and an inline location check
- Queue open/closed and locked station status (toggleable in Simulasi), per-station queue radius, circular countdowns with exact WIB payment and continuation deadlines, and a clear notification status on the waiting screen
- FIFO queue position, called turn, and a five-minute reservation
- Simulated balance payment, pending/failed/retry states, and connector confirmation
- Charging progress, a two-minute continuation offer (1 kWh), rider priority, and bay handover
- Notifications linked to the original ticket/transaction
- Receipt with delivered energy, ordered energy, and total paid across both charging segments
- Responsive layout from 320 px through 1280 px, keyboard focus, and reduced-motion support

## Demo controls

Use **Simulasi** on mobile or the simulation panel on desktop to:

- Advance or call the queue
- Jump to the one-minute reminder or expiry
- Simulate a verified socket fault and replacement
- Choose a payment outcome
- Force low balance and restore it
- Add a rider at another station
- Expire the one-minute location proof
- Change the simulated location result

All station, location, payment, charger, and notification data in this prototype are simulated. There are no live service calls, QR/QRIS screens, or camera prompts.

## Run locally

Open `index.html` in a browser. The page is self-contained: fonts, artwork, styles, and scripts are embedded with no external runtime dependencies.

## Source

The prototype is `index.html`. The design and behavior are based on the CASAN Queue v6 harness covering station queues, on-site presence checks, FIFO ordering, payment holds, continuation, and handover.
