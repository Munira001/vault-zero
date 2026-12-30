# Steal a… Game Jam — Winning Solo Heist Blueprint
**Game Title:** **`STEAL A SECOND`** *(Time-Vault Heist in The Sandbox Studio)*  
**Target Prizes:** Top 5 Cash (`$750–$3,000`) + Special Prizes (`Best Getaway`, `Best Heist Setting`, `Smoothest Operator` — `$250`) + **Best Use of Meshy AI** (`1 Year Meshy Pro`, stackable!)  
**Deadline:** January 4, 2027 · `15:00 UTC`

---

## 1. Why This Concept Scores 9–10 on Every Rubric Band
| Criterion | Weight | How `STEAL A SECOND` Hits 9–10 |
|---|---|---|
| **Gameplay & Engagement** | `×1.5` (`15` pts, #1 tie-breaker) | Hooks judges in **15 seconds**: walk into the Clocktower Museum, snatch a glowing Chronos Relic, and every relic you hold **speeds up the guards AND multiplies your escape payout** (`1x → 2x → 4x → 8x`). Push your luck or bank early! |
| **Use of Theme (`Steal a…`)** | `×1` (`10` pts) | Literal double meaning: you **steal time artifacts** AND you **steal seconds off the lockdown countdown** by snatching pocket watches from patrol guards. |
| **Creativity & Originality** | `×1` (`10` pts) | Not a generic coin collector — risk-reward **Greed Multiplier** + **Time-Freeze Smoke Bomb** + **Escape Zip-Line / Vault Door Closing Sequence**. |
| **Design & Cohesion** | `×1` (`10` pts) | Exact 6-step loop: **Scout** (glass balcony overlooking guard routes) → **Grab** (3 relic tiers) → **Escape** (rooftop getaway van + closing laser shutters) → **Bank** (drop zone counter) → **Upgrade** (Speed Boots, Quiet Step, Time-Freeze Pulse) → **Repeat** (3 escalating wings). |
| **Polish & Execution** | `×1` (`10` pts) | Solo-first (zero multiplayer sync bugs), diegetic UI (overhead loot bag glows brighter as value rises), crisp audio cues (heartbeat siren + vault slam + cash register ding). |
| **Scope & Completeness** | `×0.5` (`5` pts) | Tight, 100% playable **3-wing museum** (`5–8 min` full clear + replayable high-score speedrun timer). |

---

## 2. Exact Sandbox Studio Build Plan (No-Code Visual Logic)

### Map Layout (1 Compact, Vertical Hub — Fast to Build, Zero Dead Space)
1. **Start Balcony (`0–15s` Onboarding):**
   - Player spawns overlooking the brightly lit **Grand Clocktower Hall**.
   - Single glowing objective beam pointing at **Relic #1 (Bronze Pocket Watch)** right below + 1-line floating sign: `GRAB RELIC -> BANK AT GETAWAY VAN -> UPGRADE`.
2. **Wing 1 — The Glass Atrium (Easy):**
   - 2 slow patrolling **Clockwork Guards** (`Behavior: Patrol` + `Detection Cone` trigger).
   - 3 **Bronze Relics** (`+100` each) + 1 **Laser Hallway** (toggles every 3s via `Timer` trigger).
3. **Wing 2 — The Pendulum Gallery (Medium):**
   - Swinging pendulum hazards + 3 faster guards.
   - 3 **Gold Chronos Relics** (`+350` each) — picking one up triggers **Alert Mode** (`30s` lockdown countdown!).
4. **Wing 3 — The Grand Time Vault (High-Risk Finale):**
   - Unlocked after banking `1,000` loot (or buying the **Vault Keycard** at the Getaway Van).
   - Centerpiece **Crown of Stolen Seconds** (`+2,000` — Meshy AI Hero Asset!).
   - Grabbing it triggers the **Final Escape Sequence**: red sirens, closing vault doors, and a rooftop dash back to the **Getaway Van**!

### Core No-Code Logic Rules (The Sandbox Studio)
- **Guard Catch Rule:** When Guard detects Player → drop unbanked loot (with knockback + alarm sound) and respawn at Balcony (keeps banked cash & upgrades — zero soft-locks!).
- **Bank & Upgrade Station (Getaway Van):**
  - Enter Van Zone → `Banked Cash += Carried Cash`, `Carried Cash = 0`, play cash chime.
  - 3 Physical Upgrade Pedestals next to the Van:
    1. **Silent Sneakers (`$300`):** `+25%` move speed.
    2. **Time-Freeze Watch (`$600`):** Press `E` to freeze all guards & lasers for `4s` (`15s` cooldown).
    3. **Master Vault Key (`$1,000`):** Opens Wing 3 Grand Vault laser gate.
- **Win / Replay Screen:** Banking the **Crown of Stolen Seconds** triggers confetti, displays final **Heist Time + Total Cash**, and offers instant **Play Again**!

---

## 3. Meshy AI 3D Asset Prompts (`Best Use of Meshy AI` — 1 Year Meshy Pro)
Generate these **3 low-poly stylized voxel/stylized assets** on [meshy.ai](https://www.meshy.ai) (`GLB` / `VOX` export) and import them into **The Sandbox Studio**:

1. **Hero Relic — Crown of Stolen Seconds:**  
   `Stylized chunky game-ready 3D crown made of brushed gold clockwork gears, glowing cyan hourglass crystal at the center, clean faceted low-poly surfaces, vibrant heist game prop, isolated on neutral background, no base`
2. **Signature Getaway Vehicle — Neon Vault Van:**  
   `Stylized chunky heist getaway van, matte midnight navy body with glowing electric purple trim, open rear doors showing stacked gold bars and a glowing digital timer screen, clean low-poly game asset, crisp edges`
3. **Patrol Enemy — Clockwork Security Sentinel:**  
   `Stylized chunky robot museum guard with brass armor plates, single glowing crimson scanner visor, ornate key-winder on its back, clean game-ready low-poly character, T-pose, high contrast`

---

## 4. Submission Checklist (Before Jan 4, 2027 · `15:00 UTC`)
- [ ] Join jam on [itch.io/jam/thesandbox-steal-a-game-jam](https://itch.io/jam/thesandbox-steal-a-game-jam).
- [ ] Build & publish playable experience inside **The Sandbox Studio** (`sandbox.game`).
- [ ] Include at least **1 Meshy AI asset** and mention it in the itch.io description to qualify for **Best Use of Meshy AI**.
- [ ] Record a 45-second gameplay trailer showing `Scout -> Grab -> Escape -> Bank -> Upgrade` and submit on itch.io before `15:00 UTC` on Jan 4, 2027.
