# Controls

Wheel, pedals, buttons, shifter, lamps.

??? question "How do I connect the wheel, pedals and buttons to the PC?"
    On a Sega cabinet, the [Mega Adapter](wiring.md) does it without touching the wiring. Otherwise, an Arduino Leonardo or Mega2560 board with [BackForceFeeder](force-feedback.md): the wheel and pedals are read on analog inputs, buttons on digital inputs, and everything shows up as a vJoy wheel.

??? question "Which pinout on the Arduino?"
    Pinout recommended by BackForceFeeder:

    | Pin | Function |
    |---|---|
    | A0 | Wheel |
    | A1 | Accelerator |
    | A2 | Brake |
    | A3 | Clutch |
    | D2 | Coin / credit |
    | D3 | Test |
    | D4 | Service |
    | D5 | Start |
    | D6, D7, D8, D12 | View buttons 1 to 4 |
    | D38 to D41 (Mega2560) | Shifter, music button |

    The full details (lamps, H shifter, drive board) are in the [BackForceFeeder README](https://github.com/njz3/vJoyIOFeederWithFFB).

??? question "How do I calibrate the wheel and pedals?"
    In BackForceFeeder, with the calibration wizards: they map your physical wheel and pedal travel to vJoy's full range.

??? question "My potentiometers are noisy, the wheel jitters at rest."
    The Mega Adapter offers optional noise filtering on the wheel, accelerator and brake. A small deadband in BFF can also help.

??? question "Which shifters are supported?"
    The Mega Adapter optionally accepts Delo H4 + sequential and Evo H4 + H6 + sequential shifters, over RJ45. In BFF, gears N, R and 1 to 6 map to vJoy buttons 17 to 24.

??? question "My view button panel is missing."
    Tibal designed a replacement panel, with 4-view (round or rectangular buttons) and 2-view + action versions. The files are on [GitHub](https://github.com/Tibal51/VIRTUAL-BUTTON-PANEL-Replacement) and the project is presented [on Gamoover](https://www.gamoover.net/Forums/index.php?topic=45488.0) (French). With a PC, one view button is enough: BackForceFeeder can cycle through views.

??? question "How do I get the lamps working (start, views, leader)?"
    BackForceFeeder reads the lamp states and drives them through the Arduino outputs (with a ULN2003 or a relay board).

    - **MAME**: `-output windows` or `-output network` option.
    - **Supermodel**: `-outputs=win` option.
    - **Model 2 Emulator and TeknoParrot**: Boomslangnz's OutputBlaster plugin.
    - **Daytona USA (Model 2)**: SailorSat's Lua script.

??? question "How do I quit a game with the cabinet's buttons?"
    BackForceFeeder can send keystrokes from buttons, including combinations (for example Escape or Alt+F4 when holding a button). In MAME, use `-keyboardprovider dinput` so it receives them.

??? question "A PC game doesn't see vJoy as a wheel."
    Some PC games (such as Crazy Taxi 3) look for a wheel and ignore a gamepad. A registry change lets vJoy be seen as a wheel, see [this post on Gamoover](https://www.gamoover.net/Forums/index.php?topic=42310.msg669263#msg669263) (French).
