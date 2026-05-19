# Progression & Unlocks

Overview
- The project includes a profile/progression system with currency (BirdCoin), packs, rarity-based rewards, match history, and save persistence.

Key components in code
- `BirdCoinLedger`: tracks currency.
- `PackReward` / `ShopRarity`: defines pack reward types and rarities.
- `BirdGame3ProfileProgressState`, `GameSaveRepository`, `BirdGame3ProgressionService`: saving and applying progression.

Earning & spending
- Earn BirdCoin through matches, progression, or campaign rewards.
- Spend BirdCoin in the shop for packs and cosmetic items.
- Packs resolve into `PackReward` entries with `ShopRarity` levels.

Notes
- Progress is saved per-profile using the GameSaveRepository; multiple local profiles supported via UI.
- For bug reports about missing unlocks, include your profile save file and a reproducible sequence.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)