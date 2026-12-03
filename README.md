# NightyAlt

Run and manage many Roblox clients at once - on one Windows PC or Mac.

NightyAlt starts several Roblox clients side by side, keeps them light (FPS cap, CPU limits, small windows,
RAM trimming), shows each one live, rejoins after disconnects and can tell your phone when something happens.

> Screenshots: _coming soon_ (add them as `docs/*.png` and link them here)

## Download

Go to **[Releases](../../releases/latest)** and pick one:

| File | For |
|---|---|
| `NightyAlt-<version>-setup.exe` | Normal install (Start menu entry, uninstaller). Data in `%APPDATA%\NightyAlt`. |
| `NightyAlt-<version>-portable.exe` | No install. Keeps its data in a `NightyAltData` folder next to the exe (USB stick friendly). |
| `signatures.json` | Signatures of both files. NightyAlt can check a download: Settings -> About -> Verify a download. |
| `NightyAlt-<version>-macos-universal.dmg` | macOS preview (Apple silicon and Intel), from 0.2.0. Not tested on a real Mac yet. Check it with the `.sha256` file next to it (`shasum -a 256 <file>`). |

## Install

1. Download the setup (or the portable exe).
2. Windows SmartScreen may say **"Windows protected your PC"** because the app is new and not code-signed by a
   paid certificate. Click **More info -> Run anyway**. Only do this for files downloaded from this page.
3. The setup shows the License, the Terms of Service and the Privacy Policy; choose "I accept" to continue. It installs for your user only (no admin rights).
4. Start NightyAlt, read and accept the documents (each one unlocks after you scroll to its end), create an app password (it encrypts your accounts and cannot be recovered).
5. Add your accounts: you sign in yourself in a private Roblox window; NightyAlt never sees your password.

To uninstall: Windows Settings -> Apps -> NightyAlt, or NightyAlt -> Settings -> About -> Uninstall. Tick
"Delete the application data" to remove your accounts and settings too.

### macOS (preview)

1. Open the .dmg and drag NightyAlt to Applications.
2. The app is not signed with an Apple Developer ID, so macOS blocks the first start. Right-click (or
   Control-click) NightyAlt in Applications -> **Open** -> **Open**. Or try to open it once, then go to System
   Settings -> Privacy & Security and click **Open Anyway**. Only do this for files downloaded from this page.
3. To move, tile and focus clients, allow NightyAlt in System Settings -> Privacy & Security -> Accessibility,
   and allow it to control "System Events" when macOS asks. For live pictures, allow it in Privacy & Security ->
   Screen Recording. The app shows a button to the right page.
4. Not available on macOS: per-client mute, spread cores, RAM trim, borderless windows and installing updates
   by itself. These are shown greyed out in the app. Updates: "Download" fetches the new .dmg, checks it and opens
   it; drag the new NightyAlt to Applications.

To uninstall on macOS: NightyAlt -> Settings -> About -> **Delete all NightyAlt data** (accounts, settings, the
Roblox copy and caches), then drag NightyAlt from Applications to the Trash.

**Linux is not supported**: Roblox has no official Linux player.

## System requirements

- Windows 10 (version 1903 or newer) or Windows 11, 64-bit
- Roblox installed normally on the same PC (open any game once from roblox.com first)
- Microsoft Edge WebView2 Runtime (already part of Windows 11; the setup installs it if missing)
- macOS preview: macOS 12 or newer, Roblox in Applications
- About 600 MB of RAM per client with the "Max clients" preset; more for higher settings

## Important

- **NightyAlt is not made by, affiliated with, sponsored by or endorsed by Roblox Corporation.**
- **You are responsible for your accounts and for following the Roblox Terms of Use.** Using it in other
  people's experiences may break the Roblox Terms of Use and can lead to moderation action against your
  accounts, including bans.
- Multiple clients and anti-AFK may stop working after Roblox updates.

## License and legal

Free to use, closed source. Copyright (c) 2026 nightycode.

- [License (EULA)](LICENSE)
- [Terms of Service](TERMS.md)
- [Privacy Policy](PRIVACY.md) - everything stays on your PC; no telemetry; nothing is sent to the author
- [Third-party notices](THIRD_PARTY_NOTICES.md)

Questions: [open an issue](../../issues).
