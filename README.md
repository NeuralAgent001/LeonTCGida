# LEONIDA TCG

![LEONIDA TCG](images/banner.jpg)

**A trading card mod for GTA VI (VISE)**

Tired of hunting collectible cards all over Leonida? LEONIDA TCG turns card collecting into a real trading card game, right inside GTA VI.

## Features

- **Booster packs at pawn shops**: lock on to the clerk and buy a pack for $20.
- **Pack opening**: tear it open with its own animation and music, then flip your 5 cards one by one.
- **490 cards across 19 sets**. Some are rarer than others... good luck.
- **Your own binder**: browse your collection set by set and see what you're still missing.
- **Sell your duplicates** at any pawn shop.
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

## Requirements

- GTA VI, game build **1.0.2.1**
- **VISE Runner 0.6.0** (with vise-luau, vise-mnk and the `scripts\lib` library shipped with VISE)

## Installation

1. Close the game.
2. Download the latest release and extract it **into your VISE folder** (the one holding `plugins` and `scripts`), merging folders. You should end up with:
   ```
   plugins\tcg-cards.asi
   scripts\tcg.luau, tcg_art.luau, tcg_coll.luau, tcg_lab.luau, tcg_tool.luau
   scripts\lib\tcg_*.luau
   scripts\tcg\        (images and sounds)
   ```
3. Start the game. After a few minutes, a tip tells you that card boosters are now sold at pawn shops.

## Controls

| Action | Controller | Keyboard |
|---|---|---|
| Buy a pack (at a pawn shop clerk) | LT on the clerk, then X | Right mouse on the clerk, then X |
| Buy a pack (near a pawn shop, no clerk) | LB + D-pad down | F3 |
| Open a pack / the binder | "LEONIDA TCG Booster" / "LEONIDA TCG Binder" in the weapon wheel (tools slot) | same |
| Pack: tear open, flip cards | A | Enter |
| Pack: show all cards | Y | Space |
| Pack: close | A or B | Enter or Esc |
| Binder: change set | LB / RB | Q / E |
| Binder: change page | Left / Right | Left / Right |
| Binder: sell duplicates (at a pawn shop) | X | S |
| Binder: close | B | Esc |

## Version safety

The plugin checks the game code itself at startup, so any launcher works as long as the game files are the same. On a different game build, it touches nothing in game memory and the mod runs in a safe reduced mode (mod packs and binder only: F3 buy, F4 open a pack, F5 binder, or LB + down / up / left on the controller).

## Uninstall

Delete `plugins\tcg-cards.asi`, `scripts\tcg*.luau`, `scripts\lib\tcg_*.luau` and the `scripts\tcg` folder.

---

*Unofficial fan mod. Not affiliated with Rockstar Games or Take-Two Interactive. Card artwork comes from the game and belongs to its owners.*
