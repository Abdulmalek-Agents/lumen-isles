# 🛠 Unity Setup Guide — Lumen Isles

## 1. Prerequisites

- Unity Hub installed
- Unity **6 LTS (6000.4.4f1)** installed via Unity Hub
- Git installed
- ~20 GB free disk for project + cache + lightmaps

## 2. Clone & open

```bash
git clone https://github.com/Abdulmalek-Agents/lumen-isles.git
cd lumen-isles
```

In Unity Hub: **Add → Open existing project → select `lumen-isles/`**.

## 3. Set render pipeline (URP)

Project Settings → Graphics → Scriptable Render Pipeline → assign `URP_Default` asset at `Assets/_Project/Settings/URP_Default.asset`.

## 4. Install required packages

Window → Package Manager → verify/install:
- URP (latest LTS)
- Cinemachine
- Timeline
- New Input System
- Localization
- Addressables
- ProBuilder (helpful for isle blocking)

## 5. Import Asset Store packs

Log into Unity Asset Store with the Inventix account. Import from Package Manager → My Assets:

| Pack | Destination |
|---|---|
| Toon Town | `Assets/_ThirdParty/ToonTown` |
| Stylized Nature Megapack | `Assets/_ThirdParty/StylizedNature` |
| Stylized Weather System | `Assets/_ThirdParty/StylizedWeather` |
| Zephyr Dynamic Wind | `Assets/_ThirdParty/Zephyr` |
| BoZo Modular Characters | `Assets/_ThirdParty/BoZo` |
| Character Controller Pro | `Assets/_ThirdParty/CharacterControllerPro` |
| Traversal Pro | `Assets/_ThirdParty/TraversalPro` |
| Eyes Animator | `Assets/_ThirdParty/EyesAnimator` |
| Lumen Light FX 2 | `Assets/_ThirdParty/LumenFX2` |
| VoluSmokeFX | `Assets/_ThirdParty/VoluSmokeFX` |
| Screenspace VFX | `Assets/_ThirdParty/ScreenspaceVFX` |
| Casual RPG VFX | `Assets/_ThirdParty/CasualRPGVFX` |
| Heat UI | `Assets/_ThirdParty/Heat` |
| Bamao Pack Fantasy GUI | `Assets/_ThirdParty/Bamao` |
| Pixel Crushers Dialogue System | `Assets/_ThirdParty/PixelCrushers` |
| Game UI & Puzzle SFX Pack | `Assets/_ThirdParty/GameUISFX` |
| Cutscene Engine | `Assets/_ThirdParty/CutsceneEngine` |

## 6. Painterly shader (Month 1 critical commission)

The painterly shader is COMMISSIONED — not asset-store. Once delivered, place in `Assets/_Project/Shaders/Painterly/` and assign as the default material at `Materials/Painterly/M_PainterlyBase.mat`.

**Gate: Month 3 perf test.** Painterly shader must hold 60fps on Steam Deck with full Isle 1 load + creature herd + weather + lighting.

## 7. Wire prefabs

1. Open `Scenes/Bootstrap.unity`. Press Play — title card.
2. Open `Scenes/Skiff.unity`. Drag `Prefabs/Player/Mira.prefab` into the scene.
3. Drag `Prefabs/Skiff/Skiff.prefab` for the home base.
4. Open `Scenes/Isle_01_LanternGarden.unity`. Drag isle prefabs + 3 Hush-Deer creature prefabs.
5. Press Play. Mira spawns on the isle dock. Walk + raise camera (RMB) + click (LMB) = first photo.

## 8. Test the CompositionAnalyzer

- Frame a Hush-Deer in centre of camera at dusk light (Stylized Weather → "Dusk" preset)
- Press LMB → photo captures; in Album, quality should rate ~Bright or Brilliant
- Drag photo to a Lantern Frame in the Atelier (Skiff scene) → lantern lights

## 9. Build targets

- PC (Windows/Mac/Linux): IL2CPP, LZ4HC
- PS5: Unity PS5 SDK (separate licence)
- Xbox Series: Unity Xbox SDK
- Switch 2: Unity Switch SDK
- iPad: Unity iOS SDK
- Steam Deck: Verified profile (Phase 7)

## 10. No proxy server, no API key, no internet required

The shipping game is fully offline. There is no runtime LLM call.

## 11. Troubleshooting

| Symptom | Fix |
|---|---|
| Pink materials | URP not assigned — re-assign in Graphics settings |
| Painterly shader missing | Confirm the commissioned shader is dropped in `Shaders/Painterly/`; re-assign M_PainterlyBase to materials |
| Frame rate <60fps | Profile; suspect first: foliage density (Zephyr Wind impostors), creature AI tick rate, or shader pass count |
| Photo quality always Faint | Confirm `CompositionAnalyzer.LightQuality` is reading the right Light2D/Light3D sources; verify dusk preset is active |
| First-person motion sickness reports | FOV slider, motion blur toggle, head bob toggle all in `Settings → Comfort` |
