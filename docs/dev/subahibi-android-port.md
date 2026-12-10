# Subarashiki Hibi Full Voice HD: Android port log

This file is the durable project log. Update it after every meaningful source change, build, or device test so the work can resume without repeating investigations.

## Goal and constraints

- Target: the exact **Subarashiki Hibi / Wonderful Everyday Full Voice HD Edition**, with the English patch and bonus chapter, engine build **1.647**.
- The game is already downloaded and extracted on the user's Android phone. Do not send the user back to download another edition or repeat extraction.
- The user has no PC. The workflow must remain phone-first: GitHub source changes and cloud builds, then download/install/test on Android.
- The game data is user-owned content and must not be added to this repository or any build artifact.
- Primary source branch: `Fwlai/openbgi`, branch `subahibi-hd-android`. Keep unrelated repositories and branches untouched.

## User's local game files

Extracted folder:

```text
/storage/emulated/0/Games/SubaHibi/r66338/Subahibi FVHD Full English/
```

Termux path:

```text
~/storage/shared/Games/SubaHibi/r66338/"Subahibi FVHD Full English"
```

The extracted directory is about 4.1 GB and contains, among other files:

- `BGI.exe`, `BHVC.exe`
- `ipl._bp`
- `system.arc`, `sysprg.arc`, `sysgrp.arc`, `data*.arc`
- `Graphic/`, `Script/`

The user already has the game data; no replacement download is needed.

## Previous Android test and local bytecode patch

- Installed APK: official Cytlan/OpenBGI Android **v1.1a Pre-release 2**.
- The game was detected as engine 1.647 and initially opened to a black screen.
- First error:
  `An invalid frame rate [ 0 ] was specified`.
- Applied the upstream SubaHibi patcher:
  `compat/subahibi_ipl_patch.py`, from OpenBGI-NX.
- Command used in Termux:

```bash
curl -L "https://raw.githubusercontent.com/himawariyum/openbgi-nx/main/compat/subahibi_ipl_patch.py" -o ~/subahibi_ipl_patch.py
python ~/subahibi_ipl_patch.py ~/storage/shared/Games/SubaHibi/r66338/"Subahibi FVHD Full English"/ipl._bp --in-place
```

- The patch changes only the startup FPS immediate from 0 to 60 and creates `ipl._bp.bak`.
- Patched file SHA-256 recorded at the time:
  `106628914672ad05819518e0659447daaac4777999e656c469a0cefeb05d1aa0`.
- This fixes the zero-FPS error but does **not** implement VM opcode `91 0A`.

## Current VM error and diagnosis

After the FPS patch, OpenBGI reported:

```text
Thread No. [ 1 ] , Program [ ipl._bp ]
IP [ Thread : $00000151 / Program : $00000151 ] , Instruction No. [ $910A ] , SP [ $000007A4 ]
Opcode $910A of engine version 1.647 is not implemented yet
```

Important correction to an earlier diagnosis:

- `91 xx` is the **gfx1** instruction family, not CPU identification.
- CPU brand is `81 0A`, not `91 0A`.
- The missing instruction is `gfx1.set_internal_feature` (`91 0A`).
- The current upstream source's opcode-set survey already marks the opcode as present for later generations, but the handler table did not have an implementation.
- OpenBGI-NX implements this instruction for generation 1.653 onward. It accepts exactly feature IDs `0x01220000` and `0x80111600`; both are legacy renderer optimizations with no counterpart in OpenBGI. Any other feature raises the original script error:
  `This hardware does not support required function.`
- The handler pops `enabled` first and `feature` second. The accepted feature is stored nowhere; `enabled` is intentionally ignored.

## Source changes already committed

Repository: [Fwlai/openbgi](https://github.com/Fwlai/openbgi)

Working branch: `subahibi-hd-android`

1. **Commit `b6de413468b6e307f091850bf8e8acee37c90ed0`**
   - File: `src/vm/ops_gfx1.c`
   - Added `Opcode_Gfx1_SetInternalFeature`.
   - Added opcode-table entry `{0x0A, Opcode_Gfx1_SetInternalFeature, GEN_1_653, GEN_LAST}`.
   - Implementation follows the OpenBGI-NX behavior, adapted to the current OpenBGI API and its `GFX_ERROR(o, t, ...)` macro.

2. **Commit `357a68c391da7a6538d94ccb066b24b7ec5daafd`**
   - File: `src/core/version.c`
   - Added game detection entry:
     `{"SubarashikihibiHD", "1.653", NULL, "Wonderful Everyday Full Voice HD"}`.
   - The identifier spelling is taken from the validated HD `ipl._bp` patcher's embedded game identifier.
   - The game is build 1.647, for which this source has no exact built-in profile. The 1.653 profile supplies the needed later opcode set and the same modern pointer-layout family; this profile choice must still be verified by running the game.

## External references examined

- [Cytlan/OpenBGI](https://github.com/Cytlan/openbgi): current source, opcode tables, VM and libretro host.
- [himawariyum/OpenBGI-NX](https://github.com/himawariyum/openbgi-nx): documents Wonderful Everyday Full Voice HD as playable after the FPS patch; contains the `91 0A` handler.
- [nurwed/openbgi-subahibi-android](https://github.com/nurwed/openbgi-subahibi-android): SDL2 Android port developed against the standard English release, engine 1.643.1, with a 1.653 profile. It is not a confirmed Full Voice HD build.
- [nurwed/Android-wrapper-for-OpenBgi](https://github.com/nurwed/Android-wrapper-for-OpenBgi): Android Studio wrapper for that older SDL2 engine.
- The wrapper's example `games.json` entry is for `SubarashikihibiENG`, not this HD edition. Do not copy that identifier for the HD game.

## Android build route selected

The current OpenBGI source already has a **libretro core**. This is a more direct route than transplanting the older SDL2 backend into the newer engine:

- Build target: Android ARM64 libretro core for RetroArch.
- Make target:
  `make libretro PLATFORM=android ARCH=arm64 ANDROID_NDK=... ANDROID_DEPS=...`
- Android toolchain: NDK r27, API 28.
- FreeType must be built as a static Android ARM64 library under `ANDROID_DEPS/arm64`.
- Use `VORBIS=stb` so the build uses the bundled single-file Vorbis decoder rather than requiring separate libogg/libvorbis static builds.
- Build bundled FFmpeg with `make ffmpeg PLATFORM=android ARCH=arm64 ...`; this preserves movie playback support.
- Expected output:
  `bin/android/libretro-arm64/openbgi_libretro_android.so`
  and `bin/android/libretro-arm64/openbgi_libretro.info`.

A GitHub Actions workflow was added:

- `.github/workflows/android-libretro.yml`
- The workflow file is present on `main` so GitHub Actions can discover it, and also on `subahibi-hd-android`.
- It installs NDK `27.2.12479018`, builds static FreeType 2.14.1, builds FFmpeg, builds the ARM64 core, and packages the core plus its `.info` file.
- Expected artifact name: `subahibi-openbgi-libretro-arm64`.
- First three CI attempts exposed workflow setup issues, not game-engine failures:
  - Run 1: the setup action attempted to install the obsolete Android SDK package `tools`.
  - Run 2: same obsolete-package failure.
  - Run 3: `yes | sdkmanager --licenses` returned a broken-pipe status under Bash `pipefail`.
- Both workflow issues were corrected. **Run 4 succeeded**:
  - Run: [48539194432](https://github.com/Fwlai/openbgi/actions/runs/48539194432)
  - Built source commit: `cf23f1d43dcaf3e443845b01d348b11ede29c7e8`
  - Artifact ID: `16403013403`, artifact name: `subahibi-openbgi-libretro-arm64`
  - Artifact archive SHA-256: `1039ce27a44e186ea7bfcaaa6dc72d145dc226ffdf0fbe371459c9e2760cd0ff`
  - The package contains `openbgi_libretro_android.so`, `openbgi_libretro.info`, and `INSTALL.txt`.
  - Core size: 39,925,440 bytes. Verified as ELF64, AArch64, Android API 28, built with NDK r27c (27.2.12479018).
  - Core SHA-256: `27d484a19a57d89c1f7b951cce40f2bb8602bea1d9a7647363eb430293ff9a0e`.
  - User-facing package ZIP SHA-256: `10cb6786915a599e00217c96f09c99fbb5fc55b5b490ec1b24714f2ce7d60082`.
- The GitHub Actions artifact expires on 2027-01-09. A copy of the package was also materialized in the current ChatGPT conversation for direct download.
- This is a successful **core build**, not yet a successful game run. No standalone APK was built.

## Current status and next steps

1. Install the Android ARM64 libretro core in RetroArch using the supplied ZIP. The core and info file must both be installed.
2. Load the OpenBGI core, choose Load Content, and select `ipl._bp` (or another supported file such as `system.arc`) inside the existing extracted game folder. The parent folder is used as the game directory.
3. Verify that the engine selects profile 1.653 and gets past opcode `91 0A`.
4. Record each subsequent error verbatim, inspect its exact opcode/format, implement only the required behavior, rebuild, and repeat.
5. Test the title screen, text, choices, save/load, sound, and movies before calling the port playable.

Do not claim the game works until the user has tested the resulting build on the phone.


## Resume audit and packaging cleanup (2026-12-10)

- Re-inspected the repository tree, branch history, workflow runs, Android core, and the libretro player/build documentation.
- The successful build is GitHub Actions run [48539194432](https://github.com/Fwlai/openbgi/actions/runs/48539194432), run 4, built from source commit `cf23f1d43dcaf3e443845b01d348b11ede29c7e8`. All build steps succeeded, including NDK setup, static FreeType, FFmpeg, OpenBGI core compilation, AArch64 verification, packaging, and artifact upload.
- Artifact ID: `16403013403`; artifact name: `subahibi-openbgi-libretro-arm64`; it is not expired at the time of this audit.
- Downloaded and inspected the artifact. The Actions download was a ZIP containing another ZIP. The inner package contains `openbgi_libretro_android.so` (39,925,440 bytes), `openbgi_libretro.info`, and `INSTALL.txt`.
- Verified core SHA-256: `27d484a19a57d89c1f7b951cce40f2bb8602bea1d9a7647363eb430293ff9a0e`; ELF64, AArch64, Android API 28, NDK r27c.
- A clean one-level package was prepared for the user as `SubaHibi-OpenBGI-libretro-arm64-clean.zip`; SHA-256: `8df29ed4671be3726bb67d594b2e5d10273b23992cfdd01fcbab352af4e3a466`. It contains the same verified core, info file, and install instructions.
- Fixed `.github/workflows/android-libretro.yml` so future Actions artifacts upload the staged files directly (`package/*`) instead of uploading a ZIP inside the Actions ZIP. Workflow cleanup commit: `85f48f036f076495c860f0c05f72bafd164f109a`.
- Branch head after the workflow cleanup: `85f48f036f076495c860f0c05f72bafd164f109a`.
- The source build is confirmed successful, but the game itself has **not** yet been tested on the user's phone. The 1.653 profile selected for the game's 1.647 engine remains a compatibility hypothesis until runtime testing.
- Next step: install the clean ARM64 core in RetroArch, load the existing game's `ipl._bp`, and record the next screen/error exactly. Do not redownload or re-extract the game.


## First successful Android runtime test (2026-12-10)

**Confirmed by the user on the target Android phone: the exact Full Voice HD English-patched game now launches and runs through the OpenBGI libretro core in RetroArch.** This is the first successful end-to-end runtime test, not merely a successful compile.

Observed and confirmed:
- The game launches from the user's existing extracted directory; no re-download or re-extraction was needed.
- The running game is the intended English-patched Full Voice HD edition, with English game text and Japanese voice acting.
- The user confirmed that the game's picture, audio, and save functionality work.
- The tested input file is `ipl._bp` in the root of the existing game directory:
  `/storage/emulated/0/Games/SubaHibi/r66338/Subahibi FVHD Full English/`.

### Important launch-path finding

- When the user selected the content through the Android system file picker, RetroArch/OpenBGI failed with:
  `The specified file [ : ipl._bp ] does not exist`.
- The same game launched successfully after selecting `ipl._bp` through RetroArch's **built-in file browser** instead of the Android system file picker.
- The likely issue is how the Android picker hands off a content URI or path to the libretro core, but this has not yet been proven from logs. Treat this as a reproducible workaround, not a confirmed root-cause diagnosis.
- Working launch sequence:
  1. Load the installed OpenBGI core in RetroArch.
  2. Open **Load Content**.
  3. Use RetroArch's own built-in file browser to navigate to the existing game folder.
  4. Select `ipl._bp`.
- The file extension filter initially hid the game's files. Disabling the filter made `ipl._bp` visible.
- Do not use the Android system file picker for this game with the current core build; use RetroArch's internal browser.
- The earlier `No Core Available` message occurred during the user's attempts to associate/load content. The final successful launch used the already-installed OpenBGI core. The `.info` file is core metadata; it is not game content and should not be confused with the launch-path workaround.

### Updated project status

- **Milestone achieved: game boots and is playable on Android through RetroArch/OpenBGI.**
- The earlier “not yet tested” statements in this log are superseded by this runtime result.
- Keep the successful source branch and build intact. Do not change unrelated repositories or merge this work into `main` without a separate reason.
- Next engineering work should focus on making the Android system picker path robust, checking longer-session stability and movie playback, and documenting any remaining compatibility issues. Do not risk the working setup merely to improve the picker; preserve this known-good build as the baseline.
