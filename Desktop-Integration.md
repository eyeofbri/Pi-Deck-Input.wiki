# Desktop integration

Enable the optional tray icon in System. The desktop panel must support StatusNotifier icons; the tested panel is wf-panel-pi under labwc. The tray can open Control Center and switch profiles. A temporary numbered badge is optional and its duration is configurable from 1–10 seconds.

Tray preferences save automatically per desktop user. If the tray is missing, disable and re-enable it in the local desktop session, or log out and back in. The older Ayatana GTK3 library is retained for the tested Trixie setup; do not mix unstable repositories simply to remove its deprecation warning.

The running Control Center dock icon and the tray icon are separate. Restart the desktop session after updates to refresh tray code.
