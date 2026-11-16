[![GitHub release](https://img.shields.io/github/v/release/bocan/bocan-music?color=4BC51D)](https://github.com/bocan/bocan-music/releases)
![macOS 15+](https://img.shields.io/badge/macOS-15%2B-blue)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/bocan/bocan-music/blob/main/LICENSE)

**The music player macOS deserves.** No Electron. No Catalyst. No subscription. No cloud. Just your music, played beautifully.

Bòcan is a native Swift 6 music player for macOS 15 (Sequoia) and later, built around owning and enjoying your own library. It plays local files, podcasts, internet radio, Subsonic-family servers and Jellyfin servers through one gapless audio engine.

![Bòcan demo](https://raw.githubusercontent.com/bocan/bocan-music/main/assets/demo.gif)

## Install

Download the DMG from [bocan.app/download](https://bocan.app/download) or the [GitHub Releases](https://github.com/bocan/bocan-music/releases) page, or use Homebrew:

```bash
brew tap bocan/bocan
brew install bocan
```

Sparkle keeps the app current after that. New here? Start with [[Getting Started|Getting-Started]].

## Features

- [[Feature List|Features]]: everything Bòcan does, divided into seven topic pages, plus what it deliberately does not do.

## User Guide

- [[Installation]]: install, verify the download, update, and uninstall.
- [[Phone Sync|Phone-Sync]]: pair an Android phone and sync your library over Wi-Fi.
- [[Troubleshooting]]: logs, data locations, and answers to frequent problems.

## In-App Help

The same eight pages as the in-app help (**Help → Bòcan Music Help**), in the same order. The Podcasts and Internet Radio pages here have more detail than the app.

- [[Getting Started|Getting-Started]]: your first ten minutes.
- [[Podcasts]]: subscribe, download, chapters, transcripts, and per-show settings.
- [[Internet Radio|Internet-Radio]]: add stations and station lists, and see stream details.
- [[Subsonic Servers|Subsonic-Servers]]: Subsonic, Navidrome, and Airsonic as sources.
- [[Jellyfin Servers|Jellyfin-Servers]]: Jellyfin as a source, with password or Quick Connect sign-in.
- [[Keyboard Shortcuts|Keyboard-Shortcuts]]: the full shortcut reference.
- [[Mouse Buttons|Mouse-Buttons]]: back and forward buttons, and the Logitech workaround.
- [[Supported Formats|Supported-Formats]]: what plays and which tags are read.

## Developer Documentation

- [[Architecture Overview|Architecture-Overview]]: the twelve modules, their dependencies, and where the design is written down.
- [[Building from Source|Building-from-Source]]: prerequisites, first setup, common commands, and how to contribute.
- [[Testing]]: the test layers, which command to run, fixtures, and what CI checks.
- [[The Bòcan Release Process|The-Bòcan-Release-Process]]: branches, pull requests, and how a release is cut.
- [Development Guide](https://github.com/bocan/bocan-music/blob/main/DEVELOPMENT.md): the full reference in the main repository.
- [Contributing](https://github.com/bocan/bocan-music/blob/main/CONTRIBUTING.md) and the [design specs and ADRs](https://github.com/bocan/bocan-music/tree/main/docs/design-spec).

## Design Notes

- [[No AI Features|No-AI-Features]]: why there is no MCP server or AI control.

## Get Help

- [Report a bug or ask for a feature](https://github.com/bocan/bocan-music/issues)
- [Changelog](https://github.com/bocan/bocan-music/blob/main/CHANGELOG.md)
- [Privacy](https://bocan.app/privacy/)
