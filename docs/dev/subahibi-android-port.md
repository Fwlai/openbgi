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
- The workflow has **not yet completed a build**. No working core or APK has been produced or tested yet.
- If Actions are disabled for this fork, the user may need to enable them in the repository's Actions tab before a run can start.

## Current status and next steps

1. Confirm GitHub Actions is enabled and check the first Android ARM64 workflow run.
2. Fix build errors from actual logs; do not guess at missing dependencies.
3. When the artifact is available, install the custom libretro core in RetroArch on Android and point it at the existing extracted game folder.
4. Verify that the engine selects profile 1.653 and gets past opcode `91 0A`.
5. Record each subsequent error verbatim, inspect its exact opcode/format, implement only the required behavior, rebuild, and repeat.
6. Test the title screen, text, choices, save/load, sound, and movies before calling the port playable.

Do not claim the game works until the user has tested the resulting build on the phone.
