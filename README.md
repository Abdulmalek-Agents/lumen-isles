# 🦋 Lumen Isles

> *"The photographs you take become the lanterns that light the world."*

A **stylized 3D cozy photography exploration game** set across a floating archipelago at perpetual dusk. You play **Mira**, a young cartographer commissioned by the Lantern Keepers' Guild to document the creatures and flora of the Isles. Wander painted islands, photograph shy creatures from the right angle and light, and watch as your photographs are bound into **luminous lanterns** that physically light the world. No combat. No fail states. Just curiosity, light, and the quiet poetry of looking closely.

**Pitch in one line:** *Pokémon Snap × Eastshade × Studio Ghibli's warmth — in stylized painterly 3D.*

| | |
|---|---|
| **Genre** | Stylized 3D Cozy Photography & Exploration |
| **Platforms** | PC (Steam) primary; Switch 2, PS5, Xbox Series, iPad stretch |
| **Engine** | Unity **6 LTS (6000.4.4f1)** + URP + custom painterly shader |
| **Target frame-rate** | 60 fps on integrated GPU / Steam Deck |
| **Vertical slice scope** | *The Lantern Garden* — first isle + first 8 creatures + first 4 lanterns lit |
| **Designed for** | 6 isles + finale across ~15–20 h main + ~30 h completionist |
| **Team size** | **5–7 people** |
| **Budget** | **$200–350k** (18-expert board sign-off) |
| **Target ship** | **18–24 months from greenlight** |
| **Runtime AI features** | **None** — fully offline. All NPC dialogue is hand-authored `DialogueNodeSO`. |
| **AI in development** | Claude Code & Claude Agents are used in the studio workflow. |

## Why this game

Eastshade (Eastshade Studios, 2019): cozy painting walking-sim, 300k+ Steam units at 96% positive on a tiny team. A Short Hike (adamgryu, 2019): 500k+ at 99% positive. Beasts of Maravilla Island (Banana Bird, 2021): photography niche, 50k+ at 95%. TOEM (Something We Made, 2021): 200k+ at 98%. **The cozy photography lane is real, validated, and undersupplied.** Lumen Isles is the first to combine all four: painterly 3D + cozy mood + photography mechanics + a *consequence* (your photos become lanterns that change the world). The Game Awards Indie category routinely rewards exactly this profile.

Details in [`docs/01_IDEATION_AND_TRENDS.md`](docs/01_IDEATION_AND_TRENDS.md).

## What's in this repo

```
lumen-isles/
├── README.md                              ← you are here
├── LICENSE                                ← MIT (original code/docs only)
├── CHANGELOG.md
├── .gitignore                             ← Unity-standard
└── docs/
    ├── 00_PORTFOLIO_REVIEW_BOARD.md       ← 18-expert vote + verdict
    ├── 01_IDEATION_AND_TRENDS.md          ← market evidence
    ├── 02_GAME_DESIGN_DOCUMENT.md         ← full GDD
    ├── 03_ASSET_PLAN.md                   ← Unity Asset Store + commission list
    ├── 04_TECHNICAL_ARCHITECTURE.md       ← Unity 3D URP + custom painterly shader
    ├── 05_PRODUCTION_PLAN.md              ← 18–24 month phase plan
    ├── 06_CRITIC_REVIEW_CYCLES.md         ← 3-cycle critic review (18 experts)
    ├── 07_UNITY_SETUP_GUIDE.md            ← click-by-click setup
    └── 08_MARKETING_PLAN.md               ← wishlist + Steam Next Fest plan
```

## Quick start

1. Read [`docs/07_UNITY_SETUP_GUIDE.md`](docs/07_UNITY_SETUP_GUIDE.md).
2. New Unity **6 LTS (6000.4.4f1)** URP project.
3. Import: Character Controller Pro, Traversal Pro, Toon Town, Stylized Nature Megapack, BoZo Modular Characters, Stylized Weather System, Zephyr Dynamic Wind, Heat UI, Cutscene Engine, Lumen Light FX 2 — from inventory. Plus must-buy: **custom painterly shader commission** (~$2,500) and creature art commissions (~$8,000).
4. Open `Scenes/Bootstrap.unity` → Play.

## Status

| Stage | Status |
|---|---|
| 18-expert Cycle 1 vote (concept) | ✅ Approved (avg **8.39/10**) |
| 18-expert Cycle 2 (GDD) | ✅ Approved with 4 required changes (all applied) |
| 18-expert Cycle 3 (architecture + asset + marketing) | ✅ Final Approved (18/18 clean) |
| *Lantern Garden* vertical slice implementation | ⏳ Pending Phase 1 |
| Isles 2–6 + finale outlined | ✅ Data-driven |
| Steam page | ⬜ Schedule for Month 5 |

> Maintained by Abdulmalek-Agents (Inventix Games). PRs welcome.
