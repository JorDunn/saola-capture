# Skuggsja

Skuggsja makes screenshots and video of the screen. Skuggsja runs on the niri compositor, in the Midgard desktop environment.

The program and the package are called `skuggsja`. The package also installs `midgard-capture`, an alias for the program. Use the alias when another app starts this one: it stays the same if the program gets a new name.

Up to version 0.1.0-dev.1 this project was called `saola-capture`. See "Moving from saola-capture" below.

## What this tool does

- Skuggsja makes an image of the full screen, one region, or one window.
- Skuggsja records video of the screen.
- The edit tool can crop an image, draw lines, add text, and hide private content.
- Skuggsja keeps a list of saved images and video files.
- Skuggsja can get the color of one point on screen.
- You can select the image format, the video format, and the audio device.

## Install

### Arch Linux package

This gets the PKGBUILD file of the latest release and builds the package.

```sh
mkdir -p ~/builds/skuggsja && cd ~/builds/skuggsja
curl -fLO https://github.com/JorDunn/skuggsja/releases/latest/download/PKGBUILD
makepkg -si
```

Release tags are `v<version>`, such as `v0.1.0-dev.2`. A package version cannot contain a hyphen, so pacman shows that release as `0.1.0dev.2`. Use a release after 0.1.0-dev.1. The PKGBUILD files of the two releases before the rename do not build, because their package version contains a hyphen.

### Build from source code

These tools are needed: Rust 1.70 or later, ffmpeg, libwayland-dev, libxkbcommon-dev, libpipewire-0.3-dev, and clang.

```sh
cargo build --release
```

The program is then `target/release/skuggsja`. `cargo install --path .` puts it in `~/.cargo/bin`. Only the Arch package makes the alias. To make it yourself, run `ln -s skuggsja ~/.cargo/bin/midgard-capture`.

### Moving from saola-capture

Skuggsja does not read the old names, and it does not move or remove anything. Do these steps by hand, once.

1. Stop the old daemon: choose "Quit daemon" in its tray menu. If the old daemon keeps running, it answers the new commands too, because the D-Bus name is the same.

2. Replace the old program.
   - **Arch package:** build and install the new package with `makepkg -si`. When pacman says that `skuggsja` and `saola-capture` are in conflict and asks to remove the old one, answer yes. The default answer is no, and it cancels the install.
   - **cargo install:** run `cargo uninstall saola-capture`, then install again.
   - **A program in a checkout:** build again. The old `target/debug/saola-capture` or `target/release/saola-capture` stays there and still runs the old code, so delete it.

3. Edit `~/.config/niri/config.kdl`. Change `saola-capture` to `skuggsja` in each key binding that starts it, and in the `spawn-at-startup` line. A binding with a full path, such as `~/Developer/saola-capture/target/debug/saola-capture`, needs the new program name at the end. The folder changes only if you rename the folder.

4. Change `SAOLA_CAPTURE_FFMPEG_LOGLEVEL` to `MIDGARD_CAPTURE_FFMPEG_LOGLEVEL` where you set it.

5. Change the name in your own scripts. The window title now starts with "Midgard Capture", not "Saola Capture", so change a niri window rule that matches on the title. The tray item's ID is now `io.nodetwo.Midgard.Capture`, not `saola-capture`.

6. Start the new daemon with `skuggsja daemon`, or log in again.

These stay the same: `~/.config/saola/capture.toml` and its settings, `$SAOLA_CONFIG_DIR`, the capture history in `~/.local/share/saola/capture`, your saved files, the D-Bus names, and the layer-shell namespaces (`saola-capture`, `saola-capture-overlay` and `saola-capture-countdown`).

## Configure

Make a file at `~/.config/saola/capture.toml`.

Each item below has a default value. A bad value prints a message. Skuggsja then uses the default value.

`save-dir` is the save folder for images. Default: the Captures folder.

```toml
save-dir = "~/Pictures/Screenshots"
```

`image-format` is the image format, webp or png. Default: webp.

```toml
image-format = "webp"
```

`webp-quality` is a number from 1 to 100. PNG has no quality number; PNG is always lossless. Default: 90.

```toml
webp-quality = 90
```

`png-also` is true or false. True saves a PNG copy along with the main format. Default: false.

```toml
png-also = false
```

`video-preset` is the video codec: hevc, av1, or h264. Default: hevc.

```toml
video-preset = "hevc"
```

hevc and av1 save Matroska; h264 saves MP4, ready for fast web playback. hevc and h264 use hardware encoding; av1 uses hardware encoding when ready, else software.

`vaapi-device` names the render device for hardware encoding. Default: Skuggsja finds one on its own.

```toml
vaapi-device = "/dev/dri/renderD128"
```

`audio` names the audio device to use. Default: none.

none records no audio; mic records the input device; system records the output device; both records both, mixed into one track.

```toml
audio = "none"
```

`audio-mic-source` names the input device. Default: Skuggsja finds one on its own.

```toml
audio-mic-source = "alsa_input.example-mic"
```

`audio-system-source` names the output device. Default: Skuggsja finds one on its own.

```toml
audio-system-source = "alsa_output.example-speakers.monitor"
```

`audio-offset` is a time shift for audio, in seconds. A positive number delays the audio. Range: −5 to 5. Default: 0.13.

```toml
audio-offset = 0.13
```

`cursor` is true or false. True shows the pointer in images and video. Default: true.

```toml
cursor = true
```

`delay` is a wait time before capture, in seconds. Default: 0.

```toml
delay = 0
```

`toasts` is true or false. True shows notices after capture. Default: true.

```toml
toasts = true
```

`copy` is true or false. True copies images to the clipboard. Default: true.

```toml
copy = true
```

## Command line

### Make an image

Skuggsja makes an image of the full screen.

```sh
skuggsja shot --fullscreen
```

Skuggsja shows a box on screen. Drag the box, then press Enter to keep it, or Escape to cancel.

```sh
skuggsja shot --region
```

This uses an exact position and size.

```sh
skuggsja shot --region --geometry 640x480+100+100
```

This is for the active window.

```sh
skuggsja shot --window
```

Skuggsja makes an image of one window, named by its window ID.

```sh
skuggsja shot --window --window-id 42
```

Skuggsja waits, then makes an image. This example waits 3 seconds.

```sh
skuggsja shot --fullscreen --delay 3
```

This example makes an image with the daemon off.

```sh
skuggsja shot --fullscreen --no-daemon --format=webp --output=/tmp
```

### Record video

This records video.

```sh
skuggsja record start
```

This command stops an active video capture.

```sh
skuggsja record stop
```

This toggles video capture on or off.

```sh
skuggsja record toggle
```

Skuggsja shows a box on screen for the region to record.

```sh
skuggsja record start --region
```

This uses an exact position and size.

```sh
skuggsja record start --region --geometry 640x480+100+100
```

This records one window, by ID.

```sh
skuggsja record start --window --window-id 42
```

This example records with system audio.

```sh
skuggsja record start --audio system
```

This turns audio off.

```sh
skuggsja record start --audio none
```

This example records for 5 seconds, then saves nothing.

```sh
skuggsja record start --dry-run
```

### Get a color

Press the screen to select a point. Skuggsja puts the color on the clipboard.

```sh
skuggsja pick-color
```

### Show the app window

This command shows the main window.

```sh
skuggsja window
```

This command shows the edit tool for one image.

```sh
skuggsja window edit ~/Pictures/Captures/Screenshot.webp
```

### Run the daemon

This starts the background service.

```sh
skuggsja daemon
```

## Configure niri

Add Skuggsja to niri.

### Install ffmpeg

ffmpeg is necessary. Run this command:

```sh
sudo pacman -S ffmpeg
```

### Add key combinations

Edit `~/.config/niri/config.kdl`. Add these three lines to the `binds` section:

```kdl
Print hotkey-overlay-title="Screenshot (full screen)" { spawn "skuggsja" "shot" "--fullscreen"; }
Mod+Shift+S hotkey-overlay-title="Screenshot (region)" { spawn "skuggsja" "shot" "--region"; }
Mod+Shift+R hotkey-overlay-title="Record (toggle)" { spawn "skuggsja" "record" "toggle"; }
```

### Run the daemon at boot

Put this line by itself, not in binds.

```kdl
spawn-at-startup "skuggsja" "daemon"
```

## Facts to know

- The region box is for one screen only. You cannot select a region across two screens.
- Skuggsja reads Wayland and PipeWire on its own. Skuggsja does not use the desktop portal protocol.
- Notices show in a card for 5 seconds, then fade. A future project component will handle notices later.
- The edit tool has no video support. To edit a recorded video, export it to a GIF or an animated WebP from the history screen. Or, use a different program.

## How Skuggsja runs

Skuggsja runs as two programs.

- The daemon handles image capture, video capture, on-screen elements (the region box, notices), the tray menu, and D-Bus messages. The daemon uses the iced library.
- The app window shows the main screen, the edit tool, and the history screen. The app window is its own program. It starts when a command opens it.

Each command (`shot`, `record`, `pick-color`, and more) sends a D-Bus message to the daemon. A command starts the daemon if it is not active.

Skuggsja saves images to disk. Skuggsja puts them on the clipboard if `copy` is true. Skuggsja sends a message when a capture is done.

## Work on the code

This builds Skuggsja.

```sh
cargo build
```

This runs the lint tool. A warning becomes an error.

```sh
cargo clippy --all-targets -- -D warnings
```

This runs the tests.

```sh
cargo test
```

This runs the daemon.

```sh
cargo run -- daemon
```

This makes a screenshot.

```sh
cargo run -- shot --fullscreen
```

## License

This project has two licenses: MIT and Apache 2.0. You can pick MIT or Apache 2.0.
See LICENSE-MIT and LICENSE-APACHE for the full text of each license.

This project uses niri-ipc. niri-ipc has the GPLv3 license.
The built program combines every dependency into one binary. That binary follows the GPLv3 terms too.
