# Marooned for PortMaster (Unity, arm64)

Porting **Marooned** (Fastfly, `com.fastfly.marooned` v2.7) to Linux handhelds via PortMaster, using the runtime
[portmaster-unity](https://github.com/wild1walker/portmaster-unity) (`ua_host64`): Unity's Android player runs
directly on the device.

> **There are no game files in this repo.** You must provide your own valid APK.

## Game info

| | |
|---|---|
| Package | `com.fastfly.marooned`, version 2.7 (code 83) |
| Engine | Unity 2022.3.62f2c1, IL2CPP |
| ABI | arm64-v8a |
| Tested on | Anbernic RG35XXH, muOS Jacaranda |

Test results: game loads, sound is normal, controls work. This port is still an early draft, and other devices have not been tested.

## Installation

1. Copy `Marooned.sh` and the `marooned/` folder to the ports folder on the handheld, just like other PortMaster ports.
2. Place the complete Marooned APK (which still contains `assets/bin/Data/data.unity3d`) in `marooned/gamedata/`.
3. Connect to Wi-Fi (see the *Internet* section), then run **Marooned** from the Ports menu.

When first launched, the launcher extracts `lib/arm64-v8a/*.so` from the APK and saves the APK as `base.apk`.
The initial load time can take about 20 seconds. Logs are located in `marooned/log.txt`.

## Controls

This game is made for touchscreens, so there are two modes. Select switches between them.

- Cursor mode (initial): Left stick / d-pad moves the cursor, A taps, B taps. Used for menus and touching objects in the world.
- Gamepad mode: The pad transforms into a finger on the screen (see `UA_TOUCHMAP` in `port.env`).
- Left stick: walking joystick.
- Right stick: stone throwing crosshair (drag to aim, release to throw).
- L1: top-left tool icon. Y: bottom-center bag. A: tap on character position.
These three buttons are guessed from the HUD position, so change the coordinates if they have different functions.
- Exit: Select + Start.

Coordinate format: `name@x/y` where x and y are screen fractions from 0 to 1. Joysticks use `name@x/y/range`.
The button names follow the Android buttons after the launcher swap in muOS (a = down, b = right, x = left, y = up).

## Internet

Marooned counts the number of times it's opened without a network and requests a connection after a certain threshold. The original runtime,
`portmaster-unity`, always reports "no network," so the game always requests the internet. This port uses
`ua-net.diff`, which makes the runtime report the network **according to the real state**:

- Real internet connection present (Wi-Fi connected): reported online.
- No: still reported offline.

Nothing is faked, and the count in the save game remains unchanged. Connect to Wi-Fi before opening the game. To force offline status, enter `export UA_NET=off` in `marooned/port.env`.

### A "Need the internet!" popup appears.

![Need the internet popup](docs/need-internet.png)

If this screen appears, it means the game isn't detecting an internet connection. The *Connected* button in the popup won't open Wi-Fi settings, so pressing it won't help. What to do:

1. Exit the game (Select + Start).
2. Turn on Wi-Fi in muOS and make sure you're connected to a network that actually has internet.
3. Open the game again from the Ports menu.

If the popup still appears even though Wi-Fi is connected, make sure `UA_NET=off` is disabled in `marooned/port.env` and use `ua_host64` built with `ua-net.diff`. With the default `ua_host64` upstream, this popup will always appear.

## Configuration

Edit `marooned/port.env`. Important settings: `UA_POINTER*` (cursor mode), `UA_TOUCHMAP` (gamepad mode map),
`PKD_SHOTS=1` (automatic screenshots to the port folder, useful for compiling control maps), `UA_NET`.

## Building `ua_host64`

This repo does not contain runtime sources. `ua_host64` is built with GitHub Actions (arm64 runner) from the upstream [portmaster-unity](https://github.com/wild1walker/portmaster-unity) plus two patches from this repo:

1. In the **Actions** tab, select **Build patched ua_host (arm64)**, then **Run workflow**. Fill in `upstream_ref` with the upstream commit hash that matches the patch (default is `main`, but may fail to stick if the upstream has changed).

2. The workflow applies `ua-patch.diff` (the ad SDK stub and JNI catch-all) and then `ua-net.diff` (the actual network state).
3. Download the `ua_host64` artifact and place it in `marooned/`.

## Known issues

- Ads, in-game purchases, and Google Play Games are not working (no Google services on the device). `NullReferenceException` errors from billing logs are not malicious.
- Certain consent screens or ad SDKs have not been fully tested.
- RAM usage is approximately 440 MB on a 1 GB device.
- Game data separated from the APK (`data.unity3d` detached) has not been tested. Use the full APK.

## Credits and license

- Runtime: [portmaster-unity](https://github.com/wild1walker/portmaster-unity) along with its third-party components. The license text is in `marooned/licenses/`.

- Marooned is owned by Fastfly. This repo is not affiliated with them and does not include any game assets or code.