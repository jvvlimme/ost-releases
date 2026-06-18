# OST Manager — Releases

Download the latest **OST Manager** desktop app from the [Releases page](https://github.com/jvvlimme/ost-releases/releases/latest).

OST Manager is a desktop app for building [Opportunity Solution Trees](https://www.producttalk.org/opportunity-solution-tree/) — the product-discovery framework by Teresa Torres.

> The source code lives in a separate private repository. This repository only hosts the compiled binaries.

## Install

### macOS

1. Download the right DMG for your Mac:
   - Apple Silicon (M1/M2/M3/M4): `OST.Manager-*-arm64.dmg`
   - Intel: `OST.Manager-*.dmg` (no `-arm64` suffix)
2. Open the DMG and drag **OST Manager** into the Applications folder.
3. The first time you open it, macOS will say "OST Manager can't be opened because Apple cannot check it for malicious software."  
   → Right-click the app icon in Applications → **Open** → **Open** in the dialog.  
   (On macOS 15+, you may need: System Settings → Privacy & Security → "Open Anyway".)
4. After that, double-click as normal.

### Windows

1. Download `OST.Manager-*-setup.exe`.
2. Double-click to install. Windows SmartScreen will warn: "Windows protected your PC."  
   → Click **More info** → **Run anyway**.
3. Follow the installer prompts.

These warnings appear because the binaries aren't yet code-signed. They go away once we ship signed builds.

## Where is my data stored?

OST Manager stores everything in a local SQLite database, on your machine only — nothing is sent over the network. The database lives at:

- **macOS**: `~/Library/Application Support/OST Manager/ost.db`
- **Windows**: `%APPDATA%\OST Manager\ost.db`

## Reporting issues

Issue tracker isn't open on this public repo. Email me or open an issue on the source repo (if you have access).
