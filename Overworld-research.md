[link-glossary-event]: #Event
[link-glossary-field-effect]: #Field%20effect
[link-glossary-object-event]: #Object%20event
[link-glossary-player-avatar]: #Player%20avatar
[link-enum-player-avatar-flag]: #PLAYER_AVATAR_FLAG_
[link-enum-player-avatar-state]: #PLAYER_AVATAR_STATE_

# Research

## VRAM
### Palettes
| BG Pal. # | Count | Description |
| -: | -: | :- |
| 0 | 6 | Primary map tile palette. Count is determined by `NUM_PALS_IN_PRIMARY`. |
| 6 | 6 | Secondary map tile palette. First ID and count are determined by `NUM_PALS_IN_PRIMARY` and `NUM_PALS_TOTAL`. |
| 13 | 1 | Unused? |
| 14 | 1 | Menu window contents (`STD_WINDOW_PALETTE_NUM` in `menu.c`; `BuyMenuInitWindows` in `shop.c`) |
| 15 | 1 | Dialog window contents (`DLG_WINDOW_PALETTE_NUM` in `menu.c`) |

Sprite palette IDs for the overworld are defined in `event_object_movement.h`. All object event graphics are defined (in `/src/data/object_events/object_event_graphics_info.h`) as using the constants below, specified in the `ObjectEventGraphicsInfo::paletteSlot` field. They also specify matching "palette tag" constants in `ObjectEventGraphicsInfo::paletteTag`.

| OBJ Pal # | Description |
| -: | :- |
| 0 | `PALSLOT_PLAYER` |
| 1 | `PALSLOT_PLAYER_REFLECTION` |
| 2 | `PALSLOT_NPC_1` |
| 3 | `PALSLOT_NPC_2` |
| 4 | `PALSLOT_NPC_3` |
| 5 | `PALSLOT_NPC_4` |
| 6 | `PALSLOT_NPC_1_REFLECTION` |
| 7 | `PALSLOT_NPC_2_REFLECTION` |
| 8 | `PALSLOT_NPC_3_REFLECTION` |
| 9 | `PALSLOT_NPC_4_REFLECTION` |
| 10 | `PALSLOT_NPC_SPECIAL` |
| 11 | `PALSLOT_NPC_SPECIAL_REFLECTION` |
| 12 | Variable (field effects, UI, etc.). |
| 13 | Variable (field effects, UI, etc.). |
| 14 | Variable (field effects, UI, etc.). |
| 15 | Variable (field effects, UI, etc.). |

The "variable" palettes' uses include:

* Disturbed ash when running through tall grass in ashfall
* Disturbed bubbles when moving through seaweed underwater
* Footprints in sand and shallow water
* Pokemon sprites when using a field move
* Weather particle effects

The "player" and "special" palette slots will load palettes dynamically. All normal overworlds share a small set of common palettes, e.g. `gObjectEventPal_Npc1`, which are kept loaded at all times while in the overworld. These palettes are referenced in a list, `sObjectEventSpritePalettes`, which is loaded and managed via functions like:

* `void LoadObjectEventPalette(u16 paletteTag)`
* `void PatchObjectPalette(u16 paletteTag, u8 paletteSlot)`
* `u8 FindObjectEventPaletteIndexByTag(u16 tag)`

### Backgrounds
| Layer | Purpose |
| :- | :- |
| 0 | UI |
| 1 | Map tiles, in front of characters |
| 2 | Map tiles, ground, front |
| 3 | Map tiles, ground, back |

Tile IDs (overall):

| Offset | Count | Purpose | Source |
| -: | -: | :- | :- |
| 0 | 512 | Primary tileset. Count is determined by `NUM_TILES_IN_PRIMARY`. | `fieldmap.h` and `fieldmap.c`; `LoadMapTilesetPalettes` and friends |
| 512 | 512 | Secondary tileset. Count and offset is determined by `NUM_TILES_TOTAL` and `NUM_TILES_IN_PRIMARY`. | `fieldmap.h` and `fieldmap.c`; `LoadMapTilesetPalettes` and friends |
| 1024 | 1 | BG0 layer transparent tile |
| 1025 | 262 | Text windows A |
| 1287 | 30 | Map name pop-up window |
| 1317 | 219 | Text windows B |
| 1535 | 1 | BG layer transparent tile |
| 1536 | 14 | Dialog frame tiles | 1024 + `DLG_WINDOW_BASE_TILE_NUM` |
| 1556 | 9 | Menu frame tiles (player's chosen style) | 1024 + `STD_WINDOW_BASE_TILE_NUM` |
| 1565 | 32 | Map name pop-up tiles (graphics, not text) |
| 1597 | ... | Unused?... |
| 1792 | 256 | Tilemap data (all four tilemaps) |

Tile IDs (dialogs):

| | Purpose | First ID | Last ID | Count | Source |
| :-: | :- | -: | -: | -: | :- |
| **A** | PC menu windows | 1025 | 1154 | 130 |
| **A** | Save window (details) | 1032 | 1143 | 112 |
| | Map name pop-up window | 1287 | 1316 | 30 |
| **B** | Yes/No dialog window | 1317 | 1336 | 20 |
| **B** | Start menu window | 1337 | 1420 | 84 |
| **B** | Unused? | 1421 | 1427 | 7 |
| **B** | Dialog window | 1428 | 1534 | 107 |

Several of these dialogs are mutually exclusive. In theory, you could adjust the tile IDs they use to shift them downward, thereby making room for more map tiles.


# Possible engine improvements

* Several mutually-exclusive field dialog windows use separate ranges of VRAM tile IDs. If these were to be overlapped, and all shifted nearer to the end of VRAM, then it'd become possible to expand the tilesets for overworld landscapes.
* People have already made patches which allow for dynamic overworld palettes. Might be fun to try rolling my own. We'd need a system which remembers what palette tag has been loaded into what palette, given the first 13 OBJ palette slots; and then, we could use palette tags as unique IDs (which, uh, they are) to allow dynamically loading and unloading palettes.
  * In particular, if we can skip loading reflection palettes on maps with no reflective surfaces, then we double the number of palettes that can be loaded simultaneously for those maps &mdash; caveat being palettes for objects that are allowed to move across maps, e.g. the player and any follower NPC or Pokemon.
  * If we get extra strict about field effect and UI sprite palettes, and really track down how many non-object-event OBJ palettes are used, it may turn out that we have more than 13 slots to use at a time.


# Enums

## `COLLISION_...`

Result codes, returned when an [object event][link-glossary-object-event] is testing whether it's possible to move to a destination tile. Some values are only used for the player; in general, there are different collision-checking mechanisms for NPCs, player movement without a vehicle, and player movement on a bike.

| Constant | Meaning |
| :- | :- |
| `COLLISION_NONE` | The destination tile is unobstructed. |
| `COLLISION_OUTSIDE_RANGE` | The object event has a limited movement range, and the destination tile is too far from the object event's initial position. |
| `COLLISION_IMPASSABLE` | The destination tile is solid, *or* the destination tile is outside of the map (and not beyond a map connection), *or* the destination tile cannot be passed given the object event's current movement direction, *or* the object event is linked to the camera and the camera cannot move any further in this direction. |
| `COLLISION_ELEVATION_MISMATCH` | The object event is on a different elevation from the destination tile. |
| `COLLISION_OBJECT_EVENT` | The destination tile is obstructed by another object event. |
| `COLLISION_STOP_SURFING` | Used only for the player. The destination tile is on a shoreline elevation but is otherwise unobstructed, and the player is on a different elevation and is surfing. |
| `COLLISION_LEDGE_JUMP` | Used only for the player. The destination tile is a ledge, and the player can jump it given their current movement direction. |
| `COLLISION_PUSHED_BOULDER` |
| `COLLISION_ROTATING_GATE` |
| `COLLISION_WHEELIE_HOP` |
| `COLLISION_ISOLATED_VERTICAL_RAIL` |
| `COLLISION_ISOLATED_HORIZONTAL_RAIL` |
| `COLLISION_VERTICAL_RAIL` |
| `COLLISION_HORIZONTAL_RAIL` |

## `PLAYER_AVATAR_FLAG_...`
State flags for the [player avatar][link-glossary-player-avatar].

| Constant | Meaning | [Linked state][link-enum-player-avatar-state] |
| :- | :- | :- |
| `PLAYER_AVATAR_FLAG_ON_FOOT` | The player is not in any special state. | `PLAYER_AVATAR_STATE_NORMAL` |
| `PLAYER_AVATAR_FLAG_MACH_BIKE` | The player is riding the Mach Bike. | `PLAYER_AVATAR_STATE_MACH_BIKE` |
| `PLAYER_AVATAR_FLAG_ACRO_BIKE` | The player is riding the Acro Bike. | `PLAYER_AVATAR_STATE_ACRO_BIKE` |
| `PLAYER_AVATAR_FLAG_SURFING` | The player is Surfing. | `PLAYER_AVATAR_STATE_SURFING` |
| `PLAYER_AVATAR_FLAG_UNDERWATER` | | `PLAYER_AVATAR_STATE_UNDERWATER` |
| `PLAYER_AVATAR_FLAG_CONTROLLABLE` | | None |
| `PLAYER_AVATAR_FLAG_FORCED_MOVE` | | None |
| `PLAYER_AVATAR_FLAG_DASH` | The player is running (i.e. with the Running Shoes). | None |

## `PLAYER_AVATAR_STATE_...`
Distinct movement states for the player-character on the overworld &mdash; specifically, the [player avatar][link-glossary-player-avatar].

| Constant | Meaning | [Linked flag][link-enum-player-avatar-flag] |
| :- | :- | :- |
| `PLAYER_AVATAR_STATE_NORMAL` | The player is not in any special state. | `PLAYER_AVATAR_FLAG_ON_FOOT` |
| `PLAYER_AVATAR_STATE_MACH_BIKE` | The player is riding the Mach Bike. | `PLAYER_AVATAR_FLAG_MACH_BIKE` |
| `PLAYER_AVATAR_STATE_ACRO_BIKE` | The player is riding the Acro Bike. | `PLAYER_AVATAR_FLAG_ACRO_BIKE` |
| `PLAYER_AVATAR_STATE_SURFING` | The player is Surfing. | `PLAYER_AVATAR_FLAG_SURFING` |
| `PLAYER_AVATAR_STATE_UNDERWATER` | | `PLAYER_AVATAR_FLAG_UNDERWATER` |
| `PLAYER_AVATAR_STATE_FIELD_MOVE` | | None |
| `PLAYER_AVATAR_STATE_FISHING` | The player is fishing. | None |
| `PLAYER_AVATAR_STATE_WATERING` | The player is watering a berry tree. | None |

## `PLAYER_SPEED_...`
The player's movement speed.

| Constant | Meaning |
| :- | :- |
| `PLAYER_SPEED_STANDING` | The player isn't moving. |
| `PLAYER_SPEED_NORMAL` | Normal walking movement speed. |
| `PLAYER_SPEED_FAST` | Movement speed while running (i.e. with the Running Shoes) or Surfing. |
| `PLAYER_SPEED_FASTER` | Movement speed on the Acro Bike, and on the Mach Bike before it accelerates. |
| `PLAYER_SPEED_FASTEST` | Movement speed on the Mach Bike once it has accelerated to top speed. |

# Glossary

## Event
An entity on the overworld which is potentially involved with the script engine. This includes both interactive objects, such as NPCs and hidden items, and invisible trigger tiles that have some effect when stepped on.

### Object event
An event which consists of a (typically) visible or interactable entity. Notably, the player-character is themselves an object event &mdash; one hardcoded to be spawned onto every map. Other object events are typically spawned from a template (`ObjectEventTemplate`) which allows the following fields to be defined:

* Berry tree unique ID
* Flag ID. The object is disabled if the flag is set.
* Graphics ID: the overworld sprite to use.
* Movement range: Limits how far the event can move from its initial spawn position. Used to prevent Gen I-style exploits wherein the player can force an object event to move very far across the map.
* Position, defined as coordinates and an elevation.
* Script pointer to run on interact
* Trainer type
* Trainer sight range

The run-time state for object events (`ObjectEvent`) includes:

* **Field effect sprite ID.** If the object event is running a [field effect][link-glossary-field-effect] that spawns an additional `Sprite`, then this is the ID of that sprite. For example, when the player uses Surf, the sprite they're riding on is tracked here.
* **Map number and group.** In past Pokemon games, all object events on the current map were loaded at once, and if you walked off a map's edge via a map connection, then those events would despawn. In the Pokemon GBA games, only object events that are on-screen or near the screen are loaded, and if you walk off a map's edge via a map connection, those events remain loaded. The game, then, must remember which map a loaded object event originates from.
* **Movement type.**
* **Sprite ID.** The "graphics ID" indicates which overworld sprite, out of all defined overworld sprites, the event should use. The "sprite ID" indicates which active `Sprite` is being used to display the event.

### Warp
An event which consists of an invisible overlay placed over certain map tiles. When the player activates the warp (usually by stepping onto it), they'll be taken from their current map and position to some other map and/or position.

## Field effect
Broadly, a visual effect that occurs on the overworld, involving object events, map tiles, or both. Examples include:

* The animations for healing at a Pokemon Center, which involve both spawned sprites and changes to map tiles.
* The visual effects associated with the player using Surf.

## Player avatar
Unique state related to player movement. The player-character seen and controlled on the overworld is the combination of an [object event][link-glossary-object-event] and the `gPlayerAvatar` global.

| Field | Meaning |
| :- | :- |
| `flags` | The [`PLAYER_AVATAR_FLAG_...`][link-enum-player-avatar-flag] values currently active for the player. The `SetPlayerAvatarStateMask` function modifies the flags related to the player-avatar's current [state][link-enum-player-avatar-state]. |
| `transitionFlags` | A flags-mask: one bit per [`PLAYER_AVATAR_STATE_...`][link-enum-player-avatar-state] value. This mask queues a transition into the given states. The `SetPlayerAvatarTransitionFlags` function is exposed to the outside world to set these flags. The internal `DoPlayerAvatarTransition` function actually carries out the transition. |
| `runningState` | <p>One of the following values.</p><dl><dt><code>NOT_MOVING</code></dt><dd>The player is standing still.</dd><dt><code>TURN_DIRECTION</code></dt><dd>The player is turning in place, without moving.</dd><dt><code>MOVING</code></dd><dd>The player is moving.</dd></dl> |
| `tileTransitionState` | <p>One of the following values.</p><dl><dt><code>T_NOT_MOVING</code></dt><dd>The player is standing still.</dd><dt><code>T_TILE_TRANSITION</code></dt><dd>The player is moving from one tile to another.</dd><dt><code>T_TILE_CENTER</code></dt><dd>The player is moving, but they're on a frame of animation in which they are centered on a tile. They may continue moving or stop moving.</dd></dl> |
| `spriteId` |
| `objectEventId` | The ID of the [object event][link-glossary-object-event] that the player is in control of. |
| `preventStep` | If true, then the `PlayerStep` function is mostly disabled, even if player controls aren't locked. The vast majority of the game's code sets and clears this flag alongside locking and unlocking player controls, so it seems redundant. The sole place where this flag is used on its own is part of the code for Secret Base decorations that make the player jump when stepped on, and the implementation for those is... strange, and could potentially be refactored to remove the need for this flag. |
| `gender` | 0 for male, 1 for female. Unclear why this is tracked separately from the player's save file, other than for compartmentalization, perhaps. |
| `acroBikeState` |
| `newDirBackup` |
| `bikeFrameCounter` | Bike state. On the Mach Bike, this is a boolean indicating that the bike is moving but not yet accelerating (which has a one-tile delay). On the Acro Bike, this is a timer. |
| `directionHistory` | Acro Bike state, used for tricks like side-jumps. A single `u32` which acts, functionally, as an array of eight frames, each frame tracking which D-Pad buttons were down. Four bits per frame; the least-significant bits are the most recent; within a frame, the buttons are up/down/left/right in order from least to most significant bit. |
| `abStartSelectHistory` | Acro Bike state, used for tricks like side-jumps. A single `u32` which acts, functionally, as an array of eight frames, each frame tracking which of the A, B, Start, and Select buttons were down. Four bits per frame; the least-significant bits are the most recent; within a frame, the buttons are A/B/Select/Start in order from least to most significant bit. |
| `dirTimerHistory[8]` | Acro Bike state. |
| `abStartSelectTimerHistory[8]` | Acro Bike state. |

# Index of useful functions

## Miscellaneous

| Function | Header | Purpose |
| :- | :- | :- |
| `void GetCameraFocusCoords(u16* x, u16* y)` | `fieldmap.h` | Gets the camera's default focus coordinates: the player's saved position, offset so that it's under the camera's centerpoint. |
| `void CB2_ReturnToField(void)` | `overworld.h` | A CB2 function which returns to the overworld. |
| `void CB2_ReturnToFieldCableClub(void)` |
| `void CB2_ReturnToFieldContestHall(void)` |
| `void CB2_ReturnToFieldContinueScript(void)` | `overworld.h` | A CB2 function which returns to the overworld, and then resumes execution of the current script, locking player controls on the assumption that there *is* a current script. |
| `void CB2_ReturnToFieldContinueScriptPlayMapMusic(void)` | `overworld.h` | A CB2 function which returns to the overworld, and then resumes map music and execution of the current script, locking player controls on the assumption that there *is* a current script. |
| `void CB2_ReturnToFieldFadeFromBlack(void)` | `overworld.h` | A CB2 function which returns to the overworld, blacking out the screen and resuming the overworld simulation only after fading in from black. |
| `void CB2_ReturnToFieldFromMultiplayer(void)` |
| `void CB2_ReturnToFieldWithOpenMenu(void)` | `overworld.h` | A CB2 function which returns to the overworld, with the start menu open. |
| `void ShowMapNamePopup(void)` | `map_name_popup.h` | Shows a pop-up window in the top-left corner, for the current map. If a pop-up window is already being displayed, it's queued to rush off-screen, update, and re-show. |
| `void CB2_WhiteOut(void)` | | Waits for two seconds, and then performs all tasks associated with "whiting out" after losing a battle, including warping the player to their last Pokemon Center. |

## Player-character manipulation

| Function | Header | Purpose |
| :- | :- | :- |
| `void GetOnOffBike(u8 transitionFlags)` | `bike.h` | If the player is riding a bike, forces them to dismount. Otherwise, forces them to start riding the appropriate bike. Applies the bike music change as well. Pass `PLAYER_AVATAR_FLAG_ACRO_BIKE` or `PLAYER_AVATAR_FLAG_MACH_BIKE` as the argument. |
| `s16 GetPlayerSpeed(void)` | `bike.h` | Returns the player's current movement speed, as a value from the `PLAYER_SPEED_...` enum. (This function never returns `PLAYER_SPEED_STANDING` unless the player is on the Mach Bike.) Despite being in the bike header, this function returns speeds for non-bike movement as well. |
| `void SetPlayerAvatarStateMask(u8 flags)` | `field_player_avatar.h` | Set [player avatar flags][link-enum-player-avatar-flag], without changing any flags that are unrelated to [player avatar states][link-enum-player-avatar-state]. |

## Warps

| Function | Header | Purpose |
| :- | :- | :- |
| `void SetContinueGameWarpStatus(void)` | `load_save.h` | Enables the continue-game warp. If the game is saved while the warp is enabled, then on the next load, the player will warp to `gSaveBlock1Ptr->continueGameWarp` instead of whatever map they saved in. |
| `void ClearContinueGameWarpStatus(void)` | `load_save.h` | Disables the continue-game warp. |
| `u32 UseContinueGameWarp(void)` | `load_save.h` | Checks if the continue-game warp is enabled, and returns a non-zero value if so. This doesn't actually *use* the warp; the function name is a question, not a command. |
| `void SetContinueGameWarp(s8 mapGroup, s8 mapNum, s8 warpId, s8 x, s8 y)` | `overworld.c` | Sets the continue-game warp location, but does not enable the continue-game warp. |
| `void SetContinueGameWarpToHealLocation(u8 healLocationId)` | `overworld.c` | Sets the continue-game warp location, but does not enable the continue-game warp. |