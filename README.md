# LEONIDA TCG

![LEONIDA TCG](images/banner.jpg)

**A trading card mod (Working with VISE)**

Tired of hunting collectible cards all over Leonida? LEONIDA TCG turns card collecting into a real trading card game.

## 🎬 Official Trailer

https://github.com/user-attachments/assets/e10844ea-7508-4db5-9171-10ce8d5d34a7

## 🆕 Version 1.2.1

- **WhatNut controller fix**: buttons and tabs now work for players whose controller was ignored or opened another app.
- **WhatNut flickering fix**: the phone's home screen no longer flashes over the app.

## Version 1.2

![Update 1.2: the WhatNut app](images/update-1.2.jpg)

https://github.com/user-attachments/assets/64446c0b-c7de-40bc-855e-8deeda714eff

- **WhatNut, a card trading app on your in-game phone**: daily prices, live auctions, buyers and market news.
- **Over 3 times less disk space**: about 160 MB once installed instead of 520 MB, with the same image quality.
- **5 boosters a day**: pawn shops now sell up to 5 boosters per in-game day.

## Version 1.1

![Update 1.1: 66 new cards](images/update-1.1.jpg)

- **66 new cards in 6 new sets**: *B&W Wasted*, *A Better Paradise*, *Leonida Unfiltered*, *Urban Legends*, *Midnight Motors* and *Consume!*
- **Over 3 times smaller download**: images are unpacked automatically on first launch.
- **Works with frame generation** (use borderless windowed mode).
- **Smoother start**: no more freezes, stutters or card notifications when a game loads.

## Features

- **Booster packs at pawn shops**: lock on to the clerk and buy a pack for $20 (up to 5 per in-game day).
- **Pack opening**: tear it open with its own animation and music, then flip your 5 cards one by one.
- **556 cards across 25 sets**. Some are rarer than others... good luck.
- **Your own binder**: browse your collection set by set and see what you're still missing.
- **Sell your cards** at any pawn shop, or from your phone with **WhatNut**: market price, live auctions or daily buyers. The money goes to BuckMe.
- **In-game collection**: every card you pull is also added to your safehouse collection.
- **4 languages**: English, French, Spanish and Italian, following your game language.

## Drop rates

Each pack holds 5 cards, and the 5th card is at least Bronze.

| Rarity | Cards 1–4 | Card 5 |
|---|---|---|
| Standard | 55% | — |
| Color | 33% | — |
| Bronze | 8% | 60% |
| Silver | 3% | 30% |
| Gold | 1% | 10% |

Any card can also be replaced by one from a special set:

| Special set | Chance |
|---|---|
| Uncommon (the 5 other new sets) | about 1 pack in 3 |
| B&W Wasted | about 1 pack in 8 |
| Leonida Legendary | even rarer... |

## Requirements

- **Compatible with VISE 0.6.0 and newer** (with vise-luau, vise-mnk and the `scripts\lib` library shipped with VISE)
- **Recommended: VISE 0.9.0 or newer**

## Installation

1. Close the game.
2. Download the latest release and extract it **into your VISE folder** (the one holding `plugins` and `scripts`), merging folders. You should end up with:
   ```
   plugins\tcg-cards.asi, tcg-market.asi
   scripts\tcg.luau, tcg_art.luau, tcg_coll.luau, tcg_lab.luau, tcg_market.luau, tcg_tool.luau
   scripts\lib\tcg_*.luau
   scripts\tcg\, scripts\tcg_market\   (images and sounds)
   ```
3. Start the game. The first launch takes a little longer while the images are unpacked. After a few minutes, a tip tells you that card boosters are now sold at pawn shops.

**Updating from an older version?** Follow the same steps and replace the files when asked. Your cards and boosters are kept.

## Controls

| Action | Controller | Keyboard |
|---|---|---|
| Buy a pack (at a pawn shop clerk) | LT on the clerk, then X | Right mouse on the clerk, then X |
| Open a pack / the binder | "LEONIDA TCG Booster" / "LEONIDA TCG Binder" in the weapon wheel (tools slot) | same |
| Pack: tear open, flip cards | A | Enter |
| Pack: show all cards | Y | Space |
| Pack: close | A or B | Enter or Esc |
| Binder: change set | LB / RB | Q / E |
| Binder: change page | Left / Right | Left / Right |
| Binder: close | B | Esc |
| WhatNut: open | WhatNut icon on the in-game phone | same |
| WhatNut: move, select, back | D-pad, A, B | Arrows, Enter, Esc |
| WhatNut: change tab | LB / RB | Q / E |

## Version safety

The plugin checks the game code itself at startup, so any launcher works as long as the game files are the same. On a different game build, it touches nothing in game memory and the mod runs in a safe reduced mode (mod packs and binder only: F3 buy, F4 open a pack, F5 binder, or LB + down / up / left on the controller).

## Uninstall

Delete `plugins\tcg-cards.asi`, `plugins\tcg-market.asi`, `scripts\tcg*.luau`, `scripts\lib\tcg_*.luau`, and the `scripts\tcg` and `scripts\tcg_market` folders.

---

Everything here is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/neuralagent001) ☕

*Unofficial fan mod.*
