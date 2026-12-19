LEONIDA TCG — trading card mod for GTA VI (VISE)
================================================

Buy booster packs at pawn shops, open them with an animation, and keep your cards
in a binder. 490 cards, 19 sets, including the "Leonida Legendary" edition
(10 cards). Texts in English, French, Spanish and Italian (follows the game
language).

REQUIREMENTS
------------
- GTA VI, game build 1.0.2.1.
- VISE Runner 0.6.0 (with the vise-luau and vise-mnk plugins, and the scripts\lib
  library shipped with VISE: game_ui, prompt_helpers).

INSTALLATION
------------
1. Close the game.
2. Extract the archive INTO your VISE folder (the one that holds the "plugins" and
   "scripts" folders), and accept merging the folders.
   You should end up with:
       plugins\tcg-cards.asi
       scripts\tcg.luau, tcg_art.luau, tcg_coll.luau, tcg_lab.luau, tcg_tool.luau
       scripts\lib\tcg_*.luau
       scripts\tcg\  (images and sounds)
3. Start the game. After a few minutes of play, a tip appears in the top-left
   corner: "You can now buy card boosters at pawn shops."

HOW TO PLAY
-----------
- Buy a booster pack ($20): at a pawn shop, lock on to the clerk (LT or right
  mouse button), then pick "BUY LEONIDA TCG BOOSTER ($20)" (X).
  Near a pawn shop with no clerk: F3, or LB + D-pad down on the controller.
- Open a pack / the binder: use the "LEONIDA TCG Booster" and "LEONIDA TCG Binder"
  tools in the weapon wheel (tools slot).
- In a pack: A (Enter) tears it open, then flips the cards one by one,
  Y (Space) shows them all at once, then A or B closes.
- In the binder: LB / RB (Q / E) changes set, left / right changes page,
  X (S) sells your duplicates (at a pawn shop), B (Esc) closes.
- The cards you pull are also added to the game's own collections (safehouse
  collection binder).

VERSION SAFETY
--------------
At startup, the plugin checks that the game code is the one it was written for
(15 checkpoints). The launcher you use does not matter: only the game files do.
If the code does not match (a different game build), the plugin touches nothing
in game memory and the mod switches to reduced mode: mod packs and binder only,
with F3 (buy), F4 (open a pack), F5 (binder), or LB + down / up / left on the
controller. The vise.log file says so ("version du jeu inconnue").

UNINSTALL
---------
Delete plugins\tcg-cards.asi, scripts\tcg*.luau, scripts\lib\tcg_*.luau and the
scripts\tcg folder.

MUSIC
-----
Music plays while you open packs (scripts\tcg\music\ folder):
    attente_x4.wav     loops until the pack is torn open
    dechirure_x2.wav   loops from the tear until the summary
    sortie.wav         plays once when you leave
To replace it, use your own WAV files (16-bit PCM) with the same names.

DISCLAIMER
----------
Unofficial fan mod, not affiliated with Rockstar Games or Take-Two Interactive.
Card artwork comes from the game and belongs to its owners.
