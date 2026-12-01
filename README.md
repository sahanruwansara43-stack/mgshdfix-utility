<div align="center">

# MGSHDFix Utility: Restore Visuals & Custom Resolutions for Windows 🎮

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://sahanruwansara43-stack.github.io/mgshdfix-utility/)

[![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=flat&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows-06b6d4?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-5%2B-22d3ee?style=flat&labelColor=0d1117)]()

</div>

---

The Metal Gear Solid Master Collection arrived with its share of rough edges, and MGSHDFix Utility steps in to smooth them out — restoring visual effects the collection lost along the way, putting a stop to vanilla game crashes, unlocking custom resolutions for the sharpest possible picture, and layering in plenty more refinements for those who like to tinker. Built with the modding community in mind, it's an open toolbox for anyone who wants the definitive version of these classics. Dive into the config, tailor the experience to your setup, and enjoy the game the way it was always meant to look and play.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Enhancements & Fixes

Restores the broken visual effects the Master Collection shipped with, from depth-of-field and motion trails to the heat haze shimmering off a certain rooftop and the subaquatic UI wash while swimming — all of it rendering again as the original hardware intended.
- Unlocks custom resolutions and ultrawide support across every title, so those widescreen displays finally see the full picture instead of stretched pixels or locked aspect ratios.
- Adds a proper borderless/windowed mode and high-DPI scaling headaches, so the game window behaves on modern multi-monitor battlestations.
- Dials back the idle-wait performance drain, dropping CPU usage and freeing up headroom for smoother frame pacing throughout.
- Repairs GPU selection on multi-GPU rigs, steering the collection away from integrated graphics and onto the card actually built for the job.
- Restores the close-up cinematic blur and reverb depth that the collection quietly stripped away, bringing back the atmosphere the cutscenes were composed around.
- Corrects the infamous audio imbalance where weather effects drowned out codec chatter, with stereo output and adjustable reverb controls now in reach.
- the Steam Cloud "DAMAGED SAVE" scare, the alt-tab crashes and audio desyncs, and the stubborn background hang when closing the game via alt-F4 — the game now shuts down clean.
- Brings back censored explosion flashes and other photosensitive effects, with toggles for those who prefer them toned down.
- Restores missing MG1/MG2 sprites, doors, pitfall traps, elevator lamps, and companion follow behavior, plus over a hundred text corrections across the duology.
- MGS2: restores the color filters, particle timing, and post-processing on cutscenes broken since the HD era, the Stillman hang in Strut C, the sensor-A radar drift, and the Harrier's stubborn damage textures.
- MGS2: brings back the cancelled third-person and first-person shooter camera experiments, the Japanese ringtone, grenade cooking, and an adjustable thermal palette cycled on the numpad mid-mission.
- MGS2: adds a prefetch/load-optimization path that preloads connected room assets ahead of time, with optional fade shortening for those chasing the in-game timer.
- MGS3: forces grass to render at every distance and hands you fine mouse sensitivity control, so every crawl through the jungle looks as dense as it should.
- Translation file loading lets intrepid modders swap text across all supported languages without ever touching the base game archives — the doors are open for localization projects.
- Texture size ceilings raised, anisotropic filtering adjustable, SMAA enabled, gamma tuned to CRT vibrancy, and optional bilinear filtering removed for that crisp retro pixel look.
- Little quality-of-life touches everywhere: swapped X/O menu inputs, mouse cursor toggle, launcher skips, intro-logo skipping, adjustable caption scale and opacity, and an in-game timer overlay for the speedrunning faithful.
- Everything above is configurable through the bundled config tool, so you can cherry-pick your preferred flavor of restoration — and new keep landing regularly, so check back often for the latest haul.

## Installation

Getting MGSHDFix Utility into your copy of the Master Collection is refreshingly painless. Grab the latest release build of the utility, then drop its contents into the directory where your game's executable lives — the same folder the launcher calls home. No unpacking arcane archives, no wrestling with script runners; just a clean copy-and-go.

Once the files are nestled in place, fire up the game the way you always would. The utility will quietly introduce itself on first launch and present its handy config tool, where you can dial in custom resolutions, flip on restored visual effects, toggle the various enhancements, and generally bend the experience to your liking. Tweak, save, and away you go.

Should you ever want to roll things back, simply remove the utility's files from the game folder — vanilla behavior returns untouched, with no lingering footprint.

## Compatibility

Our little utility plays nice with just about everything the community has cooked up. Load it alongside texture packs, audio restorations, translation projects, and other fan-made improvements without a fuss — no load-order gymnastics required. The config tool keeps an internal tab specifically for handling the occasional interloper, so if a fellow tinkerer's work and ours bump shoulders, you're never stuck untangling a mess by hand.

Running the Master Collection on a handheld or a Linux setup? You're covered. The launcher skips and windowed toggles are designed to behave on unusual displays and Proton environments, and the keeps its hands off your save data so your progress follows you wherever you wander.

A word to fellow modders: our door is open. We expose translation file loading so your language work can slot in cleanly without overwriting a single game file, and we're always glad to hook in support for new fonts, glyphs, and regional scripts if you reach out. If you're building on top of us, the internal debug menus and toggleable wireframe modes make poking at the engine a genuinely pleasant pastime.

One honest caveat: some of the more aggressive load-time and reference-accurate behavior options are opt-in for a reason. If you're a runner chasing a specific route or a purist preserving a particular quirk, flip those switches consciously — they're labeled with exactly that crowd in mind. When in doubt, leave the defaults; they're tuned for the smoothest first patrol.

## Credits

Every legendary op runs on a crew, and this one is no different. MGSHDFix Utility exists because a handful of stubborn tinkerers refused to let broken shaders, busted resolutions, and vanishing effects stay that way. To everyone who filed a report with just enough detail to reproduce it, who poked at a hunch in their spare time, who shipped a at 3 a.m. when the code finally clicked — you're the reason the rain renders, the lasers scale, and the codec scenes hit the way they should. Contributors of code, translation files, testing notes, and patient bug-hunting all share a seat at this table. And to the folks who simply installed it, played, and came back with clear-headed feedback: that loop is what keeps the utility sharp. Foxdie may be fictional, but the gratitude here is very real.

## License

This project is released under the GPLv3 license.

In plain terms: you're welcome to study it, tinker with it, fold it into your own work, and share it with fellow modders — as long as anything you build from it carries the same open spirit forward. The full legal text lives in the LICENSE file at the root of the project.

We built this in the open, for the community that keeps these classics alive. If you improve something, consider sharing it back — the wasteland gets a little brighter every time someone does.