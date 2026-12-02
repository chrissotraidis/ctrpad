# Building CTRPad

[Back to the README](../README.md)

Players can build CTRPad with PadMint as described in the [README](../README.md#get-ctrpad). These are the manual builds.

## Install status

| Target | Current status | Best path today |
|---|---|---|
| iPhone, iPad and Apple Silicon Mac | **Build your own with PadMint** | [PadMint](https://github.com/chrissotraidis/padmint/releases/latest) builds CTRPad on your Apple Silicon Mac, or the iPhone and iPad app through [GitHub Cloud Build](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed) without one, from this repository's latest release. Releases publish no app. |
| iOS Simulator | **Available for development** | Build the Simulator preset and use the guarded installer. Simulator is not physical-device proof. |
| Windows and Linux | **Supported by the native codebase** | Use the desktop scripts or CMake presets. Apple platforms are CTRPad's primary focus. |
| App Store / TestFlight | **Not announced** | No official listing, public TestFlight, or paid build exists. |

The current Apple builds have been launched and played on Apple Silicon macOS,
an iPad Pro, and an iPhone 14. The screenshots below are iPad captures.
Physical controller compatibility still depends on the controller model and
operating system, and the full controller hardware matrix remains open.

## Build from source

Compilation and retail-free self-tests do not require game data. To play,
every target requires your own NTSC-U, single-track raw MODE2/2352 Crash Team
Racing BIN; cooked 2048-byte ISOs omit required XA/STR sectors.

See [source maintenance and exact dependency pins](source-maintenance/README.md)
for the retained upstream base, comparison/update procedure and source archives.
See [diagnostics](DIAGNOSTICS.md) for logs and crash-report instructions.

### Requirements

- a clone of this repository;
- CMake 3.20 or newer;
- Ninja for the Apple presets;
- Xcode and its command-line tools for Apple builds; and
- for gameplay, your own compatible NTSC-U retail disc image.

On macOS, install the build tools with Homebrew:

```sh
brew install cmake ninja
git clone https://github.com/chrissotraidis/ctrpad.git
cd ctrpad
```

### Apple Silicon Mac

```sh
cmake --preset macos-arm64-app
cmake --build --preset macos-arm64-app
ctest --preset macos-arm64-app
open build-macos-arm64-app/CTRPad.app
```

CTRPad opens a native file picker on first launch. Choose your BIN once; the
app validates it, remembers its external location, and keeps saves and logs in
Application Support. For packaged builds, Gatekeeper behavior, disc changes,
and optional Developer ID notarization, read
[Install CTRPad on macOS](INSTALL-MACOS.md).

### iPhone or iPad

The same device build supports both iPhone and iPad:

```sh
cmake --preset ios-device-arm64
cmake --build --preset ios-device-arm64
./package-ios.sh
```

The resulting IPA under `dist/` is deliberately unsigned. It contains no
maintainer certificate, provisioning profile, game data, or save data. Sign it
with your own Apple ID using a compatible sideloading tool, or supply your own
Apple development identity and profile to `package-ios.sh` for direct device
installation.

The complete signing commands, profile requirements, AltStore Classic path,
in-place update procedure, and device-verification workflow are in
[Build, sign, and sideload CTRPad](INSTALL-IOS.md). Deleting the app also
deletes its private imported disc and saves unless your sideloading tool backs
them up; update-install instead whenever possible.

### iPhone or iPad Simulator

```sh
cmake --preset ios-simulator-arm64
cmake --build --preset ios-simulator-arm64

./tools/install-ios-simulator.sh \
  --device YOUR_BOOTED_SIMULATOR_UDID \
  --launch
```

Boot exactly one iPhone or iPad Simulator before running the installer. The
helper signs an isolated Simulator copy and verifies that the installed
executable matches the product just built.

### Windows and Linux

Windows MSVC and MinGW scripts plus the Linux build remain available for the
desktop native port. See [Desktop builds](#desktop-builds) below.

## Retail-free and reproducible

The build never reads or packages your retail disc. Game data enters only on
first launch through Files/macOS selection, or through an explicit ignored
development path.

```mermaid
flowchart LR
    A["CTRPad source"] --> B["Native Apple build"]
    B --> C["Retail-free app or unsigned IPA"]
    D["Your compatible retail BIN"] --> E["Local file selection"]
    C --> F["CTRPad runtime"]
    E --> F
    F --> G["Private saves and logs"]
```

Create a corresponding-source archive from a clean committed checkout with:

```sh
./package-source.sh
```

The source, macOS, and iOS packagers reject disc images, extracted game data,
saves, runtime containers, provisioning profiles, keys, and unrelated binary
packages. Each Apple build records its full source commit, and the packaging
workflow verifies that identity before producing an artifact.

## Desktop builds

### Windows with MSVC

Install Visual Studio 2022 or Build Tools 2022 with **Desktop development with
C++**, a current Windows SDK, and CMake. Then run:

```bat
build-msvc.bat
```

### Windows with MinGW

Install MSYS2 i686 GCC, CMake, and Make, then run:

```bat
build.bat
```

### Linux

On Debian or Ubuntu:

```sh
sudo apt install gcc-multilib libx11-dev libxext-dev libgl1-mesa-dev \
  libasound2-dev libudev-dev libdbus-1-dev
chmod +x build.sh
./build.sh
```

SDL3 is vendored and linked statically.

## Project map

| Path | Purpose |
|---|---|
| [`main.c`](../main.c) | Process entry point and native platform boundary |
| [`platform/`](../platform/) | Audio, input, storage, disc, rendering, lifecycle, and PSX facade glue |
| [`game/`](../game/) | CTR-ModSDK-derived game source used by the native build |
| [`include/`](../include/) | Native and game-facing declarations |
| [`externals/SDL/`](../externals/SDL/) | Vendored SDL3 source |
| [`platform/apple/`](../platform/apple/) | macOS/iOS integration, property lists, touch UI, and asset catalog |
| [`docs/INSTALL-MACOS.md`](INSTALL-MACOS.md) | macOS build, install, controls, and packaging guide |
| [`docs/INSTALL-IOS.md`](INSTALL-IOS.md) | iOS/iPadOS build, signing, sideload, and device guide |
| [`docs/ANDROID-FEASIBILITY.md`](ANDROID-FEASIBILITY.md) | Source-backed Android scope, estimates, risks, phases, and acceptance gates |
| [`docs/history/`](history/) | Complete Apple-port campaign history |
| [`docs/parity/`](parity/) | Timestamped implementation and validation evidence |
| [`package-ios.sh`](../package-ios.sh) | Retail-free unsigned or user-signed IPA creation |
| [`package-macos.sh`](../package-macos.sh) | Retail-free ad-hoc or notarized macOS ZIP creation |
| [`package-source.sh`](../package-source.sh) | Deterministic corresponding-source archive |
| [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Contribution and validation expectations |
| [`RIGHTS_AND_LICENSES.md`](../RIGHTS_AND_LICENSES.md) | Source, third-party, game-data, and trademark boundaries |

Generated build trees, packages, game data, saves, credentials, and local
reference material must not be committed.
