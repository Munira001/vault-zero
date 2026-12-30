# STEAL A SECOND

A luxury 3D time-vault heist prototype and official **The Sandbox Studio** build blueprint created for **The Sandbox "Steal a…" Game Jam**.

- **Live Playable 3D Web Prototype:** https://steal-a-second.vercel.app
- **Official Jam:** [The Sandbox "Steal a…" Game Jam](https://itch.io/jam/thesandbox-steal-a-game-jam)

![STEAL A SECOND Cover](assets/STEAL_A_SECOND_Cover_630x500.png)

## Core Heist Loop

`Scout → Grab → Escape → Bank → Upgrade → Repeat`

1. **Choose a Vault Contract:** `Atrium` (`60s · 1.0×`), `Gallery` (`65s · 1.35×`), or `Sun Vault` (`75s · 1.8×`).
2. **Infiltrate the Sunlit Marble Observatory:** Guide an articulated 3D human heist runner past sweeping ruby lasers, wall-mounted security cameras, and the patrolling Brass Automaton.
3. **Hack & Steal:** Trigger the east-alcove **Brass Laser Override Console** (`6.5s` laser shutdown), grab rare golden time relics, and chain steals to push your combo up to `3.0×` (with slow-motion steals on the Imperial Sun Crown and `2.0×+` combos).
4. **Escape, Bank & Upgrade:** Race back to your pearl-white **Getaway Coupe** before lockdown expires, bank your haul, and unlock upgrades (`Boots`, `Vault Bag`, `Coupe`, `Time Freeze`) to climb the Ranked Leaderboard.

## Screenshots

| Ranked Menu & Contracts | 3D Human Heist Gameplay |
|---|---|
| ![Menu](assets/steal_v2_menu.png) | ![Gameplay](assets/steal_human_runner.png) |

## Repository Structure

- `public/index.html` — Playable Three.js WebGL 3D prototype with macOS/iOS Liquid Glass HUD, articulated 3D human runner, 3 contracts, laser override console, security cameras, and ranked leaderboard.
- `SANDBOX_STUDIO_BLUEPRINT.md` — Complete 60-point rubric strategy, 3-wing no-code **The Sandbox Studio** implementation guide, and **Meshy AI** 3D asset prompts.
- `ITCH_SUBMISSION_COPY.md` — Ready-to-publish itch.io project description, controls, tags, and Meshy AI asset checklist.
- `assets/` — `630×500` itch.io cover art and desktop/mobile screenshots.
