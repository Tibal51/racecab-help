# Screens

The screen type decides how to connect the PC. **The wrong signal can damage an arcade CRT.**

| Screen | Expected signal | Page |
|---|---|---|
| Low resolution CRT | 15 kHz (like a TV) | [CRT 15 kHz](crt-15khz.md) |
| Medium resolution CRT | 24 kHz | [CRT 24 kHz](crt-24khz.md) |
| High resolution CRT | 31 kHz (like a VGA monitor) | [CRT 31 kHz](crt-31khz.md) |
| Flat panel | HDMI, DVI or VGA | [LCD screen](lcd.md) |

!!! danger "Safety"
    A CRT holds a very high voltage even when unplugged. Don't open the chassis unless you know how to discharge it.

!!! tip "How to tell?"
    The frequency is often written on the monitor chassis label. A multi-frequency ("tri-sync") monitor accepts 15, 24 and 31 kHz.

## VideoAmp {#videoamp}

njz3's **VideoAmp** (assembled on demand by Bandicoot and njz3) sits between the PC and the CRT. It amplifies and protects the signal, filters sync and handles 15, 24 and 31 kHz.

It emulates a monitor's EDID: the PC only offers the resolutions you loaded into it (up to 20, generated with vmmaker or Custom Resolution Utility). A 31 kHz-only monitor is protected this way, and you no longer need CRT Emudriver, with any graphics card.

- You need a full VGA cable (EDID goes through the cable). From an HDMI, DVI or DisplayPort output, the adapter must pass EDID through.
- 2560 × 240 at 60 Hz suits most 15 kHz games.
- [VideoAmp thread on Arcade-Projects](https://arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/).
