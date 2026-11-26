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
| `Splitscreen` | Actor Blueprint (child of `ArgonSDKModBase`) | The main mod actor. Creates the extra players, runs the visibility tick, weapon clones, bindings, HUD fixes, rumble mute, native pad sharing, death-camera guard, map rotation and intro-music fix. Owns the effects of the options page: per-player look speed, field of view and rumble, the split layout, the L3 switch and the bots. Holds the mod metadata (`ModName`, `ModVersion`, `Author`, `ModRepoURL`). |
| `SplitscreenInputProxy` | Actor Blueprint | One per local player (variable `Controller`). Owns that player's loadout menu, scoreboard, View-button handling, crouch and arrow-camera holds, rumble, score toasts, death recap panel, loadout save/restore and the blood effect. |
| `SplitLoadoutScreen` | Widget Blueprint | The per-player quadrant loadout menu. Wraps the game's own `Loadout_Screen_C` and adds pad navigation, class carousel, team switch, focus handling and the options page. |
| `SS_OptionRow` | Widget Blueprint (Designer only, no graph) | One line of the options page: `SS_Head` (title and divider text), `SS_Label`, `SS_Value` and the hold ring `SS_Ring` in `SS_RingBox`. All row fonts and the row height live here. |
| `SplitHUDWidget` | Widget Blueprint (child of the game's `HUDWidget_C`) | The quadrant HUD for P1. Sets cinematics mode and scales world markers to 1/4. |
| `SS_WeaponClone` | Actor Blueprint | A bare actor with one `CloneMesh` static mesh component. The main Blueprint uses it to show weapons, shields and stuck projectiles to other viewports. |
| `SS_BloodVolume` | Actor Blueprint | A small sphere attached to each player's camera so that each view's blood and damage post-process stays bound to that view. |
| `SS_Config` | SaveGame | One int, `SSPlayers`, and one string, `SSOpt`; each setting has its own slot. Int slots: `SSConfig` (player count), `SSConfigKBM` (keyboard mode), `SSConfigSplit` (split layout), `SSConfigL3` (L3 switch), `SSConfigBots` (bots rows). String slots: `SSConfigLook` (look speeds), `SSConfigPage` (field of view and rumble per player). |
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
(older Unchained-Mods versions have a single Options box, separated by `?`). Keys are case-insensitive. Every typed
option except `ssnative` is saved to its slot and so stays in effect until changed (sticky); while it stays in the
preset it wins over the options page at every map load.

| Option | Effect | Slot |
|---|---|---|
| `ssplayers=2..4` | Number of local players | `SSConfig` |
| `sskbm=0/1` | Keyboard and mouse for P1 | `SSConfigKBM` |
| `sssplit=0/1` | 2-player split: top/bottom or side by side | `SSConfigSplit` |
| `sslook=a,b,...` | Look speed in percent per player; a negative value inverts pitch | `SSConfigLook` |
| `ssl3=0/1` | L3: the game's Alternate Attack (0) or throw and follow (1) | `SSConfigL3` |
| `ssnative=0` | Native pad sharing off for this map load only | none |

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
open, OPTIONS (`SS_OptionsBtn`) is collapsed and a native-style BACK (`SS_PageBack`) takes its place. `SS_PageBuild`
creates one `SS_OptionRow` per line in `SS_PageBox`; `SS_PageRender` writes labels and values, tints the cursor row
gold and greys read-only rows. Every player has LOOK SPEED, INVERT LOOK (Y), FIELD OF VIEW and RUMBLE. P1 also gets
session rows after a SESSION divider: PLAYERS, SPLIT, PLAYER 1, L3, BOTS, ENHANCED PLAYERBOTS, BOT TEAM, NEXT MODE,
NEXT MATCH. SPLIT is read-only unless exactly two local players exist, BOT TEAM in free-for-all. NEXT MATCH is a 1.5 s
hold (`SS_HoldStart`, `SS_HoldTick`, the game's circular progress ring) that ends the match with `TBSEndGame`.

Rows are addressed in two independent ways: the cursor index `SS_PageSel` (selectable rows; drives `SS_PageChange`,
`SS_PageA` and the hold) and the row position (child index in `SS_PageBox`; drives label, value, grey state and ring).
Cursor maps to position as index + 1, plus one after the SESSION divider. Each row is identified by integer literals on
`==` compares in both nets, and two Select nodes hold the last index and last row for P1 and for the others. To move or
add a row, change its numbers in both nets consistently; nothing else refers to row numbers. P1's page is a scrolling
window: after each render `SS_PageTop` follows the cursor and rows outside the title plus 11 lines (the literal
labelled "WINDOW SIZE") are collapsed; `SS_PageLive` (0.1 s) re-renders it while open (live bot count, held keys).

Values save when changed. Look speed goes through the main Blueprint's `SS_SetLook` (`SS_OptLook`, slot
`SSConfigLook`). Field of view and rumble are keys in one string, `SS_OptPage` (`p1;p2;p3;p4`, each part
`#,key=value,...`), written only by `SS_SetPageOpt(Idx, Key, Val)` and saved to `SSConfigPage`; a new per-player
setting is just another key. PLAYERS and PLAYER 1 apply at the next map. NEXT MODE is not saved.

### Per-player look speed, field of view and rumble
The main Blueprint applies these every frame for each local player:
- Look speed: the controller's `InputYawScale` / `InputPitchScale` = class default x the player's factor (negative pitch
  = inverted). The game's pad sensitivity setters, axis-binding scales and `InvertGamepad` do not work per player.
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
`SS_EnsureBinding` a Select of AltAttack or Throw, so it cannot re-add Throw. The proxy's L3 press path stops when
`SS_L3Alt` is set (no follow camera, no throw guard); the release path is not gated, so nothing stays stuck.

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
- NEXT MODE: `SS_SetMode` / `SS_ModeBuild` rebuild `SS_DynMaplist` with that mode's maps, and the map-rotation tick
  copies it into the game's map list; SAME rebuilds the current-mode list as before.

### Per-player HUD
The main Blueprint's `Event Tick` fixes each quadrant HUD every frame. The game's "actor under crosshair" trace aims
at the centre of the whole window, so each player's `TBLHUD.CrosshairOffset` is set to aim at their own view centre;
the pinned enemy health bar is hidden while that HUD's named enemy plate is up. The game sends sprint prompts
(battle cry, tackle, sprint attack) only to P1's crosshair and fills every character's reload-hint slot from one
widget, so the mod reconciles each HUD's hint list against its own pawn. The proxy gives each player a scoreboard on
a held View button (`SS_ViewChk`; a tap toggles the camera), scales the scoreboard headers and shows a per-player
death recap panel (`SS_HeaderFix`, `SS_SpawnPhase`), and forwards score toasts (`SS_FwdScore`). In free-for-all the
main Blueprint credits kills between local players (`SS_OnPlayerKilled`).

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
per map (or the NEXT MODE list), and falls back to a fixed free-for-all list. During the intro cinematic, splitscreen is off and the game runs
at `slomo 3`.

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
- P1's hold-L3 path to `ArrowCamPressed` in the proxy: P1 follows thrown weapons like the extras.
- The menu input gate: `Set Input Action Mode` in `SplitLoadoutScreen.OnPreviewKeyDown`, `Event On Removed From Focus Path`, the reset at the end of `SS_CloseMenu`, and the proxy's `Event End Play`.
- `SS_FocusPC` and every call to it; `SS_FixFocus` and the 0.25 s close timer; the d-pad-left re-dispatch to `InventoryPrevious` when no menu is open.
- `SS_SeedFromEquipped` (called with `SS_LoadoutWrap` as Target) and `SS_Seeded`; the subclass order in `SS_ClassCycle`'s Switch on Int and in `SS_SeedFromEquipped`'s list must match.
- The keyboard-mode key groups, the "key upkeep" step and `SS_TabGuard`: inert in pad mode, required in keyboard mode.
- `SS_FwdScore` with its Player score-group filter, and `SS_SetupScoreForwarder`.
- `CurrentPlayerIndex`: write-only, but its SET output feeds `SetPlayerControllerID`.
- `SS_SetTargetSub` on the menu: an external variable set from the proxy would not work in its place.
- The widget names inside `SS_OptionRow` (`SS_Head`, `SS_Label`, `SS_Value`, `SS_RingBox`, `SS_Ring`, all Is Variable): the page reads them by name.
- The row-number literals of the options page and the "WINDOW SIZE" literal: they are the row model, not magic numbers.
- `SS_P1Haptics` and its 1 s call in the per-frame block; the hand-placed `SET Force Feedback Enabled` there.
- The "SS SPLIT LAYOUT" boxes: `SS_SetSplit` with its `K2Node_CallDataTableFunction` node, `SS_SplitWatch` and the `Slate.AllowPerUserHitTesting 1` command.
- `SS_L3Sync` between `SS_SeedAll` and the Branch in `SS_SpawnTick`, the AltAttack/Throw Select feeding P1's `SS_EnsureBinding`, and the L3 press gate in the proxy.
- In the bots boxes: the two-call MIXED split, the team-cap raise before the adds, the `SS_BotsHumSig` hook before every `SS_BotsApply`, the VS US safety net, and the Get Owner / NOT net in `SS_BotsCount` that replaced `bIsABot`.

Several functions and events are started by `Set Timer by Function Name` with the name as a string: `SS_MapMusicTick`,
`SS_HeaderFix`, `SS_SaveLo`, `SS_LoadLo`, `SS_TryP1`, `SS_SpawnPhase`, `SS_SetupScoreForwarder`, `SS_FixFocus`,
`SS_SplitWatch`, `SS_L3Apply`, `SS_HoldTick`, `SS_PageLive`. If you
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
- Not built: a focus-free menu for P2 in keyboard mode (it would break the menu input gate), following a same-team
  bot when dead, and choosing the next map (only the next mode).
