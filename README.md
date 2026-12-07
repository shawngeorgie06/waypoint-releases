# Waypoint

How to install Waypoint on your iPhone. It takes about 20 minutes the first time.

**[Download the latest release](../../releases/latest)**

## Before you start

You need:

- An iPhone on iOS 17 or newer
- A USB cable that can transfer data (some charging-only cables can't)
- A Mac (macOS 14 or newer) or a Windows PC
- An Apple ID (a free one works)

## Which files to download

Open the **[latest release](../../releases/latest)** and scroll down to
**Assets** (click it if the list is collapsed). Download these three files into
one folder, such as Downloads:

1. `Waypoint-unsigned.ipa` (the app, everyone needs it)
2. `SHA256SUMS.txt` (used to check the downloads)
3. The setup tool for your computer, just one of these:

| Your computer | Download |
| --- | --- |
| Mac with an M-series chip (Apple menu → About This Mac shows **Chip**) | `wpspike-macos` |
| Older Intel Mac (About This Mac shows **Processor ... Intel**) | `wpspike-macos-intel` |
| Windows PC | `wpspike-windows-x86_64.exe` |

Skip **Source code (zip)** and **Source code (tar.gz)**. GitHub adds those to
every release automatically; they don't contain anything to install.

## Check your downloads

This makes sure the files arrived complete and unchanged. Do it every time you
download a new version.

**On a Mac:**

1. Open **Terminal** (press Command + Space, type *Terminal*, press Return).
2. Type `cd ` (with a space after it), drag your downloads folder into the
   Terminal window, and press Return.
3. Paste this line and press Return:

   ```sh
   shasum -a 256 -c SHA256SUMS.txt --ignore-missing
   ```

   It should print **OK** next to each file you downloaded. If any says
   **FAILED**, download that file again.

Keep this Terminal window open for Step 2.

**On Windows:**

1. Open your downloads folder in File Explorer.
2. Right-click an empty space in the folder and choose **Open in Terminal**.
   If the window's tab says **Command Prompt**, type `powershell` and press Enter.
3. Paste this line and press Enter:

   ```powershell
   Get-FileHash .\Waypoint-unsigned.ipa, .\wpspike-windows-x86_64.exe -Algorithm SHA256
   ```

4. Open `SHA256SUMS.txt` in Notepad. For each of the two files, check that the
   long code printed matches the one next to its name. If one doesn't, download
   that file again.

Keep this window open for Step 2.

## Step 1: Put the app on your iPhone

1. Plug the iPhone into the computer and unlock it. If the phone asks
   **Trust This Computer?**, tap **Trust** and enter your passcode.
2. Download and install Sideloadly from its official site,
   [sideloadly.io](https://sideloadly.io/). Don't use other download sites:
   you'll type your Apple ID password into it.
   - **Windows only:** first install **iTunes** and **iCloud** using the links
     on [sideloadly.io](https://sideloadly.io/). The Microsoft Store versions
     don't work with Sideloadly.
   - **Mac only:** drag Sideloadly into **Applications** and open it from there,
     not from the downloaded disk image. If macOS says it can't check the app,
     go to **System Settings → Privacy & Security**, scroll down, and click
     **Open Anyway**.
3. Open Sideloadly. Your iPhone should appear in the device list.
4. Drag `Waypoint-unsigned.ipa` onto the Sideloadly window.
5. Type your Apple ID email.
6. Turn on auto-refresh: hold the pointer over the round-arrows button just
   left of **Start**. The hint should say **AutoRefresh [enabled]**. If it says
   disabled, click the button once. This lets Sideloadly renew the app for you
   (see [Every 7 days](#every-7-days-renew-the-app)).
7. Click **Start** and enter your Apple ID password (and the verification code,
   if asked). Sideloadly uses your Apple ID only to sign the app. If it asks to
   enable daemon auto-start, click **Yes**.
8. Wait for **Done**. Waypoint now appears on your home screen.
9. **Write down the app ID.** Scroll up in Sideloadly's log (the text box at the
   bottom) to the line that starts with **Got bundle ID**, for example
   `Got bundle ID com.waypoint.LocationLab.AB12CD34EF`. Copy the part after
   **Got bundle ID**. You need it in Step 2.
10. Tap Waypoint. If the phone says **Untrusted Developer**, go to
    **Settings → General → VPN & Device Management**, tap your Apple ID, then tap **Trust**.

If iOS mentions **Developer Mode**, that's expected. Step 2 deals with it.

## Step 2: Run the setup tool (once)

Keep the iPhone plugged in and unlocked for this whole step. In the commands
below, replace `YOUR-APP-ID` with the app ID you copied at the end of Step 1.

### On a Mac

In the Terminal window from [Check your downloads](#check-your-downloads),
paste these lines one at a time, pressing Return after each.
Intel Mac users: replace `wpspike-macos` with `wpspike-macos-intel` everywhere.

```sh
chmod +x wpspike-macos
xattr -d com.apple.quarantine wpspike-macos
./wpspike-macos setup YOUR-APP-ID
```

If the `xattr` line says *No such xattr*, that's fine. Carry on.

### On Windows

In the window from [Check your downloads](#check-your-downloads), run:

```powershell
.\wpspike-windows-x86_64.exe setup YOUR-APP-ID
```

If Windows shows **Windows protected your PC**, click **More info → Run anyway**.

### If it asks for Developer Mode

The setup tool will tell you if Developer Mode is off. On the iPhone:

1. Open **Settings → Privacy & Security → Developer Mode** and turn it on.
2. The phone restarts. Unlock it and tap **Turn On** when asked.
3. Run the same `setup` command again.

Setup is finished when you see **Setup complete**. You can unplug the phone now.
You only need to run setup again if you delete the app.

## Step 3: Install LocalDevVPN

1. On the iPhone, install [LocalDevVPN](https://apps.apple.com/app/id6755608044)
   from the App Store.
2. Open it and connect. Tap **Allow** when iOS asks to add a VPN configuration.
3. Open Waypoint. If it asks to find devices on your local network, tap **Allow**.
4. Be on Wi-Fi when you start using Waypoint.

Waypoint's **Settings → Setup** page checks each step and shows what to do next.

## Every 7 days: renew the app

With a free Apple ID, apps you install yourself stop opening after 7 days.
If you turned on auto-refresh in Step 1, Sideloadly renews Waypoint for you,
starting about 4 days after each install. For that to work:

- Leave Sideloadly installed. You don't need to keep its window open.
- Your computer needs to be on and awake, and logged in to your account.
- The iPhone needs to be plugged in, or on the same Wi-Fi as the computer with
  Wi-Fi syncing turned on:
  - **Mac:** plug the phone in, open **Finder**, select the iPhone in the
    sidebar, check **Show this iPhone when on Wi-Fi**, and click **Apply**.
  - **Windows:** plug the phone in, open **iTunes**, click the phone icon, check
    **Sync with this iPhone over Wi-Fi**, and click **Apply**.
- If you change your Apple ID password, open Sideloadly and sign in again.

To renew by hand (if auto-refresh is off, or Waypoint stopped opening):

1. Plug the iPhone in and open Sideloadly.
2. Drag in `Waypoint-unsigned.ipa` again with the **same Apple ID**, check that
   auto-refresh is on, and click **Start**.

**Don't delete Waypoint before renewing.** Installing over it keeps your setup.
If you delete it, you'll have to run Step 2 again.

A paid Apple Developer account makes the app last a year instead of 7 days.

## Updating to a new version

1. Download the new `Waypoint-unsigned.ipa` and `SHA256SUMS.txt` from the
   [latest release](../../releases/latest), replacing the old copies.
2. Check the new app file. In the folder with the downloads:
   - **Mac** (Terminal): `grep ' Waypoint-unsigned.ipa$' SHA256SUMS.txt | shasum -a 256 -c`
     should print **OK**.
   - **Windows** (PowerShell): `Get-FileHash .\Waypoint-unsigned.ipa -Algorithm SHA256`
     should print the code next to `Waypoint-unsigned.ipa` in `SHA256SUMS.txt`.
3. Install it over the old one with Sideloadly, the same way you renew.

## Problems

| What you see | What to do |
| --- | --- |
| Sideloadly doesn't show the iPhone | Unlock the phone, tap **Trust**, try another cable. On Windows, make sure iTunes from apple.com is installed. |
| Waypoint won't open after a week | The 7 days are up and auto-refresh didn't run. Renew it by hand (see above). |
| Setup says it can't find the app | Unlock the phone and run setup again. Make sure you added the app ID from the **Got bundle ID** line in Sideloadly's log to the end of the command. |
| Setup keeps stopping at Developer Mode | Finish turning on Developer Mode after the restart, then run setup again. |
| Waypoint says it can't connect | Open LocalDevVPN and make sure it says **Connected**, and join Wi-Fi. |
