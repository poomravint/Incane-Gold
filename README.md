# Incan Gold Companion Web App

A responsive, offline-first web companion for the **Incan Gold** (Diamant) board game, designed for PC, tablet, and mobile devices without requiring real-time networking or a central server.

**Live Demo:** https://poomravint.github.io/Incane-Gold/

## Features

- **Zero-Sync Standalone Architecture:** Every device operates independently—ideal for tabletop sessions where each player tracks their own gold while one screen manages the central temple deck.
- **Responsive UI:** Touch-friendly controls and clear typography tailored for phones, tablets, and desktops.
- **Local Persistence:** Automatically saves game state in `localStorage` so accidental refreshes do not wipe progress.

### Modes

1. **Player Mode (Gold Tracker)**
   - Track **Round Gold** (at risk), **Banked Gold** (safe in camp), and the **Current Round**.
   - Quick adjustments (`+1`, `+5`, `+10`, or deltas), **Return to Camp** to bank round gold, **Busted** to clear unbanked gold on a hazard wipeout, and round/game reset controls with confirmation.
2. **Board / Deck Mode (Temple Deck Manager)**
   - Standard Incan Gold deck setup: 15 Treasure cards, 15 Hazard cards (5 types × 3 copies), and 5 Artifact cards staged across rounds.
   - Draw cards onto the path with automatic duplicate-hazard detection and permanent removal of triggering traps.
   - Optional quick-split helper for dividing treasure among active explorers and round transition controls.

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/poomravint/Incane-Gold.git](https://github.com/poomravint/Incane-Gold.git)
   cd Incane-Gold
