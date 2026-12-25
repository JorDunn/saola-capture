# Changelog

This file lists every change to this project.

This file follows the Keep a Changelog format at keepachangelog.com.
This project follows Semantic Versioning at semver.org.

## [Unreleased]

## [0.1.0-dev.2](https://github.com/JorDunn/skuggsja/compare/v0.1.0-dev.1...v0.1.0-dev.2) - 2026-12-25

### Changed

- [**breaking**] rename the app to skuggsja, with midgard-capture as an alias

  the program and the package are now skuggsja, and old
  names are not read. Quit the old daemon, install the new package, and
  change saola-capture to skuggsja in your niri key bindings and
  spawn-at-startup line. SAOLA_CAPTURE_FFMPEG_LOGLEVEL is now
  MIDGARD_CAPTURE_FFMPEG_LOGLEVEL. The window title starts with Midgard
  Capture, and the tray item ID is io.nodetwo.Midgard.Capture. Settings,
  history and saved files stay where they are.

### Fixed

- *(package)* turn off LTO so the Arch package links

## [0.1.0-dev.1](https://github.com/JorDunn/saola-capture/compare/saola-capture-v0.1.0-dev...saola-capture-v0.1.0-dev.1) - 2026-12-25

### Changed

- *(dbus)* [**breaking**] use the Midgard names on D-Bus
