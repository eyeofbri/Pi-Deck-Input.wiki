# Diagnostics

The Diagnostics tab displays readings already collected by the driver; it does not independently scan I2C. Connected means the latest relevant poll succeeded. Unavailable means an enabled device did not respond; Disabled means it is not being polled. Failed polls count individual failures since driver start, not separate incidents.

Hold each physical button briefly and check its indicator. Fast taps may be missed because the GUI shows snapshots. Move the joystick to see raw X/Y. Rotate the scroll wheel: signed total can go up or down, while absolute activity increases in either direction. Dual Button units are passive and cannot independently report connectivity.

The tab also shows driver status, configured polling rate and current profile. Diagnostics refreshes only when the tab is active; the wizard has its own temporary monitoring session. See [Reporting Issues](https://github.com/eyeofbri/Pi-Deck-Input/wiki/Reporting-Issues) to share a reviewed snapshot.
