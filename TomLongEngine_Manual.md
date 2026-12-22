# Tom Long – The Time Adventure: Python engine user manual

**TomLongEngine** is a new engine for the 1994 DOS adventure *Tom Long – The Time Adventure*. It plays the
original game files on a modern computer (Windows, Linux, macOS), with no DOSBox. It reproduces the original
game closely:
- rooms, walking, scripts and dialogues;
- the intro, the music and the sound effects;
- saved games, which are interchangeable with the original's.

It also adds a resizable window, full screen, external save files and a restart option, and fixes several
bugs of the original.

---

## Contents

1. [What you need](#1-what-you-need)
2. [Installation](#2-installation)
3. [Starting the game](#3-starting-the-game)
4. [Command-line options compared with the original](#4-command-line-options-compared-with-the-original)
5. [Playing: controls](#5-playing-controls)
6. [The menu bar](#6-the-menu-bar)
7. [Display: scaling, aspect correction, full screen](#7-display-scaling-aspect-correction-full-screen)
8. [Sound: music and effects](#8-sound-music-and-effects)
9. [The intro and the closing screen](#9-the-intro-and-the-closing-screen)
10. [Saving and loading](#10-saving-and-loading)
11. [Playing a translated version](#11-playing-a-translated-version)
12. [Bug fixes and differences from the original](#12-bug-fixes-and-differences-from-the-original)
13. [Original behaviour kept on purpose](#13-original-behaviour-kept-on-purpose)
14. [Settings file](#14-settings-file)
15. [Troubleshooting](#15-troubleshooting)
16. [Files in the package](#16-files-in-the-package)
17. [For testers: headless mode](#17-for-testers-headless-mode)
18. [Licences](#18-licences)

---

## 1. What you need

* **The original game files** (the folder with ENGINE.EXE, GRAFIK.PLB, ITEMS.ITM, the `.ROM`, `.DLG`, `.NPC`
  and `.OGM` files, and so on). The engine contains no game data; it reads everything from that folder.
* **Python 3.8 or newer with tkinter.**
  * Windows: the standard installer from python.org includes tkinter. Tick "Add Python to PATH" while
    installing.
  * Linux: install your distribution's Python and its Tk package (for example `python3-tk` on Debian/Ubuntu).
  * macOS: the python.org installer includes Tk.
* Nothing else is required. No pip packages, no pygame.
* **For sound:**
  * Windows: nothing extra. The engine uses Windows' own audio system and the included `hwopl64.dll` /
    `hwopl32.dll`.
  * Linux: the included `libhwopl.so` and one of the usual players `aplay`, `pacat` or `paplay` (normally
    already installed).
  * Any system: if the Python module `sounddevice` is installed, the engine can use that instead.

  Without any of these the game runs silently and tells you why in the **Sound** menu.

---

## 2. Installation

1. Unzip **TomLongEngine.zip** anywhere, for example `C:\Games\TomLongEngine`.
2. Keep all the files of the package together in that folder. The DLLs and `vga8x8.bin` must sit next to
   `tomlong.py`.
3. Keep the game in its own folder, for example `C:\Games\TOMLONG`. You don't need to copy anything into it.

The engine never changes the game files. The only files it writes are:
- saved games (`SAVEGAME.001`–`003`, in the game folder unless you choose another folder);
- your settings (`tomlong_settings.json`, next to `tomlong.py`);
- external save files, wherever you choose.

---

## 3. Starting the game

There are three ways to tell the engine where the game is:

* **On the command line:**
  ```
  python tomlong.py "C:\Games\TOMLONG"
  ```
* **From inside the game folder:** start `tomlong.py` with the game folder as the current folder; the engine
  finds ENGINE.EXE there by itself.
* **By double-clicking `tomlong.py`:** if no game is found, a folder dialog asks for the game folder.

On Windows you can make a shortcut whose target is
`pythonw.exe "C:\Games\TomLongEngine\tomlong.py" "C:\Games\TOMLONG"`. `pythonw` starts the game without a
console window.

The game starts with the intro (unless you switched it off). Then Tom's room appears, exactly as in the
original.

---

## 4. Command-line options compared with the original

The original is started with `TOMLONG.BAT`, which runs `INTRO.EXE music`, then `ENGINE.EXE music`, then
`INTRO.EXE out`. ENGINE.EXE itself understands only one argument.

| Original (ENGINE.EXE / TOMLONG.BAT) | New engine (`tomlong.py`) | Notes |
|---|---|---|
| `music`: music and sound effects | `--sound music` | the default |
| `fx`: sound effects only | `--sound fx` | as in the original: songs are loaded but not played, effects play |
| no argument: no sound at all | `--sound none` | |
| — | *(also in the **Sound** menu)* | the choice is remembered |
| intro run by TOMLONG.BAT | `--intro on` / `--intro off` | also in the **Game** menu; remembered |
| — | `GAME_FOLDER` (first argument) | where the original game files are |
| — | `--scale 1`, `2`, `3`, `4` | window size: 320×200 × factor (default: last used, else 3) |
| saves always in the game folder | `--saves FOLDER` | folder for SAVEGAME.001–003 (default: the game folder) |
| Save button locked until the Hardy conversation | `--original-save-lock` | restores that lock; normally Save works from the start |

Example: start silently at double size, with saves in your documents folder and no intro.

```
python tomlong.py "C:\Games\TOMLONG" --sound none --scale 2 --saves "%USERPROFILE%\Documents\TomLong" --intro off
```

Options given on the command line are saved as the new default (scale, sound, intro). `--saves` and
`--original-save-lock` apply only to that run.

---

## 5. Playing: controls

The controls are the original's.

### Mouse

| Action | Effect |
|---|---|
| **Left click** in the picture | Tom walks there, or carries out the current verb on the thing you clicked (he walks to it first) |
| **Right click** | next verb: Walk → Look → Take → Use → Talk → Walk. While you hold an item, a right click drops it and returns to Walk |
| **Left click on a verb button** (bottom-left of the bar) | selects that verb |
| **Left click on an inventory item** | depends on the verb (see below) |
| **Arrow buttons** next to the inventory | scroll the inventory (5 items are visible) |
| **Load / Save buttons** (bottom-right) | open the Load or Save menu with slots 1–3 |

What a click on an inventory item does, by the current verb:

| Verb | Effect |
|---|---|
| Walk or Take | picks the item up; the pointer becomes the item; then click on what to use it with |
| Look | Tom describes it |
| Use | uses it on its own, or picks it up if it has to be used with something |

The hover label shows the name of whatever is under the pointer.

### Keyboard

| Key | Effect |
|---|---|
| `S` | quick save (slot 1) |
| `L` | quick load (slot 1) |
| `M` | music on/off; the song starts again from the beginning, as in the original |
| `Esc` | the quit menu, or skips the current dialogue where allowed (see below) |
| `1`, `2`, `3` | pick a dialogue choice |
| `F11` | full screen on/off |

### Dialogues

Click a choice, or press its number. **Esc** skips the whole conversation, but only where the original
allows it:
- **skippable:** 43 of the 58 conversations, including the opening ones with Tom's mother;
- **not skippable:** the 15 "quest" conversations whose outcome matters (they are started with script command
  DA): DIAL05B, 05C, 05D, 11, 17A, 17B, 20, 21, 23A, 25C, 25D, 26A, 26B, 29A and 29C.

---

## 6. The menu bar

### Game

| Item | Effect |
|---|---|
| **Restart…** | asks for confirmation, then starts a new game from the opening scene, without the intro; unsaved progress is lost |
| **Quick save** (S) / **Quick load** (L) | slot 1, as the keys |
| **External save…** | saves the game to any file name in any folder (see §10) |
| **External load…** | loads a saved game from any file |
| **Play the intro at start** | turns the intro on or off for the next start |
| **Quit menu…** (Esc) | the game's own quit question |
| **Exit** | closes the program at once (no closing screen) |

### View

| Item | Effect |
|---|---|
| **Scale** 1x–4x | window size (320×200, 640×400, 960×600, 1280×800) |
| **Aspect correction (4:3)** | shows the picture 4:3, the way it looked on a CRT monitor, instead of square pixels (16:10) |
| **Full screen (F11 to leave)** | full screen without a title bar or menu bar (see §7) |

### Sound

| Item | Effect |
|---|---|
| **Music** (M) | music on/off |
| **Sound effects** | sound effects on/off |

If sound can't start, a greyed line tells you the reason.

### Help

**Controls:** a short list of the controls.

---

## 7. Display: scaling, aspect correction, full screen

* **Window mode:** the 320×200 game picture is enlarged by a whole factor (1×–4×) with sharp pixels.
* **Aspect correction:** the original ran on 4:3 monitors, where each pixel was slightly taller than wide.
  With aspect correction the picture is shown 4:3 (for example 1280×960 at 4×), as it looked back then.
  Without it, pixels are square (16:10).
* **Full screen (F11):**
  * the title bar and menu bar disappear;
  * the picture fills the screen as far as possible while keeping its proportions (16:10, or 4:3 with aspect
    correction), centred, with black bars where needed;
  * the size is not limited to whole factors. On a 1920×1080 screen the picture is 1728×1080 (16:10) or
    1440×1080 (4:3);
  * at such in-between sizes a few rows and columns of game pixels are one screen pixel thicker than the
    others. That is the price of staying sharp instead of blurry;
  * the menus are not available in full screen; use the keys (S, L, M, Esc) or press **F11** to return to the
    window;
  * if you close the game in full screen, it starts in full screen next time.
* The intro's high-resolution title pictures (640×480) are drawn at the full window or screen size, so they
  stay sharp.

---

## 8. Sound: music and effects

The engine plays the game's AdLib music and sound effects. It re-implements the original music driver
("ORPHEUS Player386"), which produces the same sequence of sound-chip commands as the original. Those
commands go to the same OPL2 sound-chip emulator DOSBox uses (DBOPL). The music therefore sounds like the game
in DOSBox with an AdLib/Sound Blaster.

* **Music** and **Sound effects** can be switched separately, in the **Sound** menu or with `--sound`.
* **Music off** works like the original's `fx` mode: songs are still loaded, so effects play at the right
  speed, but no music is heard.
* **`M`** switches the music, as in the original; the song starts again from the beginning.
* As in the original:
  * re-entering a room with the same song doesn't restart it;
  * some rooms (MSG1, MSG2, HOF2) keep the previous room's music;
  * the time jump is silent.
* Sound runs in the background and never slows the game down. The delay between an event and its sound is
  about a tenth of a second.

---

## 9. The intro and the closing screen

The intro is INTRO.EXE re-created:

1. the "Promotion Software" title picture;
2. the McCain picture;
3. the animated title sequence with the lightning flash, played to MACCAIN.OGM.

Each picture fades in, stays about 3 seconds and fades out, as in the original.

* **Any key or mouse click** skips the rest of the intro, and the game starts. Unlike the original, the key
  you pressed is not passed on to the game.
* **Closing screen:** when you quit through the game's quit menu, the McCain picture is shown once more before
  the program ends (as TOMLONG.BAT does). Any key or click skips it. **Game → Exit** or the window's close
  button end the program at once.
* Switch the intro off with **Game → Play the intro at start** or `--intro off`.

---

## 10. Saving and loading

* **Slots 1–3**, through the **Save** and **Load** buttons in the bar, as in the original. `S` and `L` use
  slot 1.
* **Compatible files:** the saved games are the original's files (`SAVEGAME.001`–`003`, 1356 bytes), so you
  can continue in the engine a game saved in DOSBox, and the other way round. Both use the game folder unless
  you start the engine with `--saves`.
* **External save / External load** (Game menu) use the same file format with any name and folder. The
  default name is `tomlong.sav`. That gives you as many save files as you like:
  * an external save renamed to `SAVEGAME.001`, `002` or `003` works in the original game;
  * an original `SAVEGAME.00n` can be opened with External load;
  * a file that is not a Tom Long save is refused with the game's "loading failed" message.
* If you choose External save/load during a conversation, it happens as soon as the conversation ends.
* **The Save button works from the very start.** In the original it stayed hidden until a certain
  conversation, but could still be clicked by accident. Start with `--original-save-lock` to get the original
  behaviour.

---

## 11. Playing a translated version

The engine reads whatever files are in the game folder. To play a translation (for example one made with the
**[Tom Long Translator](https://github.com/havas79/tom-long-translation)**):

1. Make a copy of the game folder.
2. Copy the translated files over the originals in that copy (the `.DLG` files, `ITEMS.ITM`, `PROCS.CMD`,
   `.ROM` files and a translated `ENGINE.EXE`).
3. Start the engine with that folder.

The translated ENGINE.EXE supplies the verb names, Tom's default replies and the Save/Load/Quit menus; the
engine reads them from it. Split speech bubbles (long translated lines shown as several bubbles in a row) work
as in the original.

---

## 12. Bug fixes and differences from the original

### Bugs of the original that are fixed

| Original bug | In the engine |
|---|---|
| **The Save button is hidden at the start but still clickable**, and still shows its "Save" label under the pointer. It only appears after the Hardy conversation, or after loading a game | Save works and is visible from the start (`--original-save-lock` brings the lock back) |
| **Pressing Esc in the Save or Load menu** leaves that menu as the current "verb": from then on every click first opens the menu again, then does what you clicked | Esc closes the menu cleanly and the previous verb comes back |
| **A hidden inventory bar still reacts to clicks and shows labels** (for example on the message screens and the ending) | nothing happens while the bar is hidden |
| **Objects marked "in front" are never drawn** (a broken flag in the original) | they are drawn in front |
| **A verb with no script reads from an empty pointer** (works only by luck) | treated as "no script": Tom gives his default reply |
| **Morphing an object without a picture into one with a picture** writes outside a table | handled safely |
| **The key that skips the intro is passed on to the game** | swallowed |

The two bugs in the first two rows can also be fixed in the original DOS game with the separate patch
**TOMFIX.COM** (3 bytes).

### Additions

| Feature | Where |
|---|---|
| Window scaling 1×–4× and 4:3 aspect correction | View menu, `--scale` |
| Full screen that fills the screen with the correct proportions | F11, View menu |
| Restart without quitting | Game menu |
| External save/load to any file | Game menu |
| Intro on/off | Game menu, `--intro` |
| Music and effects switchable separately at any time | Sound menu, `--sound` |
| Saves in another folder | `--saves` |
| Settings remembered between runs | `tomlong_settings.json` |
| Runs on Windows, Linux and macOS without DOSBox | — |

---

## 13. Original behaviour kept on purpose

These are part of how the game plays, so the engine keeps them:

* **Tom's routes:** the walking routes, including the original path finder's odd detours (which come from
  bugs in it), are reproduced exactly, so Tom walks the same way as in DOS.
* **Timing:** the game runs at the original speed of 9.1 steps per second. Walking, animations, waits and
  scrolling take exactly as long as in the original.
* **Verb reset:** after any action the verb goes back to Walk.
* **Talk on an inventory item** behaves as in the original: it uses the item with the last item you held.
* **Song changes:** a room's song doesn't restart when you come back to it; `M` restarts the song.
* **Waits without sound:** script waits around sound effects take place even with sound off, so scenes keep
  their rhythm.
* **The inventory bar after "hide inventory":** once a scene has hidden the bar (the message screens, the
  ending), the original keeps it blank, even in the next room, until something changes the inventory, you
  scroll it or you load a game. The engine does the same.
* **Text limits:** dialogue texts wrap at 31–32 characters, speech bubbles hold 24 characters, and so on, as
  in the original.

---

## 14. Settings file

`tomlong_settings.json` next to `tomlong.py` keeps your choices:

| Key | Meaning |
|---|---|
| `scale` | 1–4 |
| `aspect` | aspect correction on/off |
| `fullscreen` | start in full screen |
| `music`, `fx` | music / sound effects on/off |
| `intro` | play the intro at start |

Delete the file to return to the defaults (scale 3, no aspect correction, window, sound on, intro on).

---

## 15. Troubleshooting

| Problem | Solution |
|---|---|
| "Can't start the game: … not found" | the chosen folder is not the game folder; choose the folder that holds ENGINE.EXE, GRAFIK.PLB and so on |
| No sound; the Sound menu says "No sound: OPL emulator library not found" | keep `hwopl64.dll` / `hwopl32.dll` / `libhwopl.so` next to `tomlong.py` |
| No sound on Linux ("no aplay/pacat/paplay found") | install `alsa-utils` (aplay) or `pulseaudio-utils` (pacat), or `pip install sounddevice` |
| Keys do nothing | click once inside the game window so it has keyboard focus (the engine also tries to take focus by itself) |
| How do I leave full screen? | press **F11** |
| The game feels choppy at a large full-screen size | use window mode with a whole scale, or switch aspect correction off; full screen costs more drawing time |
| A saved game won't load | the file must be a 1356-byte Tom Long save naming an existing room; check that the game folder is complete |
| "music stopped: …" in the console | the sound output failed (for example the audio device disappeared); the game keeps running silently; restart the program to get sound back |

---

## 16. Files in the package

| File | Purpose |
|---|---|
| `tomlong.py` | **start this**: the window, menus, keys, display |
| `tl_engine.py` | the game engine (rooms, walking, drawing, scripts, dialogues, saves) |
| `tl_formats.py` | readers for the game's file formats |
| `tl_walk.py` | the original path finder, reproduced exactly |
| `tl_music.py` | music and effects: sound-card output |
| `tl_orpheus.py` | the re-implemented ORPHEUS music driver |
| `tl_intro.py` | the re-implemented intro |
| `hwopl64.dll`, `hwopl32.dll`, `libhwopl.so` | DOSBox's OPL sound-chip emulator for 64-bit Windows, 32-bit Windows and Linux |
| `hwopl_src/` | source code of the emulator library (GPL) |
| `vga8x8.bin` | the PC's 8×8 text font, which the game uses for all its text |
| `Reverse engineering summary.md` | findings of the reverse engineering process |

---

## 17. Licences

* The engine code re-implements the behaviour of the original program; it contains no original game data.
  You need your own copy of the game.
* `hwopl*.dll` / `libhwopl.so` are DOSBox's DBOPL emulator (GNU GPL v2 or later) with a small C wrapper
  (GPL v3). Their source is included in `hwopl_src/`.
* `vga8x8.bin` is the IBM VGA 8×8 font, taken from DOSBox's source.
