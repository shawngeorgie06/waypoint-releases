# Waypoint

Install files for Waypoint on iPhone. Download everything from the
[latest release](../../releases/latest).

## What you need

- An iPhone on iOS 17 or later, and a USB cable that carries data
- A Mac (macOS 14 or later) or a Windows x64 PC
- An Apple ID

## Downloads

Get `Waypoint-unsigned.ipa`, `SHA256SUMS.txt`, and the setup tool for your computer:

| Computer | Setup tool |
| --- | --- |
| Mac with Apple silicon (About This Mac shows "Chip") | `wpspike-macos` |
| Intel Mac (About This Mac shows "Processor: Intel") | `wpspike-macos-intel` |
| Windows x64 | `wpspike-windows-x86_64.exe` |

## 1. Install the app

Plug in and unlock the iPhone. Tap **Trust** if it asks.

1. Install [Sideloadly](https://sideloadly.app/). On Windows, also install the
   Apple-distributed versions of iTunes and iCloud (not the Microsoft Store versions).
2. Open Sideloadly and select your iPhone.
3. Drag `Waypoint-unsigned.ipa` into it, enter your Apple ID, and press **Start**.
4. If the iPhone says **Untrusted Developer**, go to
   **Settings → General → VPN & Device Management** and trust your Apple ID.

[AltStore](https://faq.altstore.io/) works too if you already use it.

## 2. Run setup once

Keep the iPhone plugged in and unlocked. Open a terminal in the folder with the downloads.

**Mac (Apple silicon).** For an Intel Mac, use `wpspike-macos-intel` instead.

```sh
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
chmod +x wpspike-macos
xattr -d com.apple.quarantine wpspike-macos
./wpspike-macos setup
```

If `xattr` says the attribute isn't there, carry on.

**Windows (PowerShell)**

```powershell
Get-FileHash .\wpspike-windows-x86_64.exe -Algorithm SHA256
.\wpspike-windows-x86_64.exe setup
```

Compare the hash with the line in `SHA256SUMS.txt`. If SmartScreen stops it, choose
**More info → Run anyway**.

If the tool says Developer Mode is off, turn it on in
**Settings → Privacy & Security → Developer Mode**, let the iPhone restart, unlock it,
and run the same command again. Wait for **Setup complete**.

## 3. Connect LocalDevVPN

Install [LocalDevVPN](https://apps.apple.com/app/id6755608044) from the App Store,
approve its VPN configuration, and connect. Open Waypoint and allow Local Network
access if asked. Stay on Wi-Fi when you start using the app.

## Renewing

With a free Apple ID, the app stops opening after 7 days. Re-sign
`Waypoint-unsigned.ipa` with the same tool and Apple ID and install it over the
existing app. **Don't delete Waypoint first.** Deleting it removes the setup from
step 2, and you'd have to run it again.
