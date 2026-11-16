WavePod is ready to use: download it, install it like any other app and
start it. You don't need to build anything.

> **WavePod is beta software.** Always make a backup recording of every show
> with something else, for example on your mixer's SD card or a second
> recorder.

### 1. Download

[![Download from the Microsoft Store](https://raw.githubusercontent.com/michaelkleinhenz/wavepod/main/site/img/microsoft-store-badge-dark.svg)](https://apps.microsoft.com/detail/9NRV8PP5JPCB)

**Windows:** get WavePod from the
[Microsoft Store](https://apps.microsoft.com/detail/9NRV8PP5JPCB). Microsoft signs
it, so it installs without any warning (also with Smart App Control on), and
the Store keeps it up to date.

For macOS and Linux, or if you prefer an installer on Windows, get the file
for your computer from the
[latest release](https://github.com/michaelkleinhenz/wavepod/releases/latest)
(under **Assets**):

| Computer | File to download |
| --- | --- |
| Windows 10 or 11 (64-bit) | [Microsoft Store](https://apps.microsoft.com/detail/9NRV8PP5JPCB), or `WavePod-<version>-win-x64.exe` |
| Mac with Apple silicon (M1 or newer) | `WavePod-<version>-mac-arm64.dmg` |
| Ubuntu, Debian, Linux Mint, Pop!_OS | `WavePod-<version>-linux-amd64.deb` |
| Other Linux (Fedora, Arch, …) | `WavePod-<version>-linux-x86_64.AppImage` |

There is no build for Macs with an Intel processor yet.

> **Windows 11 users:** if **Smart App Control** is switched on, Windows blocks
> the `.exe` installer without offering "Run anyway". Install WavePod from the
> [Microsoft Store](https://apps.microsoft.com/detail/9NRV8PP5JPCB) instead; see
> [Windows: Smart App Control blocks WavePod](#windows-smart-app-control-blocks-wavepod).

### 2. Install and start

WavePod's installers are not signed with a code-signing certificate, so
Windows and macOS warn you the first time (the Microsoft Store version is
signed by Microsoft and doesn't warn). That is expected; the steps below
get you past it once. (Why aren't they signed? See
[Why WavePod isn't code-signed](#why-wavepod-isnt-code-signed).)

**Windows, from the Microsoft Store**

1. Open [WavePod in the Microsoft Store](https://apps.microsoft.com/detail/9NRV8PP5JPCB) and click **Get** (or **Install**).
2. Start WavePod from the Start menu.

**Windows, with the `.exe` installer**

1. Double-click the downloaded `.exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then
   **Run anyway**.
3. Follow the installer. You can choose where WavePod goes.
4. Start WavePod from the Start menu or the desktop shortcut.

If Windows instead says **"Smart App Control blocked an app that may be
unsafe"** and there is no **Run anyway** button, see
[Windows: Smart App Control blocks WavePod](#windows-smart-app-control-blocks-wavepod).

**macOS**

1. Double-click the downloaded `.dmg` and drag **WavePod** onto
   **Applications**.
2. Open WavePod from Applications or Launchpad. macOS says it can't check
   the app for malicious software; click **Done** (or **OK**).
3. Open **System Settings › Privacy & Security**, scroll down to the message
   about WavePod and click **Open Anyway**, then confirm with your password.
   (On older macOS versions you can instead right-click WavePod in
   Applications and choose **Open**.)
4. When WavePod asks to use the microphone, click **Allow**. Without it,
   recordings stay silent. You can change this later under **System Settings
   › Privacy & Security › Microphone**.

If macOS says WavePod "is damaged and can't be opened", the download was
quarantined. Run this once in Terminal and open WavePod again:

```sh
xattr -cr /Applications/WavePod.app
```

**Ubuntu, Debian and other Debian-based Linux**

1. Double-click the `.deb` to install it with your software centre, or run
   this in a terminal in your Downloads folder:
   ```sh
   sudo apt install ./WavePod-*-linux-amd64.deb
   ```
2. Start WavePod from the app grid / applications menu, or run `wavepod`.

Prefer the `.deb` on Ubuntu: it installs WavePod under `/opt/WavePod`, adds
it to the app grid, and installs the AppArmor profile Ubuntu 23.10+ needs to
run it (the AppImage crashes there with `SIGTRAP`).

**Other Linux (AppImage)**

1. Install FUSE 2 if your system doesn't have it (Ubuntu:
   `sudo apt install libfuse2t64`, Fedora: `sudo dnf install fuse-libs`).
2. Make the file executable and start it:
   ```sh
   chmod +x WavePod-*-linux-x86_64.AppImage
   ./WavePod-*-linux-x86_64.AppImage
   ```
   Most file managers can do the same: **Properties › Permissions › Allow
   executing file as program**, then double-click it.

The AppImage doesn't add itself to the app menu; see
[GNOME launcher](Build-from-source#linux-gnome-launcher-for-the-appimage) if you want that.

### 3. First start

WavePod opens with a short beta notice, then on **Setup › Project**:

1. Type a name under **Start a new episode** and create it.
2. On **Setup › Audio**, pick your interface under **Record from** and your
   headphones under **Listen on**. Speak into each mic and watch the meters.
3. Click **Create speaker tracks**, switch to **Record & Edit** (`Ctrl+2`)
   and press `R` to record.

Press `F1` at any time for the built-in user guide; its
[Getting started](Getting-started) page walks you through the
first episode. No interface at hand? You can still try editing with your own
audio files: **File › Import Audio…** or drag them onto the timeline.

On Linux, keep **Audio driver** on **System default** unless you know you
need something else (see [Linux: which audio driver](#linux-which-audio-driver)).

### Updating and uninstalling

The Microsoft Store version updates itself. Otherwise, to update, download
the new release and install it over the old one (on
Linux: `sudo apt install ./WavePod-*.deb` again, or replace the AppImage).
Your episodes and settings are kept: episodes live in `Documents/WavePod`.

To remove WavePod, use **Settings › Apps** on Windows, drag it from
Applications to the Bin on macOS, or run `sudo apt remove wavepod` on
Debian/Ubuntu. Your episodes in `Documents/WavePod` stay where they are.
When you uninstall the Microsoft Store version, Windows also removes its
settings (API keys, devices, preferences), because Store apps keep them in
their own package folder; the `.exe` version leaves `%APPDATA%\WavePod` in place.

### Windows: Smart App Control blocks WavePod

The easy way: install WavePod from the
[Microsoft Store](https://apps.microsoft.com/detail/9NRV8PP5JPCB). Microsoft signs
the Store version, so Smart App Control lets it run and you don't have to
change anything. If you already installed the `.exe` version, uninstall it
first under **Settings › Apps** so you don't have WavePod twice; your
episodes in `Documents/WavePod` stay where they are.

If you want the `.exe` installer instead, read on.

Smart App Control is a protection in Windows 11 that only lets apps run that
are code-signed or that Microsoft already knows. Because WavePod isn't
signed, Smart App Control blocks it, and unlike the "Windows protected your
PC" screen, it has **no way to allow a single app**. The only way to run
WavePod is to switch Smart App Control off:

1. Open **Windows Security** (search for it in the Start menu).
2. Go to **App & browser control › Smart App Control settings**.
3. Choose **Off**.
4. Start the WavePod installer again. If "Windows protected your PC" appears,
   click **More info › Run anyway**.

Your other protection, including Microsoft Defender Antivirus and SmartScreen,
stays on. Only turn Smart App Control off if you trust the download: get
WavePod only from the
[official releases page](https://github.com/michaelkleinhenz/wavepod/releases).

Can you turn it back on later? On an up-to-date Windows 11 you can switch it
on again on the same page. On older Windows 11 versions, turning it off was
permanent until Windows was reset or reinstalled. Keep in mind that while it is on, WavePod (and every
update of it) is blocked again.

Not sure whether Smart App Control is on? The same page shows **On**,
**Evaluation** or **Off**. Most PCs that were upgraded from Windows 10 have
it off already, and then you only see the "Windows protected your PC" screen.

### Why WavePod isn't code-signed

Signing an app so that Windows and macOS trust it right away costs money every
year: a Windows code-signing certificate costs a few hundred euros a year,
and Apple's Developer Program costs 99 USD a year. WavePod is a free,
open-source project without income, so it can't pay for that. The builds are
made by GitHub Actions straight from the public source code in this
repository, so you can always check what you install, or
[build it yourself](Build-from-source#build-from-source).

The [Microsoft Store](https://github.com/michaelkleinhenz/wavepod/blob/main/README.md#microsoft-store) version is the exception: Microsoft
checks and signs every Store release for free, so on Windows it runs without
any warning.

For a RØDECaster Pro II with all 16 channels, also install RØDE's ASIO
driver (see [Using a RØDECaster Pro II](#using-a-rødecaster-pro-ii)).

### Using a RØDECaster Pro II

1. Enable multitrack mode in the RØDECaster's USB audio settings
   and connect it over USB.
2. In WavePod's **Setup** view, on the **Audio** tab, pick the RØDECaster
   under **Record from**.
3. Further down the **Audio** tab the 16 channels appear with their names and
   live meters. Click **Create speaker tracks**: each mic and remote source
   gets its own armed track.
4. Switch to **Record & Edit** and press `R`.
5. When the recording is done, run **Edit › Prepare All Tracks for Editing**
   (or the toolbar button) to unarm all tracks, so `R` can't start a new take
   while you cut. Tick **Prepare for Editing When Recording Stops** in the
   same menu to have this happen automatically.

On Windows the multitrack channels are only exposed through RØDE's ASIO
driver; pick **ASIO** as **Audio driver** (Setup › Audio › Advanced audio
settings) if it is offered.

### Linux: which audio driver

On a desktop with PipeWire or PulseAudio running, the sound server keeps the
sound cards to itself. "System default" then uses PulseAudio / PipeWire, which
reaches every device with all its inputs (e.g. a RØDECaster Pro II in its
multitrack profile). Over ALSA only the server's shared "Default ALSA Device"
is left (stereo, no separate inputs), and Setup says so. Pick ALSA only when no
sound server runs.
