# Gezenguz ED Monitor v1.19

Elite Dangerous companion app — multi-commander journal tracking, exploration, nav route, leaderboards, and more.

[![Version](https://img.shields.io/badge/version-1.19-orange.svg)](https://github.com/gezenguz1234/Gezenguz-ed-monitor/releases)
[![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red.svg)]()

---

## Features

- **Real-time journal monitoring** — automatic detection and processing of Elite Dangerous journal files
- **Multi-commander support** — track multiple commanders with individual data isolation; if you start playing with a different commander (for example an alt) while the app runs, it keeps their data out of your account and tells you — switch to that commander in Settings to track it separately
- **Exploration tracking** — high-value body detection, exobiology, FSS/DSS data
- **Nav route** — next systems in route with scoopable star indicators
- **Mining tracker** — prospector feed, session totals, hotspot data, and community surface mining spots: when you mine on a planet surface your finds are shared anonymously (system, body, coordinates), searchable by commodity and filterable by how many rigs fit, with an overlay arrow and distance meter that guides you back to the exact spot
- **Outfitting** — ship engineering planner: per-module material and engineer requirements (including Merc Coin modifications and their Merc coin cost), with one-click export to EDSY; it can also use modules you already own (stored or fitted on your other ships) and leave them out of the materials and the engineer route
- **Ships & Stored Modules** — all your ships with their location, modules and engineering, and all your stored modules with location, transfer cost and value; plus a view of the ship you are currently flying
- **Pin planner** — a tab in the Engineers window: record the blueprint you pinned at each engineer and see what you can engineer remotely; the Outfitting planner skips that engineering
- **Fleet Carrier** — your own carrier at a glance: location and jump countdown, tritium, balance, upkeep, capacity, services, cargo and market orders, locker and route history
- **Squadron** — your squadron overview, members, bank and Squadron Carrier
- **Tech Broker** — module calculator: pick Human/Guardian tech-broker modules and see the total material cost against your current stock, plus the nearest brokers to unlock them; modules you have already unlocked are marked and left out of the requirement
- **Loadout** — Odyssey suit & weapon planner with per-grade stats and modification effects
- **Materials "Where to find"** — click any material for its sources, plus crystalline shard / brain tree systems; on-foot (Odyssey) items, components and data now show where to find them too (settlement lockers, devices, planetary sources, data ports with spawn chance, mission rewards), and are colour-coded by usefulness (useful / Powerplay / safe to sell) with quick filters
- **Material watch** — the overlay can show which materials you still need for a saved outfitting or loadout plan (or a custom list), updating live as you collect
- **Leaderboards** — 38+ categories across all commanders; if you are not in the top 10, your own rank and the gap to the top 10 are shown
- **Powerplay** — rank/merit tracking with tier-based perk calculator
- **Community Goals** — progress tracking per commander
- **HGE sightings** — high-grade emission logging by material
- **Market prices & trade routes** — commodity tracking across stations, best profit routes, and high-demand goods
- **Overlay** — in-game HUD overlay with live data, including an on-foot exobiology sampling assistant (live clonal-colony distance meter while collecting samples); click-through when it isn't the active window, so it never steals the cursor or your clicks from the game; open a second overlay with its own view, and choose which modes appear in the overlay menu; a Fleet Carrier mode shows the jump countdown and live cargo loading; a Supercruise Overcharge (SCO) cooldown indicator shows when SCO is recharging and when it is ready to use again
- **Friends** — find other commanders by name, send/accept friend requests
- **Avatar** — set a small profile picture shown next to your name (on the main screen and in Friends), visible to everyone after approval
- **Colonisation** — track your construction projects (system, station, progress, remaining commodities); share projects with friends and see theirs in a focus panel; each required commodity shows how much of it is on your own Fleet Carrier (colour-coded by what is still needed), and you can optionally share your carrier cargo with friends so they see it when helping your build
- **Colonisation helper / reservations** — reserve a quantity of a commodity for a friend's build so they get notified that you're bringing it ("X is helping with N units"); reservations are pure coordination and never alter the official remaining amount
- **CAPI** — Frontier API integration; signing in is required to use the app (token management in Settings)
- **Automatic updates** — when a new version is required, the app downloads and installs it itself and restarts (your settings are kept)
- **ED Settings** — view and edit your Elite Dangerous control binds and graphics settings in one window: browse all binds by category with search, each shown with its readable in-game name and context, with a hint if the same input is bound twice in one context; spot unbound actions; edit graphics values such as FOV (beyond the in-game limit, with an out-of-range warning); and rebind or clear keyboard, mouse or joystick binds (including modifiers) into a new preset so your current controls stay untouched; a backup is made before each change
- **Background running** — optionally start with Windows and minimize to the system tray, so the client keeps monitoring quietly in the background
- **Data consent & privacy** — a clear first-run notice explains what the app reads (your game journal files) and what it shares with the community, and what it never touches (passwords or sign-in details); you can request deletion of your personal data from Settings

---

## Requirements

- **Windows** (PC)
- **Elite Dangerous** with journal files enabled

---

## Installation

Download **`gezenguz-ed-monitor-client-full.zip`** from the [Releases](https://github.com/gezenguz1234/Gezenguz-ed-monitor/releases) page. Everything — including the Electron engine — is bundled, so there is no separate download and no `install.bat`.

1. **Extract** the zip anywhere — it creates a `Gezenguz-Ed-Monitor` folder (you no longer need to make one yourself)
2. **Add that folder to your antivirus exclusions** *(Avast: Menu → Settings → General → Exceptions → Add)* — some antivirus tools flag the bundled `electron.exe`
3. Run `start_client_normal.bat`

> Use `start_client_debug.bat` instead if something goes wrong: it keeps the console open and shows errors.

**Updating:** from v1.8 on, the app updates itself when a new version is required. Coming from v1.7 or older, install the latest version once manually: close the app (tray icon > Exit) and extract the new zip over your existing folder. Your settings and saved plans are kept.

**First run:**
1. Enter your Commander name
2. Select your journal folder (auto-detected on most systems)
3. Click Register — API key is generated automatically

---

## Community & Feedback

Questions, ideas, or bug reports? Join the Discord — that's the best place to reach me:

**[discord.gg/U2WBgf6p86](https://discord.gg/U2WBgf6p86)**

---

## License

© 2026 GEZENGUZ. All rights reserved.

---

*o7 Commanders*
