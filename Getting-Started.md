# Getting started

Have a Raspberry Pi running Raspberry Pi OS 64-bit with an ordinary mouse or touchscreen available for initial setup. Python 3.11+, systemd and APT are required. Read [Supported Hardware](https://github.com/eyeofbri/Pi-Deck-Input/wiki/Supported-Hardware) before connecting anything.

1. Enable I2C: run `sudo raspi-config`, choose Interface Options → I2C → Enable. Reboot if needed. This enables communication with the modules.
2. Shut down and disconnect power, wire the modules, then boot again.
3. Open a terminal or SSH session and run:

```bash
sudo apt update
sudo apt install -y git i2c-tools python3-smbus2 python3-evdev
```

This installs Git, the I2C utilities and Python interfaces for hardware and virtual input.

```bash
cd ~
git clone https://github.com/eyeofbri/Pi-Deck-Input.git
cd Pi-Deck-Input
git checkout v0.9.0
```

This downloads the source and selects the release covered by this guide. Review the source and release before executing privileged installation scripts. If the tag is not published yet, wait for the release or choose an existing reviewed tag.

```bash
sudo bash install.sh
systemctl status pi-deck-input --no-pager
```

The installer creates and starts the background driver. Expect active (running); test the actual controls too.

```bash
sudo bash install-gui.sh
sudo usermod -aG pi-deck-admin "$USER"
```

The first command installs the optional graphical application. The second authorizes your current desktop account for daily driver settings and controls. Only authorize trusted users. Run this from your normal desktop user's shell, not a root shell. Log out and back in (or reboot), then open Accessories → Pi-Deck-Input. The driver starts at boot independently of the GUI.

If you already installed the driver, do not clone over your checkout. See [Updates and Rollback](https://github.com/eyeofbri/Pi-Deck-Input/wiki/Updates-and-Rollback).
