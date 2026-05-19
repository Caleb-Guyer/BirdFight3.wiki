# Skins — Complete Reference

This page documents the game's cosmetic skins, their internal keys/flags, and where they are typically unlocked or used. Skin boolean flags, unlock state, and networking flags are derived from the game source (profile progress state, profile controller, LAN state, and UI helpers).

Source files referenced by this page:
- Profile save flags and skin unlock fields: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressState.java
- Unlock wiring (episode/classic/finale rewards): src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java
- LAN state skin flags: src/main/java/com/example/birdgame3/LanBirdState.java
- Classic/skin-queue code: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java
- Where the UI uses skins in towers / previews: src/main/java/com/example/birdgame3/TowerDefenseMode.java

Important conventions
- Internal pref keys frequently prefix with "skin_" (e.g., `skin_mint_penguin`) and are saved to the profile preferences.
- Classic skins are referenced by data keys of the form `CLASSIC_SKIN_<BIRD>` (e.g., `CLASSIC_SKIN_PIGEON`).
- Many skins are cosmetic only and do not change numeric stats; they alter portrait art, color theme, visual effects, or special particle variations.
- Some skins are granted by completing Classic runs, story episodes, finale rewards, or special adventure chapter rewards. Others may be distributed via shop/packs or event unlocks.

---

## Global mapping (networked flags)
When the game transmits state over LAN or companion feed it uses per-bird boolean flags. These are useful to identify which skin variants are active on a connected client:
- isCitySkin
- isNoirSkin
- isFreemanSkin
- isClassicSkin
- isNovaSkin
- isDuneSkin
- isMintSkin
- isCircuitSkin
- isPrismSkin
- isAuroraSkin
- isBeaconSkin
- isStormSkin
- isSunflareSkin
- isLoreAccurateHummingbirdSkin
- isGlacierSkin
- isTideSkin
- isNullRockSkin
- isEclipseSkin
- isUmbraSkin
- isResonanceSkin
- isIroncladSkin
- isSunforgeSkin
- isPhotoEagleSkin
- isPhotoTurkeySkin
- isMirageSkin
- isVoidHeraldSkin

These flags are listed in the LAN snapshot code and are how the companion/LAN view shows player skins.

---

## Skin list (key, display hint, pref key / internal flag, typical unlock source, notes)

- City Pigeon  
  - Internal flags / pref keys: `skin_citypigeon` (profile flag)  
  - Typical unlock: Pack/shop/classic or special reward (stored in profile)  
  - Notes: Alternate pigeon portrait / city-themed outfit.

- Noir Pigeon (NOIR_PIGEON)  
  - Pref key: `skin_noirpigeon`  
  - Typical unlock: Classic completion of Pigeon or Pigeon episode completion; also set by classic-reward paths in the profile controller.  
  - Notes: Noir palette and alternate portrait; also special profile reconciliation logic sets this on episode/classic completion.

- Freeman Pigeon  
  - Pref key: `skin_freeman_pigeon`  
  - Typical unlock: Profile flag — adventure/pack/achievement reward.

- Beacon Pigeon  
  - Pref key: `skin_beacon_pigeon`  
  - Typical unlock: Adventure-chapter / story reward (profile controller can call `unlockBeaconPigeon()`).

- Storm Pigeon  
  - Pref key: `skin_storm_pigeon`  
  - Typical unlock: Event or special reward (profile flag).

- Eagle (Sky / Photo variants)  
  - Pref key: `skin_eagle` (general eagle skin unlock), `isPhotoEagleSkin` used in state for a photo/easter variant  
  - Typical unlock: Classic run / episode rewards; eagle skin is toggled by profile flows (pelican episode completion sets eagle skin unlocked).  
  - Notes: `SKY_KING_EAGLE` is a special classic skin key used by the profile progress controller.

- Nova Phoenix  
  - Pref key: `skin_nova_phoenix`  
  - Typical unlock: Profile reward (classic/packs/episode).

- Dune Falcon  
  - Pref key: `skin_dune_falcon`  
  - Typical unlock: Profile reward (adventure/pack).

- Mint Penguin  
  - Pref key: `skin_mint_penguin`  
  - Typical unlock: Profile reward; alternative penguin palette.

- Circuit Titmouse  
  - Pref key: `skin_circuit_titmouse`  
  - Typical unlock: Profile flag — cosmetic variant inspired by circuit / techno theme.

- Prism Razorbill  
  - Pref key: `skin_prism_razorbill`  
  - Typical unlock: Profile reward / pack.

- Aurora Pelican  
  - Pref key: `skin_aurora_pelican`  
  - Typical unlock: Profile reward.

- Ironclad Pelican  
  - Pref key: `skin_ironclad_pelican`  
  - Typical unlock: Tempest finale reward (the profile controller calls `unlockIroncladPelicanReward(true)` when `tempestFinaleCompleted` is true).  
  - Notes: Heavy / armored pelican cosmetic (also used as special reward wiring in progression code).

- Sunflare Hummingbird  
  - Pref key: `skin_sunflare_hummingbird`  
  - Typical unlock: Profile reward.

- Lore-Accurate Hummingbird  
  - Pref key: `skin_lore_accurate_hummingbird`  
  - Typical unlock: Profile reward / achievement path.

- Glacier Shoebill  
  - Pref key: `skin_glacier_shoebill`  
  - Typical unlock: Profile reward / pack.

- Tide Vulture  
  - Pref key: `skin_tide_vulture`  
  - Typical unlock: Profile reward / pack.

- Null Rock Vulture (NULL_ROCK_VULTURE)  
  - Pref key: `skin_null_rock_vulture`  
  - Typical unlock: United Finale reward — the profile controller calls `unlockNullRockVultureReward(false)` when the united finale is completed.  
  - Notes: Special boss/finale variant (treated as a notable unlock in the progression controller).

- Eclipse Mockingbird  
  - Pref key: `skin_eclipse_mockingbird`  
  - Typical unlock: Profile reward / event.

- Umbra Bat  
  - Pref key: `skin_umbra_bat`  
  - Typical unlock: Classic/path reward.

- Resonance Bat  
  - Pref key: `skin_resonance_bat`  
  - Typical unlock: Tower/upgrade-driven appearances and profile flags (the tower UI can set resonance/umbra appearance depending on upgrade paths).

- Sunforge Rooster  
  - Pref key: `skin_sunforge_rooster`  
  - Typical unlock: Profile reward / pack.

- Mirage Roadrunner  
  - Pref key: `skin_mirage_roadrunner`  
  - Typical unlock: Profile reward.

- Void Herald Raven  
  - Pref key: `skin_void_herald_raven`  
  - Typical unlock: Profile reward.

- Photo / Stock variants (photo eagle / photo turkey)  
  - Network flags: `isPhotoEagleSkin`, `isPhotoTurkeySkin`  
  - Typical unlock: special cosmetic or pack; used as alternate portrait flags.

- Classic skins (one per bird)  
  - Internal data key pattern: `CLASSIC_SKIN_<BIRD>` (generated by code via `classicSkinDataKey(type)`)  
  - Typical unlock: Completing Classic mode with that bird will unlock its classic skin; the profile controller queues skin unlock cards after classic runs and toggles `setClassicSkinUnlocked(type, true)`.

- Beacon / Storm / Other map-themed skins  
  - Pref keys: several pigeon / beacon flags already listed (e.g., `skin_beacon_pigeon`, `skin_storm_pigeon`)  
  - Typical unlock: Adventure chapter or map-specific rewards; some skins are tied to completing map/episode flows.

---

## How skins are unlocked (summary)
- Classic completion: Many birds get a "classic" skin when you complete Classic mode for that bird. The code uses `unlockClassicReward(type)` and `classicSkinDataKey(type)` to queue and set the unlock.
- Episode completion: Specific bird episodes unlock special skins (e.g., pigeon episode → Noir/Noir-like logic; pelican episode can unlock eagle/bat skin propagation).
- Finale / adventure rewards: United Finale and Tempest Finale call specific unlock functions (e.g., `unlockNullRockVultureReward`, `unlockIroncladPelicanReward`).
- Packs / Shop / Achievements: Some skins appear as pack/shop rewards or achievement claim results — check the shop/progression code if you distribute skins via packs.
- Event or developer flags: There are developer flags in the profile state that can set infinite coins or developer unlocks that may grant or bypass skin gating for testing.

---

## Where to look in the source
- skin/pref flags (read/save): src/main/java/com/example/birdgame3/BirdGame3ProfileProgressState.java  
- unlock application & reward queueing: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java  
- LAN/companion skin flags used for network sync: src/main/java/com/example/birdgame3/LanBirdState.java  
- Where classic skin keys are computed / queued: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java (method `classicSkinDataKey`)  
- Tower/tower-sprite skin toggles: src/main/java/com/example/birdgame3/TowerDefenseMode.java (skin flags for tower sprites)

---

## Notes & maintenance
- This page lists all skin flags and likely unlock paths visible in the codebase. If you add new skins or change unlock logic, update:
  - the profile save flags (to persist unlocks),
  - the profile controller (to queue/unlock),
  - the LAN/LanBirdState flags (if you need a new networked display flag),
  - this wiki page.
- If a skin is added only as a data asset (art only), the unlock persistence must still be wired in `BirdGame3ProfileProgressState` and `BirdGame3ProfileProgressController` to survive reboots and to be visible to other players.

---