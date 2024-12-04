Suzumiya Haruhi no Chokuretsu was developed by Shade and published by SEGA. Thus, it uses common Shade formats as well as some proprietary Sega formats.

## ROM Structure
The Chokuretsu ROM contains the following files:

* `bgm/` &ndash; A directory containing background music
    - `BGM001.bin` through `BGM034.bin` &ndash; Music files in ADX format.
* `movie/` &ndash; A directory containing movie files using MODS format (Mobiclip DS encoding &ndash; decoder [here](https://github.com/Gericom/MobiclipDecoder); however, it doesn't properly extract audio for this game)
    - `MOVIE00.mods` &ndash; The OP video
    - `MOVIE01.mods` &ndash; The ED/credits video
* `vce/` &ndash; A directory containing voice files
    - Various `.bin` voice files &ndash; All stored in Sega's ADX and AHX formats (used as far back as the Dreamcast).
* `dat.bin` &ndash; Data file container.
* `evt.bin` &ndash; Event file container. Most of these are standard event files containing scene dialogue.
* `grp.bin` &ndash; Graphics file container. Contains texture/tile, layout, and animation data. A special file of note is the very last file in the archive, #0xE50 (ZENFONTBNF), which is the font file. It has no header and is simply a standard DS 4BPP, 16-pixel wide tile file.
* `scn.bin` &ndash; The contents of this file archive are unknown and have not been reverse engineered.
* `snd.bin` &ndash; A standard SDAT archive containing the sound effects used in the game.

All files are little-endian (as expected of ARM architecture).

## Archive Files
The Shade archive files are arcane and honestly very ugly; however, they are fairly well-understood. The structure is as follows:

* **0x00-0x03** &ndash; The number of items contained within the archive.
* **0x04-0x07** &ndash; The "magic integer most-significant bits multiplier" (MMSB), used in the calculation of the "magic integer."
* **0x08-0x0B** &ndash; The "magic integer least-significant bits multiplier" (MLSB), used in the calculation of the "magic integer."
* **0x0C-0x0F** &ndash; The "magic integer most-significant bits shift" (S), used in the calculation of the "magic integer."
* **0x10-0x13** &ndash; The "magic integer least-significant bits bitwise-and" (A), used in the calculation of the "magic integer."
* **0x14-0x17** &ndash; This value acts as an integrity check for the archive; it should always be 0xADEC1493 or 0xADEC1494.
* **0x1C-0x1F** &ndash; The length of the filename section.
* **Magic Integer Section** &ndash; Starting at 0x20 and ending at (0x20 + 4 * NumItems), this section comprises the "magic integers" which contain
    the offsets and compressed lengths of the files in the archive. The offset is calculated from this number by the following formula:
    ```csharp
        Offset = (MagicInteger >> S) * MMSB;
    ```
    The compressed length meanwhile starts with:
    ```csharp
        MagicLengthInteger = 0x7FF + (MagicInteger & A) * MLSB;
    ```
    and then uses that MagicLengthInteger in an absolutely unhinged routine to calculate the file length. An implementation of the routine can be found
    in the `GetFileLength()` method in [`ArchiveFile.cs`](https://github.com/haroohie-club/ChokuretsuTranslationUtility/blob/main/HaruhiChokuretsuLib/Archive/ArchiveFile.cs).

    Encoded file lengths and offsets are all multiples of 0x800.
* **Secondary Integer Section** &ndash; Starting at (0x20 + 4 * NumItems) and ending at (0x20 + 8 * NumItems), this section's function remains unknown. It does not seem to be used in-game.
* **Filenames Section** &ndash; Starting at (0x20 + 8 * NumItems), this section is not used in-game, only by Shade tooling. It contains the filenames of all the files with a simple cipher.
* **Files** &ndash; The files in the archives are compressed using a custom LZ algorithm (referred to as Shade compression). 

## Notable Data Files
The files in `dat.bin` largely each have their own class or struct that they serialize and thus are difficult to generalize. However, some of these files
have been reverse-engineered, so their structures will be noted in this section. Additionally, while they each represent their own thing, they do have
a common header structure that they share with the event files in `evt.bin`. In this section, we will also denote a few files which are stored in `evt.bin` that
are not event files and thus have more in common with the data files.

### Header Structure
* **0x00-0x03**: Number of sections in the file
* **0x04-0x07**: Pointer to the end pointers section
* **0x08-0x0B**: Pointer to start of the file
* **0x0C-(0x0C + 0x08 * `NumSections`)**: A list of the sections in the file: the first four bytes describe a pointer to that section while the following four bytes describe the number of items in the section
* **End Pointers section**: At the end of the file, there is a set of pointers that point to every pointer in the main file. This allows those pointers to be resolved into RAM addresses when the file is loaded

### DAT #0x003 (BGTBL.S)
This is the "background table" file which contains definitions for all the backgrounds in the game (including top screen "kinetic backgrounds" and CGs). The structure of each entry is as follows:

* **0x00-0x01**: The type of the background; the options are:
    - `KINETIC_SCREEN` (0): this is the top screen backgrounds scroll continuously to the left; they are defined as "screen" files that contain data loaded directly into VRAM
    * `TEX_BG` (1): a standard, two-component visual novel background used on the bottom screen
    * `TEX_CG` (10): a standard, two-component CG used on the bottom screen
    * `TEX_CG_DUAL_SCREEN` (11): a large, two-component CG displayed on both the top and bottom screens that can be scrolled up and down
    * `TEX_CG_WIDE` (12): a wide, two-component CG displayed on the bottom screen that can be scrolled left and right
    * `TEX_CG_SINGLE` (15): a tall, single-component CG displayed on the bottom screen that can be scrolled up and down
* **0x02-0x03**: The index of the first background image (or screen data for `KINETIC_SCREEN` BGs)
* **0x04-0x05**: The index of the second background (0 for `TEX_CG_SINGLE`)

### DAT #0x007 (CHIBI.S)
This is the chibi definition file which defines all the chibis used on the top screen and during the ADV portions of the game. Each chibi in the file is composed of 56 chibi entries; the structure of each is:

* **0x00-0x01**: The chibi's texture, the grp.bin index of the sprite texture
* **0x02-0x03**: The chibi's animation, the grp.bin index of the sprite animation

The chibi entries are defined in a set order that determines their function. The order of this is reproduced below:
1.  Idle animation, facing down to the left
2.  Idle animation, facing down to the right
3.  Idle animation, facing up to the left
4.  Idle animation, facing up to the right
5.  Walk cycle animation, facing down to the left
6.  Walk cycle animation, facing down to the right
7.  Walk cycle animation, facing up to the left
8.  Walk cycle animation, facing up to the right
9.  Search for singularity animation, facing down to the left
10. Search for singularity animation, facing down to the right
11. Search for singularity animation, facing up to the left
12. Search for singularity animation, facing up to the right
13. Erase singularity animation, facing down to the left
14. Erase singularity animation, facing down to the right
15. Erase singularity animation, facing up to the left
16. Erase singularity animation, facing up to the right
17. Puzzle phase failure animation, facing down to the left
18. Puzzle phase failure animation, facing down to the right
19. Puzzle phase failure animation, facing up to the left
20. Puzzle phase failure animation, facing up to the right
21. Puzzle phase success animation, facing down to the left
22. Puzzle phase success animation, facing down to the right
23. Puzzle phase success animation, facing up to the left
24. Puzzle phase success animation, facing up to the right
25. Puzzle phase ability use animation, facing down to the left
26. Puzzle phase ability use animation, facing down to the right
27. Puzzle phase ability use animation, facing up to the left
28. Puzzle phase ability use animation, facing up to the right
29. Puzzle phase ability failure animation, facing down to the left
30. Puzzle phase ability failure animation, facing down to the right
31. Puzzle phase ability failure animation, facing up to the left
32. Puzzle phase ability failure animation, facing up to the right
33. Run cycle animation, facing down to the left
34. Run cycle animation, facing down to the right
35. Run cycle animation, facing up to the left
36. Run cycle animation, facing up to the right
37. Unknown
38. Unknown
39. Unknown
40. Unknown
41. Look animation, facing down to the left
42. Look animation, facing down to the right
43. Look animation, facing up to the left
44. Look animation, facing up to the right
45. Static pose 97, facing down to the left
46. Static pose 97, facing down to the right
47. Static pose 97, facing up to the left
48. Static pose 97, facing up to the right
49. Static pose 98, facing down to the left
50. Static pose 98, facing down to the right
51. Static pose 98, facing up to the left
52. Static pose 98, facing up to the right
53. Static pose 99, facing down to the left
54. Static pose 99, facing down to the right
55. Static pose 99, facing up to the left
56. Static pose 99, facing up to the right

### DAT #0x008 (CHRDATA.S):
This is the "character data" file which defines all the character sprites. Each sprite is composed of three components:
* The **body** of the sprite, which involves three textures and a layout; multiple sprites can share the same body
    - Two of the textures are common between all the sprites that share that body, but the third is unique to each sprite
* The **eye** texture and animation
* The **mouth** texture and animation

 The structure of each sprite entry is as follows:

* **0x00-0x01**: Unknown
* **0x02-0x03**: A boolean determining whether this sprite is a "large" sprite or not; large sprites are ones in which the character is closer to the screen and thus the mouth and eye components are larger
* **0x04-0x05**: The character the sprite is associated with (uses the `Speaker` enum)
* **0x06-0x07**: The grp.bin index of the first body texture
* **0x08-0x09**: The grp.bin index of the second body texture
* **0x0A-0x0B**: The grp.bin index of the body layout
* **0x0C-0x0D**: The grp.bin index of the third body texture
* **0x0E-0x0F**: Unused; the disassembly implies that this is for a common animation file (possibly a body animation?)
* **0x10-0x11**: The grp.bin index of the eye texture
* **0x12-0x13**: The grp.bin index of the eye animation
* **0x14-0x15**: The grp.bin index of the mouth texture
* **0x16-0x17**: The grp.bin index of the mouth animation

### DAT #0x06F (EXTRA.S)
This is the "extras" definition file that determines various things in the extra mode. It is composed of three sections:
1. The BGM data section
2. The CG data section
3. The extras "settings" section, which contains the number of BGMs and CGs and the pointers to those sections

#### BGMs
Each entry in the BGM extra data section is structured as follows:
* **0x00-0x01**: The index of the BGM in `SND_DS.S`
* **0x02-0x03**: The ID of the flag indicating that the BGM has been encountered in-game
* **0x04-0x07**: A pointer to a string which defines the title of the BGM as displayed in the BGM viewer in the extras mode

#### CGs
Each entry in the CG extra data section is structured as follows:
* **0x00-0x01**: The index of the CG in `BGTBL.S`
* **0x02-0x03**: Unknown
* **0x04**: Unknown
* **0x05**: A byte representing the flag indicating the CG has been encountered in-game; this flag is offset by 851 (e.g. the actual value of the flag is `[this byte] + 851`)
* **0x06-0x07**: Padding
* **0x08-0x0B**: A pointer to a string which defines the title of the CG as displayed in the CG viewer in the extras mode

### DAT 0x009-0x06D (Chess Files)
Each of these contains the chess files defining the layout of a chessboard to be used by a chess puzzle. These files are structured in a single section as follows:

* **0x14-0x17**: The number of moves the player is permitted to make to solve the puzzle
* **0x18-0x1B**: The time limit for completing the puzzle in seconds
* **0x1C-0x1F**: Unknown
* **0x20-0x6F**: A 64-byte array representing each space on the chessboard from the top left to the bottom right. The chess pieces are defined as follows:
  - 0x00: Empty space
  - 0x01: King
  - 0x02: Queen
  - 0x03: Left Rook
  - 0x04: Right Rook
  - 0x05: Left Bishop
  - 0x06: Right Bishop
  - 0x07: Left Knight
  - 0x08: Right Knight
  - 0x09-0x10: Each of the pawns from files A-H

If the 0x80 bit in the byte is set, the piece is black; if it is clear, the piece is white.

### DAT #0x070 (FACEMOVE.S)
Unknown at this time.

### DAT #0x071 (FONT.S)
Contains the charmap for the font (mapping characters to positions on the font graphic)

### DAT #0x072 (ITEM.S)
Contains definitons for the unused "items" in the game. Each item entry is simply a short pointing to a `grp.bin` index of the graphic associated with that item

### DAT #0x075 (MESS.S)
Contains definitions for all of the UI text in the game. Each entry is a pointer to a string containing UI text.

### DAT #0x076 (MESSINFO.S):
This is the dialogue settings file and contains a standard header followed by (at **0x14**) a list of structs (the number of which is stored in **0x10-0x13**) containing
information on each character's dialogue settings. The 8-byte structs are structured as follows:
* **0x00-0x01** &ndash; short containing the index of the speaker whose settings are being defined. This maps exactly to the index used in the Dialogue Section of event files
    and thus is also represented by `enum Speaker`.
* **0x02-0x03** &ndash; short containing the index of the sound font used by this character (for unvoiced lines).
* **0x04-0x07** &ndash; integer containing the text timer/inverse text speed for the character. The higher this number is, the slower they speak.

### DAT #0x079 (PARAM.S)
Unknown at this time.

### DAT #0x07A (PLACE.S)
Contains definitions for the various "place" graphics displayed on the top screen to indicate the current location. Each entry contains an integer pointing to the `grp.bin` index of that place graphic.

### DAT #0x07D (QMAP.S)
Contains definitions for the various point-and-click adventure/puzzle maps in the game. The structure of each entry is as follows:

* **0x00-0x03**: A pointer to the name of the map file
* **0x04-0x07**: A boolean value indicating whether the map is a puzzle phase map (0: adventure, 1: puzzle)

### DAT #0x09A (SND_DS.S)
Contains definitions of all the different audio for the game. This file has 9 sections, but only three are currently understood.

#### SFX Section (Section 4)
The SFX section contains definitions for all the sound effects used in the game (SFX are contained in the `snd.bin` SDAT). The entries are defined as follows:

* **0x00-0x01**: The index of the sequence archive in the SDAT containing this SFX
* **0x02-0x03**: The index of the SFX's sequence in that sequence archive
* **0x04-0x05**: The volume at which to play the SFX by default
* **0x06-0x13**: Unknown (one short followed by three ints)

#### BGM Section (Section 5)
The BGM section contains definitions for all of the background music tracks used in the game. Each BGM track is defined as a pointer to a string with the name of the file to play.

#### Voice Section (Section 6)
The voice section contains definitions for all of the voiced line files used in the game. Each voiced line track is defined as a pointer to a string with the name of the file to play.

### DAT #0x09B (SYSTEX.S):
This file contains references to several graphics files used throughout the game. The file contains two sections: a section defining each system texture and a section defining load orders for those systex entries.

#### System Texture Entry
The system texture entries are defined as follows:
* **0x00-0x03**: An integer indicating which screen the texture is optimized for; the main engine (bottom screen) is 0 and the sub engine (top screen) is 1
* **0x04-0x05**: The `grp.bin` index of the texture
* **0x06-0x07**: The *tpage* of the texture &ndash; this property's name is known through debug strings found in the ARM9 binary but its exact function is not understood yet
* **0x08-0x09**: Palette number &ndash; the index of the palette to use in 4bpp/16-color images (0-15)
* **0x0A-0x0B**: A boolean value that, if false, will cause the game to skip some validation routines when loading the texture
* **0x0C-0x0D**: A short indicating the "load method" for the texture &ndash; not well understood at this point
* **0x0E-0x0F**: Unknown
* **0x10-0x11**: Presumably, this is related to the maximum VRAM to allocate for the texture; the name of the property is known from ARM9 binary debug strings but its exact function is not well-understood
* **0x12-0x17**: Three unknowns shorts
* **0x18-0x19**: The `grp.bin` index of the animation used by the system texture
* **0x1A-0x1B**: If the texture is optimized for the sub engine, this is the width of the tiles that should be allocated to the OAM
* **0x1C-0x1D**: If the texture is optimized for the sub engine, this is the height of the tiles that should be allocated to the OAM
* **0x1E-0x23**: Three unknown shorts
* **0x24-0x2B**: Two unknown integers

#### Load Order Entry
Each load order is a short containing an index to a specific system texture entry. The load orders are what are usually read by the game when determining which system texture to display (rather than directly referencing a systex entry).

### DAT #0x09D (TRANSITION.S)
This file presumably contains definitions for the transitions used by the `TRANS_IN` and `TRANS_OUT` commands; it is currently not reverse-engineered.

### EVT #0x06A (CHESS.S)
This file defines the chess menu as it appears in the extras mode. It is structured into seven sections: the first is a simple list of all the event files in the game that are contained in the chess extras mode. The second through seventh are "chess definitions" for each character tab in the chess menu.

The list of event file indices is simply a list of shorts padded to four-byte alignment.

Each "chess character definition": is structured as follows:
* **0x00-0x01**: A short representing the `Speaker` enum character associated with this chess definition
* **0x02**: A boolean value -- if 1, this chess mode needs to be unlocked by completing the previous chess mode
* **0x03**: A byte representing the number of chess puzzles defined for this character
* **0x04-0x07**: An integer pointer to the title of this chess character (displayed at the top of the chess menu)
* **0x08-0x0B**: An integer pointer to the string displayed when this chess character is still locked (if applicable)

After this point, the chess puzzles for this character are defined. Each chess puzzle definition is a 12-byte struct structured as follows:
* **0x00-0x01**: A short representing the flag that is set when this puzzle is completed
* **0x02-0x03**: A short representing the `evt.bin` index of the event file to load for this chess puzzle
* **0x04-0x07**: An integer boolean value representing whether this puzzle is timed -- if 1, will display a little stopwatch icon next to the puzzle's title
* **0x08-0x0B**: An integer pointer to the title of this chess puzzle

### EVT #0x219 (EVTTBL.S)
This file contains the event table which defines special properties for the event files. Each entry in the event table is structured as follows:

* **0x00-0x03**: A string representing the name/title of the event file
* **0x04-0x05**: The `evt.bin` index of the event file
* **0x06-0x07**: An index indicating which SDAT group the event uses (determining which sound effects should be loaded into memory when the event is started)
* **0x08-0x09**: The first read flag of the event file; every section of the event file has an automatically-assigned read flag incremented sequentially from this value
* **0x0A-0x0B**: Padding

### EVT #0x244 (SCENARIO.S)
The scenario file contains the definition of the overall game flow as well as definitions for each of the "group selection" events in the game. First, a definition of terms:

* The _scenario_ (or _game flow_) is a set of commands that defines the overall structure of the game, including which events are displayed as well as puzzle phases and other encounters
* A _group selection_ (or _scenario selection_) is the portion of the game where groups of characters are allocated to different activities, causing a branching narrative path.
* A _scenario activity_ (or _route_selection_) is one of the two to four activities available for allocating characters to during a group selection event. Each activity has a name and is also positioned on the screen
    in a colored block labeled A, B, C, or D.
* A _scenario route_ (or _route_) is a combination of characters allocated to a particular activity. If Kyon is present in that allocation, then the game will progress to the event associated with that route

* A set of sections the contents of the group selections. Each group selection has a set of sections defining the "Kyonless Topics" for each route, followed by a set of sections defining the route selections for that group selection.
* A section defining the group selections
* A section defining the overall scenario (list of scenario commands)
* A settings section

#### Kyonless Topic Sections
Each Kyonless topic section defines a set of topics that will be received if all the characters required for a route _except Kyon_ are allocated to that position. Each topic is definied as a short index into `TOPIC.S`.

#### Scenario Activity Sections
Each scenario activity section contains is structured as follows:

* **0x00-0x03**: A pointer to the title of the activity
* **0x04-0x07**: A pointer to the "future description" of the activity (i.e. the description of what _will_ happen if the activity is selected; seen on the group selection screen)
* **0x08-0x0B**: A pointer to the "past description" of the activity (i.e. the description of what _happened_ if the activity was selected; seen on the after action/topics collected screen)
* **0x0C-0x17**: A set of three integers defining the _best_ character combination for this activity (i.e. the most topics will be received)
* **0x18-0x23**: A set of three integers defining the _worst_ character combination for this this activity (i.e. the least topics will be received)
* **0x24-0x27**: An integer indicating a required brigade member for this activity (i.e. a character locked into this activity)
* **0x28-0x2B**: An integer boolean indicating whether Haruhi is present on the activity (Haruhi is always locked to a particular activity)

Characters for the best/worst groups and the required brigade member are defined as follows:
* -1: Any
* 3: Mikuru
* 4: Nagato
* 5: Koizumi
* 22: None

Following this are a list of all the routes for this activity. Each route has the following structure:

* **0x00-0x03**: An integer indicating which characters are involved (see below for how this is defined)
* **0x04-0x05**: The `evt.bin` index of the event file associated with this route
* **0x06-0x07**: The flag indicating this route has been completed
* **0x08-0x0B**: A pointer to the Kyonless topics section associated with this route
* **0x0C-0x0F**: A pointer to the title for this route (seen in a speech bubble when Kyon is placed with the other characters required for this route)

The characters involved are defined with a bitmask.

| Brigade Member | Bitmask     |
|----------------|-------------|
| Kyon           | 0b0000_0010 |
| Haruhi         | 0b0000_0100 |
| Mikuru         | 0b0000_1000 |
| Nagato         | 0b0001_0000 |
| Koizumi        | 0b0010_0000 |

Thus, a route that only involves Kyon would have a value of 2. A route with both Kyon and Haruhi would have a value of 6. A route with all characters would have a value of 62.

#### Group Selections Section
Each group selection has a simple definition in this section:

* **0x00-0x03**: The number of activities in the selection (2-4)
* **0x04-0x13**: The pointers to the activities in the selection (0 if null)

#### Scenario Commands Section
This section defines the overall game flow (the main scenario) as a series of commands. The commands available are defined in the [scenario commands](Scenario-Commands) document.

#### Scenario Settings Section
This section contains pointers to the scenario commands section and group selections section as well as the number of commands and selections in each of those sections.

### EVT #0x245 (TOPIC.S):
This file contains definitions for all the topics in the game. The topic entries are defined as follows:

* **0x00-0x01**: The "card type" of the topic
    - 0: Main
    - 1: Haruhi
    - 2: Mikuru
    - 3: Nagato
    - 4: Koizumi
    - 5: Sub
* **0x02-0x03**: The "type" of the topic
    - 0: Main
    - 1: Haruhi
    - 2: Character
    - 3: Sub
* **0x04-0x05**: The ID of the topic (this is also the flag associated with obtaining the topic)
* **0x06-0x07**: The `evt.bin` index of the event file associated with this topic (for non-sub topics, the scene that plays when using the topic in the puzzle phase)
* **0x08**: The episode group of the topic (1-5)
* **0x09**: The puzzle phase group of the topic (referenced by the puzzle phases)
* **0x0A-0x0B**: The category of the topic -- this is essentially the same as the topic type but contains an additional value for "hidden" topics (i.e. fake main topics, described below)
    - 0: Main
    - 1: Sub
    - 3: Character
    - 4: Haruhi
    - 5: Hidden
* **0x0C-0x0D**: The base time gain from this topic (the amount of time you gain by using it before modified by the character accompanying Haruhi)
* **0x0E-0x11**: Two unknown shorts
* **0x12-0x13**: The percentage to multiply the base time gain by if Kyon is accompanying Haruhi
* **0x14-0x15**: The percentage to multiply the base time gain by if Mikuru is accompanying Haruhi
* **0x16-0x17**: The percentage to multiply the base time gain by if Nagato is accompanying Haruhi
* **0x18-0x19**: The percentage to multiply the base time gain by if Koizumi is accompanying Haruhi
* **0x1A-0x1B**: Padding
* **0x1C-0x1F**: A pointer to the title of this topic
* **0x20-0x23**: A pointer to the description of this topic

#### Main Topics and Hidden Topics
Unlike most topics, main topics are confusing as there are actually _two_ of them for each topic. The first is the actual main topic that is used and referenced by the scripts. The second is a
hidden main topic that contains the reference to the associated event. The hidden topic has an ID/flag 40 greater than the actual main topic. The reason for this system's existence is unknown.

### EVT 0x24C (TUTORIAL.S)
This file contains the mappings for the five tutorials in the game. These tutorials are hardcoded as part of the puzzle phase. The entries are structured as follows:

* **0x00-0x01**: The ID/flag of the tutorial
* **0x02-0x03**: The `evt.bin` index of the tutorial's event file

### EVT 0x24D (VOICEMAP.S)
This file is only included in our patch (not in the base game), but I am documenting it here anyway. This file controls the subtitles displayed for the voiced lines in the game.

Each voiced line is treated as its own section. Additionally, instead of the "start file" offset in the header, the text `SUBS` is placed as a means of identifying
whether this file has been loaded into memory.

Each voice map is structured as follows:

* **0x00-0x03**: A pointer to the name of the voiced line file to subtitle
* **0x04-0x07**: A pointer to the text to display as the subtitle
* **0x08-0x09**: The x-position on the screen to display the subtitle at
* **0x0A-0x0B**: The y-position on the screen to display the subtitle at
* **0x0C-0x0D**: The font size for the subtitle
* **0x0E-0x0F**: The target screen for the subtitle (0: bottom, 1: top)
* **0x10-0x13**: The timer for how long the subtitle should be displayed on-screen 

## Event Files
Event files control all of the scenes ("events") in the game and are all contained within `evt.bin`. They share the same header structure as data files.

Their sections are defined as follows.

### Title Section
Defines the title of the event, which is the same as the script name. This is not used in all files, however.

### Unknown Section 1
Unknown. Entries in this section are single integers.

### Interactable Objects Section
For ADV map events, contains definitions for the interactable objects in the scene. The objects are defined as follows:

* **0x00-0x01**: The object ID (as defined in the map file)
* **0x02-0x03**: The ID of the script block triggered by interacting with this object
* **0x04-0x05**: Padding

### Unknown Section 3
Unknown. Entires in this section are a set of three integers.

### Starting Chibis Section
Contains definitions for the chibis that appear on the top screen when the event is loaded. The entries for this section are defined as follows:

* **0x00-0x01**: The `CHIBI.S` index of the chibi
* **0x02-0x0D**: A series of five unknown shorts; as best we can tell, these are most likely just padding and unused by the game's code

### Map Characters Section
For ADV map events, contains definitions for the characters that appear on the isometric map. The entries for this section are defined as follows:

* **0x00-0x03**: The `CHIBI.S` index of the chibi for this character
* **0x04-0x05**: The direction the character faces
    - 0: Down left
    - 1: Down right
    - 2: Up left
    - 3: Up right
* **0x06-0x07**: The X position of the chibi on the map (in terms of tiles)
* **0x08-0x09**: The Y position of the chibi on the map (in terms of tiles)
* **0x0A-0x0B**: The index of the script seciton that triggers when talking to the character
* **0x0C-0x0D**: Padding

### Unknown Section 6
Unknown. Entries in this section are single integers.

### Unknown Section 7
Unknown. Entries in this section are a series of two shorts.

### Choices Section
Defines the choices used by the `SELECT` command. The choices are defined as follows:

* **0x00-0x03**: The ID of the cohice that will be referenced in the `SELECT` command
* **0x04-0x0B**: Padding
* **0x0C-0x0F**: Pointer to the text of the choice
* **0x10-0x13**: Padding

### Unknown Section 8
Unknown. Entries for this section are a series of four integers.

### Unknown Section 9
Unknown. Entries for this section are a series of two integers.

### Unknown Section 10
Unknown. Entries for this section are a series of two integers.

### Labels Section
Defines the labels for (or names of) the script blocks. The entries are defined as follows:

* **0x00-0x01**: Padding
* **0x02-0x03**: The ID of the script block
* **0x04-0x07**: The pointer to the script block's name

### Dramatis Personae Sections
A series of sections each defining a character's name, referenced by the dialogue section. Not used in-game, was presumably used by Shade's tooling?

### Dialogue Section
Defines the dialogue lines used in the event. The dialogue structures are defined as follows:

* **0x00-0x03**: An integer (`Speaker` enum) indicating the speaker of the dialogue line
* **0x04-0x07**: A pointer to the dramatis personae section with the speaker's name
* **0x08-0x0B**: A pointer to the dialogue line itself.

### Conditionals Section
Defines the conditionals used by the script commands. Each conditional is just a pointer to a string. Conditional strings may only contain upper-case letters (`A`-`Z`),
numbers (`0`-`9`), the `_` underscore character, and the comparator operators (`<`, `>`, `=`, `!`).

### Script Sections
Each script section contains the commands that define what happens during the event. Commands for the event files are documented on the [Event File Commands](Event-File-Commands) page.

### Settings Section
Defines the settings for the event. The settings object is defined as follows:

* **0x00-0x03**: Pointer to the title section
* **0x04-0x07**: Number of Unknown 1 sections
* **0x08-0x0B**: Pointer to the Unknown 1 section pointer
* **0x0C-0x0F**: Number of interactable sections
* **0x10-0x13**: Pointer to the interactable objects section pointer
* **0x14-0x17**: Number of Unknown 3 sections
* **0x18-0x1B**: Pointer to the Unknown 3 section pointer
* **0x1C-0x1F**: Number of starting chibi sections
* **0x20-0x23**: Pointer to the starting chibi section pointer
* **0x24-0x27**: Number of map characters sections
* **0x28-0x2B**: Pointer to the map character section pointer
* **0x2C-0x2F**: Number of Unknown 6 sections
* **0x30-0x33**: Pointer to the Unknown 6 section pointer
* **0x34-0x37**: Number of Unknown 7 sections
* **0x38-0x3B**: Pointer to the Unknown 7 section pointer
* **0x3C-0x3F**: Number of choices
* **0x40-0x43**: Choices section pointer
* **0x44-0x4B**: Unused
* **0x4C-0x4F**: Number of Unknown 9 objects
* **0x50-0x53**: Pointer to Unknown 9 section
* **0x54-0x57**: Number of Unknown 10 objects
* **0x58-0x5B**: Pointer to Unknown 10 section
* **0x5C-0x5F**: Number of labels
* **0x60-0x63**: Pointer to the labels section
* **0x64-0x67**: Number of dialogue entries
* **0x68-0x6B**: Pointer to the dialogue section
* **0x6C-0x6F**: Number of conditionals
* **0x70-0x73**: Pointer to the conditionals section
* **0x74-0x77**: Number of script sections
* **0x78-0x7B**: Pointer to the script defintion section

There are an additional 0xAC bytes of space that are used during runtime.

### Dialogue Notes
The game uses a static-width font that can fit 16 characters per line over two lines in a text box. Dialogue is all Shift-JIS encoded. In addition to standard text,
there are a few scripting control codes that are ASCII-encoded.

* `${num}` &ndash; Text speed controller &ndash; controls how fast the text is unrolled on the screen. Used only in voiced sections to sync the dialogue with voiced lines.
* `#W{num}` &ndash; **W**aits a certain amount of time before proceeding with text unrolling. Used in voiced sections to sync the dialogue with voiced lines as well as in unvoiced sections for dramatic effect.
* `#P{num}` &ndash; Don't know what the P stands for, but this adjusts text color. `{num}` is always two digits. The values are as follows:
    - `#P00` &ndash; standard white text
    - `#P01` &ndash; yellow, used for Kyon's monologue
    - `#P02` &ndash; slightly off-white version of the standard
    - `#P03` &ndash; gray-ish
    - `#P04` &ndash; lavender, used for Information text
    - `#P05` &ndash; red, used for mentioning Topics in dialogue
    - `#P06` &ndash; faded gray
    - `#P07` &ndash; black
* `#DP` &ndash; Always seen on its own, this likely stands for "**D**ialogue **P**laceholder." It seems to allow other actions to take place (likely stuff in the Control Section).
* `#SE{num}` &ndash; Plays a **S**ound **E**ffect from `snd.bin`. Something else is responsible for loading sound effects from the appropriate sound banks. `{num}` is always three digits.
* `#SK0` &ndash; Text **S**ha**k**e effect. Used primarily when Mikuru is afraid. Terminated with `#sk`.

## SHTX Shade Texture Files
Shade texture files (SHTX) are standard graphics files that are all contained within `grp.bin`. The structure of these files is as follows:

* **0x00-0x05** &ndash; The file identifier. Usually is `SHTXDS` (likely, "Shade Texture DS"), but there are three instances of `SHTXD5` occurring. It is unknown if these
    second files have different properties than the `SHTXDS` files.
* **0x06-0x07** &ndash; A short representing the color-space of the image. `0x10` corresponds to 16-color images (4bpp) and `0x100` corresponds to 256-color images (8bpp).
* **0x08-0x09** &ndash; Currently unknown
* **0x0A-0x0B** &ndash; The width of the graphic as it will be rendered on the screen
* **0x0C-0x0D** &ndash; The height of the graphic as it will be rendered on the screen
* **0x0E-0x0F** &ndash; The width (0x0E) and height (0x0F) of the image, each encoded as a single byte. The dimensions are obtained by raising two to the power of the given byte.
* **0x10-0x11** &ndash; The total length of the pixel data array (render width * render height)
* **0x12-0x13** &ndash; Currently unknown
* **Palette Section** &ndash; Starting at 0x14 and spanning 0x60 bytes for 4bpp images and 0x200 bytes for 8bpp images, this section represents the color palette of the image.
    Each color is encoded in a short and uses 15-bits (five bits for each RGB component) with the most-significant bit going unused.
* **Pixel Data Section** &ndash; The remainder of the file after the palette is used to encode the pixel data. The pixel data is encoded in one of two ways:
    - Tile: Standard DS tile format where pixels are encoded in 8x8 blocks. Additionally, these files are all "tiled" in blocks of varying sizes.
    - Texture: Pixels are encoded from left to right, top to bottom. Very straightforward and simple format.
    In both cases, pixels are encoded as byte-long (or 4-bit long in the case of 4bpp images) indices into the palette.

## Graphical Layout Files
Graphical layout files define the way graphics are drawn to the screen, carving out quads from SHTX files and then placing them in 2D screen space.
The structure of these files is as follows:
* **0x00-0x03** &ndash; Appears to be a standard identifier for these files; can either be `0x0001C000` or `0x10048802`.
* **Layout Entries Section** &ndash; Starting at 0x08 and continuing through the end of the file, layout entries are 0x1C-byte long structs that contain
    data about a particular quad to be drawn. Their structure is a series of shorts as follows:
    - **0x00-0x01** &ndash; Unknown short #1.
    - **0x02-0x03** &ndash; SHTX index. This is the index of the SHTX file loaded in memory to pull the quad from.
    - **0x04-0x05** &ndash; Unknown short #2.
    - **0x06-0x07** &ndash; Screen X position; the X position that the quad will be drawn to on the screen.
    - **0x08-0x09** &ndash; Screen Y position; the Y position that the quad will be drawn to on the screen.
    - **0x0A-0x0B** &ndash; Texture width; the width of the quad bounding box within the reference texture.
    - **0x0C-0x0D** &ndash; Texture height; the height of the quad bounding box within the reference texture.
    - **0x0E-0x0F** &ndash; Texture X position; the X position of the quad bounding box on the reference texture.
    - **0x10-0x11** &ndash; Texture Y position; the Y position of the quad bounding box on the reference texture.
    - **0x12-0x13** &ndash; Screen width; the width of the quad as drawn on the screen. If negative, the texture will be flipped.
    - **0x14-0x15** &ndash; Screen height; the height of the quad as drawn on the screen. If negative, the texture will be flipped.
    - **0x16-0x17** &ndash; Unknown short #3.
    - **0x18-0x1B** &ndash; Tint; a 32-bit integer representing an ARBG color to tint the texture.
