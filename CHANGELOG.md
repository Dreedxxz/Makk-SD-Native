# Changelog

## 0.2.2.28
- Startup voice pronunciation fixed: "Makk" is now said with a short a (mak), not "Mark" (all editions)
- Battery icon on Home is smaller, matching the Wi-Fi/clock scale
- Profile avatar on Home is slightly bigger
- Home layout no longer lifts/shifts when system navigation buttons are revealed by swipe: stable immersive insets, bars overlay transiently
- Liquid Glass Ultra is now near-transparent white glass everywhere (Pill/Table HUD, Home cards, Settings surfaces): background visible through, soft specular edge, dark readable text/icons

## 0.2.2.27
- HUD fix: Pill no longer stretched/warped, Classic no longer a squeezed oval with clipped text (small corners, inner padding, radius capped to the block)
- Liquid Glass Ultra is Pill and Table only; Classic gains Classic Gold / Neon / Nothing / Dashboard styles (visual only)
- HUD style picker rebuilt: clean Pill / Table / Classic groups, 2-per-row Liquid Glass chip grid, single-line labels, no overlap or overflow; on-screen controls dim behind the panel
- HD background art replaces immediately on download finish or game added/selected on Wi-Fi (parallel fetch, prefetch, stale art invalidated, no restart)
- Battery icon on Home beside Wi-Fi/profile/clock: white minimalist, percent, theme-accent fill, red when low, charging bolt/pulse
- Table HUD smaller/compact by default, less screen obstruction, Size setting kept
- Quick/app settings buttons slightly smaller with spacing gaps, no touching/overlap
- New startup voice: original cute anime-inspired cheerful girl voice (synthesized, not a character clone), clear edition name

## 0.2.2.26
- Faster shader preparation: duplicate shader parts compiled once and skipped, preparing threads on the fast cores, wider startup pipeline slots, fewer cache-copy stalls, shaders/sec + time left on the Preparing shaders screen (first preparation per driver still needed once; progress resumes)
- Controller themes in the in-game Controls panel: compact expandable chip grid, applied live, kept for all games
- HD background: wide high-resolution art only, Pokemon Legends: Z-A 1920px key art, new art cache, auto-fetch on Wi-Fi/unmetered, cover only offline
- Home: no strip/shift after Back; smooth Bluetooth controller navigation (GameSir Nova Lite tuned), single selection ring, no ghost frames
- Compact Library button at the bottom expands to Ready / Build needed / Not supported yet; no Benchmark button on Home (FPS text stays, per-game Benchmark on the game page)
- Both landscape directions (sensor landscape), never portrait
- HUD redesign (visual only): Pill/Classic in the Table design language, Liquid Glass Ultra HUD, grouped picker (Pill / Table / Classic families)
- Clearer cute startup voice

## 0.2.2.25
- Snapdragon max performance settings (Settings > Graphics), mirroring the Mali edition's MediaTek settings: chip-tier preset with Auto detect, Adreno texture compression, 1 GB shader cache, thermal guard, GPU clock floor (KGSL), async pipelines, fast shader preparation, classic render passes off
- Preset applies Handheld 720p, resolution scale by tier, SGSR 1, and fast cores; existing per-game settings are kept on update
- Benchmark fixed: true measured in-game FPS (average, 1% low, peak, temp, driver/settings) recorded while playing; estimates capped at native frame pacing (Jump Force 30 FPS, FG shown as 30→60), no more inflated numbers

## 0.2.2.24
- Bundled cute startup voice, white minimalist Wi-Fi / data icon
- Benchmark button on home, Liquid Glass Ultra theme

## 0.2.2.23
- About cleaned, always full-screen home, changeable profile picture, smoother browsing

## 0.2.2.22
- Per-game benchmark with estimated FPS and recommended settings

## 0.2.2.21
- Full PS5 console home ported: themes, landscape, immersive, swipe and controller navigation
- Auto HD background, game Details, font picker, HUD frame-generation FPS
- Super optimized for Snapdragon: generic ARMv8 tuning, Turnip support, fast shader preparation, RAM saver on 8 GB and below
- Heavy games optimized per processor, 5.5-second startup, instant UI sounds

## 0.2.2.11 and earlier
- PS5 Console design, Nothing Glass panel, gaming icon and startup
- Settings design fix, clearer Liquid Glass, World War Z Fully offline
- HUD styles, controller styles, app font picker, benchmark
- Jump Force, World War Z (experimental), Tomb Raider: Definitive Edition
- Based on Peanuts Native 0.2.2.1
