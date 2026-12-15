# Chivalry 2 Splitscreen

![Four-player splitscreen](docs/screenshot.jpg)

Local splitscreen for Chivalry 2: **2 to 4 players on one PC and one screen**, each with their own view, HUD, scoreboard and loadout menu.

A Blueprint mod for the [Unchained](https://github.com/Chiv2-Community/UnchainedLauncher) mod framework. You install one `.pak` file and nothing else.

## Features

- 2, 3 or 4 local players in offline matches, with bots if you want them
- Each player has their own HUD, crosshair, scoreboard, loadout menu and first/third-person view
- Full gamepad controls and rumble for every player
- An options page in each player's loadout menu: look speed, inverted look, field of view, rumble and a handicap (health, one-hit, stamina, health regeneration) per player
- Match rules on player 1's options page, for everyone including bots: kills to win, last-one-standing rounds, match time, respawn time, game speed, gravity, one health for everyone, friendly fire, forced class or subclass, fists only, no ranged weapons, no throwing, no special items, infinite ammo
- The game's announcements and kill feed appear in every player's view
- Top/bottom or side-by-side screen split for 2 players
- Bots from the options page: change the number during a match, put all bots on the other team, pick the next game mode and map
- Optional keyboard and mouse for player 1
- Settings are remembered between sessions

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

Players 2 to 4 see the **PLAYER** tab. Player 1 also gets the tabs **MATCH**, **WEAPONS**, **BOTS** and **SESSION**; LB / RB switch tabs (shown left and right of the tab names).

**PLAYER** (every player sets their own values)

| Row | What it does |
|---|---|
| Look speed | Gamepad look speed, 25 to 300 % |
| Invert look (Y) | Inverts looking up and down |
| Field of view | `GAME` (the game's own setting) or 80 to 120. The game caps third person at 100 |
| Rumble | Gamepad rumble on or off |
| Health | Your maximum health, 25 to 200 % of your class's health, or `ONE HIT`: any weapon hit or arrow kills you (kicks and fists do normal damage). Locked while player 1 sets Everyone health |
| Stamina | Your maximum stamina, 50 to 200 % |
| Health regen | `OFF`: your health does not come back by itself (bandages still heal) |

**MATCH** (player 1; applies to every player, bots included)

| Row | What it does |
|---|---|
| Kills to win (all) | `GAME DEFAULT` or 3 to 50. In free-for-all the first player (or bot) to reach it wins |
| Rounds to win (FFA) | `OFF` or 1 to 10. Last one standing: whoever dies waits until one player is left. The round winner stays where they are, healed, with ammo and special item back; everyone else respawns. First to the number of round wins takes the match |
| Match time | Sets the time left to 1 to 60 minutes when player 1 closes the menu. TDM, FFA and Brawl |
| Respawn time | `GAME` or 1 to 20 s countdown. Default 3 s |
| Game speed | 50 to 300 %, once the match is playable (the intro runs normally) |
| Gravity | `NORMAL`, `LOW` (50 %) or `VERY LOW` (25 %). Also for thrown weapons and arrows. In low gravity there is no fall damage and nobody drops their weapon on a long fall |
| Friendly fire | `GAME` (25 %), `OFF` or `FULL` (100 %). Team modes only |
| Everyone health | `OWN` (each player's own Health row), or `ONE HIT` or 25 to 200 % for every player and bot. While set, each player's Health row shows this value and is locked |

**WEAPONS** (player 1; applies to every player, bots included)

| Row | What it does |
|---|---|
| Forced class | `ANY`, or only `ARCHER`, `VANGUARD`, `FOOTMAN` or `KNIGHT` (any subclass, own weapons). A player on another class switches at their next spawn |
| Forced subclass | `ANY` or one of the 12 subclasses |
| Fists only | `OFF` or `ON` |
| Ranged weapons | `ON`, `NO DAMAGE` (projectiles do no damage) or `OFF` (no archer classes, projectiles do no damage) |
| Throwing | Throwing weapons on or off |
| Special items | Special items (medic kit, oil pot, banner ...) on or off |
| Infinite ammo | Arrows, bolts and throwables refill at once |

**BOTS** (player 1)

| Row | What it does |
|---|---|
| Bots | `AUTO` (the number set in the Unchained menu) or 0 to 64. Changes during the match; hold left or right to scroll fast. From 0, left goes to `AUTO` and then to 64; from 64, right goes to 0 |
| Enhanced playerbots | Bots with player-style outfits and voices |
| Bot team | `MIXED` (even teams) or `VS US` (all bots against the splitscreen players). Team modes only |

**SESSION** (player 1)

| Row | What it does |
|---|---|
| Players | 2, 3 or 4 players, from the next match |
| Split (2 players) | Top/bottom or side by side. Changes at once |
| Player 1 | `GAMEPAD` or `KBM` (keyboard and mouse), from the next match |
| L3 | `THROW` (the left stick click throws, see [Controls](#controls)) or `ALT ATTACK` (the game's own: hold L3 while attacking, LB + RB throws). For all players |
| Next mode | Game mode of the next map: `SAME`, TO, TDM, FFA, LTS, ARENA or BRAWL |
| Next map | `ROTATION` or one map of the next mode |
| Next match | Hold A to end the match and load the next map |

D-pad or left stick up and down picks a row, left and right changes it, B or View goes back. Changes are saved as you make them, except Match time, Next mode and Next map, which are for one match only.

## Typed options

You can also set the main options before a match. On the Play Offline screen click **Edit options**, type one option per line, then click **Save preset**. Saving is needed even for the **Temporary** preset.

| Option | What it does |
|---|---|
| `ssplayers=3` | Number of players, 2 to 4 |
| `sskbm=1` | Player 1 uses keyboard and mouse, and gamepads start at player 2. `sskbm=0` turns it off |
| `sssplit=1` | Side-by-side split for 2 players. `sssplit=0` is top/bottom |
| `ssl3=0` | L3 is the game's own Alternate Attack for all players. `ssl3=1` is throw |

Example:

```
ssplayers=4
sskbm=1
```

Splitscreen remembers these four options, whatever the preset is called. An option stays in effect until you change it, here or on the options page.

Handicaps and match rules can be typed too. These are not saved: they apply at every map load while they are in the preset, and then win over the options page. Players are numbered from 0 here (`sshp1` is player 2).

| Option | What it does |
|---|---|
| `sshp0` to `sshp3` | Health of player 1 to 4 in %. `0` = ONE HIT |
| `ssst0` to `ssst3` | Stamina of player 1 to 4 in % |
| `ssrg0` to `ssrg3` | `1` = no health regeneration for player 1 to 4 |
| `sskills=10` | Kills to win |
| `ssrounds=3` | Round wins needed (free-for-all) |
| `ssrespawn=5` | Respawn countdown in seconds. `0` = the game's own |
| `ssspeed=150` | Game speed, 50 to 300 % |
| `ssgravity=50` | Gravity in %, 10 to 100 |
| `ssff=0` | Friendly fire off. `2` = full damage |
| `sshpall=50` | Health of every player and bot in %. `0` = ONE HIT |
| `sscls=1` | Forced class: 1 archer, 2 vanguard, 3 footman, 4 knight |
| `sssub=5` | Forced subclass, 1 to 12 in the order of the options page |
| `ssweap=1` | Fists only |
| `ssranged=0` | No ranged weapons. `2` = projectiles do no damage |
| `ssthrow=0` | No throwing |
| `ssspecial=0` | No special items |
| `ssammo=1` | Infinite ammo |

On older Unchained-Mods versions with a single **Options** box, type the options there, separated by `?` (`ssplayers=4?sskbm=1`).

## Controls

Every player uses the normal Chivalry 2 gamepad controls. The mod makes the left stick click (L3) throw:

| Gamepad | Action |
|---|---|
| L3 | Throw your weapon, also while your last throw is still in the air or has just landed. LB + RB still throws too |
| L3 + X (hold both) | The camera follows the thrown weapon until you let go (the game's own control) |

Holding L3 does not throw again when the weapon lands. L3 throw replaces Alternate Attack (hold L3 while attacking). Player 1 can switch L3 back to Alternate Attack for everyone on the options page.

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
| O | Open or close the options page (W / S pick a row, A / D change it, Comma / Period switch tabs, hold Enter for Next match) |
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
- Rounds to win works in free-for-all only. Round wins show in the banners, not on the scoreboard.
- With Ranged weapons `OFF` and an archer class or subclass forced, archers still spawn, but their arrows do no damage. Do not combine them.
- Infinite ammo does not refill special items or bandages, and a thrown sword or mace does not come back.
- Friendly fire only works in team modes.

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
- **An options page change is undone at the next map.** The same option is still typed in the preset, and a typed option wins at every map load. Remove it from the preset.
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
