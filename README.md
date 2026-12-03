# NightyAlt

Run and manage many Roblox clients at once - on one Windows PC.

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

## Install

1. Download the setup (or the portable exe).
2. Windows SmartScreen may say **"Windows protected your PC"** because the app is new and not code-signed by a
   paid certificate. Click **More info -> Run anyway**. Only do this for files downloaded from this page.
3. The setup shows the License, the Terms of Service and the Privacy Policy; choose "I accept" to continue. It installs for your user only (no admin rights).
4. Start NightyAlt, read and accept the documents (each one unlocks after you scroll to its end), create an app password (it encrypts your accounts and cannot be recovered).
5. Add your accounts: you sign in yourself in a private Roblox window; NightyAlt never sees your password.

To uninstall: Windows Settings -> Apps -> NightyAlt, or NightyAlt -> Settings -> About -> Uninstall. Tick
"Delete the application data" to remove your accounts and settings too.

## System requirements

- Windows 10 (version 1903 or newer) or Windows 11, 64-bit
- Roblox installed normally on the same PC (open any game once from roblox.com first)
- Microsoft Edge WebView2 Runtime (already part of Windows 11; the setup installs it if missing)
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
