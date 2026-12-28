# Force feedback (FFB)

BackForceFeeder, drive boards, settings.

??? question "How does force feedback work with a PC?"
    The reference software is **BackForceFeeder** (BFF), by njz3. It creates a virtual **vJoy** wheel with force feedback on Windows. Games and emulators send their effects to this wheel, and BFF passes them to the cabinet's drive board through an Arduino board (Leonardo or Mega2560) or directly over a serial port.

    Links: [BackForceFeeder on GitHub](https://github.com/njz3/vJoyIOFeederWithFFB), [Gamoover thread](https://www.gamoover.net/Forums/index.php?topic=42477.0) (French).

??? question "Which drive boards are supported?"
    | Cabinet | Method |
    |---|---|
    | Sega Model 1 and 2 (Daytona USA, Sega Rally) | Arduino, PWM mode |
    | Indy 500 style Model 2/3 drive boards (Touring Car, Le Mans 24, Super GT…) | Arduino Mega2560, parallel bus |
    | Model 3 with Sega Rally 2 EPROM (Scud Race, Daytona USA 2, Sega Rally 2, ECA, Dirt Devils, F355…) | Arduino Mega2560, parallel bus. Best torque control |
    | Naomi, Lindbergh, RingEdge, RingWide (Initial D, OutRun 2…) | direct serial link (RS_SEGA mode) with a USB to RS232/RS422 adapter |
    | Happ or DC motors (Midway, Sega Rally 3, GRID, Cruis'n…) | L6204 or BTS7960 H-bridge |

??? question "What is the difference between emulated FFB and RAW mode?"
    - **Emulated FFB**: works with any emulated game. BFF recreates the effects with fast torque commands. The motor must at least handle constant torque (a rumble-only setup won't do).
    - **RAW mode** (or M2PAC): the game drives the original drive board directly, for a faithful feel. Game, motor board, drive board and its EPROM must match.

??? question "How do I install BackForceFeeder?"
    1. Install **vJoy 2.2.2** (shipped with BFF), not another version.
    2. Configure vJoy with at least 3 axes and 32 buttons.
    3. Flash the Arduino board with the code shipped with the same BFF version.
    4. Install BFF, open the hardware page, stop the manager, choose your cabinet's mode, then start it again.
    5. Calibrate the wheel and pedals with BFF's wizards.

??? question "How do I enable force feedback in MAME, Model 2 Emulator, Supermodel or TeknoParrot?"
    Use Boomslangnz's **FFB Plugin** and tick the "Alternative FFB" mode.

??? question "Can I play F355 Challenge with the original FFB?"
    Yes: with recent Flycast and BFF updates, F355 plays with RAW force feedback on original Model 3 FFB boards.

??? question "No force feedback after reinstalling vJoy."
    Redo the vJoy configuration with the Configure vJoy tool: reset, set your settings again, then Apply.

??? question "The wheel oscillates left and right (Daytona USA 1 and 2)."
    Lower the Global Gain and add a small 0.05 deadband.

??? question "The wheel and effects lag, or it slows down."
    The CPU is probably maxed out and the exchanges with the Arduino fall behind. Lower the game's graphics quality or use a faster PC (4 cores minimum recommended).

??? question "How do I reset BFF's configuration?"
    Delete the XML files in `Documents\BackForceFeeder`.

??? question "Some options are greyed out in BFF."
    Stop the manager first by clicking the status button (green). Conversely, some options are only active while the manager runs.

??? question "Virtua Racing has no force feedback in MAME."
    In the game's service menu, set the cabinet type to "upright".

??? question "My Model 3 drive board is broken."
    Tibal documented repairs in the [SEGA Model 3 Driveboard repair thread on Gamoover](https://www.gamoover.net/Forums/index.php?topic=44778) (French).

??? question "First test precaution"
    !!! warning "Safety"
        A force feedback wheel can turn suddenly. Keep your hands off the wheel on the first test.
