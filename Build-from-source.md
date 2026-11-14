For developers and anyone who wants to run the current `main` branch.

```sh
git clone https://github.com/michaelkleinhenz/wavepod.git
cd wavepod
make install   # npm ci
make start     # build and run
make demo      # run with virtual devices only, no audio hardware needed
make test      # unit + engine tests
make dist      # build installers for this OS into release/
make help      # all targets
```

Requires Node.js 22, CMake and a C++ compiler: `npm ci` compiles a patched copy
of the `audify` audio module (see `patches/` and `scripts/build-audify.mjs`;
the upstream prebuilt binary crashes under Electron 43+). `npm install` or
`npm rebuild` can put that prebuilt back; `make build` and every `make dist*`
notice this and compile the patched copy again before bundling. On Linux this also
needs the ALSA and PulseAudio headers: `sudo apt install libasound2-dev
libpulse-dev pkg-config` on Debian/Ubuntu, `sudo dnf install alsa-lib-devel
pulseaudio-libs-devel pkgconf` on Fedora. If the JACK headers are installed too
(`libjack-jackd2-dev`, or `pipewire-jack-audio-connection-kit-devel` on Fedora),
the build also includes JACK; they are optional. VST3 support needs the helper in `native/vsthost`:
`make vsthost` builds it (CMake 3.25+ and a C++17 compiler; it downloads
Steinberg's VST3 SDK), and `make dist*` builds it automatically. Without it
WavePod runs fine, just without the VST3 entry. On Linux the app needs `libasound2` and `libpulse0`
(present on normal desktop installs).

### Linux: Chromium sandbox

Electron sandboxes its renderer processes. On Linux it does this with
unprivileged user namespaces, or, where those are blocked, with the setuid
helper `node_modules/electron/dist/chrome-sandbox`, which must be owned by
root. Ubuntu 23.10+ blocks user namespaces through AppArmor, and npm installs
the helper as your user, so plain `npx electron .` aborts with
`SIGTRAP` ("The SUID sandbox helper binary was found, but is not configured
correctly"). WavePod itself never needs root. `make start` detects this and
prints the options instead of crashing:

- Keep the sandbox (redo after every `npm ci`):
  ```sh
  sudo chown root:root node_modules/electron/dist/chrome-sandbox
  sudo chmod 4755 node_modules/electron/dist/chrome-sandbox
  ```
- Keep the sandbox permanently by allowing user namespaces for this Electron
  binary with an AppArmor profile (run from the repo root):
  ```sh
  sudo tee /etc/apparmor.d/wavepod-electron-dev >/dev/null <<EOF
  abi <abi/4.0>,
  include <tunables/global>
  profile wavepod-electron-dev "$PWD/node_modules/electron/dist/electron" flags=(unconfined) {
    userns,
    include if exists <local/wavepod-electron-dev>
  }
  EOF
  sudo apparmor_parser -r /etc/apparmor.d/wavepod-electron-dev
  ```
- Development only, without the sandbox: `WAVEPOD_NO_SANDBOX=1 make start`.

### Linux: GNOME launcher for the AppImage

The AppImage does not add itself to the app grid. To get WavePod (with its
icon) into GNOME's Activities and dock, run this in a checkout of this
repository:

```sh
make desktop-install WAVEPOD_EXEC=$HOME/Applications/WavePod.AppImage
make desktop-uninstall   # to remove it again
```

This copies `build/linux/wavepod.desktop` and the icons into
`~/.local/share`. The entry's `StartupWMClass` and `Icon` are `wavepod`,
matching `desktopName` in `package.json`, so running windows group under the
launcher.

### App icon

`build/icon.svg` is the one source for the app, installer and web page icon.
After editing it, `make icons` re-renders `build/icons/*.png`,
`build/icon.png`, `build/icon.ico`, the Microsoft Store tiles in `build/appx/`,
the favicons in `site/` and copies the SVG
to `site/img/icon.svg` (needs Playwright's Chromium and ImageMagick). A test
checks the web copy matches. The icon has no lettering, so renaming the app
only touches `productName`, `desktopName` and the `.desktop` file.
