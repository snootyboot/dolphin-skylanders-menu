# Dolphin 2609b + Skylanders Quick Menu

Personal build of [Dolphin](https://github.com/dolphin-emu/dolphin) 2609b with an in-game,
controller-driven menu for swapping Skylanders on the emulated Portal of Power.

- `skylanders-quick-menu.patch` — the source changes (applied on top of tag `2609b`).
- `.github/workflows/build.yml` — on every push to `main`, builds Windows x64
  (`Dolphin-2609b-SkylandersMenu.zip`) and a Steam Deck / Linux Flatpak
  (`Dolphin-2609b-SkylandersMenu-SteamDeck.flatpak`, app ID `io.github.snootyboot.DolphinSkylanders`,
  manifest in `flatpak/`) and publishes both in a Release.

## Controls (DualSense, player 1 / `SDL/0`)

| Button | Action |
|---|---|
| PS | Open / close the menu |
| D-pad or left stick | Move around the grid (hold to scroll) |
| L1 / R1 | Change slot: Slot 1, Slot 2, Slot 3 (Items) |
| Cross | Place the highlighted figure on the selected slot |
| Triangle | Remove the figure from the selected slot |
| Circle | Close |

The menu is drawn in a Skylanders style (gold-framed panel, spinning portal showing the selected
slot's figure, element-coloured cards that lift and shine when highlighted) with small synthesised
sounds for moving, changing slot, placing, removing, opening and closing. The sounds follow
Dolphin's volume and mute settings. After placing or removing, a pop-up confirms it over the game.

Slots 1 and 2 list characters: a **Recent** row first (the newest figure of each element), then
one group per element. Slot 3 lists magic items and adventure packs, then sidekicks (and traps, if
you have Trap Team files).

Every Spyro's Adventure figure is listed. Figures marked **NEW** have no file yet; one is created
in your Skylanders folder (`%AppData%\Dolphin Emulator\Skylanders`) the first time you place it.
Placing a figure that's already in another slot moves it over.

**Portraits:** put `Portraits\<Name>.png` (transparent background) in the Skylanders folder and
it's drawn over the figure's element colour. Figures without one show their initials.
Recently used figures are remembered in `QuickMenuRecent.txt` in the same folder.

The game keeps running behind the menu but ignores controller input until it closes.

The buttons are rebindable under **Options → Hotkey Settings → USB Emulation Devices**.
Requires **Tools → Emulated Skylanders Portal → Emulate Skylander Portal** to be on.

Fonts: Lilita One and Nunito (SIL Open Font License, see `fonts/`), copied into `Sys\Resources`.

Dolphin is licensed under GPLv2+; this patch is too.
