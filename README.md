<p align="center"><img src="assets/VAULT_ZERO_GameLogo.png" alt="VAULT ZERO" width="520"/></p>

# VAULT ZERO

A solo 3D luxury time-vault stealth heist game built with Three.js WebGL and a native-inspired Liquid Glass interface.

- **Play Live:** https://steal-a-second.vercel.app

![VAULT ZERO](assets/STEAL_A_SECOND_Cover_630x500.png)

## Overview

In **VAULT ZERO**, you infiltrate a sunlit travertine-marble observatory, bypass sweeping ruby lasers and wall-mounted security cameras, steal high-value time relics, and escape to your pearl-white coupe before lockdown seals the vault.

### Key Features
- **3 Vault Contracts:** `Atrium` (`60s · 1.0×`), `Gallery` (`65s · 1.35×`), and `Sun Vault` (`75s · 1.8×`).
- **Articulated 3D Heist Runner:** Animated human sprint cycle, forward lean, and golden relic satchel when carrying loot.
- **Stealth & Timing:** Trigger the east-alcove **Laser Override Console** (`6.5s` laser shutdown), slip past sweeping security cameras, and evade the patrolling Brass Automaton.
- **Risk-Reward Combos:** Chain consecutive steals up to a `3.0×` multiplier with slow-motion camera punch on high-value grabs.
- **Upgrades & Ranked Mode:** Bank stolen relics at the getaway coupe to unlock `Boots`, `Vault Bag`, `Coupe`, and `Time Freeze`, then climb the S/A/B/C ranked leaderboard.

## Screenshots

| Ranked Menu & Contracts | 3D Vault Gameplay |
|---|---|
| ![Menu](assets/steal_v2_menu.png) | ![Gameplay](assets/steal_human_runner.png) |

## Controls

- **Move:** `WASD` / Arrow Keys or on-screen Thumb Joystick
- **Dash:** `Shift` or `Dash` button
- **Time Freeze (once unlocked):** `E` / `Space` or `Freeze` dock button
- **Pause / Contracts:** `Esc` or `Menu` button

## Tech Stack

- **3D Engine:** Three.js WebGL (procedural travertine marble, brushed brass PBR materials, PMREM studio reflections, dynamic lighting)
- **Audio:** Procedural Web Audio API synthesizer
- **Hosting:** Static deployment on Vercel (`public/index.html`)
