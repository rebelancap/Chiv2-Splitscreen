# Changelog

## 0.6.5

FEATURES
- Added more player options: Health, Stamina, Health Regen
- Added more Match options: KILLS TO WIN, ROUNDS TO WIN (free-for-all last one standing), MATCH TIME, RESPAWN TIME, GAME SPEED, GRAVITY, FRIENDLY FIRE, EVERYONE HEALTH
- Added Match Weapon Options: FORCED CLASS, FORCED SUBCLASS, fists only, RANGED WEAPONS, THROWING, SPECIAL ITEMS, INFINITE AMMO
- Added more NEXT MATCH options for convenience
- Added option to instantly change class at very beginning of match (free suicide)

FIXES
- Fixed: TDM clock
- Fixed: more reliable L3 THROW, move FOLLOW Thrown Weapon to game's original L3 + X
- Fixed: with a LOOK SPEED other than 100 %, gamepad look speed could grow over time
- Fixed: more reliable kill counter between splitscreen players in FFA

## 0.6.0

- Bots on player 1's options page: number of bots (0 to 64) changed during the match, enhanced playerbots, all bots against the splitscreen players (`VS US`) or even teams, and the game mode of the next map
- L3 switch on player 1's options page: throw and follow (default) or the game's own Alternate Attack, for all players (`ssl3=0`)
- Options page in every player's loadout menu (View, or O on keyboard): look speed, inverted look, field of view and rumble per player
- Player 1's options page also sets the player count, the screen split, gamepad or keyboard and mouse, and can end the match (hold A)
- Side-by-side split for 2 players, switchable during a match (`sssplit=1`)
- Per-player look speed can also be typed (`sslook=100,150`)
- Fixed: Random (Y) in the loadout menu did nothing
- Fixed: an unnamed second health bar flashing when aiming away from a player
- Fixed: turning keyboard and mouse mode off left player 1 without rumble
- Fixed: the scoreboard header was oversized in a half-width view
- Known: gamepad aim assist does not work properly in splitscreen (it is measured from the centre of the whole screen)

## 0.5.0

First public release.

- 2 to 4 local players in offline matches, each with their own view
- First-person and third-person view per player; bodies, weapons, shields and weapons stuck in shields show correctly in every view
- Full gamepad combat controls for players 2 to 4, with native gamepad handling (throw chord, aim assist, look sensitivity)
- L3 tap to throw, and hold L3 to follow the thrown weapon, for every player
- Loadout menu per player: class, subclass, weapons and team switch; opens on the class you are wearing
- Per-player HUD: crosshair, enemy name plate, scoreboard, sprint and reload hints, death and spawn messages, damage vignette
- Rumble on each player's own gamepad
- Keyboard and mouse mode for player 1 (`sskbm=1`)
- Player count from the Play Offline Options box (`ssplayers=N`), remembered between sessions
- One-second warmup instead of the full pre-match wait
- Fixed: a dead or commending player pulling another player's camera away
- Fixed: intro music playing once per player
