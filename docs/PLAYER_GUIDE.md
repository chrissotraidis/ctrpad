# CTRPad player guide

[Back to the README](../README.md) · [iOS install](INSTALL-IOS.md) · [macOS install](INSTALL-MACOS.md)

![CTRPad running Crash Cove on iPad with the touch controller](readme/ctrpad-crash-cove-gameplay.png)

## Features

- Native ARM64 application bundles for Apple Silicon macOS, iPhone, and iPad.
- Native OpenGL on macOS and GLES 3 through SDL/UIKit on iOS and iPadOS.
- Files-based disc selection with validation and non-destructive replacement.
- Touch-anywhere horizontal analog steering, editable controls, visible Gas lock, handedness,
  size, and 10%–100% opacity controls.
- 1×, 2×, 3×, and 4× internal geometry resolution across macOS, iPhone, and
  iPad, with 4× as the Apple Silicon Mac default.
- Consistent SDL game-controller input across Apple platforms, plus
  racing-first, remappable keyboard controls on macOS.
- Private memory-card saves, rotating logs, and update installs that preserve
  the application data container.
- A committed engineering journal and parity ledger explaining how the port
  was built, including failed and rejected approaches.

## Required Crash Team Racing disc image

CTRPad accepts the North American NTSC-U retail disc identified as
`SCUS_944.26`, stored as a **single-track raw MODE2/2352 BIN whose data track
starts at byte zero**. When a dumping tool creates a BIN/CUE pair, select the
`.bin` data track in CTRPad, not the `.cue` file.

CTRPad rejects cooked 2048-byte ISOs, CUE files, CHD or compressed archives,
other regions, and incomplete images. Those formats do not provide the exact
raw XA audio and STR video sectors required by the game. CTRPad validates the
image before replacing a working import. A PlayStation BIOS is not required.

## First launch on Apple platforms

CTRPad never downloads or bundles game data.

On iPhone or iPad:

1. Launch CTRPad and select **Choose CTR disc image**.
2. Pick your own compatible raw NTSC-U BIN through Files.
3. Wait while CTRPad stages, validates, and imports the image.
4. The game starts in the same app process after a valid import.

The imported image is stored privately under
`Documents/CTRPad/assets/ctr-u.bin`. Invalid or cancelled replacements preserve
the previous verified import. Open **Options → Change disc…** to select another
image.

On macOS, launch `CTRPad.app` and choose the BIN in the native first-launch
panel. The app remembers the external file path without copying game data into
the bundle. Run `CTRPad --choose-disc` when you deliberately want to select a
different image.

### macOS keyboard controls

The default macOS layout is designed to be playable without consulting the
original PlayStation bindings:

| Action | Default keys |
|---|---|
| Steer and navigate | `W` `A` `S` `D` or arrow keys |
| Accelerate / confirm | Either Shift key |
| Brake / reverse | `E` (alternate: `X`) |
| Use item | Space (alternate: `V`) |
| Camera / back | Escape (alternate: `Z`) |
| Drift / boost | `Q` or `R` |
| Start / pause | Return (alternate: `P`) |
| Select | Tab |

Click the **•••** button at the top right of the macOS game window to open the
native **Display**, **Keyboard**, and **Controller** tabs. The Keyboard tab
remaps primary and alternate keys or restores these defaults. Keyboard
preferences are host-side aliases: changing them does not modify the retail
game's controls.

## Native resolution and Options

Open **Options** during play on any Apple target to select 1×, 2×, 3×, or 4×
internal resolution. Higher values render game geometry at a larger internal
framebuffer size, which improves polygon edges while retaining the original
PS1 textures and logical VRAM effects. Higher scales use more GPU power; 1× is
the compatibility baseline. Apple Silicon Mac builds default to 4× and apply
changes immediately. iPhone and iPad keep their existing mobile defaults.

Options also contains:

- on-screen control visibility;
- left- or right-side steering;
- global control size;
- a continuous 10%–100% opacity slider;
- the touch-layout editor and reset action; and
- safe disc reselection.

CTRPad preserves the original 4:3 presentation. It does not stretch the image
to fill a widescreen display.

## Touch controls

CTRPad provides separate safe-area-aware landscape defaults for iPhone and
iPad. Touch anywhere in the lower steering-side half to place a horizontal
analog steering slider under your thumb. Only left/right travel affects racing
precision. Short vertical swipes publish D-pad menu directions, and the slider
disappears on release.

| Touch control | PlayStation input | Typical use |
|---|---|---|
| Horizontal steer | Left analog stick X | Continuous steering |
| Vertical steering gesture | D-pad up/down | Menu navigation |
| **Gas ✕** | Cross | Accelerate and confirm |
| **Brake □** | Square | Brake, reverse, and menu action |
| **Item ○** | Circle | Use item and menu action |
| **View △** | Triangle | Camera, skip, and menu action |
| **Boost Tap** | L1 | Tap in the red zone while Drift is active |
| **Drift Toggle** | R1 | Tap to begin a drift; tap again to release |
| **Start / Pause** | Start | Start, advance, pause, or resume |
| **Select** | Select | Retail Select input |

For a drift boost, steer past half lock, tap **Drift Toggle**, then tap
**Boost Tap** when the meter reaches the red zone. Keep steering and tap Boost
up to three times. Lifting the steering thumb releases Drift automatically.

Turn **Classic controls** on in Options to restore the circular analog stick
and physically held L/R Drift controls. Standard and Classic layouts are stored
independently so switching modes does not overwrite either customized layout.

### Customize the layout

1. Open **Options**.
2. Choose **Edit touch layout**.
3. Drag any gameplay control to reposition it.
4. Select a control and use **−** or **+** to resize it from 70% to 150%.
5. Choose **Done**, or **Reset** to restore the device and steering-side
   defaults.

Phone/tablet and left/right-steering profiles persist independently. Options
remains reachable when the gameplay overlay is hidden.

### Gas lock

Hold **Gas ✕** for two seconds to lock acceleration. A ring fills around the
button while it charges; the label changes to **Auto Gas** with visual and
haptic confirmation when locked. Tap it once to release. All held inputs are
released when controls are hidden or rebuilt, the editor opens, gameplay ends,
or the app moves to the background.

## Controllers and local multiplayer

CTRPad includes SDL's native game-controller path with both sticks, D-pad,
face buttons, L1/L2/R1/R2, Start, Select/Back, hot-plug handling, and rumble
when the controller and operating system support it. Touch can remain enabled
beside a controller or be hidden from Options.

The controller mapping is shared by the macOS, iOS, and iPadOS builds. A
standard controller's south/east/west/north buttons map to Cross/Circle/Square/
Triangle, its shoulders and triggers map to L1/R1/L2/R2, and its D-pad, sticks,
Start, and Back/Select retain their corresponding PlayStation inputs.

The software input path and virtual-controller integration tests cover
standardized buttons, axes, slot ownership, hot-plug, and rumble. A particular
Bluetooth, USB, MFi, Xbox, PlayStation, or Nintendo controller still requires
model-specific physical testing.

**Local multiplayer is not currently advertised as complete.** Desktop input
supports four controller slots and a PlayStation multitap-shaped bus, but the
current split-screen, battle, and multiplayer end-state paths have not had a
complete acceptance run. On iPhone and iPad, touch, keyboard, and connected
gamepads intentionally compose into player one instead of creating additional
players.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="readme/ctrpad-title-screen.png" alt="CTRPad title screen on iPad"></td>
    <td width="50%"><img src="readme/ctrpad-character-select.png" alt="CTRPad character selection on iPad"></td>
  </tr>
  <tr>
    <td align="center"><strong>Native startup</strong><br>The complete retail presentation runs inside the iPad app.</td>
    <td align="center"><strong>Menus and characters</strong><br>Models, textures, audio, UI, and touch input stay in one process.</td>
  </tr>
  <tr>
    <td width="50%"><img src="readme/ctrpad-polar-pass-grid.png" alt="Polar Pass starting grid in CTRPad on iPad"></td>
    <td width="50%"><img src="readme/ctrpad-polar-pass-gameplay.png" alt="Polar Pass race in CTRPad on iPad"></td>
  </tr>
  <tr>
    <td align="center"><strong>Full race presentation</strong><br>Karts, effects, track scenes, and the editable overlay render together.</td>
    <td align="center"><strong>Touch-first play</strong><br>Analog steering and every required PlayStation control remain reachable.</td>
  </tr>
</table>

All five captures in this guide were supplied from an iPad running CTRPad with a
locally provided retail image. The disc image, extracted assets, and saves used
for these captures are not part of this repository or its packages.
