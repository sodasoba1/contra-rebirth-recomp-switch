Contra RBnx - Contra ReBirth for Nintendo Switch (static recompilation)  @VERSION@
https://github.com/sodasoba1/contra-rebirth-recomp-switch

No game data is included. You need your own Contra ReBirth WAD:
  Contra ReBirth (USA), WiiWare, title ID WKTE (00010001-574B5445), title version 1
  main.dol inside it: 2,410,528 bytes, sha1 825fb4ec04335500ca9e172d05b2e593c5ab7dc9
The European version (WKTP) has a different main.dol and will not start.

Setup
  1. Copy the "switch" folder from this zip to the root of your SD card:
       sdmc:/switch/ContraRBnx/contrarebirth.nro
  2. Put your WAD in the same folder:
       sdmc:/switch/ContraRBnx/<your Contra ReBirth WAD>.wad
  3. Start Contra RBnx from the homebrew menu. Title takeover (hold R while starting a game) is
     recommended: it gives the full memory and CPU.
  4. The first start unpacks the WAD into sdmc:/switch/ContraRBnx/game (progress bar, about a
     minute). After that the WAD is not needed any more.

Controls (Pro Controller, Joy-Con pair or handheld = Wii Classic Controller)
  A B X Y, L R ZL ZR, + -, both sticks, d-pad   same buttons on the Classic Controller
                                                (if the game asks for a grip, pick Classic Controller)
  + and - together                              settings menu (the game pauses; the button
                                                can be changed in the menu)
  Hold L or ZL while starting the .nro          settings menu before the game starts
  Right stick click (hold)                      fast-forward
  There is no Wii HOME button; the Switch HOME button works as usual.

Files (in sdmc:/switch/ContraRBnx/)
  contrarebirth.ini   settings (created on the first start; also editable in the settings menu)
  contrarebirth.log   log of the last run (off by default; Log file in the menu)
  nand/         saves
  game/         the unpacked game (made from your WAD)

Unofficial fan project, not affiliated with Konami, M2 or Nintendo. The .nro contains code
machine-translated from the game's executable; all game data comes from your own WAD.
Recompilation, runtime and tools: darkuni (https://github.com/darkuni/contra-rebirth-recomp).
Switch port: SodaSoba1. System font: Droid Sans replacements from Dolphin (Apache 2.0, see
ipl-font-licenses.txt). Menu font: DejaVu Sans Mono (see THIRD_PARTY_NOTICES.md).
