# Splitscreen: developer guide

This guide is for modders who want to understand or change the Splitscreen mod for Chivalry 2. The mod is
Blueprint-only. It is built in the community ArgonSDK project (Unreal Engine 4.25) and loaded by the Unchained
launcher. Nihi created the original mod; rebelancap develops and maintains this version.

In this guide, "P1" to "P4" mean local players 1 to 4, and "extras" means players 2 to 4. A "1P" mesh belongs to the
first-person rig (arms and held weapons seen by the owner); a "3P" mesh belongs to the third-person body that other
players see.

## 1. The assets

This repository is the mod's content folder. Clone it into an ArgonSDK project at
`<ArgonSDK>/Content/Mods/AgMods/Splitscreen`.

| Asset | Type | Role |
|---|---|---|
| `Splitscreen` | Actor Blueprint (child of `ArgonSDKModBase`) | The main mod actor. Creates the extra players, runs the visibility tick, weapon clones, bindings, HUD fixes, rumble mute, native pad sharing, death-camera guard, map rotation and intro-music fix. Owns the effects of the options page: per-player look speed, field of view, rumble and handicaps, the split layout, the L3 switch, the bots and the match rules (incl. rounds and infinite ammo), plus the rule store and the options table (`SS_OptTable`). Also puts the game's announcements and kill feed into every view. Holds the mod metadata (`ModName`, `ModVersion`, `Author`, `ModRepoURL`). |
| `SplitscreenInputProxy` | Actor Blueprint | One per local player (variable `Controller`). Owns that player's loadout menu, scoreboard, View-button handling, crouch hold, the L3 throw lock, rumble, score toasts, death recap panel, loadout save/restore and the blood effect. |
| `SplitLoadoutScreen` | Widget Blueprint | The per-player quadrant loadout menu. Wraps the game's own `Loadout_Screen_C` and adds pad navigation, class carousel, team switch, focus handling and the options page. |
| `SS_OptionRow` | Widget Blueprint (Designer only, no graph) | One line of the options page: `SS_Head` (title and divider text), `SS_Label`, `SS_Value` and the hold ring `SS_Ring` in `SS_RingBox`. All row fonts and the row height live here. |
| `SplitHUDWidget` | Widget Blueprint (child of the game's `HUDWidget_C`) | The quadrant HUD for P1. Sets cinematics mode and scales world markers to 1/4. |
| `SS_WeaponClone` | Actor Blueprint | A bare actor with one `CloneMesh` static mesh component. The main Blueprint uses it to show weapons, shields and stuck projectiles to other viewports. |
| `SS_BloodVolume` | Actor Blueprint | A small sphere attached to each player's camera so that each view's blood and damage post-process stays bound to that view. |
| `SS_Config` | SaveGame | One int, `SSPlayers`, and one string, `SSOpt`; each setting has its own slot. Int slots: `SSConfig` (player count), `SSConfigKBM` (keyboard mode), `SSConfigSplit` (split layout), `SSConfigL3` (L3 switch), `SSConfigBots` (bots rows). String slots: `SSConfigLook` (look speeds), `SSConfigPage` (field of view, rumble and handicaps per player), `SSConfigRules` (match rules). |
| `SS_Save` | SaveGame | Per-player loadout, slot `SSLoadout_<ControllerID>`. Only `P1Class` and `P1Loadout` are used, for every player. |
| `ModMarker` | DataAsset (`DA_ModMarker_C`) | Points the Unchained mod framework at `Splitscreen`. |
| `Addon_Marker` | ForceFeedbackEffect | An empty framework marker. It is not a rumble effect. |

Do not rename save-game fields (`SSPlayers`, `SSOpt`, `P1Class`, `P1Loadout`) or slot names: save files are keyed by
name, and a rename silently loses every user's saved settings and loadouts.

## 2. Building

1. Clone this repository into `<ArgonSDK>/Content/Mods/AgMods/Splitscreen` and open `TBL.uproject` in UE 4.25.
2. Cook:
   `UE4Editor-Cmd.exe <ArgonSDK>/TBL.uproject -run=cook -targetplatform=WindowsNoEditor` (add `-iterate` for speed).
   Output lands in `<ArgonSDK>/Saved/Cooked/WindowsNoEditor/TBL/Content/Mods/AgMods/Splitscreen/`. The base SDK cook
   may report errors in unrelated SDK widgets; only errors that mention `Mods/AgMods/Splitscreen` matter.
3. Pack with UnrealPak. Write a `filelist.txt` with one line per cooked file:
   `"<absolute cooked file>" "../../../TBL/Content/Mods/AgMods/Splitscreen/<relative path>"`
   then run `UnrealPak.exe Splitscreen.pak -create=filelist.txt -compress` and check it with
   `UnrealPak.exe Splitscreen.pak -List`. The mount point must be `../../../TBL/Content/Mods/AgMods/Splitscreen/`.
   The SDK's in-editor Mod Packer widget does the cook and pack for you.
4. Copy the pak into `<game>/TBL/Content/Paks` (the root, not a subfolder). Close the game first; a running game
   locks the old pak and the copy fails.

An iterative cook never removes deleted assets from the cooked folder. If you delete an asset, delete its cooked files
too before packing, or they ship forever.

## 3. How the mod works

### Player creation and count
The main Blueprint's `Event BeginPlay` reads the map option `ssplayers=N` (clamped to 2-4) and saves it to the
`SSConfig` slot. Without the option it uses the saved value (which P1's PLAYERS row also writes, for the next map),
and on a fresh install the class default of `ControllersToSpawn` (2). `ControllersToSpawn` is not a config variable,
so an `Engine.ini` section has no effect.

Typed options are entered on the in-game Play Offline screen: **Edit options**, one per line, then **Save preset**
(older Unchained-Mods versions have a single Options box, separated by `?`). Keys are case-insensitive. The session
options in the first table are saved to their slot and so stay in effect until changed (sticky). Handicap and rule
options are never saved: at map load each value is typed > stored page value > default. Either way, an option that
stays in the preset wins over the options page at every map load.

| Option | Effect | Slot |
|---|---|---|
| `ssplayers=2..4` | Number of local players | `SSConfig` |
| `sskbm=0/1` | Keyboard and mouse for P1 | `SSConfigKBM` |
| `sssplit=0/1` | 2-player split: top/bottom or side by side | `SSConfigSplit` |
| `sslook=a,b,...` | Look speed in percent per player; a negative value inverts pitch | `SSConfigLook` |
| `ssl3=0/1` | L3: the game's Alternate Attack (0) or throw (1) | `SSConfigL3` |
| `ssnative=0` | Native pad sharing off for this map load only | none |

| Option (not saved) | Effect | Page key |
|---|---|---|
| `sshp0..3=N` | Health of P1-P4 in percent; 0 = ONE HIT | `hp` (`SSConfigPage`) |
| `ssst0..3=N` | Stamina of P1-P4 in percent | `st` (`SSConfigPage`) |
| `ssrg0..3=1` | Health regeneration off for P1-P4 | `rg` (`SSConfigPage`) |
| `sskills=N` | Kills to win; 0 = off | `kills` |
| `ssrounds=N` | Round wins to win (FFA); 0 = off | `rounds` |
| `ssrespawn=N` | Respawn countdown in seconds; 0 = game timing; default 3 | `respawn` |
| `ssspeed=N` | Game speed 50-300 %; negative = game | `speed` |
| `ssgravity=N` | World gravity in percent, clamped 10-100; 0 or 100 and above = normal | `gravity` |
| `ssff=0/2` | Friendly fire off / full; anything else = game | `ff` |
| `sshpall=N` | Health of every local player and bot in percent; 0 = ONE HIT; beats `sshpN` while set | `hpall` |
| `sscls=0..4` | Forced class: ANY, ARCHER, VANGUARD, FOOTMAN, KNIGHT | `cls` |
| `sssub=0..12` | Forced subclass, carousel order | `sub` |
| `ssweap=0/1` | Fists only | `weap` |
| `ssranged=0/1/2` | Off (no archers, harmless projectiles) / on / harmless projectiles only | `ranged` |
| `ssthrow=0/1`, `ssspecial=0/1` | Throwing / special items off | `throw`, `special` |
| `ssammo=0/1` | Infinite ammo | `ammo` |
| `ssforce=archers/knight/nonarchers/fists/<path>` | Forces one of the game's special spawn specs (`USpecialSpawnSpec`); suspends the class rows (they read TYPED SPEC) | none |

Rule keys without a slot named live in `SSConfigRules`.

On the
server, `SS_SpawnTick` (a 1 s timer) creates local players until the count is reached, then enables splitscreen, hides
the spawn fade and calls `Add4pHUD`, which moves the game's HUD widgets onto each player's screen and spawns one
`SplitscreenInputProxy` per controller. On `LeavingMap` the extras are removed again (this prevents a crash on the
second map). The engine caps local players at 4.

### First-person visibility
Chivalry 2 keeps two mesh sets per character and hides the 3P set for the whole process when a player enters first
person. In splitscreen that hides one player's body from the other views. The fix uses the engine's per-view owner
flags, `SetOwnerNoSee` and `SetOnlyOwnerSee`, which are evaluated per viewport against the actor's owner chain.
`SS_SafetyTick` (every 0.03 s) works out each player's perspective geometrically (camera within 150 units of the
pawn) and calls `SS_ApplyVisibility`: 1P meshes become OnlyOwnerSee, everything else is visible to others but hidden
from the owner in first person, and head-part actors get their owner repaired. Gear is applied asynchronously and
resets these flags, so the work is repeated every tick rather than once at spawn.

`SS_HideFPExtras` walks every mesh under the 1P rig that is not a weapon mesh (bow string, quiver and so on) and makes
it OnlyOwnerSee, so nothing floats in other views. Held weapons live on the 1P rig in first person, so other views get
a copy: `SS_EnsureWeaponClone` spawns an `SS_WeaponClone`, copies the static mesh, attaches it to the 3P body at the
same socket and offset and sets OwnerNoSee. The game's `RecursiveSetVisibility` sets OnlyOwnerSee on everything under
the 3P mesh during its own first-person visibility events, which would hide the clone from everyone else, so
`SS_EnsureWeaponClone` sets `SetOnlyOwnerSee(CloneMesh, false)` every tick. No clone is made for the Fists item (it
inherits a default axe mesh) or for a mesh with no attach socket. `SS_SweepClones` and `SS_PurgeClonesFor` remove
clones whose weapon is gone; `SS_ShieldReattach` re-attaches a shield the game detaches. A projectile stuck in a shield
is attached to the real shield mesh, which is hidden from others in first person, so the stuck-projectile group after
`SS_ShieldReattach` keeps two clone copies per projectile (`SS_Stuck3P` on the shield clone, `SS_Stuck1P` on the real
shield, host in `SS_StuckHost`).

### Input bindings and native pad handling
`SS_SeedAll` adds Throw = L3, Parry = LT and Slash = RT to the global input settings if missing (the L3 switch can
take Throw out again, see below). `SS_BindTick` (once, 3 s after `SS_Init`) and `SS_ClearTick` (every 10 s) maintain
bindings: they clear gamepad Crouch (hold-R3 crouch is done by the mod), keep P1's L3 action (Throw, or AltAttack in
ALT ATTACK mode), set input-action mode and name the players "Player 1" to "Player 4". Always
pass `bBypassDialog = true` to the `SetActionBinding` family, or the game may open confirmation dialogs.

The game's `IsUsingGamepad()` reads the local player's `TBLScreenManager`, and only the first local player ever has
one. Without a fix the extras lose the LB+RB throw chord, the RT slash axis, aim assist (see also section 6) and pad look sensitivity. The
main Blueprint shares P1's screen manager with the extras (`SS_NatTick`, `SS_NatApply`, variables `SS_NatOn` and
`SS_NatMgr`) and un-shares it at `LeavingMap` and in `Event End Play`. It is on by default; `ssnative=0` turns it off
for one map load.

### Loadout menu, focus and team switch
Each proxy creates a `SplitLoadoutScreen` (`SS_LoadoutWrap`; the variable `LoadoutScreen` is the game's inner widget)
and fits it into its player's quadrant. START opens and closes it (`SS_OpenMenu`, `SS_CloseMenu`). The menu's
`OnPreviewKeyDown` override handles d-pad and stick navigation (`SS_Nav`), LB/RB class cycling (`SS_ClassCycle` over a
fixed list of 12 subclasses), Y random class, LT shuffle, RT team switch (`SS_TeamToggle`, via
`ServerRequestNextSpawnTeam`, team modes only), View options page and B close; P1's B also opens the pause menu.
`OnAnalogValueChanged` returns Handled while the menu is visible, because Slate otherwise moves focus by itself from
raw stick values. `SS_FocusPC` returns the controller whose physical pad this menu belongs to (shifted by one in
keyboard mode), and every focus call goes through it. While a menu is open, `SetInputActionMode(PC, WhitelistedOnly)`
is applied on every key the menu sees and reset to None when it closes, loses focus or ends, so menu keys do not also
act in the world. On close, `SS_FixFocus` returns focus to the game viewport after 0.25 s. `SS_SeedFromEquipped` opens
the menu on the subclass the player is using, once per map. Each player's loadout is saved every 10 s (`SS_SaveLo`) and
restored 4 s after spawn (`SS_LoadLo`).

### Options page
View (O in keyboard mode) calls `SS_PageToggle` on the menu. The page is `SS_PagePanel` inside the menu; while it is
open, OPTIONS (`SS_OptionsBtn`) is collapsed and a native-style BACK (`SS_PageBack`) takes its place. The page is
table-driven. The main Blueprint's `SS_OptTable` fills `SS_OptSpec`, one string per row:
`TAB|KEY|WHO|KIND|LABEL|VALUES|FLAGS|STORE|DEFAULT` (for example `5|ammo|1|L|INFINITE AMMO|0:OFF,1:ON|W|R|0`). The menu
copies it into `SS_Spec` when a page opens (`SS_OptSpecLoad`). The generic core (`SS_TabsBuild`, `SS_TabRowsBuild`,
`SS_PageRender`, `SS_PageChange`, `SS_PageA`, `SS_PageTab`, `SS_TabBar`) builds the tabs and one `SS_OptionRow` per row in
`SS_PageBox`, steps values (lists, ranges, wrap), tints the cursor row gold and greys read-only rows. Values come from
the menu's TABLE box: `SS_OptRead`, `SS_OptWrite` and `SS_OptFire`, one Switch case per row key. Tabs: PLAYER (every
player: LOOK SPEED, INVERT LOOK (Y), FIELD OF VIEW, RUMBLE, HEALTH, STAMINA, HEALTH REGEN), then for P1 only MATCH,
WEAPONS, BOTS and SESSION (NEXT MATCH always last). LB / RB (Comma / Period in keyboard mode) call `SS_PageTab`; a player
with one tab gets no tab bar. On a pad session the tab bar draws the game's `UniversalKeyBindingWidget` LB / RB icons
in its two hint cells (box TAB GLYPHS); `KeyDisplayTable` has no keyboard key art, so keyboard P1 keeps the COMMA /
PERIOD text. A tab holds at most 11 rows; the page does not scroll. `SS_PageLive` (0.1 s) re-renders the
open page (live bot count, rule states, held keys). NEXT MATCH is a 1.5 s hold (`SS_HoldStart`, `SS_HoldTick`, the
game's circular progress ring) that ends the match with `TBSEndGame`.

To add a row: add its string to `SS_OptTable` in the tab's block (order inside a tab = order on screen), add a read
case and a write case for its key in `SS_OptRead` / `SS_OptWrite`, and give the main Blueprint a setter. Nothing else
in the core refers to rows, and no row numbers exist any more.

Stores. Look speed goes through the main Blueprint's `SS_SetLook` (`SS_OptLook`, slot `SSConfigLook`). Per-player values
(field of view, rumble, handicaps) are keys in one string, `SS_OptPage` (`p1;p2;p3;p4`, each part `#,key=value,...`),
written only by `SS_SetPageOpt(Idx, Key, Val)` and saved to `SSConfigPage`. Match rules are keys in `SS_OptRules`
(`,key=value,...`), written by `SS_SetRule(Key, Val)` and saved to `SSConfigRules` (the existing `SSOpt` field of
`SS_Config`, so no new save-game field); a page change calls `SS_SetRule` and then the rule's `SS_RSet*` setter, so it
applies at once. At map load `SS_StoreInit` runs after every typed pass and applies each stored value whose option is
not typed; typed values are never written to the store. PLAYERS and PLAYER 1 apply at the next map. NEXT MODE, NEXT MAP
and MATCH TIME are not saved.

### Per-player look speed, field of view and rumble
The main Blueprint applies these every frame for each local player:
- Look speed: the controller's `InputYawScale` / `InputPitchScale` = base x the player's factor (negative pitch =
  inverted), divided by the game speed for pad players (pad look scales with time dilation, mouse look does not). The
  game's pad sensitivity setters, axis-binding scales and `InvertGamepad` do not work per player. The base is the class
  default of the NATIVE `TBLPlayerController` (2.5), read with Get Class Defaults on that literal class. Do not read the
  live controller's class default: both properties are `config`, the game calls SaveConfig on the controller, and UE
  then writes the changed live value into the Blueprint controller class's section of the user's `Game.ini` and into
  its class default in the same session, so the factor compounds (0.6.0 did this). `SS_LookReset` (at `Event End Play`
  and after the `LeavingMap` loop) writes the base back on every controller and triggers one native save through P1's
  unchanged show-player-list setting, which removes the keys; `SS_LookHold` stops the per-frame block once a map ends.
- Field of view: `Execute Console Command("FOV n")` with Specific Player = that controller. The game resets it on
  respawn and perspective toggle and caps third person at `ThirdPersonFOVCap` (100) by the global `CameraStyle` byte,
  so the mod re-sends when the current FOV leaves the allowed range, at most four times a second (`SS_FovSent`). `GAME`
  sends the game's own value once and then leaves the player alone.
- Rumble: players 2-4 by `bForceFeedbackEnabled` on their controller (one hand-placed SET; P1 always true). For P1's
  Wwise rumble, `SS_P1Haptics` sets the `HapticsSetting` state Off when the game's vibration option is off, in keyboard
  mode or when P1's RUMBLE row is off, else On; it runs on every change and every 1 s, so it wins over map-start writes.

### Side-by-side split (2 players)
`SS_SetSplit(Val)` writes the engine's `TwoPlayerSplitscreenLayout` on the Game Maps Settings default object with
`SetBytePropertyByName`, which is hidden from Blueprint. The paste importer rejects hidden functions only for the plain
`K2Node_CallFunction` class, so this node is stored as `K2Node_CallDataTableFunction` (a carrier class). It cannot be
placed from the palette; do not replace it. The "not blueprint visible" warning on the plain GET of that property is
expected. Only the 2-player layout is written. At map load typed `sssplit` wins (and is saved), else `SSConfigSplit`.

The game runs Slate global invalidation, so after a live layout change every player-layer widget (HUD, crosshair,
menus, scoreboards) keeps its old rectangle and `GetPlayerScreenWidgetGeometry` is stale. `SS_SplitWatch` (0.1 s, armed
by `SS_SetSplit`) watches layout, local player count and `IsSplitscreenForceDisabled`; on a change that involves side
by side it sends the console command `Slate.AllowPerUserHitTesting 1` (the shipped value; its change handler re-lays
out every widget) on four ticks. `SS_HeaderFix` judges a view small by width alone, for half-width views.

### L3 switch
Native L3 carries five actions (AltAttack among them). The mod only adds one mapping, Throw = `Gamepad_LeftThumbstick`,
to the global input settings. Players 2-4 build their keymaps from that table when created, so the switch is
session-wide. `SS_L3Alt` is the switch (true = ALT ATTACK); `SS_SetL3` saves it to `SSConfigL3` and calls `SS_L3Apply`,
which removes that one mapping (`RemoveActionMapping`) or adds it back if missing, else writes nothing. `SS_L3Sync`
runs in `SS_SpawnTick` between `SS_SeedAll` and the CreatePlayer branch; on its first call per map it takes typed
`ssl3` (saved), else the slot, and arms a 10 s looping `SS_L3Apply`. P1's upkeep in `SS_ClearTick` gives
`SS_EnsureBinding` a Select of AltAttack or Throw, so it cannot re-add Throw.

### L3 throw and the game's follow camera
L3 is throw only. Following a thrown weapon is the game's own control, a native two-key chord on the pawn's input
component: `ArrowCam_Gamepad_1` = L3 and `ArrowCam_Gamepad_2` = X (the game's `DefaultInput.ini`). Pressing either key
while both are down calls `ArrowCamPressed`; releasing either calls `ArrowCamReleased`. There is no first-player gate, so
it works for every local player. `Throw` is a separate action on the same key, so every L3 press throws. The mod never
calls `ArrowCamPressed`.

Holding L3 holds `Throw`, and the game re-requests a held Throw when the throw ends; that new throw pulls the camera off
the followed weapon. The proxy's box L3 THROW (proxy, KEEP) therefore uses the game's throw lock, `bDisableThrow` on the
combat state queue (`Get Combat State Queue`, written by name, read only by the queue's attack-start gate):
- While L3 is held and the player's own thrown projectile flies, the lock is on (watcher `SS_L3Watch`, 0.05 s). A held
  Throw refused by the lock stays pending and is dropped when the projectile lands with the lock still on.
- After the release the lock stays until the player's own `LastFiredProjectile` has landed or is gone, plus 0.25 s.
  A landed projectile has `ProjectileMovement.UpdatedComponent` = None; a landed knife is still a valid object.
- A fresh press unlocks before the game's Throw binding runs, so a press right after a landing throws at once.
- A short press (under 0.25 s, `SS_L3HoldCheck`) while the weapon flies unlocks and re-runs the Throw binding with
  `DoKeyEvent("Throw", Pressed)` on the pawn. A Throw refused from a plain press is NOT kept pending (only a replayed held
  one is), so the unlock alone would not throw.
- The box does nothing when `SS_L3Alt` is set (the release path still clears, so nothing stays stuck). Every clear
  writes `SS_RNoThrow`, so the THROWING rule keeps working.

### Bots and next mode
`SS_BotsN` (-1 = AUTO, else 0-64), `SS_BotsPB` (enhanced playerbots) and `SS_BotsVs` (VS US) are set through
`SS_SetBotsOpt` and saved in `SSConfigBots` (bots + 1 + 128 x playerbots + 256 x VS US). The per-frame block calls
`SS_BotsApply` 1 s after the last change (debounce), and 4 s after map load for a saved number. AUTO = hands off: no bot
call at all, and the next map uses the launcher's count. `SS_BotsApply` calls `AddBotsEx` / `AddPlayerBotsEx` on the
game mode: more bots of the same team and type adds the difference, anything else is `RemoveBots(true, true)` (removes
all; there is no "remove N") plus N. Team caps (`MaxNumPlayers`) are raised first. Skipped in the Frontend map.
- MIXED: the game's own pick (team -1) only evens bot counts, and removed bots linger in `PlayerArray` for seconds, so
  one call can put every new bot on one side. The mod counts local humans per team (`SS_BotsT0`, `SS_BotsT1`) and makes
  two explicit calls, team 0 and team 1, so team sizes come out even (the odd bot goes to the team without P1).
  `SS_BotsHumSig` signs the local humans' team distribution; if it changed since the last apply (checked before each
  apply, and on the 1 s tick once stable for 2 s, at most every 10 s via `SS_BotsRebT`), all bots are re-seated
  (`SS_BotsCur` = -1). Bots moved by the game's balancer do not change it, so this cannot loop.
- VS US (team modes): bots on the team opposite P1. The auto-balance switches are saved in `SS_BotsAB` and turned off,
  local humans are made not auto-balanceable (`UpdatePlayerAutoBalanceEligibility`) and moved to P1's team
  (`ServerRequestNextSpawnTeam`). A 1 s safety net queues a human on the bot side back for the next respawn and
  re-seats if a bot is on the humans' side (at most every 10 s). MIXED / AUTO restore both (`SS_BotsRestoreAB`).
- `SS_BotsCount` (1 s) counts bots by exclusion: a player state whose owner is not local controller 0-3. Playerbots do
  not set `bIsABot`, so do not go back to that flag.
- BOTS row: a STEP row; the menu's `SS_BotsStep(Dir)` steps 0-64 with AUTO between 0 and 64 and wraps at both ends
  (0 -> AUTO -> 64, 64 -> 0). Steps in one direction less than 0.5 s apart (taps or a held key) form a run, and a run
  does not wrap at an end it reached by stepping (`SS_BotsBlk`, box FIX20 BOTS STEP). A held d-pad repeats after 0.2 s
  and then every 0.1 s, so no timing rule can tell quick taps from a hold. The old body of `SS_BotsStep` is still in the
  menu but no longer reached.
- NEXT MODE: `SS_SetMode` / `SS_ModeBuild` rebuild `SS_DynMaplist` with that mode's maps, and the map-rotation tick
  copies it into the game's map list; SAME rebuilds the current-mode list as before.
- NEXT MAP: `SS_MapStep(Dir)` steps through the maps of the NEXT MODE (`SS_MapSel`, names in `SS_MapText`); a chosen map
  makes `SS_DynMaplist` that one map, ROTATION goes back through `SS_SetMode`. A NEXT MODE change resets it.

### Handicaps (per player)
`SS_HcInit` (map load) sets 100 % / 100 % / regen on, then typed `sshpN` / `ssstN` / `ssrgN`; `SS_StoreInit` then applies
stored page values. Values live in `SS_HcHp`, `SS_HcSt`, `SS_HcRg` (index = local player) and are written by
`SS_HcSetHp(Player, Pct)`, `SS_HcSetSt(Player, Pct)`, `SS_HcSetRg(Player, Off)`. `SS_HcTick` (0.25 s) calls
`SS_ApplyHandicap`: max health and stamina are changed with `ApplyBonusPercent` deltas (max = (1 + BonusPercent / 100) x
(Base + Bonus)); lowering max never clamps health, so the mod clamps; it never raises health, except that a live raise
keeps the bar's fill (`SS_HcHpLive`). Regen off = `DisableRegeneration(Health)` (`bDisableRegenTimer` is BeginPlay-only
and also stops stamina). ONE HIT (`SS_OhTick`, `SS_OhDmg`, `SS_OhKillDo`) reads the damage event: ability spec
`MeleeAttack`, `SpecialAttack` or `RangedAttack` with an item that is not fists kills with `Kill(reason, false, Killer)`,
which credits the killer. Kicks arrive as row `Shove`; a parried hit sends no damage event. Damage cannot be changed
before it lands (the delegates fire after the health write). The game's low-health blood effect uses health / class-default
health, so a reduced max shows it with a full bar; for a player at HEALTH 25-75 %, `SS_BloodGate` (0.1 s) switches off that
camera's `CharacterStatesPostProcessComponent` while health is at least half the reduced max.

### Match rules
`SS_RulesInit` (map load) applies typed options or defaults through the `SS_RSet*` setters, `SS_StoreInit` the stored
ones; `SS_RulesTick` (1 s) runs `SS_RulesAll` / `SS_RulesMap` / `SS_RulesChar`, so a page change lands within a second.
`SS_RvPass` captures the game's own values before the first write and puts them back when a rule is turned off. Levers:
- RESPAWN TIME: `SpawnSequence.SetSecondsBetweenWaves` (covers bots). Default 3 s; `MinimumSpawnDelayOverride` adds on
  top and is not used.
- GAME SPEED: global time dilation, written only while `HasMatchStarted` AND dilation < 2.995 (the intro runs at the
  mod's own `slomo 3`, exactly 3.0); 1.0 again when the match ends. 300 % is applied as 2.99 (`SS_RSetSpeed` clamps to
  299) so the gate can tell it from the intro; with the old 2.5 gate a live change down from 2.99 would never be written.
- GRAVITY: `SS_R3Tick` (0.25 s) writes `WorldGravityZ` = the map's own gravity x percent and `bWorldGravitySet` = true
  on the world settings, by name; NORMAL puts the map's value back. It is world gravity on purpose: characters, ragdolls,
  dropped items and projectiles all follow it, and it dies with the map. While GRAVITY is not NORMAL the same box sets
  `DisableFallState` on the world settings (`ATBLWorldSettings`), which turns off the Falling combat state (entered after
  1.10 s of descent, `AbilitiesConfig.FallingTime`, where the character puts the weapon away) and fall damage. That flag
  zeroes `FallDamageScale` only at character init and blocks `SetFallDamageScale`, so the box also writes every
  character's `FallDamageScale` by name (0, back to `DefaultFallDamageScale` on NORMAL). No map sets the flag itself.
- EVERYONE HEALTH (`SS_RHpAll`, -1 = OWN): `SS_R3Tick` gives players the value through the handicap seam `SS_HcSetHp`,
  so ONE HIT and the clamp work as for the HEALTH row; their own values are kept in `SS_R3HpOwn` and come back with OWN.
  The page shows the match value on each locked HEALTH row and writes nothing. Bots get `ApplyBonusPercent` with the
  difference to the current bonus, once per bot (`SS_R3Bots`), health fraction kept; OWN takes the bonus off living
  bots. ONE HIT for bots is a damage binding (`SS_R3OhDmg`) with the same weapon test, killing through `SS_OhKillDo`.
- FRIENDLY FIRE: `OnTeamDamage` (team modes only; GAME = native 25 %).
- RANGED WEAPONS: `bDisableProjectileDamage`, plus an Archer entry of 0 in `ClassLimits` for OFF. THROWING: `bDisableThrow`.
- SPECIAL ITEMS: `bDisableSpecial` plus `SetStackCount(0)` on the Special-slot item every tick. Quick-throw specials go
  straight to their ability without the input name that `bDisableSpecial` blocks, but the dispatcher refuses an item
  with stack 0. `RemoveItem` does not work: the game re-grants the item within a second.
- FORCED CLASS / SUBCLASS: `SS_ClTick` writes `ClassLimits` on the game state (class or subclass entries, 0 = blocked)
  and calls `OnRep_ClassLimits()`, only when the list differs; this binds bots too. While locked, the RANGED archer
  writer stays silent, so a forced archer class with RANGED OFF gives archers with harmless projectiles. LB / RB in the
  menu step only through allowed subclasses.
- FISTS ONLY (row on the WEAPONS tab) and typed `ssforce`: the game's `USpecialSpawnSpec` via `Spawner.OverrideNextSpawnWaveSpecialSpawnSpec`.
- KILLS TO WIN: in FFA the game's own target `Mode_FFA.MaxScore` (the game sets it only at stage creation and match
  start, so a later write holds) and the header via `FFAStage.SetMaxScore`; the mod's own check covers kills between
  local players. A no-second-victory guard stops a double win.
- MATCH TIME: `SS_TmApply`, called from the proxy's `SS_CloseMenu` for P1, calls `Add Bonus Time(Delta)` on the stage's
  `TimeObjectiveComponent_C` (re-arms the real end timer; TDM, FFA, Brawl). `SetStageTimeRemaining` only moves the clock.
- TDM clock: offline the TDM clock widget never gets a time ("14:07" is its designer placeholder); the mod sets
  `SetStageTimeRemaining` every second from the stage timer's end time.

FFA kill credit: `SS_OnPlayerKilled` adds the kill and score for a kill between local players (natively a team kill
worth 0) and then calls `OnRep_PlayerScore`, because a Blueprint SET of a native RepNotify property fires no OnRep. The
game's kill check runs before that +1 and `Mode_FFA.CurrentHighScore` starts at -1, so `SS_KlSync` / `SS_KlFloor` keep
it in step and `SS_RdLateWin` ends the match on the kill that reaches the game's target.

### Rounds (FFA)
`SS_RdKilled` (bound to On Player Killed) marks a dead player out; `SS_RdTick` (0.25 s) holds out-players with
`PlayerRequestBeginSpectating` and, at one survivor, counts the round win, heals the winner (health and stamina to the
current max), calls `SS_AmWin` (ammo, throwables, a thrown weapon in an empty slot and, unless SPECIAL ITEMS is off, the
special item back) and releases everyone else with `PlayerRequestNewTeam(FFA, immediate)`. Both calls are made only for
a controller with no character; neither kills. Works for bots. First to N calls `AwardFFAVictory`. While rounds run,
`CurrentHighScore` is held at 9999 (no kill-leader banners) and `SS_RdUi` writes the FFA header text itself (`Set Text`
on `ObjectiveTextBlock` of every `GameMode_FFA` widget); the game's header otherwise shows kill counters.

### Infinite ammo
`SS_AmTick` (0.25 s, while `SS_RAmmo`) tops up every living character. Ammo is a byte `StackCount` (with
`MaxStackCount`) on the item; bow and crossbow ammo are separate items in `Inventory.AmmoItems`
(`GetAmmoInventoryItems`). The tick sets those and the stacks in the Primary, Secondary and Item slots back to max with
`SetStackCount` (which clamps and replicates but never removes or grants). A thrown single item leaves its slot empty;
`RefillItems` re-grants it from `Inventory.SpawnedLoadout`. A used special stays in its slot at stack 0. The Special and
Bandage slots are left alone. The game's own cheat lever (`UnlimitedAmmo` stats mod) is not used: it also makes
specials infinite.

### Class pick on the first spawn
At the end of `SS_CloseMenu` the proxy calls `SS_PeClassSwap`. If the committed class differs and this is the player's
first pawn of the map (recorded by `SS_PdTick` in `SS_PfCtrl` / `SS_PfFirst`), at full health and younger than 20 s or
before the match starts, it calls `Kill(SwitchedTeams, true, None)`: the game's own spawn-room class change, which costs
no death, ticket or score. Later picks apply at the next spawn; the mod never kills on later spawns.

### Per-player HUD
The main Blueprint's `Event Tick` fixes each quadrant HUD every frame. The game's "actor under crosshair" trace aims
at the centre of the whole window, so each player's `TBLHUD.CrosshairOffset` is set to aim at their own view centre;
the pinned enemy health bar is hidden while that HUD's named enemy plate is up. The game sends sprint prompts
(battle cry, tackle, sprint attack) only to P1's crosshair and fills every character's reload-hint slot from one
widget, so the mod reconciles each HUD's hint list against its own pawn. The proxy gives each player a scoreboard on
a held View button (`SS_ViewChk`; a tap toggles the camera), scales the scoreboard headers and shows a per-player
death recap panel (`SS_HeaderFix`, `SS_SpawnPhase`), and forwards score toasts (`SS_FwdScore`). In free-for-all the
main Blueprint credits kills between local players (`SS_OnPlayerKilled`, see Match rules).

### Announcements and kill feed per view
The game's announcements (near victory, stage, tickets, time left, victory) and its kill feed live in P1's
`PlayingMenuManager_C`, which covers the whole window. `SS_BanTick` (1 s, not in the Frontend) creates one
`GameModeMessageContainer_C` per local player with Add To Player Screen (`SS_PdBan`) and collapses every container not
in that array. The same tick makes one `KillFeed_C` per local player (`SS_KfFeeds`), owned by that player so their own
kills and deaths get the game's highlight; the feed binds the game state's kill event, so every copy lists every kill.
The native feed gets Render Opacity 0 rather than Collapsed, because the game collapses it at match end and the copies
follow its visibility. Each copy asks the game's once-per-frame kill-line throttle, so with 4 players the last view can
show a kill a few frames later.

Layout: a widget added to a player's screen while split screen is still force-disabled at map start keeps a wrong
rectangle for the whole map. The "HUD LAYOUT KICK" box sends `Slate.AllowPerUserHitTesting 1` after `Add4pHUD`, after the
intro's `slomo 1` and after each late widget add (banner containers, kill feed copies).

### Rumble
Engine force feedback is per pad: a controller whose ControllerId is N rumbles pad N. The game's own rumble uses Wwise
Motion, which only reaches P1. Each extra's proxy binds its pawn's damage, parry, clash, world-hit and shield events
(rebinding from its own `Event Tick` when the pawn changes, `SS_BoundPawn`) and plays `Play Dynamic Force Feedback`
curves matched to the game's values, unless the haptics setting is off. Each player's RUMBLE row switches it per
player (see the levers above).

### Perspective toggle
On a standalone or listen server, `IsFirstPerson` and `ToggleCamera` read one process-wide value, the `CameraStyle`
byte in the game's user settings, which every perspective change rewrites. A toggle therefore flips relative to the
last player who toggled, needing two presses. The proxy writes the presser's true perspective into that byte right
before its `Toggle Camera` call, so one press always works.

### Death-camera guard
A dead player's spectator pawn can follow another local player's character and overwrite that character's camera every
tick, which yanks the living player's view. The main Blueprint's `Event Tick`, in tick group Post Physics, records each
local player's true perspective in `SS_TrueFP`. When a local pawn is being spectated, it saves the `CameraStyle` byte
in `SS_SavedCamStyle`, sets it to that pawn's perspective, puts the spectator into free camera (or clears its
spectating pawn), restores the pawn's camera parameters and restores the byte.

### Intro music and map rotation
Each local player's prologue state posts the intro music on its own controller, so the tracks stack.
`SS_MapMusicTick` (every 0.1 s) calls `StopActor` on the controllers of P2-P4 while their cinematic state is a
prologue. It also keeps map rotation on: it re-sets `bUseMaplist` (the game drops it), builds a same-mode map list once
per map (or the NEXT MODE / NEXT MAP list), and falls back to a fixed free-for-all list. During the intro cinematic,
splitscreen is off and the game runs at the mod's own `slomo 3` (`slomo 1` when it ends); GAME SPEED waits for that.

### Keyboard-and-mouse mode
`sskbm=1` or P1's PLAYER 1 row (sticky, saved in `SSConfigKBM`; `sskbm=0` or the row turns it off) gives P1 keyboard
and mouse from the next map and moves pads to start at P2. P1's Wwise rumble is muted by `SS_P1Haptics` (it would land
on P2's pad). O opens P1's options page. P1 gets keys for the quadrant scoreboard and menu (Tab,
M/L, WASD or arrows, Comma/Period class, Slash team, Enter/Escape close, P perspective). A "key upkeep" step in the main
Blueprint clears the keyboard ShowScoreboard and SelectClass bindings in keyboard mode and puts Tab/M/L back in pad
mode; these changes persist in the user's `Input.ini`. It also keeps a do-nothing action, `SS_TabGuard`, on Tab (see
section 5).

## 4. Do not remove

These look like dead code, probes or duplication, but the mod depends on them.

- `SS_SafetyTick` and its timer chain in `SS_Init` (`SS_SafetyTick` 0.03 s, `SS_BindTick` 3 s, `SS_ClearTick` 10 s): this is the visibility tick and binding maintenance.
- `SS_HideFPExtras` and its call in `SS_ApplyWeaponVisFn`: without it 1P-only meshes (bow string, quiver) float in other views.
- `SS_EnsureWeaponClone`, including both the `Static Mesh` getter and the `Clone Mesh` getter: they feed `Set Static Mesh`.
- The `Set Only Owner See` (unticked) node on the refresh row of `SS_EnsureWeaponClone`: it undoes the game's per-event OnlyOwnerSee stomp.
- The Fists / no-socket gate in `SS_EnsureWeaponClone`: without it fist-only players get an axe at their feet.
- `Set Hidden in Game` in `SS_ApplyVisibility` with Propagate to Children unticked: ticked, it shows shield collision boxes as red wireframes.
- The stuck-projectile group after `SS_ShieldReattach` and the variables `SS_Stuck3P`, `SS_Stuck1P`, `SS_StuckHost`: thrown weapons in a shield vanish for other views without them.
- The main Blueprint's `Event Tick`, its `Set Tick Group` (Post Physics) node, the death-camera guard nodes, `SS_TrueFP` and `SS_SavedCamStyle`: the guard only works in that tick group.
- The per-player HUD loop and the reload-hint loop chained off its Completed pin: per-player crosshair trace, health bar, prompts and reload hints.
- The proxy's rumble group (its own `Event Tick` rebinder, `SS_BoundPawn` and the force-feedback events): rumble for P2-P4.
- The keyboard-mode rumble mute chained after `SET GUIScale` in the main Blueprint's BeginPlay chain.
- The native pad sharing (`SS_NatTick`, `SS_NatApply`, the hand-placed `SET Active Screen Manager`, and the un-share steps at `LeavingMap` and in `Event End Play`): the extras' pad layer depends on the share, and both un-share points are required.
- The perspective pre-write right before the proxy's `Toggle Camera`: one-press toggle.
- The menu input gate: `Set Input Action Mode` in `SplitLoadoutScreen.OnPreviewKeyDown`, `Event On Removed From Focus Path`, the reset at the end of `SS_CloseMenu`, and the proxy's `Event End Play`.
- `SS_FocusPC` and every call to it; `SS_FixFocus` and the 0.25 s close timer; the d-pad-left re-dispatch to `InventoryPrevious` when no menu is open.
- `SS_SeedFromEquipped` (called with `SS_LoadoutWrap` as Target) and `SS_Seeded`; the subclass order in `SS_ClassCycle`'s Switch on Int and in `SS_SeedFromEquipped`'s list must match.
- The keyboard-mode key groups, the "key upkeep" step and `SS_TabGuard`: inert in pad mode, required in keyboard mode.
- `SS_FwdScore` with its Player score-group filter, and `SS_SetupScoreForwarder`.
- `CurrentPlayerIndex`: write-only, but its SET output feeds `SetPlayerControllerID`.
- `SS_SetTargetSub` on the menu: an external variable set from the proxy would not work in its place.
- The widget names inside `SS_OptionRow` (`SS_Head`, `SS_Label`, `SS_Value`, `SS_RingBox`, `SS_Ring`, all Is Variable): the page reads them by name.
- The options page v3 boxes (core, TABLE, TABLE LINK, TAB BAR, LB / RB and keyboard tab rungs) and the main Blueprint's OPTIONS TABLE: the table strings are the row model.
- `SS_P1Haptics` and its 1 s call in the per-frame block; the hand-placed `SET Force Feedback Enabled` there.
- The "SS SPLIT LAYOUT" boxes: `SS_SetSplit` with its `K2Node_CallDataTableFunction` node, `SS_SplitWatch` and the `Slate.AllowPerUserHitTesting 1` command.
- `SS_L3Sync` between `SS_SeedAll` and the Branch in `SS_SpawnTick`, the AltAttack/Throw Select feeding P1's `SS_EnsureBinding` (the main Blueprint's L3 SWITCH boxes).
- In the bots boxes: the two-call MIXED split, the team-cap raise before the adds, the `SS_BotsHumSig` hook before every `SS_BotsApply`, the VS US safety net, and the Get Owner / NOT net in `SS_BotsCount` that replaced `bIsABot`.
- Handicaps and rules: the boxes TYPED HANDICAP OPTIONS, SS HANDICAP, ONE HIT MODE / ONE HIT LIVE, SS RULES, ROWS2 RULES, ROWS2 RULE STORE + NEXT MAP, ROWS1 STORE INIT CALL, ROWS2 ARCHER GATE, ROWS2 CLASS LOCK CALL, CLS ANY GATE, RULE REVERT PASS and its two calls, GAME SPEED WAITS FOR PLAY, LOOK SPEED x GAME SPEED, BLOOD GATE. Box titles that still say "PROBE" with "(KEEP)" are real code.
- Kills and rounds: MATCH HEADER FFA, KILLS TO WIN FFA - GAME TARGET AND BANNER, KILLS TO WIN - NO SECOND VICTORY, KILL LEADER SYNC and its calls, ROUNDS, ROUNDS 2 and its calls, TDM CLOCK MIRROR.
- NO SPECIALS v3 + FIRST-PAWN RECORDER (the recorder feeds the class pick even with the rule off), CLASS PICK FIRST SPAWN ONLY, `SS_PeClassSwap` and its call at the end of the proxy's `SS_CloseMenu`; the match-time call (`SS_TmApply`) there too.
- INFINITE AMMO and INFINITE AMMO CALL.
- BANNER CURE, KILL FEED PER VIEW (its wire from BANNER CURE's For Each Completed) and HUD LAYOUT KICK.
- LOOK FIX and LOOK FIX CALLS: the native-class Get Class Defaults, `SS_LookHold`, `SS_LookReset` at End Play and after the LeavingMap loop.
- ROWS3 (gravity, everyone health, its timer start) with the `SS_R3*` variables, and the two edited literals of GAME SPEED (Clamp Max 299 in `SS_RSetSpeed`, the 2.995 gate); FIX20 LONG FALL.
- In the menu: TAB GLYPHS (rev 3) and FIX20 BOTS STEP with `SS_BotsBlk`.
- In the proxy: the box L3 THROW (proxy, KEEP) with its variables and timers: without it a held L3 + X follow ends
  early with a second throw, and L3 cannot throw while your last weapon still flies.

Several functions and events are started by `Set Timer by Function Name` with the name as a string: `SS_MapMusicTick`,
`SS_HeaderFix`, `SS_SaveLo`, `SS_LoadLo`, `SS_TryP1`, `SS_SpawnPhase`, `SS_SetupScoreForwarder`, `SS_FixFocus`,
`SS_SplitWatch`, `SS_L3Apply`, `SS_HoldTick`, `SS_PageLive`, `SS_HcTick`, `SS_OhTick`, `SS_OhKillDo`, `SS_PdTick`,
`SS_PdKillDo`, `SS_RulesTick`, `SS_KlFloor`, `SS_BloodGate`, `SS_BanTick`, `SS_RdTick`, `SS_RdUi`, `SS_AmTick`,
`SS_R3Tick`, `SS_L3Watch`, `SS_L3HoldCheck`. If you
rename one, change the string too. A wrong name fails silently and the feature just stops.

## 5. Engine and game traps

- A key with no action binding becomes Slate navigation. Clearing Tab's last action made Tab move UI focus instead of
  reaching the game. Leave a dummy action on any key you unbind.
- `SetHiddenInGame` and `SetVisibility` with Propagate to Children write the whole attachment tree, across actors, with
  no owner flags. Keep it off unless you mean it.
- `IsFirstPerson` and the camera manager's first-person flag read one process-wide value; derive a player's
  perspective from camera distance instead. Never call `ShowThirdPersonMesh()`: it switches cameras for everyone.
- Never use `SetInputMode_UIOnly` in splitscreen; it can take the whole viewport's input and freeze the other players.
  Per-player `SetInputMode_GameOnly` also does not apply to extra local players. Return focus with
  `SetFocusToGameViewport` after closing a menu, or Slate keeps eating d-pad keys.
- Only `LocalPlayers[0]` has a `TBLScreenManager`, and library calls like `GetActiveScreenManager` always return P1's.
  Game widgets read one global last-used-device value, so button glyphs follow whoever touched a device last.
- Slate routes raw pad N to Slate user N; keyboard and pad 0 share Slate user 0.
- Whitelisted actions (such as ShowScoreboard) bypass input consumption; to stop one for a player, clear its binding.
- A latent `Delay` inside a custom event swallows calls made while it waits, and the event's parameters end up being
  the last caller's.
- Dynamically spawned items often have no owner set, and then the owner flags silently do nothing. Set the owner first.
- `const` BlueprintCallable functions are pure (no exec pins), for example `GetChildrenComponents` and `GetAllWeaponMesh`.
- Cooked game Blueprints have no readable graphs. You can call their events and functions but not read their bodies in
  the editor.
- The engine caps local players at 4.
- Blueprint-hidden engine functions can be called through a carrier node class (see the split section); the editor
  cannot place such nodes by hand.
- The SDK's stub headers overstate `BlueprintReadWrite`: many game properties are not Blueprint-visible in the shipped
  game. `Set<Bool|Byte|Int|Float|Class>PropertyByName` on the carrier node writes them by name (no visibility check).
- A Blueprint SET of a native RepNotify property fires no OnRep (`PlayerScore`, `ClassLimits`): call the OnRep yourself.
- Never derive a value from the class default of a `config` property you also write (`InputYawScale`): the game's
  SaveConfig stores the live value in the user's ini and the class default, and the result compounds.
- A widget added to a player's screen while split screen is force-disabled keeps a wrong rectangle until the UI is
  re-laid out (`Slate.AllowPerUserHitTesting 1`).
- `ForceImmediateRespawn` is an empty stub; `SetStageTimeRemaining` only moves the HUD clock; `AInventoryItem.DamageModifier`
  does not scale damage. Global time dilation is never reset by the game at match end.
- A by-ref input pin (`const FKey&` and the like) cannot hold a literal in a paste; feed it from a node (for example a
  Make struct -> Break).
- A pasted class pin resolves only if that asset is already loaded in the editor; otherwise the node arrives with class
  None. Open the asset once and paste again.

## 6. Known limitations and ideas not built

- Dead players get a free camera. Offline, the game's spectator can only follow local humans, not bots, and following a
  local human disturbs that player's camera, so following is not offered.
- Keyboard mode: P1 has no rumble; P1's prompts show pad glyphs while P2 uses a pad; a grey focus frame can sit on a
  different tile than the gold one in P2's menu while P1 presses WASD; arrow keys do not reach P1's menu while P2's is
  open (WASD does); there is no mouse in P1's quadrant menu.
- Right after a respawn with the menu open, d-pad left can briefly cycle weapons until the next menu key re-applies
  the input gate.
- The main Blueprint's own InputKey nodes (P1 View button and R3) and the `SS_P1*` scoreboard nodes probably never fire,
  because that actor never enables input. They are left in place; prove this before deleting them.
- Gamepad aim assist does not work properly in splitscreen: the game measures it from the centre of the whole window,
  not from each view.
- Side by side on an ultrawide screen: the loadout menu fills only part of each view.
- Bots: changing the bot team, lowering the count, or a local human changing team in MIXED re-seats all bots at once
  (one round of kill-feed entries). With VS US the game's auto-balance is off for that match.
- The L3 switch is session-wide; a per-player L3 setting is not possible because all players share one input table.
- Rounds: FFA only; round wins show only in the banners. RANGED OFF with a forced archer class gives archers with
  harmless projectiles. Infinite ammo leaves specials, bandages and thrown single weapons alone. Friendly fire is team
  modes only. KILLS TO WIN is only proven in FFA.
- Not built: a focus-free menu for P2 in keyboard mode (it would break the menu input gate), following a same-team
  bot when dead, automatic handicaps, a session tally of wins across maps, and rule presets.
