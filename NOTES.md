# Contra ReBirth (WKTE, WiiWare NTSC-U) - native recomp notes

Static recompilation built on the pipeline first written for Final Fantasy Fables: Chocobo's
Dungeon (Wii): same recompiler, same runtime (threads, IOS, GX->OpenGL, AX mixer, input),
retargeted to this WiiWare title.

## Status
- Boots on the Linux headless build: health screen, Konami logo, NAND check, save creation
  (bak000 + banner.bin), intro demo, title, character select, Stage 1 gameplay renders.
- Windows exe builds (mingw-w64 + SDL2 2.30.9); not yet play-tested on Windows.
- Not done yet: audio check (AX path runs, not listened to), real input testing,
  widescreen presentation, speed check on a real GPU.

## Source title
- WAD: Contra_ReBirth_NTSC-U.wad, sha1 b203a3997311e215724187931aa6783a1e562905
- Title 00010001-574B5445 (WKTE), IOS53, group 0x3434, 5 contents, boot index 4.
- Contents: 0 = banner/meta ("wiicontra.0907222115", build Jul 22 2009),
  1 = main DOL LZ11-compressed (unpacks to 2,410,528 bytes, sha1 825fb4ec04335500ca9e172d05b2e593c5ab7dc9),
  2 = U8 data archive (PSB motion/map/font files, contra_sound.brsar, brstm streams, HomeButton3),
  3 = U8 (HomeButton2 + misc, type 0x8001), 4 = small loader DOL that unpacks content 1.
- tools/prepare_wad.py makes the `game` folder: tmd.bin, ticket.bin, content/<index>.app, main.dol.

## Binary
- Entry 0x80004050, main 0x80007170. .text 0x80006F20-0x801E9F00. dtk 1.8.4: 6,957 functions.
- Game code ~0x80006F20-0x800AB3C0 (M2 engine: Engine1A/Engine5A.., EngineDemo/Title/Select/Start,
  ChipLayer, Motion, BgTask, PSB loader). Libraries above: homebutton (nw4hbm), NW4R SND,
  RVL SDK (Feb 2009, KPAD/WPAD Jun 2009), TMC_JPEG, MSL, TRK.
- No NW4R G3D, no CRI. 2D engine renders at 320x240 into the EFB, copies to a 512x256 texture,
  then draws that onto the 640x480 frame (pillarboxed when SC aspect = 16:9).

## Naming
- tools/match.py (size-sequence match vs ogws/spm/mkw/brawl/ss/xenoblade): 2,280 renames.
  It reads ~/refs/<name>.sym / .spl (symbols.txt / splits.txt copied from those projects).
- tools/xmatch.py (masked-instruction match vs the Chocobo's Dungeon recomp's named DOL, + call propagation):
  1,466 matches; overrides the size-based names where they disagree (it fixed off-by-one names,
  e.g. AIStopDMA was really AIStartDMA). Manual: AIRegisterDMACallback 8017AC80,
  KPADInit 8019E410, KPADInitEx 8019E420.
- config/symbols.dtk.txt = raw dtk output, config/symbols.txt = named.

## Retargeting (runtime/game.h)
- AX resume callback 0x8017CE30 (__AXDSPResumeCallback), DecrementerExceptionCallback 0x80155950,
  iosFree 0x8018B020, OSExitThread 0x8015E5D0, SelectThread idle loop 0x8015E268 (recomp.py),
  interrupt table r13-0x4F70, IOS heap r13-0x54B4. Library boundary for call tracing 0x800AB3C0.

## Runtime changes vs Chocobo
- title.cpp/.h: loads TMD/ticket, content table; TMD view and ticket view builders (Dolphin formats).
- /dev/es: GetTitleID/Dir, TMD/ticket views, stored TMD, content lists, OpenContent (0x09/0x24),
  ReadContent, SeekContent, CloseContent, GetConsumption. ES_LOG=1 logs every call.
- No disc: low memory game ID from title ID + group, IOS version from TMD, dvd_init not called.
- hle_rom.cpp: __OSReadROM serves the IPL font regions (0x1AFF00 SJIS, 0x1FCF00 ANSI) from
  Dolphin's Droid Sans replacement fonts (Apache 2.0, ipl-font-licenses.txt).
- /dev/fs: GetStats reports a half-empty NAND; GetUsage computes real blocks/inodes from the host
  folder (counts the directory itself - NANDCheck subtracts 1 and wrapped to 0 free inodes).
  FS_LOG=1 logs calls.
- KPADReadEx HLE (2009 KPAD signature with error pointer).
- recomp.py: switch-table scan now tracks lis across the whole function (MSL __pformatter keeps
  the table base in r20 from the prologue).
- gx_render.cpp: EFB copies sampled through a larger texture are padded into a texture of the
  sampled size (fixes black screen after the logo). FRAMELOG=1 logs per-frame prims/copies/textures.

## v0.2 (ported from Chocobo's Dungeon 0.7/0.8)
- Audio: AI DMA periods are queued up to 16 deep instead of dropped beyond 2; the AX resume
  (DSP done) interrupt uses post_irq_front so each period mixes a fresh frame; host output goes
  through audio_ring (60 ms prefill, 200 ms cap) pulled by the SDL callback. Headless builds
  simulate a device and print [audio] underruns/skips with PERF=1.
- Game speed 1..8, always paced (the unlimited mode re-raised VI as soon as the handler returned
  and starved the game).
- EFB copies: copy format decoded correctly (bits 3-6, low bit is the msb), depth copies when the
  pixel format is Z24 (EFB depth is a texture, resolved with MSAA), format conversion pass.
  Contra's own padded-copy path for larger texture declarations is kept.

## Build (Switch, ported from sodasoba1/gradius-rebirth-recomp)
    python3 tools/prepare_wad.py Contra_ReBirth_NTSC-U.wad game
    cd src && python3 recomp.py ../game/main.dol ../config/symbols.txt gen 300
    cmake -S . -B build-nx -G Ninja -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake && ninja -C build-nx   (Switch .nro)
    (The upstream Linux headless / Windows builds were removed in this fork.)

## Follow-up optimisation investigation: Castlevania recompiler techniques

**Status: investigation only. Do not treat this section as approval to change the recompiler.** Contra currently boots and reaches Stage 1 gameplay on the documented headless baseline. Preserve that working state. Any optimisation is optional and must be proven not to change game behaviour.

### Candidate changes

The Switch Castlevania ReBirth recompiler contains two optimisations not present in this Contra `src/recomp.py` snapshot:

1. **Non-leaf register caching** (`RECOMP_NONLEAF`, `RECOMP_NONLEAF_CHECK`): keeps frequently used callee-saved GPR/FPR values in generated C++ locals across calls, relying on the PPC EABI callee-save contract. Castlevania's implementation selects a bounded set of registers (currently 8 GPRs and 6 FPRs) and writes values back to `Ctx` at required boundaries.
   - Perceived benefit: fewer repeated `Ctx` loads/stores in non-leaf functions, potentially reducing generated instruction count and memory traffic. This is a plausible performance improvement, not a measured Contra result.
   - Main risk: an incorrect call/return boundary, indirect call, exception/interrupt path, or register synchronisation assumption can corrupt guest state. Treat ABI correctness as a hard gate.

2. **GX FIFO write inlining**: Castlevania recognises the GX FIFO store pattern (base plus `-0x8000`) and emits direct ring-buffer writes for matching sites, retaining the generic path for non-matches.
   - Perceived benefit: removes repeated generic memory-mapped FIFO dispatch overhead at verified GX FIFO sites.
   - Main risk: incorrect address recognition, FIFO wrap/space handling, ordering, or bypassing runtime side effects. Do not add this unless Contra's generated code and GX runtime demonstrate the exact compatible pattern and semantics.

Reference implementation to study: `sodasoba1/castlevania-rebirth-recomp-switch`, especially `src/recomp.py` and its GX runtime implementation. Port the smallest self-contained change; do not replace Contra's recompiler wholesale. Existing CR liveness (`crlive.py`), compare/branch fusion, leaf locals, stack fast paths and save/restore helper inlining are already present here; retain them.

### Required implementation sequence and gates

1. Record a clean baseline before editing: commit SHA, generated-code statistics, successful Switch build, and repeatable gameplay checks. Keep a copy of the current generated output or a reproducible generation command and compare outputs.
2. Inspect Contra-specific call sites, indirect dispatch, interrupt/exception handling, PPC ABI assumptions, paired-single register semantics, and GX FIFO implementation. Document every assumption and identify any Contra-specific exception before coding.
3. Implement **one optimisation at a time**, behind an environment/build switch defaulting to the existing behaviour until validated. Keep an easy way to compile the unoptimised path. Do not combine non-leaf caching and FIFO in one change.
4. For non-leaf caching, add/use a checker equivalent to Castlevania's `RECOMP_NONLEAF_CHECK=1`. Exercise direct and indirect calls, nested calls, tail/branch exits, callbacks, interrupt/exception paths, and functions touching cached GPR, FPR and paired-single state. Resolve every mismatch; do not waive unexplained mismatches.
5. For GX FIFO inlining, instrument matched and unmatched sites; verify address, data width, ordering, FIFO wrap/full behaviour, synchronisation and fallback behaviour against the existing generic path. Compare emitted writes and rendered output.
6. Regenerate all code from the same DOL and symbol inputs. Review the generated diff for unexpected function/address changes, missing write-backs, stale output, new unimplemented instructions, or altered HLE/idle-loop handling.
7. Build the Switch NRO with the repository's documented devkitPro/CMake/Ninja toolchain. Also compile the baseline configuration. Do not trigger unrelated Actions/workflows as a substitute for local validation.
8. Run A/B tests on the same Switch, build settings and save state. Compare boot, health screen, Konami logo, NAND/save creation, intro/demo, title, character select, Stage 1 start and sustained gameplay. Check controls, audio, frame pacing, rendering, EFB copies, GX activity, save persistence, suspend/resume and repeated launches. Test docked and handheld where available.
9. Test beyond the currently documented headless Stage 1 milestone before calling the change safe: complete every available stage/ boss/transition, death/respawn, continue and game-over paths. If a full-game run is not completed, state the exact coverage and leave the optimisation experimental.
10. Compare performance with repeatable measurements (same scene and clocks): generated instruction/load/store counts, CPU time/frame time and frame pacing. A smaller generated-code count alone is not proof of a faster or correct game.

### Acceptance criteria

- Existing Contra gameplay remains behaviourally identical; no new crashes, hangs, visual/audio regressions, input faults, save corruption or timing changes.
- Debug checker reports no unexplained register-state mismatches; FIFO fast path is equivalent to the generic path at every matched site.
- Both optimised and fallback builds compile and run.
- Performance benefit is measured on Switch and is repeatable; otherwise do not enable the optimisation by default.
- Update this note with exact tested commit, build command, device/build settings, test coverage, results and known gaps. Never describe a Stage 1-only test as full-game validation.

