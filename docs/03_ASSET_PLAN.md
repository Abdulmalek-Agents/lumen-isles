# 🎨 Asset Plan — Lumen Isles

> Net coverage from Inventix existing inventory: **~70%**. The remaining ~30% is commissioned to maintain painterly 3D coherence.

## 1. Existing inventory used

| Asset | Used for | Critical |
|---|---|---|
| **Toon Town** ($40) | Salt Quay village + Lanternwood props | 🔴 Yes |
| **Stylized Nature Megapack** | Lantern Garden trees, foliage, rocks | 🔴 Yes |
| **Stylized Weather System** ($20) | Dusk fog, rain, wind drift, sunset shafts | 🔴 Yes |
| **Zephyr Dynamic Wind** ($40) | Foliage wind animation — critical for painterly feel | 🔴 Yes |
| **BoZo Modular Characters** ($40) | Mira + 12 Lantern Keepers | 🔴 Yes |
| **Character Controller Pro** ($28.99) | First-person + crouch + zoom | 🔴 Yes |
| **Traversal Pro** ($45) | Ledge climb (for isle cliffs) | 🟡 Helpful |
| **Eyes Animator** ($11.99) | NPC eye warmth at hub | 🟡 Helpful |
| **Lumen Light FX 2** ($35) | Lantern glow, dusk light shafts, bioluminescence | 🔴 Yes |
| **VoluSmokeFX** ($25) | Mistbroken Cove fog, atmospheric drift | 🔴 Yes |
| **Screenspace VFX** ($30) | Photo-shutter flash, soft lens-bloom | 🔴 Yes |
| **Casual RPG VFX** ($25) | Lantern catch, creature reveal particles | 🟡 Helpful |
| **Heat UI** ($69.99) | Main menu, settings, results | 🔴 Yes |
| **Bamao Pack Fantasy GUI** ($25) | Album, Atelier panels | 🟡 Helpful |
| **Pixel Crushers Dialogue System** ($75) | All Keeper dialogue trees | 🔴 Yes |
| **Game UI & Puzzle SFX Pack** ($99) | Photo shutter, lantern hum, page-flip in Album | 🔴 Yes |
| **Cutscene Engine** ($35) | First lantern, isle reveals, finale | 🔴 Yes |

**Inventory value applied: ~$700 across 17 assets.** Already owned.

## 2. Commissioned art / audio (the painterly investment)

| Gap | Description | Cost |
|---|---|---|
| **Painterly URP shader** | Custom URP toon/painterly hybrid with contour-line pass, paint-stroke normal map, dusk palette ramp | $2,500 |
| **Mira character model + rig + 20 anims** | Walk/crouch/photo-stance/sit/sail/conversation | $1,500 |
| **40 creature models + animations** | ~6-7 unique per isle; 4-frame anim loops | $8,000 |
| **Isle environment props (unique, per isle)** | Lantern frames, lighthouse, Atelier, skiff variants | $4,000 |
| **OST (10 tracks)** | Acoustic + flute + cello + ambient field recordings | $3,000 |
| **Bespoke field-recording ambience + creature calls** | Wind, water, birds, deer huff, cliff-singer whale, etc. | $1,500 |
| **Steam capsule + key art (3 illustrations)** | Hero shots for marketing | $1,500 |
| **Voice acting (optional, ~120 lines)** | 12 Lantern Keepers | $1,000 |

**Commission total: ~$23,000.** Within $200–350k team-budget envelope.

## 3. Visual coherence rule (Cycle 2 required change — Elena + Sora)

**Single environment artist commission lock by Month 2.** Painterly 3D lives or dies on style coherence across 6 isles. One artist commits to delivering all 6 isle environments + props — NOT a rotating freelance pool.

## 4. Folder organisation

```
Assets/_Project/
├── Art/{Player,Creatures,Environments,Lanterns,VFX,UI}
├── Audio/{Music,SFX,Ambient,CreatureCalls}
├── Animations/{Player,Creatures}
├── Materials/{Painterly,Lantern,Environment}
├── Shaders/Painterly
├── Prefabs/{Player,Creatures,Lanterns,Environment,UI,VFX}
├── Scenes/
├── Data/{Isles,Creatures,Lanterns,Photos,Keepers,DialogueNodes,LineBanks}
└── Scripts/{Core,Photo,Lantern,Album,Atelier,Dialogue,UI,Save}
```

## 5. Performance tweaks (Diego V's plan)

- Painterly shader uses GPU instancing for foliage
- Creature AI uses sparse-tick (10Hz at distance, 30Hz when near player)
- Object pooling for photo-shutter flash, lantern catch VFX
- Each isle pre-baked lightmap + reflection probes
- Steam Deck target: 60fps with full isle load + creature herd + weather
- Build size <12GB compressed (Addressables-streamed isles)

## 6. Licence audit ✅

Unity Asset Store EULA covers all listed packs. Commissioned art = work-for-hire with explicit commercial-use buyout. **Asset binaries are NOT redistributed in this repo.**

## 7. Post-purchase checklist

- [ ] Confirm all Asset Store packs accessible to team
- [ ] **Commission painterly shader (Month 1 — critical path)**
- [ ] Commission environment artist (Month 2 lock)
- [ ] Commission composer (Month 1 — Cycle 2 mandate)
- [ ] Commission creature artist (Month 3)
- [ ] Build Player_Mira.prefab (first-person camera + crouch + zoom)
- [ ] Build Lantern.prefab with bind-photo interaction
- [ ] Build Skiff.prefab + sail-to-isle navigation
- [ ] Build Album.prefab + Atelier.prefab
- [ ] Author 6 IsleDataSO + 60 CreatureDataSO + 36 LanternFrameSO
- [ ] Author 12 KeeperSO (DialogueNodeSO trees)
