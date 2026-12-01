<p align="center">
  <img src="docs/images/kid-with-sword-remake-icon.png" width="160" alt="Kid with Sword Remake app icon: a snow-leopard cat dressed as Link">
</p>

<h1 align="center">Kid with Sword Remake</h1>

<p align="center">
  <b>The Legend of Zelda: Ocarina of Time (Nintendo Switch 2 Edition) as a native iPhone and Mac app</b><br>
  built on <a href="https://github.com/seedds/nxnative">nxnative</a>
</p>

<p align="center">
  <a href="https://github.com/cheemu21/kid-with-sword-remake/releases"><img src="https://img.shields.io/github/v/release/cheemu21/kid-with-sword-remake?include_prereleases&label=latest&color=2e7d32" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/iOS-26%2B-000000?logo=apple" alt="iOS 26 or later">
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon-000000?logo=apple" alt="macOS on Apple silicon">
  <img src="https://img.shields.io/badge/graphics-Metal%204-1565c0" alt="Metal 4">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-c9a227" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/cheemu21/kid-with-sword-remake/releases">Releases</a> ·
  <a href="#features">Features</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#build">Build</a> ·
  <a href="#install-and-play">Install and play</a> ·
  <a href="#mac-app">Mac app</a> ·
  <a href="#best-settings">Best settings</a> ·
  <a href="#known-issues">Known issues</a> ·
  <a href="#credits">Credits</a>
</p>

> [!NOTE]
> **Not an emulator.** The game's own code runs directly on the Apple chip, with its graphics rebuilt on Metal. Nothing from the game is in this repository or in any release: you build the app yourself from your own copy of the game. Not affiliated with Nintendo.

## Latest: L10.4

L10.4 shows the version in the launcher and makes texture lookups cheaper. L10.3 cut the CPU work of every draw by about a quarter, and L10.1 fixed Wide View's HUD and made new screen buffers nearly free. L9 and L10 are about **performance and memory on iPhone**, with two full updates to the newest nxnative engine. Every release is source code only. See [Releases](https://github.com/cheemu21/kid-with-sword-remake/releases) for older builds.

**L10.4: the version in the launcher, cheaper texture lookups**

- **The launcher shows which version you run**, under the title (for example `Version L10.4 · 2f1e4cc`). The same line opens `log.txt`, so send it with any report.
- **Cheaper texture lookups.** A profiling build found that the 8-12 % of texture lookups that took the slow path cost about 90 % of the textures' time: every write the engine made to game memory, anywhere, sent the textures loaded from game memory through a full check again. They are now checked again only when their own memory is written. A normal run measured the same speed as L10.3 (about 5.2 ms of replay CPU a frame at full speed), so the gain is small in play; the next update looks for what still sends textures down the slow path.
- **No false freeze reports after leaving the app for a moment.** The freeze watchdog no longer counts the pause while the app is out of focus (Control Center, the app switcher) as a stall.

**L10.3: less CPU work per draw**

- **About 25 % fewer CPU instructions per draw** in steady play on an iPhone 18 Pro: 32,000–34,000, against 41,500–47,000 in L10.1. Setting up each draw's data costs about 0.8–0.9 µs, against about 1 µs or more.
- **Why it was slow:** the game constantly writes a few memory pages that sit beside texture data (an OS lock). Since L8, any such page made two engine caches throw away their saved results on every single draw: each draw's prepared data (none of it was ever reused), and every texture lookup. Both now notice only real writes, and textures on those pages are still checked every time.
- **Saved draw data survives shader program changes** and the engine's own new program combinations. The phone measurement showed little gain from this part, because nearly every program change comes with new textures anyway.
- **Frames hold better when iOS slows the CPU part way** (about 2.6–2.9 GHz): 35–39 ms at the 95th percentile. At the lowest clock (about 1.5 GHz) frames still drop.
- **New switch:** `DM_NVN_ARGS_KEEP=0` goes back to ending the saved draw data at every program change.

**Smoother play** (L9–L10.1)

- **Far fewer dropped frames.** In normal play L9.7 dropped about 85 % fewer frames than L8 on an iPhone 18 Pro (a median of 1.5 per 300 frames against 10).
- **Less CPU work every frame** (L10): nxnative's per-draw caches and lighter command handling (PR #3344). L10.3 makes those caches work in this game.
- **Lighter shaders on the GPU** (L10, nxnative): the iPhone GPU's hidden-surface removal works again for shaders that read the game's texture tables, and reads of the game's memory are faster.
- **New screen buffers nearly free** (L9.7, L10.1): the drawing pass that first uses one clears it, and the rest are cleared inside the frame's own GPU work instead of a separate upload. In the game's busiest area the cost went from 7.5 ms of CPU a frame to 0.2 ms, and dropped frames there from 58 to 1–2 per 300.
- **Wide View's HUD is no longer stretched** (L10.1): L10's faster per-draw path had skipped the HUD's correction.
- **Render Scale starts at 0.5 with Frame Generation on** (L9.5), and frame generation works at 0.5 of the screen (L9.2): with frame generation every picture is shown at that size, so the extra pixels at 0.6 were drawn and then shrunk away. Texture filtering is capped at 4x on iPhone (`DM_NVN_ANISO_MAX`).

**Memory**

- **3.2 GB less** (L9.1): the shaders are read straight from their files while the phone has the address space for it. The merged engine copied every one into memory on every iPhone.
- **About 1.2 GB less at start, and area loads without 1–2 s freezes** (L9.3): the startup pipeline list is back to L8's size.
- **Memory-saving mode follows the room iOS actually leaves the app** (under 3 GB), not a fixed 4.6 GB, and keeps reusable screen buffers while it is on (L9.4). It switched on too early before and made the game slower.

**Stability** (from nxnative): fixes for GPU page faults in Ocarina (memory pool teardown), the Metal 4 mesh-pipeline GPU hang entering Kakariko Graveyard, a broken prewarm row, and steadier pacing after a hitch on 120 Hz screens.

> [!IMPORTANT]
> **The first start of L10 is slow.** Every shader was translated again, so the phone prepares its pipelines once more. Let it finish; later starts are normal.

**Since L8**: the ocarina by voice with a sensitivity slider and a tester, modded Link always showing, mods from the launcher, the Texture Memory Saver, the Mac app, and freeze reports in `log.txt`.

## Features

| Feature | What it does |
|---|---|
| ⚔️ **Native speed** | The game's code runs on the Apple chip; pipelines are built once, then it starts in about 3 seconds |
| 🎞️ **Frame generation** | 30 frames drawn, 60 shown, with MetalFX's frame interpolator |
| 🔍 **MetalFX upscaling** | In place of the game's own upscaler, which cost a phone 5–10 ms a frame |
| 📱 **Wide view** | Fills the iPhone's screen at its own shape, nothing stretched |
| 🎵 **Ocarina with your microphone** | Hum or whistle the notes into your iPhone's or Mac's microphone; a sensitivity slider and a mic tester in the launcher |
| 🛡️ **Amiibo** | From a list, a real figure over NFC, or Shortcuts |
| 🧩 **Mods** | Import romfs mods as a .zip or folder, switch them on and off, set their order; modded Link models always show |
| 🧠 **Texture Memory Saver** | Keeps the app under 5 GB, on by default on iPhone |
| 🥔 **Ultra Potato Mode** | Render Scale down to 0.25 for older phones |
| 💻 **Mac app** | The same launcher, made for the Mac |

In detail:

- **Native speed on iPhone.** The game's code runs on the Apple chip; its shaders are translated ahead of time and its pipelines are built once on the phone, then started in about 3 seconds.
- **Frame generation.** The game draws 30 frames a second and the screen shows 60, with MetalFX's frame interpolator. It never falls back to 30 in play, pauses in the game's menus, and keeps the HUD sharp.
- **60 fps** on an iPhone 18 Pro while the phone is cool.
- **MetalFX upscaling** in place of the game's own upscaler, which cost the phone 5–10 ms a frame.
- **Wide view.** The game fills the iPhone's screen at its own shape, with nothing stretched.
- **A launcher** with the frame limit, frame generation, Wide view, the Ocarina microphone, the Performance HUD and a Render Scale slider on its main screen, and every other setting under All Settings. The iPhone only shows the settings that help a phone.
- **A Mac app** with the same launcher, for Apple silicon Macs.
- **Play the ocarina with your microphone,** on iPhone and Mac. Hum or whistle the notes and the game hears them, like playing the ocarina for real. Turn on **Ocarina Mic** on the launcher's main screen (off by default); the system asks for the microphone once.
- **Amiibo**: pick one from an in-game list, scan a real figure with the iPhone's NFC reader, or tap one through Shortcuts in LiveContainer.
- **Mods** (iPhone): the launcher's Mods button imports a .zip or a folder, finds its `romfs` folder wherever it is, and lists each mod with a switch, an order (the higher one wins a shared file) and swipe to delete. Mods load at Play. 7z and RAR files need unpacking first. See [Mods](docs/playing.md#mods).
- **Touch controls**, and any controller iOS supports.
- **No long freezes when a new shader appears**: a new pipeline gets at most 50 ms of a frame, and is built in the background after that.
- **Steady after area changes**: unused render targets are freed a few at a time, and texture uploads go in batches of at most 48 MB, so memory stays under 5 GB without spikes.
- **Texture Memory Saver**: the finest two detail levels of large textures are left out (All Settings → Performance), on by default on iPhone.
- **Cutscenes in time with their sound** at 30 fps.

## Requirements

- **To build:** an Apple silicon Mac with macOS 26.6 or later, [Xcode](https://developer.apple.com/download/all/?q=Xcode%2027.2) 27.2 with its iOS platform, [Homebrew](https://brew.sh) and Python 3.12 or newer. About 100 GB of free disk for the first build (the game's files, both shader sets and their compile cache).
- **The game:** your own dump of The Legend of Zelda: Ocarina of Time for Nintendo Switch 2, base game plus update v131072.
- **iPhone:** iOS 26 or later. Tested on an **iPhone 18 Pro (12 GB)**. The aim of L7 is the **iPhone 15 Pro and newer**: with the Texture Memory Saver the game stays under 5 GB, which an 8 GB phone can hold, but the 15 Pro and 16 Pro are still untested. On those, start with Render Scale 0.5 or lower.
- **Storage on the phone:** keep at least 15 GB free. The game stops itself under 5 GB free.

## Build

**1. Install the tools** (once), in Terminal:

```
xcodebuild -downloadComponent MetalToolchain
git clone -b L https://github.com/cheemu21/kid-with-sword-remake.git && cd kid-with-sword-remake
brew install xcodegen zstd glslang
python3 -m pip install lz4 "capstone>=5,<6" fonttools nsz zbic "backports.zstd; python_version < '3.14'"
```

The shaders are built with Xcode 27.2's Metal compiler: select it first with `sudo xcode-select -s /Applications/Xcode.app`.

**2. Put your game in a folder**, as a dump (no `prod.keys` needed):

```
~/Games/OcarinaOfTime/
  base/exefs/            main, main.npdm, sdk, rtld
  base/romfs/
  updates/131072/exefs/
  updates/131072/romfs/  the patched RomFS
```

**3. Save the build settings** below as `env.txt`, then **build**:

```
python3 scripts/build_ipa_from_nsp.py ~/Games/OcarinaOfTime --romfs separate --env-file env.txt
```

The app gets the port's icon (`dm/games/0400486024DEC000/icon.png`), as a dump folder has none of its own. To use another picture, add `--icon <image>` (any JPEG or PNG).

The IPA appears in the game's folder. For a direct install with iLoader, add `--pso-archive native` to let Metal open the pipeline archive directly from the app bundle. For LiveContainer, keep the default wrapped archive. The first build compiles about 43,000 shaders and takes one to two hours; building again reuses them and takes minutes.

### Build settings

Save these lines as `env.txt`:

```
DM_UPSCALER=metalfx
DM_FPS_HOLD=off
DM_THERMAL_CAP=0
DM_QOS_MAP=1
DM_QOS_EDGES=45,59
DM_NVN_GPUPROF=every:600
DM_BOOTPROF=1
DM_GUEST_FILE=1
DM_NVN_TEX_MIP_LEVELS=2
DM_FRAMEGEN_SCALE=0.5
DM_NVN_PASS_SPLIT=0
DM_NVN_ANISO_MAX=4
```

Since L9.2: frame generation at 0.5 of the screen, no pass splits, and texture filtering at most 4x, for less GPU work a frame.

## Install and play

1. Install the IPA with LiveContainer (or AltStore, Sideloadly). Turn on **Increased Memory Limit** if your tool offers it.
2. With `--romfs separate`, copy the game files to the phone once with the command the build prints.
3. **First start:** the phone builds its shader cache once, which can take 30–60 minutes. Keep it plugged in on the preparing screen. The second start tidies the cache for a few minutes; after that, starts take about 3 seconds.
4. Your log is `log.txt` in the game's Documents folder: send it with any report.

Controls, saves and settings: [Playing](docs/playing.md).

## Mac app

The same game as a double-clickable Mac app, for Apple silicon Macs. It uses the same game folder and the same launcher as the iPhone: the Render Scale slider, Frame Limit, Frame Generation, Wide view, Ocarina Mic, the Performance HUD and Display Mode (window or full screen) are on its main screen, and every setting is under **All Settings**, including the Mac-only ones.

Build it after step 1 of [Build](#build):

```
python3 scripts/build_ipa_from_nsp.py ~/Games/OcarinaOfTime --platform mac-app --env-file env.txt -o ~/Desktop/"Kid with Sword Remake.app"
```

The Mac build compiles its own shaders and makes the pipelines for your Mac's GPU, so the first build takes a while. It does not need Xcode's iOS platform. On the same disk as the build, the app's game files are APFS clones and take almost no extra space.

- **Your own background picture:** set `DM_LAUNCHER_BG=<image>` (and `DM_LAUNCHER_TITLE=<title>` for the title) when you build, or pick one later under All Settings → **Look** → **Choose a File…**.
- **Keyboard:** Return plays, ⌘, opens All Settings, Esc closes it.
- **Show this window at launch:** turn it off to go straight into the game; hold Option while opening the app to see the launcher again.
- The app is signed ad-hoc, so it opens on the Mac that built it. Copied to another Mac, macOS may block it: allow it under System Settings → Privacy & Security → **Open Anyway**.

## Best settings

| Setting | Value |
|---|---|
| Render Scale | **0.5** (the default with Frame Generation on); **0.25 (Ultra Potato Mode 🥔)** if an older phone struggles |
| Frame Limit | **30 with Frame Generation**, or **60** while the phone is cool |
| Texture Memory Saver | **On** (the default on iPhone) |
| Wide view | Your choice: about 18 % more pixels to draw |
| Performance HUD | Off unless you are measuring |

The iPhone launcher already hides the settings that would make it slower, and uses MetalFX for the game's upscaler. On the Mac, keep **Game's Upscaler** on MetalFX, **Upscaling** on Standard and **Dynamic Resolution** off.

Start with a cool phone: when iOS reports the phone as hot, it halves the CPU's clock and frames drop.

## Known issues

- **After a couple of minutes, sooner on a phone that is already warm, iOS can cut the CPU to about 1.5 GHz** even at the "fair" heat level. Frames then drop: at that clock the engine's draw work still takes about 21–23 ms a frame (L10.3). Start from a cool phone. Bigger cuts to the per-draw work are the next target.
- Area loads can still pause for about 0.2–0.4 s while the game's data comes back from storage.
- **The first start of L10 is slow** (see Latest).
- **With a mod on, the first 20–25 seconds ignore input** on purpose, so a modded Link always shows.
- iPhone 15 Pro and 16 / 16 Pro (8 GB) are still untested by us: they start at Render Scale 0.5, and iOS leaves them less room than a 12 GB phone.
- If the picture ever stops for 5 seconds, a watchdog writes the game's threads to `log.txt`: send that log.

## Credits

- **Amiibo and NFC** by **Tizzle2x**.
- **nxnative** by **seedds**, and the current nxnative main these builds start from.
- **ChiefSZ13**: the game's profile and bring-up.
- **vladbondarenko97**: Wide view, first as nxnative PR #1460.
- **Puca**: the movie player's pictures per frame (nxnative PR #2456).
- **AmateurWizrd**: mesh stage memory (nxnative PR #2308).
- **dpadr**: no more write-fault loops on pages the game writes all the time (nxnative PR #3180, in L8).
- **seedds and the nxnative contributors** of the upstream fixes in L8 (PRs #1696, #2714, #2720, #2868, #2870, #3060, #3065).
- **seedds and the nxnative contributors** of the two engine updates in L9 and L10, among them **Alexander Gurov** (the per-draw caches and lighter command handling, nxnative PR #3344, with seedds), **Alexander Theißen** (frame pacing on 120 Hz screens and the present path), **babybert** (the prewarm-row and pipeline guard, #3462), **AlphaGolalala** (sparse texture mips), **dationguyen** (Joy-Con pairs) and **dpadr** (the memory census).
- **Xipzer**: guest thread wakes (nxnative PR #1466).
- **Pedro Nascimento (lunks)**, **Oliver Ames**, **nanotchec**, **Adrian Smith**, **Romen Adama Caetano Ramírez**, **Travis (travislikestocode)**, **David Lepe**, **uncraftablexd**, **mmkzer0**, **Nimesh Ambepitiya**, **MetaIX**, **TheGoldfish11**, **David Padron-Harris**, **zatteogit**, **tut**, **bettterlabs**, the author of the oot2 branch, and a contributor who signed only as "contributor".

What each made: [docs/games/kid-with-sword-remake.md](https://github.com/cheemu21/kid-with-sword-remake/blob/kid-with-sword-remake/docs/games/kid-with-sword-remake.md#credits).

## Acknowledgements

This project is built on other people's work ([licenses](dm/third_party/README.md)):

- **[nxnative](https://github.com/seedds/nxnative)** (MIT): the engine this port runs on.
- **[d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile)** (MIT) developed this native-execution approach, for Diablo II: Resurrected; nxnative started from its generic parts.
- **Ryujinx** (MIT): its shader translator turns the game's shaders into SPIR-V, and its emulation of the system is a reference.
- **[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere)**: its kernel, mesosphère, is the reference for Horizon's synchronization.
- **[LibHac](https://github.com/Thealexbarney/LibHac)**: reading game packages.
- **[SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)** and **[glslang](https://github.com/KhronosGroup/glslang)**: shaders to Metal.
- **[MacNativeGames](https://github.com/ly05010419/MacNativeGames)** (MIT): 8-bit index widening, in-pass clears and the visibility-counter lowering.
- **Apple's [MetalFX](https://developer.apple.com/documentation/metalfx)**: the spatial scaler and the frame interpolator behind frame generation.
- **[Hookshot](https://github.com/NotRexed/Hookshot)** by NotRexed: the idea of frame generation for Ocarina of Time. No code was taken (Hookshot is GPL-3.0).

## License

MIT ([LICENSE](LICENSE)). Third-party code keeps its own license ([dm/third_party](dm/third_party/README.md)).
