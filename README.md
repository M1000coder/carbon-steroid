# 🌍 Carbon Steroid

**Your footprint in kilograms, not vague guilt.**

Built for households, drivers and anyone cutting emissions: twelve calculators that answer in seconds, plus a local **Reduction actions** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Carbon Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/carbon-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Reduction actions board (for example: Replace 2 car trips / this week).

## The 12 tools

- **Car trip CO2** (kg CO2) — fields: Distance (km), Fuel use (L/100km), Factor (kg CO2/L)
- **Flight CO2 per passenger** (kg CO2) — fields: Distance (km), Factor (kg CO2/km)
- **Home electricity CO2** (kg CO2/year) — fields: Electricity (kWh/year), Grid factor (kg/kWh)
- **Heating gas CO2** (kg CO2/year) — fields: Gas (m³/year), Factor (kg CO2/m³)
- **Meat meals CO2** (kg CO2/year) — fields: Meat meals per week, kg CO2 per meal, Weeks
- **Trees to offset** (trees for 1 year) — fields: CO2 to offset (kg), Absorbed per tree (kg/year)
- **Solar avoided CO2** (kg CO2/year) — fields: Panels, kWh per panel/year, Grid factor (kg/kWh)
- **Bike instead of car saving** (kg CO2/year) — fields: km cycled per week, Car factor (kg/km), Weeks
- **Train instead of car saving** (kg CO2) — fields: Distance (km), Car factor (kg/km), Train factor (kg/km)
- **LED saving CO2** (kg CO2/year) — fields: Bulbs, Watts saved each, Hours on per year, Grid factor (kg/kWh)
- **Footprint per person** (kg CO2/person) — fields: Household CO2 (kg/year), People
- **Reduction gap** (kg CO2 to cut) — fields: Current (kg/year), Target (kg/year)

## Honest limits

- Emission factors vary by country, vehicle and year — edit them to your local values; this is an estimate, not an audit.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
