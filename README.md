# Game Unlocker 144 — 144 FPS preset build

A modded build of [Game Unlocker](https://github.com/yadavnikhil03/GameUnlocker) (Zygisk) that ships the **iQOO 15 (V2505A)** spoof profile proven to unlock the **144 FPS** option in **Valorant Mobile CN** (`com.tencent.tmgp.codev`).

## What this build changes vs upstream

- Adds profiles: `IQOO15_V2505A` (iQOO 15), `IQOO13_V2408A` (iQOO 13), `IQOO_NEO11_V2520A` (iQOO Neo 11), `ONEPLUS_15_PLK110` (OnePlus 15), `REDMAGIC_11_PRO_NX809J` (RedMagic 11 Pro).
- Pre-routes `com.tencent.tmgp.codev` (Valorant Mobile CN) to `IQOO15_V2505A` (`profiles/valorant_144_preset.json`).
- Enables GPU name spoof for `com.tencent.tmgp.codev` (Adreno 840).
- Default config (`common/config.json`) already contains the preset — flash and reboot.
- Native `GpuHook` patch: the GL renderer hook removes itself ~2.5 s after the game's first startup GPU query (`GpuHook(vanta-gl-uh2)`), so the 144 option stays unlocked without the hook staying attached for the whole session.

## Install it

Requirements: Android 8+, rooted with **Magisk 24+**, **KernelSU** or **APatch**, and a Zygisk provider (Magisk built-in Zygisk, Zygisk Next, ReZygisk, or NeoZygisk).

1. Download `GameUnlocker_v2.3.0-beta.5.zip` from [Releases](https://github.com/itstedxd/GameUnlocker-144FPS/releases).
2. Install it as a module in Magisk / KernelSU / APatch.
3. Reboot.
4. Open the module WebUI (Magisk: **Action** button; KSU/APatch: module page) → check **Games** → `Valorant Mobile CN` should show the phone **iQOO 15**.
5. Force-close Valorant, launch it, open graphics settings → pick the 144 FPS option.

## Manual setup (any country client)

Open the WebUI → **Phones** → `iQOO 15 (V2505A)` (auto-added from the shared list via `profiles/` or `cloud_profiles.json`) → **Games** → pick your Valorant package (`com.riotgames.valormobile` for global, `com.tencent.tmgp.codev` for CN) → select **iQOO 15** → turn on **Graphics name** → Save → force-close the game and relaunch.

Raw profile for importing elsewhere: [`profiles/iqoo15_v2505a.json`](profiles/iqoo15_v2505a.json) · preset bundle: [`profiles/valorant_144_preset.json`](profiles/valorant_144_preset.json).

## Verify it worked

```bash
adb logcat -d | grep -iE 'GameUnlocker|GpuHook'
```

Expected lines:

```
GameUnlocker: Spoofer: applied spoof — model=V2505A board=canoe
GameUnlocker: GpuHook(vanta-gl-uh2): vendor='Qualcomm' renderer='Adreno (TM) 840' ...
```

(Then the game's own config decides whether it shows the 144 option — check Settings → Graphics → Frame rate.)

## Notes / risks

- Works on any rooted arm64 device with Zygisk; only the spoof values are iQOO 15. Other profiles are selectable per game in the WebUI.
- Changing device identity can break a game's rules — use an account you can afford to lose.
- This is a community fork of the MIT-licensed Game Unlocker by yadavnikhil03; full credit and license remain with upstream (see `LICENSE`, `THIRD_PARTY_NOTICES.md`).

---

<div align="center">

<img src="banner.png" alt="Game Unlocker" width="720">

**Unlock the frame rate and graphics options that games keep for flagship phones.**

[![Release](https://img.shields.io/github/v/release/yadavnikhil03/GameUnlocker?include_prereleases&label=release&color=1f86dc)](https://github.com/yadavnikhil03/GameUnlocker/releases) [![Downloads](https://img.shields.io/github/downloads/yadavnikhil03/GameUnlocker/total?color=1f86dc)](https://github.com/yadavnikhil03/GameUnlocker/releases) [![Android 8+](https://img.shields.io/badge/Android-8%2B-1f86dc)](#what-you-need) [![License: MIT](https://img.shields.io/github/license/yadavnikhil03/GameUnlocker?color=1f86dc)](LICENSE)

[Download](https://github.com/yadavnikhil03/GameUnlocker/releases) · [Install](#install) · [Supported games](#supported-games) · [Something not working?](#something-not-working) · [Changelog](changelog.md)

</div>

Many games look at your phone's model to decide which settings you get. Game Unlocker is a root module that shows a game a different phone, such as a Galaxy S24 Ultra, so it can offer you the higher options. You choose the phone for each game, and every other app keeps seeing your real one.

![The WebUI: your games, choosing a phone for a game, the list of phones, and the dark theme](docs/webui.png)

## Why use it

- **Set up in a few taps.** Tap a game, swipe to a phone, save. There are no package names to type.
- **Over 70 games are ready to go.** You can add any other app you have installed.
- **Lower resolution for weak phones.** A game can draw at 85%, 70% or 50% of your screen's resolution, which gives a slow graphics chip much less to do (Android 12+).
- **Only your games are touched.** System apps are always skipped, and you can list banking or payment apps to leave alone.
- **Nothing stays behind by default.** The module changes what the game sees, then unloads before the game starts.
- **Performance mode while you play.** On phones that support it, the GPU and CPU react faster while a game is open and go back to normal afterwards.

> [!NOTE]
> A different phone shows you more options, it does not make yours faster. If a game stutters, lower its **Resolution**. The game's developer has the final say, so some settings can stay locked.

## What you need

- **Android:** 8 or newer, on a phone or an x86_64 emulator.
- **Root:** [Magisk](https://github.com/topjohnwu/Magisk) 24+, [KernelSU](https://github.com/tiann/KernelSU), or [APatch](https://github.com/bmax121/APatch).
- **Zygisk:** [ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext), [ReZygisk](https://github.com/PerformanC/ReZygisk), or [NeoZygisk](https://github.com/JingMatrix/NeoZygisk). Magisk's built-in Zygisk also works.

## Install

1. Make sure Zygisk is on.
2. Download the newest `GameUnlocker_v….zip` from [Releases](https://github.com/yadavnikhil03/GameUnlocker/releases).
3. Install it as a module in Magisk, KernelSU, or APatch, then restart your phone.

Updates show up in your root manager, and your games and phones are kept.

## Set up a game

1. Open the WebUI:
   - **KernelSU, APatch, or MMRL:** open the module's page.
   - **Magisk:** tap **Action** on the module. It opens in [KSU WebUI](https://github.com/KOWX712/KsuWebUIStandalone) if you have it, or in your browser for five minutes.
2. Tap a game and swipe to the phone it should see.
3. Save, close the game fully, and open it again.

**Resolution** is safe to try, because Android itself does the scaling. Leave **Graphics name** and **Processor name** off unless a setting stays locked. They have to stay in the game's memory, so anti-cheat can notice them.

## Supported games

These are set up from the start. Regional versions of some games are included too.

| Phone the game sees | Games |
| --- | --- |
| **Samsung S24 Ultra** | BGMI, PUBG Mobile, Mobile Legends, Wild Rift, Valorant Mobile, Honor of Kings, Arena of Valor, EA Sports FC Mobile |
| **RedMagic 9 Pro** | Call of Duty: Mobile, Warzone Mobile, Delta Force, Arena Breakout, Wuthering Waves, Brawl Stars, Diablo Immortal, Asphalt 8, Asphalt Legends, CarX Highway Racing, Shadow Fight 3 |
| **Pixel 9 Pro** | Free Fire, Free Fire MAX, Genshin Impact, Honkai: Star Rail, Zenless Zone Zero, Black Desert Mobile |
| **Xiaomi 11T Pro** | Clash of Clans, Tower of Fantasy |

You can also pick the Samsung S25 Ultra, or add your own phone on the **Phones** page.

## Something not working?

<details>
<summary><b>The game still shows the old options</b></summary>

Close the game fully and open it again. If nothing changes, check that Zygisk is on and that the game isn't under **Settings → Apps to leave alone**, then try another phone.
</details>

<details>
<summary><b>The game crashes</b></summary>

Turn off **Graphics name** and **Processor name** for it and try again. If it still crashes, go to **Settings → Log → Save** and attach the file to an [issue](https://github.com/yadavnikhil03/GameUnlocker/issues).
</details>

<details>
<summary><b>My phone doesn't start after installing</b></summary>

Connect it to a computer with USB debugging on and run this while it starts. It removes **all** Magisk modules and restarts the phone:

```bash
adb wait-for-device shell magisk --remove-modules
```

You can also delete `/data/adb/modules/Game-Unlocker` from a recovery that can open `/data`.
</details>

<details>
<summary><b>Can my game account get banned?</b></summary>

There is always a risk. Changing what a game sees can break its rules, and no module can promise that it won't be noticed. Don't use it on an account you can't afford to lose.
</details>

When you [report a problem](https://github.com/yadavnikhil03/GameUnlocker/issues), include your phone, Android version, root manager, the game, and the saved log.

## How it works

<details>
<summary>For developers and the curious</summary>

- **Device identity:** the Zygisk library updates `android.os.Build` and edits a private copy of the matching `ro.*` properties inside the game's process. Values that Android uses to find graphics drivers (`ro.hardware`, `ro.board.platform`, `ro.product.board`) stay real, and so does the API level.
- **Graphics name (optional):** hooks the GLES and Vulkan calls that report the GPU. The name only changes within the same family, for example Adreno to Adreno, because a mismatch can crash games.
- **Processor name (optional):** gives the game its own copy of `/proc/cpuinfo` with a different `Hardware` line. Nothing is mounted system-wide.
- **Performance mode:** a root daemon, `gu_controller`, follows the game's process and, only while it is in use, raises the lowest GPU speed (Adreno, MediaTek, Exynos, Tensor, Unisoc) and lets the CPU governor react sooner. It saves the original values first and restores them afterwards, even if it was stopped in between.
- **Resolution:** `cmd game`, the game service of Android 12 and newer, scales the picture. The setting is applied again after a restart and undone when the module is removed.
- **WebUI:** plain JavaScript modules with no build step. In a browser it runs on a local server that only your phone can reach.

Everything is stored in `/data/adb/modules/Game-Unlocker/config.json`.
</details>

## Build it yourself

You need Android NDK `r27c`, CMake 3.22 or newer, Ninja, `jq`, `curl`, `zip`, Node.js, and ShellCheck.

```bash
export ANDROID_NDK=/path/to/android-ndk-r27c
bash .github/scripts/check.sh     # scripts, WebUI, config, and version numbers
bash .github/scripts/package.sh   # builds the ZIP into build/
```

## Credits

[COPG](https://github.com/AlirezaParsi/COPG) for ideas on spoofing and the daemon, [Magisk](https://github.com/topjohnwu/Magisk) for the Zygisk API, [ByteHook](https://github.com/bytedance/bhook) for native hooks, [nlohmann/json](https://github.com/nlohmann/json) and [jq](https://github.com/jqlang/jq) for JSON, and [Archivo](https://github.com/Omnibus-Type/Archivo) for the WebUI's font.

Released under the [MIT License](LICENSE). Other licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
