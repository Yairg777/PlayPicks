# PlayPicks

**PlayPicks** is a single-file, real-time web game combining **Daily Fantasy Sports Pick'em**, **62-card Pokémon TCG booster pack ripping & binder collection**, **14 neon arcade games**, and **live screen events**. Built with HTML, Tailwind CSS, and vanilla JavaScript, it runs directly in the browser with optional Firebase Realtime Database sync and local storage fallback.

---

## Features

### ⚡ Daily Fantasy Pick'em (`Player Props Board`)
* Filter player props across **Hoops**, **Football**, and **Soccer** (or view **All**).
* Pick **More** or **Less** on **2–6 player props** per slip.
* Switch between **Power** (up to **37.5x** payout on full hits) and **Flex** modes, adjust entry amounts, and refresh lines anytime.

### 🃏 Pokémon TCG Packs & Collector Binder
* Rip booster packs across **Standard**, **Elite**, and **Mythic Vault** tiers.
* Collect from a **62-card roster** spanning **7 rarities** (*Common*, *Uncommon*, *Rare*, *Epic*, *Legendary*, *Mythic*, and *Secret/Cosmic*) plus the **Illustrator Pikachu (CoroCoro 1998, CGC 9) Grail**.
* Track duplicate counts, graded/serial metadata, and total binder value, with search and rarity filters inside your collection.

### 🕹️ 14 Arcade Originals
Play across **Crash & Instant**, **Cards & Table**, and **Grid & Luck** categories:
* **Crash & Instant:** Dice, Crash, Plinko, Limbo, Coinflip, Wheel, and Asteroid Dodge.
* **Cards & Table:** Blackjack 21, Hi-Lo Streak, and Cyber Slots.
* **Grid & Luck:** Mines, Keno, Tower, and Gem Match.

### ☁️ Real-Time Sync, Profiles & Consoles
* **Accounts & Persistence:** Play as a guest or create an account with balance, wager tracking, VIP rank progress, and a personal profile view.
* **Realtime DB & Local Fallback:** Syncs account data and live global screen events when connected to Firebase Realtime Database, while falling back cleanly to local storage when offline.
* **Role Consoles & Hidden ARG:** Includes **Owner** and **Developer** moderation/management tools, plus a multi-stage **ARG (`SYS_ROOT`)** challenge in the footer for players who uncover it.

---

## Quick Start

1. Download or clone the repository containing `PlayPicks_RealTime-v2.html`.
2. Open `PlayPicks_RealTime-v2.html` directly in any modern desktop or mobile web browser (no build step required).
3. Sign in or continue as a guest to start making picks, ripping packs, and playing arcade games.

---

## Tech Stack

* **Markup & Styling:** HTML5, Tailwind CSS, custom animations
* **Logic & Audio:** Vanilla JavaScript, Web Audio synthesizer
* **Data & Sync:** Browser `localStorage` and Firebase Realtime Database (`RTDB`)

---

## Project Structure

* `PlayPicks_RealTime-v2.html` — Complete standalone game client, UI views, game engines, TCG pack/binder logic, and sync code.