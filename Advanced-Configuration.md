# Advanced configuration

The installed runtime is `/opt/pi-deck-input`; the saved overrides are `/etc/pi-deck-input/config.local.toml`. Your Git checkout is separate. Edit saved settings with `sudoedit /etc/pi-deck-input/config.local.toml`, then `sudo systemctl restart pi-deck-input`. Do not store credentials in this file.

For manual development, stop the service with `sudo systemctl stop pi-deck-input`, enter your checkout and run `sudo python3 main.py`. Ctrl+C stops the manual copy. Restore the installed driver with `sudo systemctl start pi-deck-input`. Never run both at once.

To remove the application, disable tray from the desktop and use System → Uninstall or `sudo bash uninstall.sh` from a trusted checkout. Personal settings and dependencies remain. See [configuration](https://github.com/eyeofbri/Pi-Deck-Input/blob/main/docs/configuration.md), [service management](https://github.com/eyeofbri/Pi-Deck-Input/blob/main/docs/service.md) and [architecture](https://github.com/eyeofbri/Pi-Deck-Input/blob/main/docs/architecture.md) for technical details.
