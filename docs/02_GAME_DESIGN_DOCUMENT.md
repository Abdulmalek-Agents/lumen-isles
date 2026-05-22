# 📜 Game Design Document — Lumen Isles

> **GDD v1.1** — approved by Creative Director after 18-expert Cycle 2 review (15/18 clean, 3 approved-with-notes, 4 required changes applied).

## 1. High-concept

You are **Mira**, a young cartographer commissioned by the **Lantern Keepers' Guild** to document the creatures and flora of the **Lumen Isles**, a chain of floating islands suspended in eternal dusk. The world is fading. The old lanterns that lit the isles have dimmed. The Guild believes that documenting the creatures — truly *seeing* them — will rekindle the lanterns. You sail a small skiff between isles, walk painted forests, kneel in moss to photograph shy creatures, and as each photograph is bound into a lantern, that lantern lights a new path, reveals a new creature, opens a new island.

**Player fantasy:** *I am the patient observer whose looking restores the world.*

**Emotional journey:** Curiosity (a strange island appears) → patience (the deer won't approach in bright light) → wonder (the right photograph at dusk) → reverence (the lantern catches) → longing (one more island, one more creature).

**Pillars (do not violate):**
1. **No combat. No fail states. Ever.**
2. **Patience is rewarded.** Creatures behave on their own time. Players who rush miss the best shots.
3. **Photographs change the world.** This is not just a score system — lanterns physically alter the navigable world.
4. **Painterly above realism.** Custom shader, never photorealism.
5. **Audio carries the experience.** 60% of the mood is sound (Hiroshi's mandate).

## 2. Core game loop

```
Set sail → Approach an isle → Walk + listen + look
↓
Spot a creature → Read its behaviour → Wait for right light/angle/distance
↓
Photograph → Album entry created with auto-rated qualities (composition, light, subject behaviour)
↓
Bind a photograph to a Lantern Frame in the Atelier
↓
Lantern lights — a new path/creature/island unlocks
↓
Next isle
```

## 3. Player verbs

| Verb | Input | Notes |
|---|---|---|
| Walk / sprint | WASD / Shift | No stamina; sprint is a comfort feature |
| Crouch | C | Lowers your visibility to creatures |
| Steady camera | RMB | Raises the photo camera; locks first-person |
| Photograph | LMB | Click while camera raised; freezes a frame |
| Adjust focus | Scroll | Manual focus ring for foreground/background |
| Zoom | Z / right stick | 1× → 3× → 5× |
| Look up / down | Mouse / right stick | Free-look; no aim assist (cozy game) |
| Open Album | J | Pause; review photos; rate, favourite, mark for lantern-binding |
| Open Skiff | M | Map; sail to known isles |
| Talk to NPC | E near NPC | Branching `DialogueNodeSO` |
| Whistle (call creatures) | F | Limited per isle; some creatures respond, some flee |
| Camera-comfort options | Pause menu | First-person comfort (FOV, motion blur, head bob — all toggleable) |

## 4. The Lantern system (the mechanical consequence)

When you bind a photograph to a Lantern Frame in the **Atelier** (Mira's skiff cabin), the photograph's qualities (light, composition, subject behaviour) determine the **lantern's strength**:

- **Faint lantern** (rough photo): lights a small radius; reveals minor flora
- **Bright lantern** (good photo): lights a medium radius; reveals a new path or hidden creature
- **Brilliant lantern** (perfect photo — right subject + right light + right composition): lights a wide radius; unlocks a new island or rare creature line

Each isle has **6 Lantern Frames** awaiting photographs. Players who rush will get faint lanterns and unlock fewer secrets. Players who linger will be rewarded with brilliant lanterns and the deepest content. **Patience is the mechanic.**

## 5. Progression

| System | Start | Late-game ceiling |
|---|---|---|
| Isles unlocked | 1 | 6 + finale |
| Creatures catalogued | 0 | 60 (10 per isle avg) |
| Lanterns lit | 0 | 36 (6 per isle) |
| Album photos kept (max) | 50 | 500 |
| Skiff upgrades | 0 (basic sail) | 8 (faster, more cargo, better light at night) |
| Atelier upgrades | basic frame | 6 (specialist frames per creature type) |
| Lantern Keeper NPCs met | 1 (the Master) | 12 |

## 6. Isle structure (6 isles + finale)

Each isle has its own **cinematic moment** for the trailer (Cycle 2 required change — Marcus).

| # | Isle | Theme | Signature creature | Cinematic moment |
|---|---|---|---|---|
| **1** | *The Lantern Garden* | Tutorial isle; soft hills, low cliffs, fireflies | The Hush-Deer | First lantern catches → path of light blooms across the garden |
| 2 | *Mistbroken Cove* | Coastal cliffs, fog, gulls + tidal creatures | The Cliff-Singer | Foghorn calls a great whale through the mist (one frame, perfect light) |
| 3 | *The Lanternwood* | Painted autumn forest | The Lantern-Moth | A swarm of moths follows your bright lantern |
| 4 | *Salt Quay* | Fishing village above the clouds; first NPC hub | The Saltdrake | The drake rises from the cloud-sea at dawn |
| 5 | *The Long Shore* | Endless beach at twilight; quiet | The Glasswing Heron | One photograph; the heron turns to you and lifts off |
| 6 | *Skyhollow* | Cave-pocked sky-isle; bioluminescence | The Brilliant Star-Sloth | Photographing its sleep-pose lights the whole cave |
| Finale | *The Lighthouse Isle* | Final isle, broken main lantern | The Lighthouse Keeper (the missing Master) |

## 7. Vertical slice — *The Lantern Garden* (Mission 1)

**Goal:** Onboard photography, lantern-binding, creature behaviour, and the patience reward loop. **Duration:** 60–90 min (player-paced).

**Cinematic moment:** the first lantern catches — the camera pulls back, the dark garden lights up in concentric circles, a Hush-Deer steps into the new light. Held shot. The trailer's hero moment.

**Flow:**
1. **Skiff Arrival** — Mira docks. Lantern Keeper Master greets her. Letter from the Guild.
2. **First Tutorial** — photograph a single firefly (auto-success; teaches camera + LMB).
3. **Second Tutorial** — Hush-Deer appears at distance. The light is wrong. Player must wait (or move to better angle) for a good photograph.
4. **Album** — the photo gets a quality rating (e.g. "Soft Light" / "Centred Composition" / "Subject Alert"). Quality maps to lantern brightness.
5. **Atelier** — player binds the photograph to a Lantern Frame. The lantern lights.
6. **First reveal** — the lit lantern reveals a hidden path of bioluminescent moss leading deeper into the garden.
7. Player explores. 6 more creatures available across 4 lantern frames.
8. **End of isle** — Mira returns to skiff; Master hints at next isle.

**Objectives (in MissionDataSO):**
- `m1_meet_master` (1)
- `m1_first_photo_firefly` (1)
- `m1_photo_hush_deer` (1)
- `m1_bind_first_lantern` (1)
- `m1_explore_lit_path` (1)
- `m1_total_creatures_catalogued` (6)
- `m1_brilliant_lantern_bonus` (1, optional — unlocks a secret cove)

## 8. Audio (Hiroshi — Cycle 2 required change: commission Phase 1, not later)

Audio is **60% of the experience**. Commission begins **Phase 1**, not Phase 4. 10 tracks:

1. *Title* — single piano + cello
2. *The Lantern Garden (day)* — acoustic guitar + flute
3. *The Lantern Garden (lit)* — same theme, brighter, with chimes
4. *Mistbroken Cove* — cello + ambient field recordings (gulls, water)
5. *The Lanternwood* — plucked strings, woodwinds
6. *Salt Quay (village)* — hurdy-gurdy + light percussion (only village track)
7. *The Long Shore (twilight)* — single flute over wind
8. *Skyhollow (cave bioluminescence)* — choir + soft synth
9. *Finale (lighthouse)* — full orchestral builds
10. *Credits* — piano + cello reprise

Diegetic SFX: wind, water, footsteps per surface, creature calls (commissioned per creature), photo-shutter click, lantern catch. Field recordings (real-world) are the production-cheap mood foundation.

## 9. UI

| Screen | Asset |
|---|---|
| Main menu | Heat UI (custom painterly re-skin) |
| HUD | Minimal: just film-frame counter + compass |
| Camera view (raised) | Full-screen viewfinder + focus ring + zoom indicator |
| Album | Custom 3D-styled grid; photos float as physical prints |
| Atelier | Custom 3D: drag photo onto lantern frame |
| Skiff map | Hand-drawn cartography style |
| Dialogue | Pixel Crushers Dialogue UI |

## 10. Accessibility (Priya)

- **First-person motion comfort**: FOV slider (60–110), motion blur toggle, head bob toggle, vignette toggle, sprint-FOV toggle
- **No fail state ever**: removes accessibility-anxiety entirely
- **Subtitle for all dialogue + creature calls** (e.g., "deer huffs softly")
- **Colourblind palette** for lantern-light strength indicators
- **One-handed control layout** (Xbox Adaptive Controller mapping)
- **Dyslexia font option**
- **Photo-mode tutorial replayable** any time

## 11. Visual identity (Elena + Diego V + Sora)

Custom **painterly URP shader** commissioned Phase 1. References: *Sable* (painted contour lines), *Eastshade* (warmth), *The Wind Waker* (sea light), Studio Ghibli backgrounds (atmosphere). Palette: **dusk gold, deep teal, lavender shadow, white-paper-edge contour lines.** Six isles, each with its own dominant hue: golden, blue, autumn-red, salt-white, lilac-twilight, bioluminescent cyan.

**Look-lock Month 3** (Diego V's go/no-go): painterly shader holds 60fps on Steam Deck with full Sector 1 load + creature herd + weather + lighting.

## 12. Cut-list (if scope slips)

1. Isle 5 (The Long Shore) folds into a sub-area of Isle 4.
2. Voice acting (defer entirely — text + audio cues only).
3. 10 of 60 creatures (4 per isle minimum).
4. Console launches deferred +120 days.
5. iPad port deferred to post-launch.

**Never cut:** the Lantern Garden, the first-lantern cinematic, the painterly shader, the no-fail-state rule.

✅ **Approved by Creative Director + 18-expert Cycle 2 (with 4 required changes applied).**
