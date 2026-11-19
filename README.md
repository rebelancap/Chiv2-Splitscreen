# Chivalry 2 Splitscreen

![Four-player splitscreen](docs/screenshot.jpg)

Local splitscreen for Chivalry 2: **2 to 4 players on one PC and one screen**, each with their own view, HUD, scoreboard and loadout menu.

A Blueprint mod for the [Unchained](https://github.com/Chiv2-Community/UnchainedLauncher) mod framework. You install one `.pak` file and nothing else.

## Features

- 2, 3 or 4 local players in offline matches, with bots if you want them
- Each player has their own HUD, crosshair, scoreboard, loadout menu and first/third-person view
- Full gamepad controls and rumble for every player
- Optional keyboard and mouse for player 1
- Player count and input mode are remembered between sessions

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
3. Click the skull next to **Splitscreen** in the mod list. It changes from blue to a **gold skull with crossed weapons**, which means the mod is on.
4. Press **Play Offline**. The extra players join when the match loads.

The mod starts with 2 players on gamepads.

## Options

Type options into the **Options** box on the Play Offline screen, after everything else is set (changing the map, mode, bots or mods rewrites the box). Separate options with `?`.

| Option | What it does |
|---|---|
| `ssplayers=3` | Number of players, 2 to 4 |
| `sskbm=1` | Player 1 uses keyboard and mouse, and gamepads start at player 2. `sskbm=0` turns it off |

Examples:

```
ssplayers=3
ssplayers=4?sskbm=1
ssplayers=4?sskbm=0?NumBots=12
```

`ssplayers` and `sskbm` are remembered. Type them again only when you want to change them.

## Controls

Every player uses the normal Chivalry 2 gamepad controls. The mod changes the left stick click (L3):

| Gamepad | Action |
|---|---|
| L3 (tap) | Throw your weapon. LB + RB still throws too |
| L3 (hold after a throw) | The camera follows the thrown weapon until you let go |

These replace Alternate Attack (hold) on L3.

START opens your own loadout menu in your part of the screen.

In the loadout menu:

| Gamepad | Action |
|---|---|
| D-pad or left stick | Move the selection (moving onto an item picks it) |
| LB / RB | Previous / next class |
| RT | Switch team (team modes only) |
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
| Enter | Close the menu |
| Escape | Close the menu and open the pause menu |

## Known limitations

- Offline play only, and at most 4 players (an engine limit).
- A dead player gets a free camera until they respawn. They cannot follow another player.
- Look speed and aim assist for players 2 to 4 follow whichever device was used last.
- Rumble needs gamepads that pass XInput vibration.

In keyboard and mouse mode:

- Player 1 has no rumble, and no mouse support in the loadout menu.
- Player 1's button prompts show gamepad icons while player 2 is using a gamepad.
- In player 2's menu, a grey focus frame can sit on a different tile than the gold one while player 1 presses W A S D.
- Arrow keys do not reach player 1's menu while player 2's menu is open. W A S D does.
- The mod removes the keyboard Tab, M and L bindings while this mode is on, and restores them the next time you play in gamepad mode.

## Troubleshooting

- **Only one player appears.** Check that the Splitscreen skull is gold, and that the gamepads are connected before the match loads.
- **The wrong number of players appears.** The mod remembers the last `ssplayers` value. Type the one you want.
- **A gamepad controls the wrong player.** With `sskbm=1` the first gamepad belongs to player 2. Type `sskbm=0` to go back.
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
