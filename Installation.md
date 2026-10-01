How to install Bòcan, check the download, keep it current, and remove it.

## Requirements

| Item | Value |
|---|---|
| macOS | macOS 15 (Sequoia) or later |
| Architecture | Apple Silicon (arm64) |
| Format | Signed and notarised disk image (`.dmg`) |

## Install from the disk image

1. Download `Bocan.dmg` from [bocan.app/download](https://bocan.app/download) or from [GitHub Releases](https://github.com/bocan/bocan-music/releases).
2. Open the disk image.
3. Drag **Bòcan** onto the Applications folder.
4. Eject the disk image.
5. Open Bòcan from Launchpad or Spotlight, then point it at your music folders. See [[Getting Started|Getting-Started]].

There is no installer and no setup wizard.

## Install with Homebrew

Add the tap once, then install:

```bash
brew tap bocan/bocan
brew install bocan
```

## Verify the download (optional)

Every DMG is signed with a Developer ID and notarised by Apple. Gatekeeper checks this the first time you open the app. Two more checks are available.

**Checksum.** Each release has a SHA-256 checksum file. Download it next to the DMG, then run:

```bash
shasum -a 256 -c Bocan.dmg.sha256
```

**Build attestation.** The release workflow publishes a signed attestation that ties the file to the commit and the workflow run that built it. With the [GitHub CLI](https://cli.github.com) installed:

```bash
gh attestation verify Bocan.dmg --repo bocan/bocan-music
```

The command fails if the file was changed or was not built by the release workflow of this repository.

## Updates

Bòcan uses Sparkle 2. It checks for a new version each day in the background and verifies each update with an EdDSA signature. It never installs an update without asking you.

- To check now, choose **Check for Updates…** from the Bòcan menu.
- The update check is the only network traffic the app makes by default. It fetches one XML feed from `bocan.app`.
- If you prefer Homebrew to do the update, run `brew upgrade --greedy bocan`.

## Uninstall

1. Quit Bòcan.
2. Move **Bòcan** from Applications to the Trash, or run `brew uninstall bocan`.
3. To remove your data too, delete the folders in [[Where Bòcan keeps its data|Troubleshooting#where-bòcan-keeps-its-data]].

Bòcan never changes your music files when you remove it. Your music folders stay as they are.
