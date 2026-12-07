<h1 align="center">Retro64 Legacy</h1>
<p align="center"><b>Super Mario 64 physics in Minecraft 1.12.2</b></p>

<p align="center">
  <a href="https://github.com/tielbirb/RetroLegacy/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/tielbirb/RetroLegacy?include_prereleases&label=release&color=e0643a"></a>
  <a href="https://github.com/tielbirb/RetroLegacy/actions/workflows/build.yml"><img alt="Build" src="https://github.com/tielbirb/RetroLegacy/actions/workflows/build.yml/badge.svg"></a>
  <img alt="Minecraft 1.12.2" src="https://img.shields.io/badge/Minecraft-1.12.2-62b47a">
  <img alt="Forge" src="https://img.shields.io/badge/Forge-14.23.5.2860-1f6feb">
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Android-lightgrey">
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center">
  Run, jump and ground-pound through your Minecraft world with the <b>real Super Mario 64 physics</b>
  (<a href="https://github.com/Retro64Mod/libsm64-retro64">libsm64</a>).<br>
  A 1.12.2 port of <a href="https://github.com/Retro64Mod/Retro64Mod">Retro64</a> by dylanpdx. Client-side only.
</p>

---

## Download

**[Go to the Releases page](https://github.com/tielbirb/RetroLegacy/releases)** and grab the newest `Retro64Legacy-1.12.2-<version>.jar`.

One jar works on every supported platform. The native libraries for Windows, Linux and Android are bundled inside it.

> No Release yet? You can get a fresh build from the **Actions** tab: open the latest green run of `build` and download the `Retro64Legacy-1.12.2` artifact.

| Platform | Status |
|---|---|
| Windows x86_64 | built by CI, untested |
| Linux x86_64 (needs `libSDL2`) | built by CI, untested |
| Android arm64 (ZalithLauncher, FoldCraft, PojavLauncher) | built by CI with the NDK, untested, no sound |

> **Early version.** The code was written without being compiled or run locally, so expect rough edges. Bug reports with your `logs/latest.log` are very welcome.

## You need

- Minecraft **1.12.2** with **Forge 14.23.5.2860** (or any 1.12.2 Forge) on **Java 8**
- **Your own US Super Mario 64 ROM**: a `.z64` file, big-endian, SHA-1 `9bef1128717f958171a4afac3ed78ee2bb4e86ce`

The ROM is never bundled and never leaves your device. The mod reads it at startup.

## Quick start (PC)

1. Put the mod jar in your `mods/` folder.
2. Put your ROM in `mods/` too (the game folder or a `retro64legacy/` folder also work).
3. Launch Minecraft, join a world and press **M**.

## Quick start (Android)

Needs an **arm64** phone or tablet. 32-bit ARM and x86 Android are not supported.

1. In ZalithLauncher / FoldCraft / PojavLauncher, create a **1.12.2 + Forge** profile with the launcher's Forge installer, and run it once.
2. Select a **Java 8** runtime for that profile.
3. Copy the mod jar **and your ROM** into that instance's `mods` folder. The game folder is usually inside the launcher's storage directory (for example `games/PojavLauncher/.minecraft` or an `instances/<name>` folder).
4. Keep the default renderer for 1.12.2 (GL4ES). Mario is drawn with plain OpenGL immediate mode, which GL4ES supports.
5. In the launcher's **custom controls** editor, add buttons for these keys:
   - **M** toggles Mario mode
   - **R** punch / kick / dive
   - Jump and Sneak are the normal Minecraft buttons
6. In a world, tap your **M** button. Drag the screen to move the camera.

<details>
<summary>Android notes and troubleshooting</summary>

- There is **no sound** on Android. The Android build uses libsm64's silent audio backend.
- The mod extracts its native library to the app's temp folder at startup. If that location is blocked it tries a few other folders.
- If it doesn't start, search `logs/latest.log` for `Retro64 Legacy could not start`.
- An `UnsatisfiedLinkError` mentioning `jnidispatch` means the launcher's Java runtime can't load the JNA library that Minecraft ships, and the mod can't run on that runtime. Please open an issue with the log.

</details>

## Controls

| Key | Mario action |
|---|---|
| **M** | Toggle Mario mode (rebindable) |
| **W A S D** | Move, relative to the camera |
| **Space** | A button: jump |
| **Shift** | Z button: crouch, ground pound |
| **R** | B button: punch, kick, dive (rebindable) |
| Mouse / touch drag | Camera. Third person only, **F5** to switch views |

Rebind M and R in Minecraft's **Controls** menu under *Retro64 Legacy*.

## Features

- Real SM64 movement from libsm64: triple jumps, wall kicks, long jumps, swimming and more
- The blocks around Mario become SM64 collision, stairs and slabs included
- Mario is rendered in-world with his original model and textures
- Smooth 30 Hz physics interpolated to your frame rate
- Client-side only, no server mod needed

## Known limitations

- No link between Minecraft health and SM64 health yet. Mario respawns in place if he dies.
- Fall damage is only cancelled in singleplayer. On servers, vanilla fall damage still applies.
- Servers with anti-cheat may rubber-band the player.
- No first-person Mario, caps, moving objects, or (on Android) sound.

## Building from source

CI ([`build.yml`](.github/workflows/build.yml)) builds `libsm64-retro64` for Linux, Windows and Android arm64, copies the binaries into `src/main/resources/assets/retro64legacy/binary/{linux,windows,android}/`, then builds the mod with Gradle 4.9 and ForgeGradle 2.3 on Java 8.

**Publish a release:** push a version tag and CI attaches the jar to a GitHub Release automatically.

```bash
git tag v1.0.0
git push origin v1.0.0
```

**Local build:** put the natives in the folder above, then run `gradle setupDecompWorkspace build` with Gradle 4.9 and JDK 8.

<details>
<summary>How it works</summary>

- A 30 Hz libsm64 Mario is stepped from the render loop, and the player entity is moved to him every frame.
- Blocks within about 6 blocks of Mario become static SM64 collision triangles, rebuilt as he moves. One block is 110 SM64 units.
- Mario is drawn in two GL passes (vertex colours, then the SM64 texture) to match libsm64's shader.
- The Android library is cross-compiled by [`scripts/build-android.sh`](scripts/build-android.sh): it skips the SDL, ALSA and PulseAudio backends, stubs `execinfo.h`, and uses `-fsigned-char` because the SM64 code assumes signed `char`.

</details>

## Credits and legal

Retro64 by dylanpdx (MIT), libsm64, and the SM64 decompilation project. No Nintendo assets are included; the ROM is read from your own copy at runtime. This is an unofficial fan project, not affiliated with Nintendo, Mojang or Microsoft. Check the libsm64-retro64 repo's licensing before redistributing built jars.
