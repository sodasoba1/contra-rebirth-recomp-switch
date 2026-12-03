# Contra RBnx - Contra ReBirth for Nintendo Switch (native recompilation)

Contra RBnx runs **Contra ReBirth** (WiiWare, NTSC-U, title `WKTE`) natively on a Nintendo Switch as a homebrew
`.nro`. It is a fork of [darkuni/contra-rebirth-recomp](https://github.com/darkuni/contra-rebirth-recomp), a
**static recompilation** of the game: the Wii's PowerPC executable is translated ahead of time into C++, and a
small runtime stands in for the Wii hardware, IOS and the audio DSP. There is no emulator in the loop; the
translated game code is compiled for the Switch's ARM CPU and drawn with OpenGL.

![Contra ReBirth title screen running on a Switch](docs/screenshots/title.jpg)

**No game data is included.** You need your own Contra ReBirth WAD (see [Which WAD](#which-wad)).

## How this fork differs from the original

The original project ([darkuni/contra-rebirth-recomp](https://github.com/darkuni/contra-rebirth-recomp))
recompiled the game and built it for **Windows** (and headless Linux). This fork keeps that recompilation and
runtime and adds a **Nintendo Switch port**, plus recompiler and renderer work aimed at the Switch's hardware.
The Switch platform layer comes from the sister project
[ReBirthNX](https://github.com/sodasoba1/gradius-rebirth-recomp) (Gradius ReBirth on Switch). The Windows /
Linux build files were removed; use the upstream repo for a PC build.

| Area | Original (Windows) | This fork (Switch) |
| --- | --- | --- |
| Platform | Windows exe, SDL2 window | Switch `.nro` (libnx, mesa EGL / OpenGL 3.3, SDL2 audio), handheld and docked |
| Release | Windows zip | `.nro` zip built by GitHub Actions on every `v*` tag |
| First start | Unpacks the WAD | Boot screen with a **progress bar** while the WAD is unpacked |
| Settings | In-game menu (F1) | In-game menu (**+ and -** by default; the game **pauses** while it is open) and a **pre-launch menu** (hold L/ZL while starting) |
| Controls | Wii Remote / Nunchuk / Classic layouts | Pro Controller, Joy-Con pair and handheld mapped to the **Classic Controller**, button for button |
| Picture | Resolution, MSAA, anisotropic, trilinear | Adds screen filters (sharp bilinear, nearest, scanlines, CRT mask, Scale2x), a sprite filter, Wii pixel aspect (10:11) and integer scaling |
| Performance | - | Faster recompiled code (see below), GX thread pinned to its own core, `GXDrawDone` HLE, leaner GL submission, Mesa GL thread, CPU boost (1785 MHz, on by default) and optional GPU / RAM boost, all restored on exit |
| Diagnostics | `contrarebirth.log` | Log levels (Off / Minimal / Full, off by default), crash dumps to the log (Minimal and Full), stall watchdog (with logging on) |

### Recompiler changes

darkuni's `recomp.py` emits one C++ function per guest function and stores every condition-register (CR) result
to the CPU context. This fork changes what it emits; the counts below are from this repo's `src/gen`. All of it
applies to every platform, not only the Switch.

Shared with ReBirthNX:
- **Stack fast path:** loads and stores through the stack pointer (`r1`) are plain RAM accesses with no
  hardware-register check: 58,596 sites.
- **Compare + branch fusion:** a compare followed directly by a branch on the same CR field tests the values
  directly instead of going through the CR: 25,150 pairs (integer and float).
- **Call tracing:** function-entry tracing is an inline write to a 64-entry ring buffer, kept for crash dumps.

New in this fork:
- **CR liveness** (`src/crlive.py`): a per-function pass works out which CR bits are read later. Of 35,078 CR
  stores, 24,632 are dropped and 10,111 store only the bits that are read.
- **Constant CR ops:** `crxor` / `creqv` / `crandc` / `crorc` with the same source bit (such as `crxor 6,6,6`
  before varargs calls) become a constant: 2,262 sites.
- **Float compares** compute only the live CR bits and no longer update the FPSCR's FPCC field.
- **Leaf functions in locals:** functions that call nothing keep their integer, float and paired-single registers
  in C locals and write them back at exits: 2,595 functions.
- **Verification builds:** `RECOMP_CR_CHECK=1` (dropped CR bits poisoned, every read checked; build with
  `-DPPC_CR_CHECK=ON`) and `RECOMP_LEAF_POISON=1` (scratch registers a leaf wrote are garbage at return). A
  CR-check build ran from boot through stage 1B with no hits; later stages and bosses are not checked yet.
  `RECOMP_CRLIVE=0` and `RECOMP_LEAF=0` turn the new passes off.

### Runtime and renderer changes

- **`GXDrawDone` HLE** (`src/runtime/hle_gx.cpp`): the game can run up to `gpu_frames_ahead` frames (ini, default 1)
  ahead of the GX thread instead of waiting for it every frame.
- **GL submission:** a shadow of the GL state so each batch only sends the calls that change something, ring
  buffers for vertex and index data (persistent, coherent mappings with the GL thread on), and a four-lane
  texture hash.
- **Paletted textures** are cached per image + palette pair. The game reloads one palette slot between sprites,
  and with only the palette address in the key every draw re-decoded and re-uploaded the texture.
- **Smaller vertices:** a 24-byte vertex head plus only the texture-coordinate slots the TEV stages read; vertex
  setup is skipped when the game rewrites registers with the same values.
- **Threads on fixed cores** (`host_thread.h`): guest code on core 0, GX on core 1, timers / input / presentation
  on core 2.
- The GX FIFO's read and write positions sit on separate cache lines; other guest memory accesses have a
  one-compare fast path.
- **Logging off by default**: full logging writes stalled the game for 45-80 ms at a time on hardware.

## Screenshots

Captured on a Switch (1280x720). The overlay at the top right is the **Frame rate display** setting: frames per
second, internal resolution and the game thread's CPU load.

| | |
| --- | --- |
| ![Boot screen](docs/screenshots/loading.jpg) | ![Title screen](docs/screenshots/title.jpg) |
| Boot screen | Title screen |
| ![Character select](docs/screenshots/character-select.jpg) | ![Gameplay](docs/screenshots/gameplay-1.jpg) |
| Character select | Gameplay at resolution 1x, 60 fps |
| ![Gameplay](docs/screenshots/gameplay-2.jpg) | ![Gameplay](docs/screenshots/gameplay-3.jpg) |
| Gameplay at resolution 1x, 60 fps | Gameplay at resolution 1x, 60 fps |

The original project's test capture, from the recompiled code:

![Stage 1 from the original project](docs/stage1.png)

## What you need

- A Nintendo Switch that runs homebrew (custom firmware with the homebrew menu).
- Your own **Contra ReBirth** WAD, as described below.
- About 70 MB free on the SD card (the WAD plus the unpacked `game` folder).

### Which WAD

Only one version of the game works, because the translated code has this executable's addresses built in:

| | |
| --- | --- |
| Game | Contra ReBirth (USA), WiiWare |
| Title ID | `WKTE` (`00010001-574B5445`) |
| `main.dol` inside the WAD | 2,410,528 bytes, SHA-1 `825fb4ec04335500ca9e172d05b2e593c5ab7dc9` |

On start the runtime checks the SHA-1 of `main.dol` (not of the WAD file, since WADs of the same title can be
packed differently).

## Installing and playing

1. Download `ContraRBnx-<version>.zip` from [Releases](https://github.com/sodasoba1/contra-rebirth-recomp-switch/releases).
2. Copy its `switch` folder to the root of the SD card, so you have `sdmc:/switch/ContraRBnx/contrarebirth.nro`.
3. Put your WAD in the same folder: `sdmc:/switch/ContraRBnx/<any name>.wad`.
4. Start **Contra RBnx** from the homebrew menu. Starting the homebrew menu through a game (hold R while starting a
   game) is recommended: that gives the game the full memory and CPU.
5. The first start unpacks the WAD into `sdmc:/switch/ContraRBnx/game` (about a minute, with a progress bar).
   After that the WAD isn't needed any more.

Files next to the `.nro`:

| File | What it is |
| --- | --- |
| `contrarebirth.ini` | Settings (made on the first start; the menus write it) |
| `contrarebirth.log` | Log of the last run (off by default, see Log file below) |
| `nand/` | Saves |
| `game/` | The game unpacked from your WAD |

### Controls

Pro Controller, Joy-Con pair or handheld act as a **Wii Classic Controller**, button for button:
A, B, X, Y, L, R, ZL, ZR, +, -, both sticks and the d-pad. If the game asks for a grip, pick Classic Controller.

| Button | Does |
| --- | --- |
| **+ and - together** | Settings menu; the game pauses while it is open (d-pad to move and change, A to apply, B to close). The button can be changed in the menu |
| **Hold L or ZL** while starting the `.nro` | Settings menu before the game starts (+ or B starts the game) |
| Right stick click (hold) | Fast-forward |
| HOME | The Switch's HOME menu (there is no Wii HOME button) |

Pressing + and - one after the other does not reach the game as a pause: the menu button's buttons are held back
from the game for a moment until it is clear they are not the menu button.

### Settings

Everything is in both menus and in `contrarebirth.ini`.

| Setting | Options | Notes |
| --- | --- | --- |
| Resolution | 1x 640x528, 2x 1280x1056, 3x 1920x1584 | Internal render resolution (handheld, and docked when docked is "Same as handheld"). Default 1x |
| Resolution docked | Same as handheld, 1x, 2x, 3x | Default 2x |
| Aspect ratio | 4:3, 4:3 Wii pixel aspect, 16:9 | Wii pixel aspect: 10:11 pixels, as on a CRT TV |
| Scaling | Fit screen, Integer | Integer: whole-number line scale, smaller picture |
| Screen filter | Smooth, Sharp bilinear, Nearest, Scanlines, CRT, Scale2x | Sharp, Nearest and Scale2x suit resolution 1x |
| Scanline strength | 15% to 90% | For Scanlines and CRT |
| Sprite filter | Game default, Sharp, Smooth | Sharp keeps pixel art crisp at 2x/3x |
| Frame rate display | Off, On | fps, resolution and the game's CPU load at the top right |
| Anti-aliasing | Off, 2x MSAA, 4x MSAA | Edges of 3D models only |
| Mipmaps | Off, On (trilinear) | Only textures drawn smaller than their size |
| Anisotropic filter | Off to 16x | Only surfaces seen at an angle |
| Game speed | Normal to 8x | Fast-forward |
| CPU boost | Off (1020 MHz), On (1785 MHz) | Default on. Fewer slowdowns in busy scenes; more battery |
| GPU boost | Off (system), 460 MHz, 768 MHz | For 2x/3x in busy scenes. Never lowers the clock |
| RAM boost (test) | Off, On (1600 MHz) | Handheld only |
| GL thread | Off, On | Mesa's GL work on a second core. Default on. Next start |
| Menu button | + and - together, L + R + -, Hold - (1 second), Left stick click | Opens and closes the settings menu |
| Log file | Off, Minimal, Full | `contrarebirth.log`. Default Off: Full logging causes brief stutters. Bug reports need Full. Next start |
| Reset to defaults | | |
| Close menu | | Also B or the menu button |
| Quit game | | Ends the process (you return to the HOME menu) |

## Status

- Handheld at resolution 1x with the defaults: stage 1 (1A and 1B) runs at 59.7-60 fps on hardware. With CPU boost
  off (1020 MHz) stage 1A holds 59.3-59.7 fps. Later stages and bosses are not tested yet.
- Quitting ends the process, so you return to the HOME menu rather than the homebrew menu.
- `language` in `contrarebirth.ini` sets the console language the game sees (-1 = auto). `wide_view` (a widescreen
  hack) and `gpu_frames_ahead` are ini only.

## Building

GitHub Actions builds the `.nro` on every push to `main` (`.github/workflows/build-switch.yml`, download from the
run's Artifacts); pushing a tag such as `v0.5.0` also publishes `ContraRBnx-0.5.0.zip` as a release. Locally, with
Docker (Windows: in WSL):

```sh
docker run --rm -it -v "$PWD":/src -w /src/src devkitpro/devkita64:latest bash -c '
  dkp-pacman -Sy --needed --noconfirm switch-sdl2 switch-mesa switch-libdrm_nouveau &&
  cmake -S . -B build-nx -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake -DCMAKE_BUILD_TYPE=Release &&
  cmake --build build-nx -j2'
```

Output: `src/build-nx/contrarebirth.nro`. The generated C++ in `src/gen` is committed, so building needs no game
files. To regenerate it from your own `main.dol` (only needed after changing `src/recomp.py`):

```sh
python3 tools/prepare_wad.py <your WAD> game          # needs: pip install libWiiPy
cd src && python3 recomp.py ../game/main.dol ../config/symbols.txt gen 300
```

| Path | What it is |
| --- | --- |
| `src/recomp.py`, `src/crlive.py` | Recompiler: `main.dol` + symbols -> `src/gen/*.cpp`; condition-register liveness pass |
| `src/gen/` | The generated C++ |
| `src/runtime/` | Runtime: CPU context and memory, threads, IOS, GX -> OpenGL 3.3, AX audio, input |
| `src/runtime/gl_platform_switch.cpp`, `switch_sys.cpp` | Switch window, input, presentation filters, boot screen, clocks |
| `src/runtime/game.h` | Contra-specific addresses the runtime needs |
| `src/hle.txt` | Guest functions replaced by host code or stubbed |
| `config/` | Symbols and decomp-toolkit (dtk) project files |
| `tools/` | WAD unpacking, symbol matching, `png_to_header.py` for the boot-screen images |

## Credits

- **[darkuni](https://github.com/darkuni)**: the recompilation itself - the recompiler, the runtime, the symbol work
  and the first-start setup, in [darkuni/contra-rebirth-recomp](https://github.com/darkuni/contra-rebirth-recomp).
  This fork is built on all of it.
- **SodaSoba1**: the Nintendo Switch port.
- [devkitPro](https://devkitpro.org), [libnx and switchbrew](https://switchbrew.org), mesa and SDL2 for the Switch
  toolchain and libraries.
- [decomp-toolkit (dtk)](https://github.com/encounter/decomp-toolkit) for DOL analysis; symbol lists from public
  decompilation projects (doldecomp/ogws, SeekyCt/spm-decomp, doldecomp/mkw, doldecomp/brawl, zeldaret/ss,
  xbret/xenoblade) named SDK and library functions; [libWiiPy](https://github.com/NinjaCheetah/libWiiPy) for WAD unpacking.
- The [Dolphin](https://dolphin-emu.org) project for the replacement Wii system fonts, and DejaVu for the menu font
  (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).

## Disclaimer

This is an unofficial fan project. It is **not affiliated with, endorsed by, or sponsored by** Konami Digital
Entertainment, M2 Co., Ltd. or Nintendo. *Contra ReBirth* and all related names and marks belong to their
respective owners. This repository and its releases contain no game data (graphics, sound, levels): those come
from your own legally obtained WAD. `src/gen` and the `.nro` contain code machine-translated from the game's executable.

## License

The project's own code is released under the [MIT License](LICENSE). Bundled third-party components (fonts,
OpenGL headers) keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
