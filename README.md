<p align="center">
  <img src="assets/icon-256.png" width="96" alt="Conservation Mode icon">
</p>

<h1 align="center">IdeaPad Conservation Mode</h1>

<p align="center">
  Turn <b>battery Conservation Mode</b> on or off on Lenovo IdeaPad laptops, without Lenovo Vantage.<br>
  When it is on, the battery stops charging at about 60% to extend its lifespan.
</p>

<p align="center">
  <a href="https://github.com/richardyusan/ideapad-conservation-mode/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/richardyusan/ideapad-conservation-mode"></a>
  <a href="https://github.com/richardyusan/ideapad-conservation-mode/actions/workflows/build.yml"><img alt="Build" src="https://github.com/richardyusan/ideapad-conservation-mode/actions/workflows/build.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
  <img alt="platform: Windows | Linux" src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D6">
  <img alt="GNOME: 45–50" src="https://img.shields.io/badge/GNOME-45%E2%80%9350-4A86CF?logo=gnome&logoColor=white">
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#ubuntu--gnome-quick-settings-toggle">GNOME toggle</a> ·
  <a href="#command-line">Command line</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#building-from-source">Build</a>
</p>

| Linux | Windows |
|---|---|
| ![Linux](docs/screenshot-linux.png) | ![Windows](docs/screenshot-windows.png) |

- **The same firmware setting as Lenovo Vantage**, sent straight to the laptop's embedded controller.
- **Windows:** one file, no installer and no admin rights.
- **Linux:** a GTK app, a GNOME Quick Settings toggle that needs no password, and a small service that keeps your choice after a restart.
- **Scriptable:** `ConservationMode status | on | off` on both systems.

## Download

Get the latest build from the [Releases](../../releases) page:

| OS | File | Requirements |
|---|---|---|
| Windows 10/11 (x64) | `ConservationMode-windows-x64.exe` | None. A single file with no installer and no admin rights. Lenovo Vantage or Lenovo Energy Management drivers must be installed (they are on stock Lenovo Windows installs). |
| Ubuntu / Debian (amd64) | `conservation-mode_<version>_amd64.deb` | Installs the app, the GNOME Quick Settings toggle and its password-free helper in one step. Ubuntu 22.04 or newer, Debian 12 or newer; the toggle itself needs GNOME 45 or newer (Ubuntu 23.10+, Debian 13+). |
| Linux (x86_64) | `ConservationMode-linux-x86_64.tar.gz` | Only standard desktop libraries: glibc and GTK 3 (preinstalled on Ubuntu, Debian, Fedora, Mint, etc.) and the in-kernel `ideapad_laptop` driver. |
| Ubuntu / GNOME 45–50 | `ConservationMode-gnome-extension.tar.gz` | Quick Settings toggle only (also included in the Linux download). Needs `sudo` once to install the helper. |

## Usage

### Windows
Double-click `ConservationMode-windows-x64.exe`, then flip the switch.

### Ubuntu / Debian (.deb)
```sh
sudo apt install ./conservation-mode_*_amd64.deb
```
This installs the app (in your app menu as "Conservation Mode"), the GNOME Quick Settings toggle and its helper. To turn on the toggle, log out and back in, then run `gnome-extensions enable conservation-mode@conservationmode.github.io`. Remove it with `sudo apt remove conservation-mode`.

### Linux (other distributions)
```sh
tar xzf ConservationMode-linux-x86_64.tar.gz
cd ConservationMode-linux-x86_64
./install.sh        # adds "Conservation Mode" to your app menu
```
Or run `./ConservationMode` directly without installing. Changing the setting asks for your password (through `pkexec`), because the kernel only lets root change it.

On Linux the app also keeps your choice after a restart. Turning the mode ON enables a small systemd service (`battery-conservation.service`) that re-applies it at boot, and turning it OFF disables that service.

### Ubuntu / GNOME Quick Settings toggle
A GNOME Shell extension (GNOME 45–50) adds a **Conservation** toggle to the Quick Settings menu (top-right, next to Wi-Fi, Bluetooth and Power Mode). It shows the current state each time the menu opens. When the mode is on, a battery icon appears in the top bar.

From the extracted Linux download, the `ConservationMode-gnome-extension.tar.gz` download, or a clone of this repository:
```sh
cd gnome-extension
sudo ./install-helper.sh   # once: root helper + polkit policy, so the toggle needs no password
./install.sh               # installs the extension for your user
```
On Wayland, log out and back in, then run:
```sh
gnome-extensions enable conservation-mode@conservationmode.github.io
```
The toggle runs `/usr/local/libexec/conservation-mode-helper on|off` through `pkexec`. The polkit policy lets the active local user run that one helper without a password. Like the app, the helper also turns the boot service on or off. To remove everything: `./install.sh uninstall` and `sudo ./install-helper.sh uninstall`.

### Command line
```sh
ConservationMode status | on | off | --version          # Linux
ConservationMode.exe status | on | off | --version      # Windows
```
On Windows there is also [`scripts/ConservationMode.ps1`](scripts/ConservationMode.ps1), a PowerShell version that needs no download.

## How it works

Both builds send the same commands to the laptop's embedded controller through the Lenovo `VPC2004` ACPI device:

| | Windows (`\\.\EnergyDrv`, IOCTL `0x831020F8`) | Linux (`ideapad_laptop` driver) |
|---|---|---|
| Turn on | `0x03` | write `1` to `/sys/bus/platform/drivers/ideapad_acpi/*/conservation_mode` |
| Turn off | `0x05` | write `0` |
| Read status | `0xFF`, bit 5 | read the same file |

> **Dual boot note:** Lenovo Vantage may re-apply its own saved choice when Windows starts, and the Linux boot service re-applies yours when Linux starts. Set the mode in each OS if you dual boot.

Tested on an IdeaPad 3 14ALC6. Other IdeaPad, Yoga and Legion models that have Conservation Mode in Vantage should work too.

## Building from source

On Ubuntu or Debian:
```sh
sudo apt install gcc libgtk-3-dev gcc-mingw-w64-x86-64
./build.sh
./packaging/build-deb.sh   # optional: dist/conservation-mode_<version>_amd64.deb
```
This builds `dist/ConservationMode` (Linux) and `dist/ConservationMode.exe` (Windows). GitHub Actions builds both on every push, and publishes a release when you push a `v*` tag:
```sh
git tag v1.0.0 && git push origin v1.0.0
```

```
src/conservation_mode_linux.c   Linux app (GTK 3)
src/conservation_mode_win.c     Windows app (Win32 + GDI+)
src/app.rc, src/app.manifest    Windows icon, version info and manifest
assets/                         App icon
scripts/ConservationMode.ps1    PowerShell command-line version
install.sh                      Linux per-user installer
packaging/build-deb.sh          Builds the .deb package from dist/ConservationMode
gnome-extension/                GNOME Quick Settings toggle, root helper and polkit policy
```

## More tools like this

| Project | What it does | Runs on |
|---|---|---|
| [ideapad-14alc6-toolkit](https://github.com/richardyusan/ideapad-14alc6-toolkit) | Conservation Mode, fan control and a list of what keeps the laptop awake, in one app | Windows |
| [ideapad-fan-control](https://github.com/richardyusan/ideapad-fan-control) | Set the cooling fan speed: automatic, manual or dust cleaning | Linux, Windows |
| [ideapad-linux-wifi-powersave-settings](https://github.com/richardyusan/ideapad-linux-wifi-powersave-settings) | Fix Wi-Fi dropouts: power save, connection timeouts, Realtek workarounds | Linux |
| [monitor-sleep-blockers](https://github.com/richardyusan/monitor-sleep-blockers) | See which apps stop the computer from sleeping | Linux |

## Disclaimer

Not affiliated with or endorsed by Lenovo. Use at your own risk.

## License

[MIT](LICENSE)
