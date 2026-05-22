# 📅 Production Plan — Lumen Isles

> 18–24 month ship plan. Phases are ordered. The critical-path actions are: (1) painterly shader Month 1, (2) environment artist lock Month 2, (3) composer Month 1, (4) Month 3 look-lock gate.

## Team (5–7 people)

| Role | FT/PT | Duration |
|---|---|---|
| Lead designer / programmer | FT | 24 months |
| Technical artist (painterly shader + perf) | FT | 12 months (Phase 1–4) |
| 3D environment artist (single artist for coherence) | FT | 18 months (Phase 2–7) |
| 3D creature artist + animator | FT | 15 months (Phase 3–7) |
| Writer / narrative designer | PT | 18 months |
| Composer | Commission | 4 months total (Phase 1–6) |
| Sound designer (field recordings + creature calls) | PT | 8 months |
| QA tester | FT | Final 3 months |

**Total team cost over 18–24 months: ~$180–300k.** Plus ~$23k in commissions. Total: **$200–325k**.

## Phase plan (18–24 months)

### Phase 1 — Foundation + Audio Commission Start
*Output: painterly shader prototype, OST commission begun, photo system mvp*

- Set up Unity 6 LTS URP project
- **Commission painterly shader** (Month 1 critical path)
- **Commission composer** (Month 1 — Cycle 2 mandate; audio is 60% of experience)
- Implement ServiceLocator, SaveService, PhotoService MVP
- Implement CompositionAnalyzer first pass
- Implement first-person camera + crouch + zoom + photo-capture
- Internal milestone: capture a photo, see quality rating, store to PNG

### Phase 2 — Vertical Slice (The Lantern Garden)
*Output: Steam Next Fest-ready demo (60–90 min playable)*

- **Commission environment artist** (Month 2 lock)
- Build Lantern Garden isle (final-quality visual)
- Implement Hush-Deer + Firefly creature behaviours
- Implement Atelier + lantern-binding interaction
- Implement world reveal effect (path-of-moss reveals lit by lantern)
- Audio: receive first 2 OST tracks (title + Lantern Garden day)
- **Look-lock at Month 3** (Diego V + Sora + Elena's go/no-go on painterly shader perf + style)
- Internal milestone: Lantern Garden fully playable

### Phase 3 — Isles 2–3
*Output: ~6h playable build*

- Build Mistbroken Cove + Lanternwood isles
- Commission creature artist (40 creatures total) — first 14 delivered
- Receive OST Phase 2 tracks (Lanternwood + Cove)
- Implement Skiff travel between isles
- Implement first NPC dialogue trees (Master Keeper + Cove Keeper)

### Phase 4 — Steam page + wishlist push + Isle 4
*Output: Steam page live, 6,000 wishlists target*

- Build Salt Quay (first NPC-dense hub)
- 14 more creatures delivered
- Publish Steam page (capsule art + key shots)
- Coordinate creator outreach (Razbuten, Jacob Geller, Pirate Software for indie reach)
- Bluesky + TikTok shorts (1/week from this point — visual-first content)
- Reddit AMAs: r/CozyGamers + r/Eastshade + r/AShortHike
- Internal milestone: 6,000 wishlists

### Phase 5 — Steam Next Fest + Isles 5–6
*Output: Public demo, 12,000 wishlists target*

- Submit to Steam Next Fest with Lantern Garden demo
- Build The Long Shore + Skyhollow isles
- Final 12 creatures delivered
- Voice acting (if budget allows) recorded
- Receive OST Phase 3 tracks (Quay + Long Shore + Skyhollow + Finale)
- Internal milestone: 12,000 wishlists

### Phase 6 — Finale + Polish
*Output: complete game build*

- Build The Lighthouse Isle (finale)
- Implement Skiff upgrades (8 tiers)
- Implement Atelier upgrades (6 frame types)
- Implement all 36 lantern frames
- Polish CompositionAnalyzer rating curve based on playtest data

### Phase 7 — Accessibility + Cert + Launch Prep
*Output: cert-ready build*

- Full accessibility pass (Priya's spec): FOV slider, motion-blur toggle, dyslexia font, etc.
- Steam Deck verified submission
- Closed beta with 100 testers from r/CozyGamers + r/Eastshade community
- Localisation: EN at launch; queue ES/DE/FR/JP for post-launch
- Press kit + capsule art finalized

### Phase 8 — Launch
*Output: Day 1 PC release*

- Steam Day 1 1.0 launch at $24.99
- Live community moderation (Amara)
- Patch hotfixes; first balance pass at Week 2

### Phase 9 — Post-launch (3 months tail beyond launch)
*Output: console ports + free updates + paid DLC*

- PS5 launch at +90 days post-PC
- Xbox Series launch at +90 days (Game Pass Day-1 target)
- Switch 2 launch at +180 days
- iPad launch at +180 days
- Free Update 1: "The Hidden Cove" (new sub-isle + 6 creatures)
- Paid DLC 1: "The Seventh Isle" ($7.99, new full isle + 10 creatures + 6 lanterns)

## Risk register

| Risk | Mitigation |
|---|---|
| **Painterly shader perf fails at Month 3** | Fallback to Unity built-in URP stylized + post-processing. Visual lane shifts from Sable-like to Wind-Waker-like. |
| Single environment artist scope creep | Lock 6 isles + 36 lanterns + Atelier + Skiff cabin in contract |
| Composer delivery delays | Royalty-free fallback OST queued; specifically buy Phase 1 fallback in Month 1 |
| Eastshade 2 / A Short Hike 2 announcement | Monitor monthly; can shift launch ±60 days |
| Wishlist below 8,000 at Phase 5 end | Marketing escalation: paid X ads + publisher pitch acceleration (Annapurna scout list) |
| Photo system feels gimmicky in playtests | Phase 5 closed beta is the rebalance gate; cut weakest 20% of photo-quality rules |

## Budget breakdown

| Item | Cost |
|---|---|
| Lead designer/programmer (24 mo FT) | $96,000 |
| Technical artist (12 mo FT) | $54,000 |
| Environment artist (18 mo FT) | $72,000 |
| Creature artist + animator (15 mo FT) | $60,000 |
| Writer / narrative designer (18 mo PT) | $36,000 |
| Sound designer (8 mo PT) | $24,000 |
| QA (3 mo FT) | $12,000 |
| **Subtotal team** | **$354,000** |
| Commissioned painterly shader | $2,500 |
| Commissioned OST (10 tracks) | $3,000 |
| Field-recording ambience + creature calls | $1,500 |
| Voice acting (optional, 12 actors light) | $1,000 |
| Steam capsule + key art | $1,500 |
| **Subtotal commissions** | **$9,500** |
| Marketing (Next Fest, ads) | $4,000 |
| Console SDK / cert | $4,000 |
| Contingency 10% | $36,000 |
| **Total** | **~$408,000** |

At the upper edge of the $200–350k envelope. To stay within budget: trim PT durations or extend writer/sound designer to commission-only basis. Honest range: **$200–410k**.
