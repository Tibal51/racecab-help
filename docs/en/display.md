# Display

CRT and LCD screens, frequencies, VideoAmp.

??? question "Can I connect my PC directly to the cabinet's CRT?"
    - **31 kHz CRT**: yes, this is the easiest case. Set the PC to 640 × 480 at 60 Hz first.
    - **15 or 24 kHz CRT**: **no**, not without preparation. A graphics card outputs at least 31 kHz by default, which can damage the screen. You need a [VideoAmp](#videoamp) or a suitable driver (see below).
    - **LCD**: yes, with the PC set to the screen's native resolution.

<a id="videoamp"></a>

??? question "What is the VideoAmp?"
    The **VideoAmp**, developed by njz3 and Bandicoot, sits between the PC and the CRT. It amplifies and protects the signal and filters sync.

    It emulates a monitor's EDID: it makes the PC output **any resolution and frequency**, including 15, 24 and 31 kHz. The PC only offers the modes you loaded into it (generated for example with vmmaker or Custom Resolution Utility), so the screen is protected. It works with any graphics card, without CRT Emudriver.

    You need a full VGA cable, because EDID goes through the cable. More on the [VideoAmp thread on Arcade-Projects](https://arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/).

??? question "Do I need CRT Emudriver?"
    Not with a VideoAmp. Without one, you need a driver that outputs 15 or 24 kHz: **CRT Emudriver** (Windows, compatible AMD Radeon cards) or **Switchres / GroovyMAME**.

??? question "Which resolution should I use on a 15 kHz CRT?"
    **2560 × 240 at 60 Hz** ("super resolution") suits most games. For PC games that then only fill a narrow band in the middle of the screen, njz3's **[SuperResScaler](https://github.com/njz3/superres_scaler)** stretches the game window to full screen (1920 × 240, 2560 × 240…).

??? question "My CRT has an RGBS input and my PC outputs VGA, what do I do?"
    PC VGA is RGBHV (separate syncs). You need an RGBHV to RGBS converter, offered as an option on the [Mega Adapter](wiring.md), or a sync combiner.

??? question "My graphics card has no VGA output."
    Use an **active** HDMI or DisplayPort to VGA adapter. With a VideoAmp, the adapter must pass EDID through (an HDMI adapter may need a modification).

??? question "I'm replacing the CRT with an LCD, what should I watch for?"
    Set the PC to the screen's native resolution, pick a low-latency screen ("game" mode) and check its inputs (HDMI, DVI, VGA). With a Mega Adapter, an LCD needs only minimal wiring.

??? question "Daytona USA has a small regular stutter, why?"
    This regular stutter (about once per second) probably comes from showing at 60 Hz a game that originally runs at about 57.5 Hz. A video mode at the original refresh rate should avoid it.

??? question "Can I work on the CRT chassis?"
    !!! danger "High voltage"
        A CRT holds a very high voltage even when unplugged. Don't open the chassis unless you know how to discharge it.
