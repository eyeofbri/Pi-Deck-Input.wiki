# Troubleshooting

| Symptom | Try this |
|---|---|
| Cursor drifts | Restore saved tuning, recalibrate, or increase dead zone slightly. |
| A device is unavailable | Check Diagnostics; power off and unplug before checking cables. |
| No pointer or button input | Check service status and hardware diagnostics. |
| Apply asks for authentication or fails | Confirm trusted desktop account belongs to pi-deck-admin and log in again. |
| Update not visible | Check cache age, network, cooldown and whether release has a runtime asset. |
| Tray missing | Enable tray in System, then log out/in if needed. |

From a terminal, `systemctl status pi-deck-input --no-pager` displays service state. `sudo journalctl -u pi-deck-input -n 50 --no-pager` shows recent driver logs; review before sharing. If necessary, stop the driver with `sudo systemctl stop pi-deck-input` before running `sudo i2cdetect -y 1`. Do not scan while the driver is active. Restart with `sudo systemctl start pi-deck-input` afterwards. Expected module addresses are 40, 61 and 63 for the full tested setup.

Report persistent issues using [Reporting Issues](https://github.com/eyeofbri/Pi-Deck-Input/wiki/Reporting-Issues).
