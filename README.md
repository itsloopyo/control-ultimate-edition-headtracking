# Control: Ultimate Edition Head Tracking

![Control: Ultimate Edition running with this mod](https://raw.githubusercontent.com/itsloopyo/control-ultimate-edition-headtracking/main/assets/readme-clip.gif)

An unofficial head tracking mod for Control: Ultimate Edition that moves the camera with your head while your mouse or controller keeps aiming, driven by OpenTrack over UDP, with no VR headset required.

> [!IMPORTANT]
> **I’ve moved all my modding to [HeadStart](https://github.com/itsloopyo/headstart).**
>
> Got a webcam? You’re ready to look around corners and lean into turns. Install HeadStart once, turn on **Auto head tracking**, and launch your games as usual. HeadStart kicks in whenever you switch to a supported game.
>
> It’s free on Windows and Linux, works with OpenTrack too, and even lets you play some games in stereoscopic 3D or VR. [Get HeadStart and see which games are supported](https://github.com/itsloopyo/headstart#supported-games).

## Features

- **Decoupled look and aim** - head movement steers the camera; aim stays on your mouse or controller
- **6DOF positional tracking** - lean and peek by moving your head, horizon-locked so leaning forward travels along the ground
- **Works with any OpenTrack compatible tracker** - free options available for PC, iOS and Android

## Requirements

- [Control: Ultimate Edition on Steam](https://store.steampowered.com/app/870780/) (app `870780`). The standard edition is untested and may need a different game-detection entry.
- A tracking source: [OpenTrack](https://github.com/opentrack/opentrack) with its UDP output, or a phone app that sends OpenTrack UDP pose data to port 4242.
- Windows 10 or 11, 64-bit.

## Installation

### Standalone Installer

1. Download the latest `ControlHeadTracking-v<version>-installer.zip` from the [Releases](https://github.com/itsloopyo/control-ultimate-edition-headtracking/releases) page.
2. Extract the ZIP anywhere.
3. Double-click `install.cmd`. It auto-detects your Steam install, installs the Ultimate ASI Loader if it is not already present, and deploys `ControlHeadTracking.asi` next to `Control_DX12.exe`.
4. Configure OpenTrack (or your phone app) to send UDP to `127.0.0.1:4242`.
5. Launch the game.

If the installer cannot find your game, point it at the install folder explicitly with either an environment variable or a positional argument:

```powershell
# Environment variable override
$env:CONTROL_PATH = "D:\Games\Control"; .\install.cmd

# Or pass the path directly
.\install.cmd "D:\Games\Control"
```

### Manual Installation

If you prefer to place files by hand:

1. Install the Ultimate ASI Loader yourself by copying its DLL (renamed to `winmm.dll`) next to `Control_DX12.exe`.
2. Download `ControlHeadTracking-v<version>-nexus.zip` and extract `ControlHeadTracking.asi` into the same directory as `Control_DX12.exe`.

The Nexus ZIP does not bundle the ASI loader; you manage that yourself.

## Setting Up OpenTrack

The mod listens for OpenTrack pose data on UDP port `4242`, on every network
interface. One datagram is six little-endian 64-bit floats in the order
`x, y, z, yaw, pitch, roll`: position in centimetres, rotation in degrees, 48
bytes in total. Anything that sends that to that port drives the view.
OpenTrack's **UDP over network** output sends exactly this, and the steps below
set it up.

1. Install [OpenTrack](https://github.com/opentrack/opentrack/releases).
2. Pick a tracker under **Input**, using the notes below.
3. Set **Output** to **UDP over network**, host `127.0.0.1`, port `4242`.
4. Press **Start**. Tracking and the game can start in either order.

### Webcam

OpenTrack ships a `neuralnet tracker` input that reads a plain webcam. Select it
under **Input**, pick your camera in its settings, and use the output settings
above. How well it tracks depends on your camera and your lighting, so try it
before buying anything.

### Phone

A phone app can reach the mod directly, with no OpenTrack on the PC, if it sends
the datagram described above. Point it at this PC's IP address (run `ipconfig`
to find it) on port `4242`. Not every phone tracker speaks this protocol, so
check yours for an OpenTrack or UDP output option first. [Headcam](https://headcam.app)
sends it, and I wrote it so decent tracking is free for anyone who already owns
a phone.

Sending direct works when the app filters its own signal on the device. The
mod's smoothing is sized to take the edge off a clean signal rather than to
rescue a noisy one, so a raw feed sent direct will jitter. If it does, point the
app at OpenTrack's **UDP over network** *input* on some other port, say 5252,
and let OpenTrack's filters and curves clean it up before its output forwards to
`127.0.0.1:4242`.

Anything arriving from outside `127.0.0.0/8` counts as a remote connection and
is smoothed with `RemoteSmoothing` rather than `LocalSmoothing`. That includes a
tracker on this very PC that sends to the machine's own LAN address, because the
mod reads the source address and not the machine.

### Headset or other hardware

If your device has an OpenTrack input driver, select it under **Input** and use
the same output settings. OpenTrack's own **Input** list is the authority on
what it can read; the mod only ever sees what OpenTrack sends.

### Centring

Centring belongs to your tracker. The mod subtracts no centre of its own: it
applies the pose it receives exactly as it arrives, so a stream of zeros holds
the view where the game itself puts it. Press the centre control in your tracker
(OpenTrack's **Center** bind, or the CENTER button in Headcam) and the tracker
zeroes its own output, which leaves the view centred with the mod doing nothing.

That is why there is no centre hotkey here and nothing to re-centre in game. Two
centres in series would drift apart, because each side re-centres at moments the
other cannot see, and you would end up pressing twice to centre once. If the
view sits off to one side, centre it in the tracker.

## Controls

Two equivalent binding sets - use whichever your keyboard has:

| Action              | Nav-cluster | Chord           |
|---------------------|-------------|-----------------|
| Toggle tracking     | `End`       | `Ctrl+Shift+Y`  |
| Cycle tracking mode | `Page Up`   | `Ctrl+Shift+G`  |
| Toggle yaw mode     | `Page Down` | `Ctrl+Shift+H`  |

`Page Up` / `Ctrl+Shift+G` cycles tracking mode:

1. Normal head-tracked gameplay.
2. Positional tracking disabled, rotational tracking enabled.
3. Rotational tracking disabled, positional tracking enabled.
4. Back to normal.

The tracking mode and the yaw mode are saved to `CameraUnlock.ini` when you
change them, and the game starts in them next time. `End` turns head tracking
on or off for this session only; `EnableOnStartup` says whether it is on when
the game starts. Every key is set in `[Hotkeys]` and can be changed or removed.

## Configuration

<!-- cameraunlock:config -->
The mod reads its settings from `CameraUnlock.ini` in the game folder, and creates the file when it starts and finds none. Edit it with any text editor.

A setting set to `default` takes its value from `Defaults.ini`, which every head tracking mod that keeps its settings in `CameraUnlock.ini` reads. Head tracking mods that keep their settings in another file do not read it. Writing a value in place of `default` changes that setting for this game only. When the mod saves a setting that a hotkey changed in game, it writes the new value in place of `default`, so that setting no longer follows `Defaults.ini` in this game until you set it to `default` again.

`Defaults.ini` is `%AppData%\CameraUnlock\Defaults.ini` on Windows; `$XDG_CONFIG_HOME/CameraUnlock/Defaults.ini` on Linux, or `~/.config/CameraUnlock/Defaults.ini` where `XDG_CONFIG_HOME` is not set, under Wine and Proton too; and `~/Library/Application Support/CameraUnlock/Defaults.ini` on macOS. The mod's log, where it writes one, names the file it read.

When the mod starts and finds no `Defaults.ini`, it creates one holding the built-in values, unless Windows runs the game as a packaged app. The mod never changes `Defaults.ini` after that. Edit it with any text editor.

The built-in value of each setting set to `default` below:

- `UdpPort=4242`
- `EnableOnStartup=true`
- `WorldSpaceYaw=true`
- `RotationEnabled=true`
- `LocalSmoothing=0.0`
- `RemoteSmoothing=0.15`
- `PositionEnabled=true`
- `PositionLimitX=0.3`
- `PositionLimitY=0.2`
- `PositionLimitYDown=0.2`
- `PositionLimitZ=0.4`
- `PositionLimitZBack=0.1`
- `ToggleKey=End, Ctrl+Shift+Y`
- `CycleTrackingModeKey=PageUp, Ctrl+Shift+G`
- `YawModeKey=PageDown, Ctrl+Shift+H`

With every setting at its default, the file reads:

```ini
; Control: Ultimate Edition head tracking settings.
; Comments start with ; and go on their own line. Text after a value is part of the value.
; Hotkeys are key names such as End, PageUp or Ctrl+Shift+Y. Separate several with commas; leave empty for none.
; A setting set to default takes its value from Defaults.ini, which every head tracking mod
; that keeps its settings in CameraUnlock.ini reads: %AppData%\CameraUnlock\Defaults.ini on
; Windows, $XDG_CONFIG_HOME/CameraUnlock/Defaults.ini (normally ~/.config/CameraUnlock) on
; Linux, under Wine and Proton too, and ~/Library/Application Support/CameraUnlock/Defaults.ini
; on macOS. The log names the file it read. Write a value instead of default to change that
; setting for this game only.

[CameraUnlock]
; Written by the mod. Leave this section in place.
ConfigFormat=1

[Network]
; UDP port the mod receives tracker data on (OpenTrack protocol).
UdpPort=default

[General]
; true: head tracking is on when the game starts. ToggleKey turns it on and off.
EnableOnStartup=default
; true: yaw turns around the world's up axis. false: around the camera's own up axis.
WorldSpaceYaw=default
; true: turning your head turns the view.
; Tracking mode at startup, with PositionEnabled. The mode hotkey changes both.
RotationEnabled=default

[Smoothing]
; Smoothing when the tracker runs on this PC. 0 is the least, 1 the most.
LocalSmoothing=default
; Smoothing when the tracker is another device on the network, such as a phone.
; 0 is the least, 1 the most.
RemoteSmoothing=default

[Position]
; true: moving your head moves the view.
; Tracking mode at startup, with RotationEnabled. The mode hotkey changes both.
PositionEnabled=default
; How far, in metres, leaning left or right can move the view.
PositionLimitX=default
; How far, in metres, raising your head can move the view.
PositionLimitY=default
; How far, in metres, lowering your head can move the view.
PositionLimitYDown=default
; How far, in metres, leaning forward can move the view.
PositionLimitZ=default
; How far, in metres, leaning back can move the view.
PositionLimitZBack=default

[Hotkeys]
; Turns head tracking on and off.
ToggleKey=default
; Changes the tracking mode: rotation and position, rotation only, position only.
CycleTrackingModeKey=default
; Switches yaw between the world's up axis and the camera's own (WorldSpaceYaw).
YawModeKey=default

[Camera]
; Field of view. Control has its own FOV Scale slider under Options > Graphics,
; but the game clamps that slider to 0.75-1.25. This is the same multiplier,
; written past the clamp and applied again every frame. 0 leaves Control's own
; slider in charge. Otherwise 0.5 to 2.0: from Control's default 70 degrees
; horizontal, 1.25 gives 82, 1.5 gives 93 and 2.0 gives 109. Cutscenes keep their
; own framing.
FovScale=0.0
```
<!-- /cameraunlock:config -->

## Troubleshooting

**Mod not loading.**
- Confirm `winmm.dll` and `ControlHeadTracking.asi` both sit next to `Control_DX12.exe`.
- Check `HeadTracking.log` in the same directory for startup diagnostics. It is rewritten from scratch on every launch; the previous launch is kept as `HeadTracking.prev.log`, which is the one to send if the game crashed and you have relaunched since.
- Look for `Build profile ... matched` in the log. If it instead says the EXE is
  newer or older than any known build, the game has been patched and the mod has
  deliberately stayed dormant; check the releases page for an update.

**No tracking response.**
- Confirm OpenTrack is outputting UDP to `127.0.0.1:4242`.
- Check the game holds the port: `Get-Process -Id (Get-NetUDPEndpoint -LocalPort 4242).OwningProcess` in PowerShell should name `Control_DX12` (or `Control_DX11`).
- Tracking may be disabled. Press `End` (or `Ctrl+Shift+Y`) and watch `HeadTracking.log` for the `Head tracking ENABLED` line.
- Head tracking only drives the camera during gameplay. It is off on the title
  screen, in the main menu, while a level loads, during cutscenes and in the
  pause menu.

**Jittery or unstable tracking.**
- Raise the smoothing value your tracker actually uses in the `[Smoothing]` section of `CameraUnlock.ini` toward `0.30` or higher: `LocalSmoothing` if it sends to `127.0.0.1`, `RemoteSmoothing` otherwise. Only loopback counts as local, so OpenTrack running on this PC but pointed at your LAN address gets `RemoteSmoothing`. The log records which of the two is in effect once tracking is running.
- Wireless and webcam trackers are noisier; a little extra smoothing helps.

**Wrong rotation axis or inverted view.**
- The directions Control needs are applied inside the mod. If one axis still
  runs the wrong way, invert it in your tracker.
- If yaw feels wrong at extreme up/down angles, toggle yaw mode with `Page Down` (or `Ctrl+Shift+H`).

## Updating

Download the new release and run `install.cmd` again. Your `CameraUnlock.ini`
is preserved.

## Uninstalling

Run `uninstall.cmd`. This removes the mod DLL and leaves your
`CameraUnlock.ini` and any `HeadTracking.ini` from an earlier version alone. The Ultimate ASI Loader (`winmm.dll`) is removed only
if the installer put it there (tracked via `.headtracking-state.json`). Use
`uninstall.cmd /force` to remove it anyway.

## Building from Source

Requires Visual Studio 2022 with the C++ workload, CMake 3.20 or newer, and
[pixi](https://pixi.sh) for task orchestration.

```powershell
git clone --recursive https://github.com/itsloopyo/control-ultimate-edition-headtracking
cd control-ultimate-edition-headtracking
pixi run build
```

Output: `bin/Release/ControlHeadTracking.asi`.

## Community & Support

- Discord: [Loop's Head Tracking Hangout](https://discord.com/invite/dxyZdyFNT9) - setup help, bug reports, and new-release announcements
- [Headcam](https://headcam.app) - free app that turns your iPhone or Android phone into the head tracker

## License

MIT License - see [LICENSE](LICENSE) for details. Third-party components bundled
or linked into the mod keep their own licenses, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credits

- **Remedy Entertainment** and **505 Games** for Control.
- **ThirteenAG** for the [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (MIT).
- **TsudaKageyu** for [MinHook](https://github.com/TsudaKageyu/minhook) (BSD-2-Clause).
- The [OpenTrack](https://github.com/opentrack/opentrack) contributors for the UDP wire format (ISC).
- [CameraUnlock Core](https://github.com/itsloopyo/cameraunlock-core) (MIT) for the shared head tracking pipeline.

## Disclaimer

This mod is not affiliated with, endorsed by, or supported by Remedy
Entertainment or 505 Games. Use at your own risk.
