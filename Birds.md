# Birds — Full Reference

This page documents every bird entry shown in the game's Bird Book, with flavor text, origin-map guidance, and notable skins/unlock flags. All descriptions and origin references are the canonical text used by the game UI.

Source references:
- BirdBook UI support and flavor text: src/main/java/com/example/birdgame3/BirdBookUiSupport.java
- Profile/unlock flags and skin keys: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressState.java
- Progression/unlock behavior: src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java

---

## How to read this page
- Flavor text = the short description shown in the in-game Bird Book.
- Origin Map = the map type the Bird Book uses as that bird's visual origin/theme (useful for portrait/backdrop selection).
- Playstyle = concise gameplay role inferred from the description and in-game behavior.
- Exact numeric stats (Power / Speed / Jump / Lift) are displayed by the game Bird Book and derived from the BirdType values; see the game UI for those precise numbers.

---

## Bird entries

### Pigeon
Flavor text: "Rooftop regular who knows every shortcut and every rumor. Never looks lost, even when the sky is falling."  
Origin Map: City  
Playstyle: Versatile, safe pick with solid stage control and positioning. Good for learning movement and confirms.

### Eagle
Flavor text: "Born to patrol the highest drafts and punish anyone below. Majestic until the dive starts, then it is all violence."  
Origin Map: Skycliffs  
Playstyle: Dive/kill-focused. Strong vertical options and punishes from above.

### Falcon
Flavor text: "Precision hunter with a chip on its shoulder. It loves the cleanest hit and the loudest crowd reaction."  
Origin Map: Skycliffs  
Playstyle: High-precision hit-and-run attacker; rewards accuracy and spacing.

### Phoenix
Flavor text: "Flies like a blaze and lands like a firework. Somehow always returns, as if it is insulting the concept of defeat."  
Origin Map: Cave  
Playstyle: Aggressive aerial control with comeback/theme mechanics.

### Hummingbird
Flavor text: "A blur with a sweet tooth and a short temper. Will duel you for a drop of nectar and win smiling."  
Origin Map: Vibrant Jungle  
Playstyle: Extremely fast, short-range skirmisher; excels at quick in-and-out trades.

### Turkey
Flavor text: "Big steps, bigger thumps. Treats the ground like an instrument and keeps the rhythm with shockwaves."  
Origin Map: Forest (default)  
Playstyle: Ground-centered heavyweight with powerful ground-breaking moves and special recovery interactions.

### Rooster
Flavor text: "Morning alarm with a battle plan. He commands a rotating brood of chicks, throws them into fights, launches off them, and recalls the whole flock on demand."  
Origin Map: Forest (default)  
Playstyle: Companion/summon mechanics; swarm control and creative combo setups.

### Roadrunner
Flavor text: "A desert menace built around momentum. He charges blitzes, ricochets through lanes, rides dust devils upward, and paints fake roads that turn enemy movement against them."  
Origin Map: Desert  
Playstyle: Momentum and dash-based play; excels at high-speed lane control and movement pressure.

### Penguin
Flavor text: "Charges belly slides, shoves icebergs, rockets upward, and builds snow forts. Cool, calm, and stubborn as a glacier."  
Origin Map: Frostbite Fjord  
Playstyle: Slide/charge specialist with environmental interactions and defensive play.

### Shoebill
Flavor text: "Stares too long, then decides. It dazes back-turned targets directly in front of its bill, winds up crushing bill thrusts, rides marsh reeds upward, and holds a stone-still statue counter."  
Origin Map: Forest (default)  
Playstyle: Strong frontal punishes and timing-based counters; rewards positioning.

### Mockingbird
Flavor text: "Old friend of Caleb Bossk and owner of the Charles Lounge. Passed the Bossk Test to become a Bosskhead, then turned every fight into his stage."  
Origin Map: City  
Playstyle: Trickster and utility; stage-control and disruption with flavor interactions.

### Razorbill
Flavor text: "Cut-clean wings and sharper intent. Prefers clean lines, clean hits, and no wasted motion."  
Origin Map: Skycliffs  
Playstyle: Precision/efficiency focused; fast, deliberate punishes.

### Grinchhawk
Flavor text: "Holiday menace with a grudge. Snatches hearts up close, rides a runaway sleigh, blasts upward with chimney flaps, and leaves fake presents where enemies least want them."  
Origin Map: Forest (seasonal/novelty)  
Playstyle: Close-range disruptor with hazard/novelty tools.

### Vulture
Flavor text: "Patient and dangerous, Vulture circles until the moment is right. 'You are lucky to be on my side. My crows could end you in seconds,' he warns."  
Origin Map: Cave  
Playstyle: Zoning, summons, and baiting; strong in controlling space and using minions.

### OpiumBird
Flavor text: "Drifts in a haze and leaves trouble behind. Calm, then suddenly cruel when the cloud rolls in."  
Origin Map: Cave  
Playstyle: Area-denial, caster-style effects and cloud mechanics.

### Heisenbird
Flavor text: "Blue-hatted and bald, Heisenbird cooks sky-blue crystals in a hidden roost. The coop whispers 'say my name' when he lands, and he is the one who pecks."  
Origin Map: Cave  
Playstyle: Resource-driven specialist with unique mechanic interactions.

### Titmouse
Flavor text: "Tiny rocket with a fearless heart. Loves speed, hates standing still, and dares you to keep up."  
Origin Map: Vibrant Jungle  
Playstyle: High mobility, speed-oriented glass cannon.

### Bat
Flavor text: "Night specialist who hears everything and hides in the shadows. It knows the cave better than the cave knows itself."  
Origin Map: Cave  
Playstyle: Stealth/ambush theme, sonic attacks and utility in darkness-themed encounters.

### Pelican
Flavor text: "Iron beak, iron will. Stores cargo in his pouch, trades mobility for weight, and hits like a loaded ship."  
Origin Map: Dock  
Playstyle: Heavy hitter with cargo/storage mechanics; weight-for-power tradeoffs.

### Raven
Flavor text: "A shadow on the skyline with a talent for misdirection. It appears, it hits, and then it is already gone."  
Origin Map: City  
Playstyle: Misdirection and hit-and-run; excels at surprise and repositioning.

---

## Known skins and internal unlock flags
The game stores many skin/unlock flags in profile progress. Common skin/unlock keys visible in the codebase include (internal flag names shown in the profile state):

- noirPigeon / NOIR_PIGEON (Noir Pigeon)
- eagleSkinUnlocked / SKY_KING_EAGLE (Eagle skin variants)
- novaPhoenixUnlocked
- duneFalconUnlocked
- mintPenguinUnlocked
- circuitTitmouseUnlocked
- prismRazorbillUnlocked
- auroraPelicanUnlocked
- ironcladPelicanUnlocked
- sunflareHummingbirdUnlocked
- loreAccurateHummingbirdUnlocked
- glacierShoebillUnlocked
- tideVultureUnlocked
- nullRockVultureUnlocked (Null Rock Vulture / special variant)
- eclipseMockingbirdUnlocked
- umbraBatUnlocked
- resonanceBatUnlocked
- sunforgeRoosterUnlocked
- mirageRoadrunnerUnlocked
- voidHeraldRavenUnlocked

These flags are used at runtime to show alternate Bird Book entries and to gate certain unlock rewards. The profile controller and progression service will toggle many of them when episodes or finale conditions are completed.

---

## Viewing exact numeric stats
The Bird Book UI displays a concise stats line for each bird in the format:
`Power: <power> | Speed: <speed> | Jump: <jumpHeight> | Lift: <flyUpForce>`

For the authoritative numeric values, view the Bird Book entry in-game or inspect the BirdType definitions in the source (the UI constructs the display from the BirdType values).

Source links (clickable)
- BirdBook UI / flavor text: https://github.com/Caleb-Guyer/BirdFight3/blob/master/src/main/java/com/example/birdgame3/BirdBookUiSupport.java
- Profile & skin flags: https://github.com/Caleb-Guyer/BirdFight3/blob/master/src/main/java/com/example/birdgame3/BirdGame3ProfileProgressState.java
- Profile progress controller (unlock wiring): https://github.com/Caleb-Guyer/BirdFight3/blob/master/src/main/java/com/example/birdgame3/BirdGame3ProfileProgressController.java

---

## Notes for modders and contributors
- The Bird Book entries are the canonical user-facing descriptions; if you add or change birds in code, update the BirdBookUiSupport switch mappings accordingly.
- Skins and unlock flags should be added in the profile progress structures and reconciled in the profile progress controller so they persist correctly.
- If you need a table export of BirdType numeric values (Power/Speed/Jump/Lift) for the wiki, include the BirdType enum here and the game will present exact values automatically when the source is updated.

---