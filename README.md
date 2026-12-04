# TinkerDesk

## [日本語README](README.ja.md)

<p align="center">
  <img src="Resources/TinkerDeskIcon.png" alt="TinkerDesk icon" width="160">
</p>

TinkerDesk is a macOS app for running PHP snippets in a local Laravel project.
Open your project to try a query or call application code and see the result.

## Installation

1. Download the app ZIP from [Releases](https://github.com/askdkc/tinkerdesk/releases) and unzip it.
2. Move `TinkerDesk.app` to Applications and open it.
3. If macOS blocks the first launch, open **System Settings → Privacy & Security**, click **Open Anyway** for TinkerDesk, and confirm.

## Local build

### Requirements

- macOS 14 or later
- Xcode 16 or later (includes the Swift 6 toolchain)

### Build and run

```sh
git clone https://github.com/askdkc/tinkerdesk.git
cd tinkerdesk
swift build
swift run
```

Run the test suite with:

```sh
swift test
```

To create a macOS app bundle in `dist/TinkerDesk.app`, run:

```sh
./Scripts/package-app.sh
```

Open the generated app with:

```sh
open dist/TinkerDesk.app
```

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `⌘O` | Open a Laravel project. |
| `⌘R` or `⌘Enter` | Run the current snippet. |
| `Esc` | Force-stop the running snippet. |
| `⌘/` | Toggle comments on the current line or selected lines. |
