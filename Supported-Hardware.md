# Supported hardware and wiring

The tested arrangement uses the Raspberry Pi 4 GPIO I2C bus, a passive Grove 1-to-3 hub, M5Stack Joystick2 U024-V2 (0x63), Unit Scroll U186 (0x40), PbHub v1.1 U041-B (0x61), and two Mini Dual Button units on PbHub CH0 and CH1.

**Power off and disconnect all power before wiring.** Raspberry Pi GPIO signals are not 5 V tolerant. Check actual module revisions and 3.3 V I2C signal compatibility; do not assume every Grove cable or hub is wired identically.

| Pi physical pin | Signal |
|---|---|
| 2 | 5 V supply |
| 3 | SDA (GPIO2) |
| 5 | SCL (GPIO3) |
| 6 | Ground |

The passive hub connects the three I2C modules in parallel. The PbHub connects the button units, not the joystick and scroll. The red buttons use IO1 and blue IO0 on each channel. Cable colors can differ; verify connector positions and continuity before powering on.

For the complete pin and channel table see the [technical wiring guide](https://github.com/eyeofbri/Pi-Deck-Input/blob/main/docs/wiring.md). This describes the GPIO arrangement, not certification of third-party power boards. The driver can disable modules you do not own. Passive buttons have no independent I2C address.
