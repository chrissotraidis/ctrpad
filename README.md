# CTRPad

<p align="center">
  <img src="platform/apple/Assets.xcassets/AppIcon.appiconset/appicon-1024.png" width="128" height="128" alt="CTRPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 15+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="macOS 11+" src="https://img.shields.io/badge/macOS-11%2B-0A84FF?logo=apple">
  <img alt="Native OpenGL and GLES renderer" src="https://img.shields.io/badge/renderer-OpenGL%20%2F%20GLES%203-5E5CE6">
  <img alt="Native decompiled game code" src="https://img.shields.io/badge/game%20code-native%20decompilation-FF9F0A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build CTRPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://github.com/chrissotraidis/ctrpad/actions/workflows/apple-packages.yml"><img alt="Apple package builds" src="https://github.com/chrissotraidis/ctrpad/actions/workflows/apple-packages.yml/badge.svg"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Crash Team Racing, rebuilt as a native app for Apple Silicon Mac, iPhone and iPad.**
CTRPad brings native ARM64 rendering, touch controls, controller support,
Files-based setup and 1× to 4× internal resolution to Crash Team Racing. It runs
the decompiled game code directly, so it needs no emulator and no PlayStation
BIOS. Supply your own compatible NTSC-U disc image.

CTRPad is built from [CTR Native](https://github.com/CTR-tools/ctr-native), the
native Windows and Linux port, and the [CTR-ModSDK](https://github.com/CTR-tools/CTR-ModSDK)
decompilation it is based on. Portions of the native platform layer and PsyQ
facade derive from [PsyCross](https://github.com/OpenDriver2/PsyCross), and
[SDL3](https://github.com/libsdl-org/SDL) supplies multimedia and controller
support. CTRPad provides the Apple app: ARM64 conversion, OpenGL and GLES
rendering, touch controls, storage, lifecycle and packaging. The
[build history](docs/history/README.md) explains how the port was made.

> [!IMPORTANT]
> This repository does **not** contain Crash Team Racing, a disc image,
> extracted retail assets, saves, Apple signing credentials or other playable
> game data. You must provide your own legally acquired compatible NTSC-U
> retail disc image. Read the [rights and licensing boundary](RIGHTS_AND_LICENSES.md)
> before redistributing the project or a build.

> [!NOTE]
> The port was developed with AI-assisted engineering through Codex under
> maintainer direction. The committed journal is the auditable record: failed
> experiments are preserved, and build, Simulator, installed process, and
> physical play evidence are not treated as interchangeable.

## Get CTRPad

CTRPad releases publish no app. The game code is compiled from the CTR-ModSDK
decompilation, so every app is a personal build. PadMint builds it on your Apple
Silicon Mac, or on GitHub's hosted Mac for iPhone and iPad. The installed app
asks for your own disc image, and the build does not need it.

**No Mac?** Build the iPhone and iPad app from Windows, Linux or any computer
with a web browser using
[PadMint's GitHub Cloud Build guide](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).
Keep your built app private.

To build on your own Mac, you need:

- a Mac with Apple Silicon (M1 or newer).
- [Xcode](https://apps.apple.com/app/xcode/id497799835), opened once, with its
  iOS platform added if you want the iPhone and iPad app.
- CMake and Ninja: `brew install cmake ninja`.
- your own compatible Crash Team Racing disc image (below).

Then:

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose **CTRPad**, then **iPhone or iPad** or **This Mac**, and select
   **Make my copy**. PadMint downloads this repository's latest release, builds
   the app and saves it in your Downloads folder: an unsigned IPA for iPhone and
   iPad, or a ZIP of `CTRPad.app` for the Mac.
3. **iPhone or iPad:** sign and install the IPA with your own Apple ID using a
   sideloading tool such as AltStore Classic, then choose your BIN through
   Files in the app.
4. **Mac:** open the ZIP, move `CTRPad.app` to Applications, open it and choose
   your BIN when it asks.

The same IPA supports iOS and iPadOS 15 or newer. Earlier releases with
prebuilt downloads are retired.

**Updating:** install over the existing app with the same bundle identity,
Apple ID and signing tool to keep your imported disc and saves. Deleting the
app also deletes its imported disc and saves.

**Disc image:** CTRPad accepts the North American NTSC-U retail disc identified
as `SCUS_944.26`, stored as a **single-track raw MODE2/2352 BIN whose data
track starts at byte zero**. When a dumping tool creates a BIN/CUE pair, select
the `.bin` data track. Cooked 2048-byte ISOs, CUE files, CHD or compressed
archives, other regions and incomplete images are rejected. See the
[player guide](docs/PLAYER_GUIDE.md#required-crash-team-racing-disc-image).

First launch, touch controls, the Options menu, Mac keyboard controls and
controllers are in the [player guide](docs/PLAYER_GUIDE.md). Installation
details are in [iOS install](docs/INSTALL-IOS.md) and
[macOS install](docs/INSTALL-MACOS.md).

## Current status

**CTRPad 0.2.5 is the current release.** With a controller on pad 1, the race
controls now hide while **Auto-hide with controller** is on, and **Options →
Show Touch Controls** brings them back with the controller still connected.
CTRPad also leaves an external display or TV to iPadOS. A physical TV and a
physical controller on an iPad have not been checked with 0.2.5 yet.

The Apple builds have been launched and played on Apple Silicon macOS, an iPad
Pro and an iPhone 14. Rendering, Files import with disc validation, 1× to 4×
resolution, touch controls with layout editing and Gas lock, controller
mapping, private memory-card saves, lifecycle handling and audio all work.

Still open:

- The full controller hardware matrix. Compatibility depends on the controller
  model and operating system.
- Local multiplayer is not advertised as complete. The split-screen, battle and
  multiplayer end-state paths have not had a complete acceptance run, and on
  iPhone and iPad connected input sources compose into player one.
- No App Store, TestFlight or paid build exists.

Windows and Linux builds come from the native codebase, and the iOS Simulator is
available for development. See [what works](docs/parity/README.md#what-works),
the [parity ledger](docs/parity/README.md) and the [roadmap](docs/ROADMAP.md).

## Frequently asked questions

<details>
<summary><strong>Does this repository include Crash Team Racing?</strong></summary>

No. Supply your own legally acquired compatible NTSC-U retail disc image. Do
not request or attach game downloads, extracted assets or saves in issues.

</details>

<details>
<summary><strong>Is CTRPad an emulator?</strong></summary>

No. CTRPad compiles decompiled C game code and a native host platform layer for
the target operating system. It still uses your original retail disc data at
runtime.

</details>

<details>
<summary><strong>Can I download an IPA or macOS ZIP?</strong></summary>

No. Releases publish only the recipe PadMint follows, because the app contains
game code compiled from the decompilation. Build your own copy with PadMint. See
[Get CTRPad](#get-ctrpad). Please don't share built apps in issues or chats.

</details>

<details>
<summary><strong>Can I move, resize, fade or hide the touch controls?</strong></summary>

Yes. Open **Options** for visibility, handedness, size and opacity. Open
**Edit touch layout** to move and resize individual controls.

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes at the software layer. CTRPad retains SDL's native controller path and a
full PlayStation-shaped mapping alongside touch and keyboard input. Physical
pairing, latency, reconnect and rumble behavior depend on the controller and
OS, so the hardware matrix is still being expanded.

</details>

<details>
<summary><strong>Does local multiplayer work?</strong></summary>

Do not rely on it yet. Desktop multi-controller transport exists, but a full
split-screen and battle acceptance run has not been completed. iPhone and iPad
currently compose connected input sources into player one.

</details>

<details>
<summary><strong>Is the Simulator result proof that it works on my iPhone or iPad?</strong></summary>

No. Simulator is useful for builds, UI behavior, persistence and automated
input checks. It does not prove physical touch ergonomics, haptics, Bluetooth,
performance, thermals or device signing.

</details>

## Report a problem

On iPhone or iPad, use **Options → Export diagnostic logs → Save to Files**
after a problem. See the [diagnostics instructions](docs/DIAGNOSTICS.md) for
logs and crash reports. [Open an issue](https://github.com/chrissotraidis/ctrpad/issues)
with the target platform, source commit or version, reproduction steps and the
relevant CTRPad log excerpt.

Never attach or request game data, disc images, extracted assets, saves or
signing material.

## Build and contribute

Compilation and retail-free self-tests do not require game data. On an Apple
Silicon Mac:

```sh
brew install cmake ninja
cmake --preset macos-arm64-app
cmake --build --preset macos-arm64-app
ctest --preset macos-arm64-app
```

The iPhone and iPad, Simulator, Windows and Linux builds and the
corresponding-source archive are covered in the build instructions.

[Build instructions](docs/BUILDING.md) · [Contributing](CONTRIBUTING.md) ·
[Source maintenance](docs/source-maintenance/README.md) ·
[Build history](docs/history/README.md) · [Android feasibility](docs/ANDROID-FEASIBILITY.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news, or
[open an issue](https://github.com/chrissotraidis/ctrpad/issues) with your
device, its OS version and the steps that led to the problem.

## License

CTRPad source is licensed under the [GNU General Public License v3](LICENSE).
Each third-party component retains its own license and copyright. See
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and
[RIGHTS_AND_LICENSES.md](RIGHTS_AND_LICENSES.md).

## Legal

CTRPad is an unofficial community project and is not affiliated with or
endorsed by Sony, PlayStation, Naughty Dog, Activision, CTR Native, or the
CTR-ModSDK maintainers. Crash Team Racing and related names, characters,
imagery, and marks belong to their respective owners.
