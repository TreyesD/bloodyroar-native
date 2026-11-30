# Bloody Roar native port: macOS build (instructions for Claude Code)

This repository is a fork of RingOut (https://github.com/jackpoison-prog/RingOut, GPL-2.0). RingOut statically recompiles a GameCube game into native code and runs it on ModernGekko, a Dolphin-based runtime.

This fork adds **Bloody Roar: Primal Fury (Japanese GameCube disc, ID `GBRJ18`)**. On Windows it runs at 100% speed with exact gameplay. **It has never been built or run on a Mac.** You are the first: build it, test it, and report what happened.

## NOTICE: no game data, ever
- This repo contains **no game data and no game code**. The player supplies their own legally owned `GBRJ18` disc image (`.iso`, `.gcm` or `.rvz`).
- Never commit, upload or share any of the following:
  - the disc image;
  - anything extracted from it (`game/`, `main.dol`, `.dat`, `.thp`, audio);
  - code generated from it (`work/`, `generated/`, the `gGBRJ18_recomp.dylib` module);
  - texture dumps or texture packs;
  - save data or screenshots of copyrighted assets.
- These paths are in `.gitignore`. Before every commit, run `git status` and check it.
- Do not ask for, download or look for the disc online. If the user has no disc image, stop and say so.

## What is different from upstream RingOut
| File | Change |
|---|---|
| `ModernGekko/vendor/dolphin/Data/Sys/GameSettings/GBRJ18.ini` | `[Core] StaticRecompIdlePC = 2148521264` (0x800FD530, the game's OS idle loop). Without it the runtime does not skip idle time and drops to 45-80% speed. |
| `dist/RingOut-1.0-dist/setup.sh` | For `GBRJ18`: `--idle-pc 0x800FD530` (auto-detection finds no loop on this disc), the measured recompiler flags, and `-DMODULE_RAM_LOCAL=ON -DMODULE_MEM_FAST=ON`. The Mac disc gate now allows `GBRJ18`. |
| `dist/RingOut-1.0-dist/macos/launcher.c` | Uses `bin/gGBRJ18_recomp.dylib` when it exists, otherwise the original `GRSEAF` module. |
| `ModernGekko/vendor/dolphin/Source/Core/VideoCommon/RecompMenu.cpp` | Hides the Soul Calibur-only "Training HUD" menu row on other games. |
| `.github/scripts/package-macos.sh` | Keeps `GBRJ18.ini` in the package. |

Recompiler flags used for `GBRJ18` (measured on Windows at 100% speed, 60 fps):
`--gamecube --idle-pc 0x800FD530 --leader-cases --chunk-overhang 512 --function-overhang 4096 --jump-tables --inline-leaves 32 --ram-bases 1,2,13 --fp-check-once --loop-budget 4000 --dynamic-loop-budget --direct-calls --self-calls --tail-calls --indirect-calls`

## Build on the Mac
The steps follow `.github/workflows/macos.yml`; read it if a step fails.

1. **Requirements:**
   - a Mac with Apple Silicon (M1 or later) on macOS 13 or newer;
   - Xcode 26 (the runtime needs `std::jthread`);
   - Homebrew, then `brew install ninja bash cmake`.
2. **Configure and build** the runtime, the recompiler and MoltenVK:
   ```sh
   cmake -S ModernGekko -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_OSX_DEPLOYMENT_TARGET=13.0 \
     -DUSE_SYSTEM_LIBS=OFF -DENABLE_QT=OFF -DENABLE_TESTS=OFF \
     -DENABLE_ANALYTICS=OFF -DENABLE_AUTOUPDATE=OFF
   cmake --build build --target moderngekko-run dolrecomp MoltenVK
   ```
   This takes a long time; it builds all of the vendored Dolphin.
3. **Smoke test.** Run the runtime with no game. It must print `usage: moderngekko-run`, and `otool -L` must show no `/opt/homebrew` libraries.
4. **Fetch the pinned toolchain** and package. Use exactly the "Fetch the pinned toolchain" step of `macos.yml`: LLVM 22.1.8, CMake 4.4.5 and ninja 1.13.2. Export the same variables (`LLVM_DIR`, `CMAKE_DIR`, `NINJA`, `NINJA_LICENSE`), then run:
   ```sh
   BUILD=build BASH4="$(brew --prefix)/bin/bash" .github/scripts/package-macos.sh
   ```
   The script prints where it put the package.
5. **Setup with the user's own disc.** In the package folder, run `Setup.command`, or `./setup.sh /path/to/BloodyRoar_GBRJ18.iso`. It extracts the disc, recompiles `main.dol` and builds `bin/gGBRJ18_recomp.dylib`. It must print `disc id: GBRJ18`.
6. **Play.** Open `RingOut.app`. The runtime log goes to `userdata/launch.log`.

## What to check and report back
- [ ] The build of step 2 passes. If it fails, report the first errors.
- [ ] Setup recognises `GBRJ18` and the module builds.
- [ ] The game boots past the Hudson logo to the title screen.
- [ ] Speed: set `STATICRECOMP_SPEED=1` to get `[perf] speed=` lines. The target is 100% after the first few seconds. If it stays at 40-80%, check that `StaticRecompIdlePC` reached the runtime (`Sys/GameSettings/GBRJ18.ini` inside the app bundle).
- [ ] A full fight with keyboard or pad: no crash, normal music speed.
- [ ] The Escape menu opens.

Write the results in `MAC-RESULTS.md`: commands run, versions (macOS, Xcode, chip), what worked, the exact errors, and any changes you made. Commit only source changes and that file, never game data.

## Known limits
- On Mac, `setup.sh` was checked only for syntax under bash on Windows. Its Mac paths are upstream RingOut's, which were tested with Soul Calibur II.
- `launcher.c` has not been compiled with the change.
- No PGO profile exists for `GBRJ18`, so the build uses none. That is expected.
- Widescreen: the generic 16:9 hack stretches the 2D HUD on this game. Leave it off.
