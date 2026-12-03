# NightyAlt - Privacy Policy

Version: 1.1 (3 December 2026)

This policy explains what NightyAlt ("the Software", by nightycode) does with your data. Short version:
everything stays on your computer, and nothing is sent to the author.

## 1. What is stored, and where

All data stays on your own computer:

- Windows: `%APPDATA%\NightyAlt` (setup) or the `NightyAltData` folder next to the exe (portable).
- macOS: `~/Library/Application Support/NightyAlt`, plus the built-in web page's caches in
  `~/Library/Caches/com.nighty.nightyalt` and `~/Library/WebKit/com.nighty.nightyalt`.

That folder holds:

- **Accounts vault** (`vault.dat`): your accounts' Roblox sign-in cookies, account details and the alert
  targets you set (ntfy topic / Discord webhook). It is encrypted with your app password (scrypt + AES-256-GCM). The password itself is never stored and cannot be
  recovered.
- **Settings** (`settings.json`): your preferences, saved games and servers, window layouts, scenarios, paired
  phones (as hashed tokens) and when you accepted these
  documents. This file is not encrypted.
- **Roblox copy and web data**: NightyAlt's own copy of the Roblox player and the data of its built-in web
  page and sign-in window.

## 2. No telemetry

NightyAlt has no analytics, tracking, crash reporting or ads. The author receives nothing: no usage data, no
accounts, no settings, no IP addresses.

## 3. Network connections

NightyAlt only connects to:

- **Roblox** (`roblox.com`, `*.roblox.com`, `*.rbxcdn.com`, over HTTPS): to check sign-ins, read account and
  game details, find servers and start the Roblox clients. Your sign-in cookies are only ever sent to Roblox.
  The sign-in window shows Roblox's own login page, which may load services Roblox uses itself (for
  example its captcha check).
- **GitHub** (`api.github.com` and GitHub's download hosts): to check for and download updates of NightyAlt.
  Only a normal web request is made; nothing about you or your accounts is sent.
- **Alerts you set up yourself**: the ntfy server/topic or Discord webhook you enter. Alerts contain short
  texts such as an account name and what happened (for example "client closed"); never cookies or passwords.
  Nothing is sent when no alert target is set.

The Roblox clients that NightyAlt starts are the normal Roblox player and talk to Roblox as usual.

## 4. Phone remote

The phone remote is off until you turn it on. It is served by NightyAlt itself and only accepts devices on
private network addresses (your home network, or your own VPN such as Tailscale), unless you turn on "Allow
outside my network" yourself. It does not use a cloud service, the author's servers or a relay. Each phone must be approved on
the computer and gets its own token, which you can remove at any time. Cookies, passwords, backups and alert
targets are never shown on the phone.

## 5. Your control

- Back up your data from Settings when you want; backups are encrypted with a password you choose. Other
  exports are plain files saved where you choose; keep them private.
- Remove a paired phone in Settings -> Remote.
- **Delete all data**:
  - Windows: uninstall NightyAlt (Settings -> About -> Uninstall, or Windows Settings -> Apps) and tick
    "Delete the application data". For the portable version, delete the `NightyAltData` folder.
  - macOS: Settings -> About -> Delete all NightyAlt data (removes the folders listed in section 1), then drag
    NightyAlt from Applications to the Trash.
  - You can also delete the folders listed in section 1 by hand.
- Roblox keeps its own data about your accounts; that is covered by Roblox's privacy policy, not this one.

## 6. Children

NightyAlt is not meant for children under the age needed to agree to these terms where you live. Roblox
accounts of children should only be used with a parent's permission.

## 7. Changes

A changed policy comes with a new version of the Software and has a new version number. NightyAlt asks you
to read it again before you continue.

## 8. Contact

Open an issue at https://github.com/NightKillerYT-DEV/NightyAlt-releases/issues. Do not post private data.

Author: nightycode
