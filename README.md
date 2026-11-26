# Chivalry 2 Splitscreen

![Four-player splitscreen](docs/screenshot.jpg)

Local splitscreen for Chivalry 2: **2 to 4 players on one PC and one screen**, each with their own view, HUD, scoreboard and loadout menu.

A Blueprint mod for the [Unchained](https://github.com/Chiv2-Community/UnchainedLauncher) mod framework. You install one `.pak` file and nothing else.

## Features

- 2, 3 or 4 local players in offline matches, with bots if you want them
- Each player has their own HUD, crosshair, scoreboard, loadout menu and first/third-person view
- Full gamepad controls and rumble for every player
- An options page in each player's loadout menu: look speed, inverted look, field of view and rumble per player
- Top/bottom or side-by-side screen split for 2 players
- Bots from the options page: change the number during a match, put all bots on the other team, pick the next game mode
- Optional keyboard and mouse for player 1
- Every setting is remembered between sessions

## Requirements

- Chivalry 2 on PC (tested on the Epic Games Store and Steam versions)
- [Unchained Launcher](https://github.com/Chiv2-Community/UnchainedLauncher/releases) v1.0.2 or newer, with Unchained-Mods v0.2.2 or newer
- One XInput gamepad per player (one fewer if player 1 uses keyboard and mouse)

## Install

**Unchained Launcher:** find **Splitscreen** in the launcher's mod list and install it.

**By hand:** download `Splitscreen.pak` from the [latest release](https://github.com/rebelancap/Chiv2-Splitscreen/releases/latest) and put it in the game's `TBL\Content\Paks\` folder, next to `pakchunk0-WindowsNoEditor.pak` (not in a subfolder).

## Play

1. Start Chivalry 2 through the Unchained Launcher and choose **Launch Unchained**.
2. In the main menu, open **Play Offline** and pick the map, game mode and bots.
3. Click **Splitscreen** in the mod list. A **gold highlight** means the mod is on.
4. Start the match. The extra players join when it loads.

The mod starts with 2 players on gamepads. To change that, use the options page in the game (see [Options page](#options-page)) or type an option before you start (see [Typed options](#typed-options)).

## Options page

Every player has an options page. Open your loadout menu with START, then press **View** (the button with two squares) for **OPTIONS**.

| Row | Who | What it does |
|---|---|---|
| Look speed | every player | Gamepad look speed, 25 to 300 % |
| Invert look (Y) | every player | Inverts looking up and down |
| Field of view | every player | `GAME` (the game's own setting) or 80 to 120. The game caps third person at 100 |
| Rumble | every player | Gamepad rumble on or off |
| Players | player 1 | 2, 3 or 4 players, from the next match |
| Split | player 1 | Top/bottom or side by side. Changes at once; 2 players only |
| Player 1 | player 1 | `GAMEPAD` or `KBM` (keyboard and mouse), from the next match |
| L3 | player 1 | `THROW + FOLLOW` (the mod's left stick click, see [Controls](#controls)) or `ALT ATTACK` (the game's own: hold L3 while attacking). For all players |
| Bots | player 1 | `AUTO` (the number set in the Unchained menu) or 0 to 64. Changes during the match; hold left or right to scroll fast |
| Enhanced playerbots | player 1 | Bots with player-style outfits and voices |
| Bot team | player 1 | `MIXED` (even teams) or `VS US` (all bots against the splitscreen players). Team modes only |
| Next mode | player 1 | Game mode of the next map: `SAME`, TO, TDM, FFA, LTS, ARENA or BRAWL |
| Next match | player 1 | Hold A to end the match and load the next map |

D-pad or left stick up and down picks a row, left and right changes it, B or View goes back. Changes are saved as you make them.

## Typed options

You can also set the main options before a match. On the Play Offline screen click **Edit options**, type one option per line, then click **Save preset**. Saving is needed even for the **Temporary** preset.

| Option | What it does |
|---|---|
| `ssplayers=3` | Number of players, 2 to 4 |
| `sskbm=1` | Player 1 uses keyboard and mouse, and gamepads start at player 2. `sskbm=0` turns it off |
| `sssplit=1` | Side-by-side split for 2 players. `sssplit=0` is top/bottom |
| `ssl3=0` | L3 is the game's own Alternate Attack for all players. `ssl3=1` is throw and follow |

Example:

```
ssplayers=4
sskbm=1
```

Splitscreen remembers its options, whatever the preset is called. An option stays in effect until you change it, here or on the options page.

On older Unchained-Mods versions with a single **Options** box, type the options there, separated by `?` (`ssplayers=4?sskbm=1`).

## Controls

Every player uses the normal Chivalry 2 gamepad controls. The mod changes the left stick click (L3):

| Gamepad | Action |
|---|---|
| L3 (tap) | Throw your weapon. LB + RB still throws too |
| L3 (hold after a throw) | The camera follows the thrown weapon until you let go |

These replace Alternate Attack (hold L3 while attacking). Player 1 can switch L3 back to Alternate Attack for everyone on the options page.

START opens your own loadout menu in your part of the screen.

In the loadout menu:

| Gamepad | Action |
|---|---|
| D-pad or left stick | Move the selection (moving onto an item picks it) |
| LB / RB | Previous / next class |
| Y | Random class and weapons |
| RT | Switch team (team modes only) |
| View | Open the options page |
| B | Close the menu. For player 1 this also opens the pause menu |
| START | Close the menu |

### Keyboard and mouse (player 1, with `sskbm=1`)

| Key | Action |
|---|---|
| Tab (hold) | Player 1's scoreboard |
| P | Switch between first and third person |
| M or L | Open or close player 1's loadout menu |
| W A S D or arrow keys | Move the selection (moving onto an item picks it) |
| Comma `,` / Period `.` | Previous / next class |
| Slash `/` | Switch team (team modes only) |
| O | Open or close the options page (W / S pick a row, A / D change it, hold Enter for Next match) |
| Enter | Close the menu |
| Escape | Close the menu and open the pause menu |

## Known limitations

- Offline play only, and at most 4 players (an engine limit).
- Changing the bot team, lowering the bot count, or a player changing team with `MIXED` bots replaces all bots at once.
- With `VS US`, the game's team auto-balance is off for that match.
- A dead player gets a free camera until they respawn. They cannot follow another player.
- Gamepad aim assist does not work properly in splitscreen. The game measures it from the centre of the whole screen, not from each player's view.
- With side-by-side split on an ultrawide screen, the loadout menu fills only part of each view.
- Rumble needs gamepads that pass XInput vibration.

In keyboard and mouse mode:

- Player 1 has no rumble, and no mouse support in the loadout menu.
- Player 1's button prompts show gamepad icons while player 2 is using a gamepad.
- In player 2's menu, a grey focus frame can sit on a different tile than the gold one while player 1 presses W A S D.
- Arrow keys do not reach player 1's menu while player 2's menu is open. W A S D does.
- The mod removes the keyboard Tab, M and L bindings while this mode is on, and restores them the next time you play in gamepad mode.

## Troubleshooting

- **Only one player appears.** Check that Splitscreen has its gold highlight in the mod list, and that the gamepads are connected before the match loads.
- **The wrong number of players appears.** The mod remembers the last player count. Change it on player 1's options page, or type `ssplayers=` with the number you want.
- **A typed option did nothing.** Click **Save preset** after typing it, also for the Temporary preset.
- **A gamepad controls the wrong player.** In keyboard and mouse mode the first gamepad belongs to player 2. Set **Player 1** back to `GAMEPAD` on the options page, or type `sskbm=0`.
- **The mod does not load after a manual install.** The pak must be in `TBL\Content\Paks\` itself, and the game must be started through the Unchained Launcher.

## Bug reports and feature requests

Found a bug or want a feature? Please [open an issue](https://github.com/rebelancap/Chiv2-Splitscreen/issues). For bugs, say how many players you had, whether keyboard and mouse mode was on, and what happened.

## Building from source

This repository is the mod's source folder. Clone it into an [ArgonSDK](https://github.com/Chiv2-Community/ArgonSDK) project as `Content/Mods/AgMods/Splitscreen`, open the project in Unreal Engine 4.25, and cook and pack it with the SDK's Mod Packer. See [DEVELOPMENT.md](DEVELOPMENT.md) for how the mod is put together.

## Credits

- **Nihi** created the original Splitscreen mod.
- **rebelancap** develops and maintains this version.

Built with ArgonSDK for the [Chivalry 2 Unchained](https://github.com/Chiv2-Community) community. This is an unofficial mod, not affiliated with Torn Banner Studios.

## License

[MIT](LICENSE)
