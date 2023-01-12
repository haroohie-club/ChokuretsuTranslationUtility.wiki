Event files contain a series of scripts that determine the flow of the scene. These script blocks have 0x24-byte compiled commands. This section attempts to document what those commands do. Please note that the names are of my own invention and do not correspond to the actual names in code; they are mnemonics to help denote what the commands do.

Parameters are all passed as an array of 14 shorts.

## (0x00)
## `DIALOGUE` (0x01)
**Subroutine address**: 0x205229C

**Parameters**:
* `dialogueIndex`: Dialogue line index
* `spriteIndex`: Index of the character sprite to display (defined in `CHRDATA.S` [dat 0x008])
* `spriteEntranceTransition`: Transition that makes the sprite enter
* `spriteExitOrInternalTransition`: Transition that makes the sprite exit
* `spriteShake`: Applies a shaking effect to the sprite 
* `voiceIndex`: Voiced line index
* `textVoiceFont`: The voice font to be applied when no voiced line is used, defined as an index into `MESSINFO.S` (dat 0x076)
* `textSpeed`: The speed at which the text is rendered

Displays a line of dialogue and/or manipulates character sprites.

### Entrance Transitions
| `spriteEntranceTransition` | Transition |
|----------------------------|------------|
| 0x00 | No transition (sprite will be invisible if not already entered; otherwise acts as a hard cut) |
| 0x01 | Slide left to center |
| 0x02 | Slide right to center |
| 0x03 | Slide left to right |
| 0x04 | Slide right to left |
| 0x05 | Slide left to right (slow) |
| 0x06 | Slide right to left (slow) |
| 0x07 | Fade to center |
| 0x08 | Slide left to right (fast) |
| 0x09 | Slide right to left (fast) |
| 0x0A | Peek right to left |
| 0x0B | Fade in left |

### Exit & Internal Transitions
| `spriteExitOrInternalTransition` | Type | Transition |
|----------------------------------|------|------------|
| 0x00 | N/A | Sprite does not exit |
| 0x01 | Exit | Slide from center to right fade out |
| 0x02 | Exit | Slide from center to left fade out |
| 0x03 | Internal | Slide center to right and stay |
| 0x04 | Internal | Slide center to left and stay |
| 0x05 | Exit | Slide left to right fade out |
| 0x06 | Exit | Slide left to left fade out |
| 0x07 | Exit | Fade out from center |
| 0x08 | Exit | Fade out left |
| 0x09 | Internal | Slide left to right and stay |
| 0x0A | Internal | Slide right to left and stay |

### Sprite Shaking Effects
| `spriteShake` | Effect |
|----------------|--------|
| 0x00 | No shake |
| 0x01 | Shake center |
| 0x02 | Bounce horizontal center |
| 0x03 | Bounce horizontal center with small shakes |
| 0x04 | Shake right |
| 0x05 | Shake left |

## `KBG_DISP` (0x02)
**Subroutine address**: 0x2052CA8

**Parameters**:
* `kbgIndex`: The index of the k-background as defined in `BGTBL.S` (dat.bin #003)

Loads a "KBG" into memory. It it unknown what these files do once loaded.

## (0x03)
## `BG_DISP` (0x04)
**Subroutine address**: 0x205602C

**Parameters**:
* `bgIndex`: The index of the background as defined in `BGTBL.S` (dat.bin #003)

Displays a background image on the lower screen.

## `SCREEN_FADEIN` (0x05)
**Subroutine address**: 0x2052E5C

**Parameters**:
* `timeToFade`: The length of the fade in frames
* `unused`
* `fadeLocation`: 0 is bottom screen, 1 is top screen, 2 is both screens
* `fadeColor`: 1 is black, 2 is white, 0 is the color set by a previous `SCREEN_FADEOUT`.
  0 must be used if there was a `SCREEN_FADEOUT` used previously. 1 and 2 must be used if no previous `SCREEN_FADEOUT` was called. Color is only applied to bottom screen fade, top screen is always black.

## `SCREEN_FADEOUT` (0x06)
**Subroutine address**: 0x2052F9C

**Parameters**:
* `timeToFade`: The length of the fade in frames
* `unused`: 
* `fadeColorRed`: Red component of the fade color (0-255)
* `fadeColorGreen`: Green component of the fade color (0-255)
* `fadeColorBlue`: Blue component of the fade color (0-255)
* `fadeLocation`: 0 is bottom screen, 1 is top screen, 2 is both screens

## (0x07)
## `SND_PLAY` (0x08)
**Subroutine address**: 0x20531E0

**Parameters**: 
* `soundIndex`: The index of the sound to be played from `snd.bin`
* `mode`: Either 6 or 7 &ndash; 6 = sound start, 7 = sound stop
* `volume`: The volume of the sound
* `crossfadeDupe`: Duplicate of `crossfadeTime` below (only used once in the game)
* `crossfadeTime`: Time in frames that the sound will crossfade; ony can be used when changing the volume of the same sound

Plays a sound from the SDAT `snd.bin`.

## `REMOVED` (0x09)
**Subroutine address**: 0x00

Removed in final version of game (not referenced in any scripts.)

## (0x0A)
## `BGM_PLAY` (0x0B)
**Subroutine address**: 0x20532B0

**Parameters**:
* `bgmIndex`: The index of the background music to be played as defined in `DS_SND.S` (dat 0x9A)
* `mode`: 2 = BGM start, 4 = BGM stop
* `volume`: The volume of the BGM
* `fadeInTime`: Time in frames that the BGM will fade in (only used in modes 2 and 5)
* `fadeOutTime`: Time in frames that the BGM will fade out (only used in modes 3 and 4)

Plays or stops background music.

## (0x0C)
## `FLAG` (0x0D)
**Subroutine address**: 0x2053490

**Parameters**:
* `flag`: The flag to set or clear
* `set`: 1 = set, 0 = clear

Sets or clears a flag. Note that the value of the flag is for some reason one greater than its actual name (e.g. "F70" is accessed by `FLAG 71`).

## (0x0E)
## `TOGGLE_DIALOGUE` (0x0F)
**Subroutine address**: 0x2053554

**Parameters**:
* `show`: If 1, shows the dialogue box; if 0, hides the dialogue box.

Shows/hides the dialogue box. Note that plenty of other commands already do one of these (e.g., `DIALOGUE` automatically shows the dialogue box).

## `SELECT` (0x10)
**Subroutine address**: 0x2053580

**Parameters**:
* `option1`: The 1-indexed number of the first choice to be presented
* `option2`: The 1-indexed number of the second choice to be presented
* `option3`: The 1-indexed number of the third choice to be presented
* `option4`: The 1-indexed number of the fourth choice to be presented
* `unknown08`: 
* `unknown0A`: 
* `unknown0C`: 
* `unknown0E`: 

Presents the player with a series of choices that branch the dialogue tree. Choices are defined in their own section and have IDs that correspond to flags set in the flag section. Each ID also corresponds to a specific code block to which the script execution jumps after selection, though this mechanism is not well understood.

## `SCREEN_SHAKE` (0x11)
**Subroutine address**: 0x2053758

**Parameters**:
* `duration`: Effect duration in frames
* `horizontalIntensity`: Intensity of the shake in the horizontal direction
* `verticalIntensity`: Intensity of the shake in the vertical direction

Shakes the bottom screen.

## (0x12)
## `GOTO` (0x13)
**Subroutine address**: 0x2053884

**Parameters**:
* `blockId`: The ID of the script block to jump to as defined in the Labels section

Jumps to a particular code block.

## (0x14)
## `WAIT` (0x15)
**Subroutine address**: 0x20539D0

**Parameters**:
* `frames`: The number of frames to wait

Waits a particular number of frames.

## (0x16)
## `NOOP1` (0x17)
**Subroutine address**: 0x2053A68

**Parameters**: None.

Does nothing. (Named `NOOP` to avoid conflict with ARM assembly `NOP`.) This command always follows `TRANS_OUT`.

## `VGOTO` (0x18)
**Subroutine address**: 0x2053A70

**Parameters**:
* `conditionalIndex`: The index of the conditional to check from the conditionals section
* `unused`
* `gotoLocation`: The ID of the script block to jump to

Goes to a specified script block if a specified conditional is true.

## `HARUHI_METER` (0x19)
**Subroutine address**: 0x2053BC0

**Parameters**:
* `unused`: Does not seem to be used
* `addValue`: The value to add to the Haruhi Meter (positive values move the meter toward Distracted while negative values move it toward Focused)
* `setValue`: The value to set the Haruhi Meter at (does not show the meter)

Modifies the value of the Haruhi Meter. The meter maximum value is 9.

## (0x1A)
## `BG_PALEFFECT` (0x1B)
**Subroutine address**: 0x2053F7C

**Parameters**:
* `paletteMode`: An index that defines how to change the palette; valid values are 216-220
* `transitionTime`: The time in frames that the BG's palette will take to switch to transition to the effect palette
* `unknownBool`: This clearly does things when looking at the assembly/decomp, but I don't know what it's doing precisely

### Palette Modes
| `paletteMode` | Effect |
|---------------|--------|
| 216 | Default colors |
| 217 | Inverted colors |
| 218 | Grayscale |
| 219 | Sepia |
| 220 | Dimmed |

## `BG_FADE` (0x1C)
**Subroutine address**: 0x20541E0

**Parameters**:
* `bgIndex`: The index of the background to display; defined in `BGTBL.S` (dat 0x003)
* `bgIndexSuper`: The index of a background to display and leave superimposed; specify instead of `bgIndex`
* `fadeTime`: The time to fade in in frames

Similar to `BG_DISPTEMP` but crossfades the background rather than just displaying it.

## `TRANS_OUT` (0x1D)
**Subroutine address**: 0x2054714

**Parameters**:
* `index`: The index of the particular transition to use

Plays a transition to black. Seems to be followed by `NOOP1`.

### Transitions
| `index` | Transition |
| 0x00 | Wipe right |
| 0x01 | Wipe down |
| 0x02 | Wipe diagonal right/down |
| 0x03 | Blinds |
| 0x04 | Blinds |
| 0x05 | Wipe left |
| 0x06 | Wipe up |
| 0x07 | Wipe diagonal left/up |

## `TRANS_IN` (0x1E)
**Subroutine address**: 0x20547AC

**Paremters**:
* `index`: The index of the particular transition to use.

Plays a transition from black into the scene.

### Transitions
| `index` | Transition |
| 0x00 | Wipe right |
| 0x01 | Wipe down |
| 0x02 | Wipe diagonal right |
| 0x03 | Blinds |
| 0x04 | Blinds |
| 0x05 | Wipe left |
| 0x06 | Wipe up |
| 0x07 | Wipe diagonal left/up |

## `SET_PLACE` (0x1F)
**Subroutine address**: 0x2054860

**Parameters**:
* `display`: 0 hides the location, 1 displays it
* `placeIndex`: Place name graphic as an index into `PLACE.S` (dat 0x07A)

Modifies the displayed "place name."

## (0x20)
## `SET_READ_FLAG` (0x21)
**Subroutine address**: 0x2054A3C

**Parameters**: None

Sets the read flag for a particular script section, indicating that this section can be skipped.

## (0x22)
## (0x23)
## `LOAD_ISOMAP` (0x24)
**Subroutine address**: 0x2054B14

**Parameters**:
* `mapFileIndex`: The index of the map in dat.bin

Loads an isometric map for usage by `ISO_START`.

## `INVEST_START` (0x25)
**Subroutine address**: 0x2054B6C

**Parameters**:
* `unknown00`
* `unknown01`
* `unknown02`
* `unknown03`
* `endScriptBlock`: The script block that contains the `INVEST_END` command.

Starts investigation mode.

## `INVEST_END` (0x26)
**Subroutine address**: 0x2054BE0

**Parameters**: None

Ends investigation mode and returns to the main visual novel format of the game.

## `CHIBI_EMOTE` (0x27)
**Subroutine address**: 0x2054C44

**Parameters**:
* `chibiIndex`: The index of the chibi to emote
* `emoteIndex`: The index of the emote that should be shown

This command displays an emote in a speech bubble above a chibi figure on the top screen.

| `emoteIndex` | Emote |
|--------------|-------|
| 0x01 | Exclamation point (!) |
| 0x02 | Light bulb |
| 0x03 | Anger mark |
| 0x04 | Music note |
| 0x05 | Sweat drop |

## `NEXT_SCENE` (0x28)
**Subroutine address**: 0x2054C78

**Parameters**: None

Ends the scene and moves to the next one as listed in `SCENARIO.S` (evt.bin #580).

## (0x29)
## `GLOBAL` (0x2A)
**Subroutine address**: 0x2054D48

**Parameters**:
* `globalIndex`: The index of the global variable to modify (2-7)
* `value`: The value to add to the global variable

Modifies one of six global variables. These variables persist across scenes.

## `CHIBI_ENTEREXIT` (0x2B)
**Subroutine address**: 0x2054D7C

**Parameters**:
* `chibiIndex`: Specifies the chibi to add (1 = Kyon, 2 = Haruhi, 3 = Mikuru, 4 = Nagato, 5 = Koizumi)
* `mode`: Specifies whether the chibi should enter or leave (0 = enter, 1 = leave)
* `delay`: Specifies the number of frames after which the chibi should enter or exit

Specifies a chibi figure to enter or exit the top screen.

## (0x2C)
## `GLOBAL2D` (0x2D)
**Subroutine address**: 0x2054FA8

**Parameters**:
* `value`: The value to set variable `global2D` to

Sets a global variable to a specified value. Only used in one place so it's difficult to determine what it affects.

## (0x2E)
## (0x2F)
## (0x30)
## (0x31)
## (0x32)
## (0x33)
## (0x34)
## (0x35)
## (0x36)
## `EPHEADER` (0x37)
**Subroutine address**: 0x20555DC

**Parameters**:
* `headerIndex`: The index of the title texture to use; corresponds to entry 0xD1 + `headerIndex` in `SYSTEX.S` (dat 0x9B), i.e. 1 = Episode 1, 2 = Episode 2, 3 = Episode 3, 4 = Episode 4, 5 = Episode 5, 6 = Epilogue (if you want to be really clever, -1 is the main menu title)

Sets the upper screen to be an episode title texture.

## `NOOP2` (0x38)
**Subroutine address**: 0x20556E8

**Parameters**: None

Does nothing. (Named `NOOP` to avoid conflict with ARM assembly `NOP`.)

## (0x39)
## `BG_DISPTEMP` (0x3A)
**Subroutine address**: 0x2055810

**Parameters**:
* `bgIndex`: The index of the background as defined in `BGTBL.S` (dat.bin #003)

Exactly as `BG_DSIP` except that the background change can be undone with `BG_REVERT`.

## (0x3B)
## `OP_MODE` (0x3C)
**Subroutine address**: 0x2055D84

**Parameters**: None

Suppresses the top screen UI, disables dialogue skipping, and marks the center of the screen as the position the Kyon chibi walks to, and sends the Kyon chibi out. Used only in the opening text crawl.

## `WAIT_CANCEL` (0x3D)
**Subroutine address**: 0x2055E78

**Parameters**:
* `frames`: The number of frames to wait.

A command nearly identical to `WAIT`, but allows for the wait to be canceled with a button press or screen tap.

## `BG_REVERT` (0x3E)
**Subroutine address**: 0x2055EEC

**Parameters**: None

Reverts the background to the last call of `BG_DISP` (i.e. undoes any `BG_FADE` or `BG_DISPTEMP` calls).

## (0x3F)