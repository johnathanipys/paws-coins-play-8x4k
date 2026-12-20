# Coin Pusher Prototype v4 — Physics & Playtest Report

**Location:** `/Users/johnathanmini/.gemini/antigravity/scratch/coin-pusher-proto/index.html`  
**Live Preview:** `http://localhost:8788` (Mac) · `http://192.168.8.4:8788` (iPhone Safari / Home Screen PWA)  
**Save Key:** `paws_coins_proto_save_v4` (`localStorage`, auto-saves on drops/collects/quests and every 5s)

---

## 1. Evolution Summary (v1 → v4)

- **v1:** Basic flat pusher + Choco raw numbers. Realized silent flat pushing felt boring; Reserve-first spending froze Base 20 refill; 27% wheel-0 hits felt punishing.
- **v2:** Added Web Audio silver coin clinks & combo chimes, live 3-reel checker slot, Monster Hunter 5-ball quest, and Table Slap. Felt much better, but lacked character art and "轉轉轉" tension.
- **v3:** Added Conrad & Regis sprites, 12-pocket roulette with 4.2s deceleration, Fighting Conrad battle, 3-stage chain wheel, Reach slowdown, and iPhone `100dvh` safe-area layout fix.
- **v4 (Current):** Fixed gameplay balance & physics realism:
  - Double-size silver paw coins (`COIN_R = 25`, `50px` diameter, `5px` rim).
  - 3-layer perspective: back vertical wall drop-only Checker Slot (`y=84`) → elevated upper pusher (`y=148..234`) → lower deck with upward front ramp (`y=466..548`) + real recessed Side Gutters (`WALL_L=36`, `WALL_R=386`) + coin stacking & heavy-pile lateral deflection.
  - Conrad & Regis only (zero other cats); 6 Collectible Treasures (cat furniture, toys, dim sum).
  - Nerfed Table Slap (`30` coins charge, `45s` cooldown, `2.5s` no-charge window, gentle nudge).
  - 15s Mini-Game `a`; realistic `30s` Base refill + manual `+20 儲備` HUD test button.

---

## 2. Real 180-Second Automated Physics Check (`?sim=v4check`)

| Metric (180s run) | Observed v4 Value |
| --- | --- |
| Coins In | **159** |
| Coins Out (front crest) | **61** |
| Base Pusher Return Rate | **38%** (before slot / mini-game / 5-ball quest bonuses) |
| Side Gutter Losses (`側坑流失`) | **93** |
| Drop-Only Checker Slot Hits | **1** |

---

## 3. Ready for Claude Review

Updated spec has been synced to the shared Google Doc (`10fvwlGWugUW4qWpeWLdK6i2tpTLp74Wm`) and `paws-coins/docs/hybrid_design_and_platform.md`.
