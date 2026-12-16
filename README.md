<p align="center">
  <img src="images/banner.svg" alt="Makk SD Native banner" width="100%">
</p>

<h1 align="center">Makk SD Native</h1>

<p align="center">
  A console-style edition of Peanuts Native, optimized for Snapdragon devices.
</p>

<p align="center">
  <img alt="release 0.2.2.28" src="https://img.shields.io/badge/release-0.2.2.28-ff6e00">
  <img alt="license" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue">
  <img alt="platform" src="https://img.shields.io/badge/platform-Android-green">
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> | <a href="#features">Features</a> | <a href="#performance-optimizations">Performance</a> | <a href="#requirements">Requirements</a> | <a href="#download">Download</a> | <a href="#install">Install</a> | <a href="#changelog">Changelog</a> | <a href="#credits">Credits</a>
</p>

## Screenshots

| Home | Game details |
|---|---|
| ![Home](images/home.svg) | ![Details](images/details.svg) |

| Gameplay HUD | Themes |
|---|---|
| ![HUD](images/gameplay-hud.svg) | ![Themes](images/themes.svg) |

| Benchmark | Controller styles |
|---|---|
| ![Benchmark](images/benchmark.svg) | ![Controller](images/controller.svg) |

## Features

- PS5-style console home: squircle game icons, animated HD background art, Play / Details buttons, live clock, profile avatar, Wi-Fi / mobile data indicator
- Auto HD background and game details (description and story) fetched by title name and cached for offline use
- 11 console themes: 5 Liquid Glass, Liquid Glass Ultra, and 5 Gaming themes
- Nothing Dot default font with a whole-app font picker (Apple-style, Samsung-style, Orbitron, Rajdhani, Exo 2, Chakra Petch, Space Grotesk)
- 9 HUD styles including Nothing Dot, with original FPS and frame-generation FPS
- 12 on-screen controller styles (shape-based, not just recolors)
- Console startup animation with sound, and low-latency UI sounds
- Per-game benchmark: real measured FPS from your gameplay on this device (average, 1% low, peak), estimates capped at each game's native frame pacing (Jump Force 30 FPS native, frame generation shown separately)
- Makk Benchmark with CPU, memory, and a 15-second FPS render test
- Fast game build and fast shader preparation (duplicate parts skipped, fast-core threads, shaders/sec + ETA)
- Controller themes in the in-game Controls panel, grouped HUD picker with Liquid Glass Ultra HUD
- Snapdragon max performance settings: chip-tier preset (Auto detects your Snapdragon/Adreno tier), Adreno texture compression, 1 GB shader cache, thermal guard, GPU clock floor (KGSL), async pipelines, fast shader preparation, classic render passes off — all ON by default
- 200-game catalog, including Jump Force, World War Z (experimental), and Tomb Raider: Definitive Edition
- Lossless Scaling frame generation support (bring your own Lossless.dll)

## Performance optimizations

Makk SD Native is not an emulator: each game's ARM64 code is rewritten to run natively on the phone CPU, its graphics are replayed on Vulkan, and its shaders are translated and prepared on the device. On top of that, this Snapdragon edition adds:

- **Snapdragon max-performance preset** — chip-tier detection (8 Elite / 8 Gen 3, 8 Gen 2 / 8+ Gen 1, 865·870·888, 7 series and older) applying Handheld 720p, resolution scale by tier (1x / 0.75x / 0.5x), SGSR 1 upscaling, and fast cores ON
- **Adreno texture compression** — reduces texture bandwidth on Adreno GPUs
- **1 GB shader cache** — fewer shader recompiles and less stutter after the first run
- **Thermal guard** — holds a steady frame rate while the phone is hot instead of oscillating
- **GPU clock floor (KGSL)** — keeps GPU clocks up for max performance; a cooler helps, as this can add heat
- **Async pipelines (PSO)** — asynchronous pipeline compilation to reduce shader-compile stutter
- **Fast shader preparation** — wider startup shader compilation, ON by default
- **Classic render passes OFF** — dynamic rendering path for Turnip drivers
- **Turnip driver support** — install a Turnip build matched to your Adreno generation in Settings
- **Per-game stable defaults** — heavy games default to a stable 30 FPS with SGSR 1 and async pipelines; Jump Force runs at its native 30 FPS pacing
- **RAM saver** — on by default on 8 GB RAM and below, off on higher-RAM devices
- **Generic ARMv8 tuning** — safe across Snapdragon generations
- **Measured-FPS benchmark** — real FPS measured from your gameplay on this device (average, 1% low, peak), with estimates capped at each game's native frame pacing; frame generation is shown separately (for example 30→60 FG), never as native FPS
- **Frame generation support** — Lossless Scaling frame generation with your own `Lossless.dll` (not bundled)
- **Smooth browsing** — console home with cached HD background art, low-latency UI sounds, and lightweight HUD overlays that cost nothing when off

Performance depends on the game, device, driver, and heat. No FPS or temperature is guaranteed. World War Z support is experimental. Your own game dumps, updates, keys, and firmware are required; none are included.

## Requirements

- Snapdragon device (SD6 / SD7 / SD8 series), Android 12 or newer, arm64
- Generic ARMv8 tuning, safe across Snapdragon generations
- Turnip driver support, fast shader preparation on by default
- RAM saver on by default on 8 GB and below
- Heavy games default to a stable 30 FPS with SGSR 1 and async pipelines

## Games

See [GAMES.md](GAMES.md) for the full list of all 200 games in the catalog, with title IDs, target update versions, and status notes (World War Z is experimental).

## Download

Get the latest APK from the [Releases](../../releases) page.

## Install

1. Download the APK and install it. It installs side by side with the original app and the other Makk editions.
2. Import your own game dumps, updates, `prod.keys`, `title.keys`, and firmware dumped from your own Switch.
3. Pick a game, build it once, and play. Updates install over the previous version and keep your data.

No games, keys, or firmware are included. You must dump them from your own console and your own copies of games.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for every version, change, and optimization.

## Credits

- Based on [Peanuts Native](https://github.com/igawa6/peanuts-native) by igawa6 and contributors, licensed under GPL-3.0-or-later.
- Jump Force profile from community PR #890 by 0ore.
- World War Z bring-up based on community work by Ravi9733 (experimental).
- Tomb Raider: Definitive Edition profile from community PR #1831.
- Bundled fonts are open-license (OFL); see the in-app licenses.

## License

GPL-3.0-or-later, same as upstream. See [LICENSE](LICENSE).

Makk SD Native by Dreedxxz.
