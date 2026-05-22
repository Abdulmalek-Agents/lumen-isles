# 🛠 Technical Architecture — Lumen Isles

> Unity **6 LTS (6000.4.4f1)** + URP (custom painterly shader). Single-player. Offline. No networking. No procedural generation (curated isles).

## 1. Tech stack

| Layer | Choice | Reason |
|---|---|---|
| Engine | Unity 6 LTS 6000.4.4f1 | Studio standard |
| Render | URP + custom painterly shader | The shader IS the visual identity |
| Custom shader | Commissioned painterly URP shader | Contour + paint-stroke normal + dusk ramp |
| Language | C# 10 | Standard |
| Data | ScriptableObjects + JSON save | Designer-friendly |
| Save | Custom JSON + Steam Cloud | Photo album persists |
| Networking | **None** | Single-player |
| Procgen | **None** | Curated isle design |
| Localisation | Unity Localization | EN @ launch; +5 langs Year 1 |
| Input | New Input System | KB+M + controller (Xbox + DualSense) |
| Photo storage | PNG screenshots in `persistentDataPath/Photos/` | Player can export |

## 2. Core architecture

### Service Locator

```
GameBootstrap
  └─ ServiceLocator
       ├─ IsleService         (current isle, weather/time, isle state)
       ├─ SaveService         (album + lanterns + progress)
       ├─ PhotoService        (capture, rate, store, render to PNG)
       ├─ LanternService      (which lanterns are lit; world reveal logic)
       ├─ CreatureService     (AI tick, behaviour tree per species)
       ├─ DialogueService     (Pixel Crushers wrapper, scripted)
       ├─ AudioService        (3-layer music + ambient + creature calls + SFX)
       └─ RuntimePerfService  (frame-budget; LOD/foliage density scaling)
```

## 3. Data layer (ScriptableObjects)

- `IsleDataSO` — environment scene reference, weather profile, creature spawn list, lantern frames, music cues
- `CreatureDataSO` — species, sprite/model, behaviour tree, photo-quality rules, calls
- `LanternFrameSO` — location, accepted photo criteria, reveal effect when lit
- `KeeperSO` — portrait, voice guide, dialogue root, isle of residence
- `DialogueNodeSO` + `LineBankSO` — scripted dialogue (no LLM)
- `WeatherPresetSO` — dusk/night/storm/clear-twilight

## 4. Photo system

```
PhotoService.Capture()
  ├─ Renders main camera frame to RT (1920x1080)
  ├─ Queries CompositionAnalyzer:
  │    ├─ SubjectInFrame (closest creature in viewport)
  │    ├─ SubjectBehaviour (creature state at frame time)
  │    ├─ RuleOfThirds (subject position score)
  │    ├─ Focus (manual focus ring alignment with subject)
  │    └─ LightQuality (lumen-based scoring at subject)
  ├─ Generates QualityRating (Faint / Bright / Brilliant)
  ├─ Stores PNG + metadata to `Photos/`
  └─ Adds to Album
```

The **CompositionAnalyzer** is the technical heart — it's where photography becomes a real mechanic, not a screenshot button.

## 5. Lantern system

```
LanternService.Bind(photoId, lanternFrameId)
  ├─ Validates: photo must contain the lantern's required subject
  ├─ Reads photo.QualityRating
  ├─ Maps rating → lantern.Strength (Faint=1, Bright=2, Brilliant=3)
  ├─ Applies world-reveal effect (lantern.Strength gates what's revealed)
  └─ Persists to save
```

Lanterns are world objects (not menu entries). Lighting them triggers:
- Lantern model visibly catches flame (animation)
- Camera pulls back for cinematic moment
- A reveal effect (path of moss, new creature spawn, new island unlock)

## 6. Creature AI (sparse-tick)

Creatures are not constantly active. Behaviour trees tick:
- **30Hz** when player is within 20m AND creature is in view frustum
- **10Hz** at 20–80m
- **1Hz** beyond 80m (creature behaves as far-distance ambient)

Each creature species has: idle anim, alert anim, flee anim, signature behaviour (e.g., "Hush-Deer pauses to listen every 8–12 seconds"). Photographing creatures during signature behaviours = higher quality rating.

## 7. Save schema (simplified)

```json
{
  "version": 1,
  "isleProgress": ["lantern_garden"],
  "creaturesCatalogued": {"hush_deer":3,"firefly":2,"cliff_singer":1},
  "lanternsLit": {"garden_01":"Brilliant","garden_02":"Bright"},
  "skiffUpgrades": ["basic_sail","better_lantern"],
  "keepersMet": ["master","keeper_salt"],
  "albumPhotos": [{"id":"p_001","file":"Photos/p_001.png","quality":"Brilliant","subject":"hush_deer"}]
}
```

## 8. Scenes

- `Bootstrap.unity` — service locator, loads MainMenu
- `MainMenu.unity` — title, continue, new game, settings, credits
- `Skiff.unity` — persistent travel scene (map, Atelier interior)
- `Isle_01_LanternGarden.unity` through `Isle_06_Skyhollow.unity`
- `Isle_07_Lighthouse.unity` (finale)
- `Credits.unity`

## 9. Performance budget (Diego V)

- 60fps on Steam Deck with full isle load (creature herd + weather + lighting + foliage)
- 120fps on RTX 4070
- Memory <3GB on Steam Deck (Addressables sector-streaming)
- Build size <12GB compressed
- Painterly shader cost: target <2ms per frame on Steam Deck

## 10. AI in development (NOT runtime)

Claude Code & Claude Agents are used for:
- C# scaffolding (CompositionAnalyzer, behaviour trees)
- Keeper dialogue first-draft (writer rewrites for tone)
- Creature behaviour-tree first-pass (designer hand-tunes)

**Shipping game contains zero runtime LLM calls.** No proxy server, no API key, no internet required.
