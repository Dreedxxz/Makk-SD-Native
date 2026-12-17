# Changelog

## v0.2.2.38
- PS5 browsing row, exactly like the console: the selected game no longer starts at the very first/leftmost position — its anchor is inset two tiles, so browsing to the right leaves the previous one or two games visible on the left, only dimmed (progressive dim with a floor, slightly smaller), never disappearing or being cut off; the row still slides under the fixed selected game and the Games label position is unchanged
- Battery percent fixed: at 100% the leading 1 was clipped and it showed 00%; the battery view is wider and the percent text can never draw off its left edge
- Settings icon redesigned as a Philippine sun: filled center disc with eight tapered rays (long cardinal, shorter diagonal), white minimalist, upper right beside search
- Includes the unpublished previous build: Red Dead Redemption mapped to the correct RDR1 Steam app (John Marston logo/hero/details, no "II"), logo cache refreshed, selected icon fully visible with its ring, ultra HD logo auto-download on Wi-Fi with text fallback offline

## v0.2.2.37
- Red Dead Redemption art fixed: it was mapped to the wrong Steam game (Red Dead Redemption 2), so the downloaded title logo, hero background and game details could show RDR2 instead of John Marston's RDR1; now mapped to the correct RDR1 Steam app
- Logo cache refreshed (new cache version) so any wrong RDR2 logo cached by the previous build is downloaded again correctly on Wi-Fi; cached RDR hero art/game info from the previous build is cleaned up once and refetched, other games' cached art is untouched
- Everything else from the previous build is unchanged: selected icon fully visible at the fixed anchor, Games/icon position unchanged, ultra HD logo auto-download on Wi-Fi with text fallback offline

## v0.2.2.36
- Selected game icon is no longer cut on the left: the icon row clip window is wider than the enlarged selected tile, so the full tile and ring show at the fixed anchor; the Games label and icon position are unchanged
- Title logo restored: the logo cache folder is now actually created and a cache write can never block showing a downloaded logo (Red Dead Redemption logo included); ultra HD logo auto-download on Wi-Fi, text fallback offline

## v0.2.2.35
- PS5 icon row: the selected game stays at its fixed anchor position and the row of icons slides under it (touch swipe, tap and controller), with previous icons shrinking and fading off the left edge — the selection no longer walks across a static row, even when all games fit on screen
- Games label and icon position are unchanged from v42; the selected icon label is no longer clipped at the left
- Game logo fixed: hard-bounded size in the bottom title area, so a huge logo can never overlap Games/icons at the top
- Ultra HD transparent logos for all games, including Nintendo/Pokemon (Bulbagarden Archives logo files and name pattern, strict Steam match, Wikimedia Commons logo search for future titles), validated wide/high-res/transparent so wrong or key-art matches are rejected; Wi-Fi only, cached, text title fallback offline
- Hero background art bleeds past every physical edge with larger overscan, so no highlight strip or seam shows at the left edge during the background animation

## v42 (0.2.2.34)
- Home no longer lifts or shrinks when the system bars are revealed: the window is pinned to the physical display (layout-in-screen, no-limits, decor-fits off, cutout always), soft-input is adjustNothing, page insets ignore bar visibility, and the stage is sized to the maximum display bounds
- Home left margin is clearly more inward (58dp) so Games, game icons and title are fully visible; right side unchanged
- PS5 Console home is permanent; the Home view setting is removed
- Clean swipe transition: old animators cancelled, title/facts swap at alpha 0, only the selected icon label shows — no ghost or double text
- PS5-style icon row: icons left of the selection slide and fade out as selection moves; the selected icon stays enlarged
- Ultra HD transparent game logo art auto-downloads on Wi-Fi and replaces the text title (cached, fast swap, text fallback offline)
- Top-right search and settings gear are PS5-style minimalist white line icons

## 0.2.2.33
- Home left side adjusted a bit more inward (Games label, game icons, title and Play/Details at a 34dp left margin); the right side keeps the v40 margin
- Removed the white light-sweep streak on the left side of Home (Ken Burns background motion stays)
- Home no longer lifts or shifts on a gesture-home swipe: constant padding and no refit while the transient system bars show

## 0.2.2.32
- Home margins balanced: the Games label, game icons, title and Play/Details sit slightly inward from the left edge, and the clock, profile and battery sit slightly inward from the right edge — a comfortable 22dp safe margin on both sides in either landscape direction, with hero art still full-bleed
- The animated M logo on the launch and Preparing shaders screens has no circle card or ring stroke at all, and its game-controller sparkles visibly move, pop and twinkle continuously
- Three new black Liquid Glass Ultra themes, whole app: Obsidian (silver specular on deep black), Midnight Neon (cyan/magenta neon on midnight black) and Carbon Gold (warm gold specular on carbon black) — near-transparent black glass with white readable text

## 0.2.2.31
- Home left edge truly fixed: the dark shade/gradient/vignette over the hero art is removed, cutout insets no longer push content from the edge, and Games, game icons, title and Play/Details sit at a minimal 8dp true-edge margin with hero art overscanned past every edge — no dark strip or cutoff in either landscape direction
- Animated Makk M logo is logo-only everywhere (no circle or background ring), now sparkly with twinkling sparkles and small game-controller glyphs around it

## 0.2.2.30
- The 'Not ready for this game' popup is removed entirely: launch proceeds on the Try anyway path by default (Android 12 / Vulkan 1.1 included); the readiness report remains in Settings > Readiness check
- Home title, facts and Play / ... / Details sit lower and slightly smaller, covering less of the hero art
- Home bottom Library pill/cards removed; Library status and Home filter (All / Ready / Build needed / Not supported yet, with counts) now live in Settings > Library
- No black cutout bar: every activity (Home and Settings included) lays out edge-to-edge into the display cutout in both landscape directions, with transparent system bars overlaying the content
- All peanut logos in the app UI are replaced with the animated Makk edition logo (pulse/scale, shine sweep, edition accent): game launch/start screen, Preparing shaders, setup, About, settings/profile badges and icons. Peanuts Native GPL credits remain as text
- Home background art animation is stronger and smooth: deeper Ken Burns zoom/pan and a brighter light sweep, still full-bleed with no lag
- Home left edge fixed: hero art bleeds past the physical left edge with overscan (no seam or cutoff), and the Games label, game icons, title, Play/Details buttons and Library cards sit at a near-edge margin, fully visible in both landscape directions; the gesture/navigation bar still overlays without shifting the layout

## 0.2.2.29
- Snapdragon presets are now genuinely tiered by chip: 8 Elite / 8 Gen 3 gets Docked 1080p, 1x resolution scale, Native upscaler, 60 fps cap and a 2 GB shader cache; 8 Gen 2 / 8+ Gen 1 gets Docked 1080p at 0.75x with SGSR 1 and 60 fps; Snapdragon 865 / 870 / 888 sits between mid and flagship with Handheld 720p, 0.75x, SGSR 1, 60 fps cap (heavy games keep their recommended 30 fps) and a 1 GB cache; Snapdragon 7 series and older gets Handheld 720p, 0.5x, SGSR 1, 30 fps cap, 512 MB cache and RAM saver
- The preset picker and settings row now show exactly what each tier applies; existing per-game settings are kept, and the thermal guard stays on
- Background art quality detection: low-res or blurry home art (dimensions, upscale factor, sharpness) is detected and an ultra HD replacement is fetched automatically on Wi-Fi and swapped in fast; Pokemon Legends: Arceus key art mapping added
- Controls panel: Edit layout and Controller theme buttons are smaller with a clear gap between them
- Liquid Glass Ultra Pill/Table HUD text stays readable over dark games (stronger glass tint), and the HUD no longer ghosts behind the Controls panel
- HUD contrast fixed for every style (Neon, Pill, Table, Classic variants, Minimal): values stay readable on bright and dark games, no dark-on-dark or light-on-light
- Home bottom cards work: tapping Ready / Build needed / Not supported yet filters Home to those games (tap again for All), with a separate small minimize button to fold the cards
- Hero background art is full-bleed edge to edge: the left shade barrier is gone and the background zoom/pan is gentler, so art is no longer cut at the left edge
- Home no longer shows a bottom strip or shifts when the gesture/navigation bar is swiped in: the stage is sized to the full display and the bar overlays transiently
- Game icon row aligns with the Games/title margin with no left cutoff; Settings sidebar items are slightly smaller with clear gaps between them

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
