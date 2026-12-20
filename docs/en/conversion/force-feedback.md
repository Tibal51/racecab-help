# Force feedback

A cabinet's force feedback goes through its wheel drive board (or servo board). On PC, the reference software is **BackForceFeeder** (BFF), by njz3.

## BackForceFeeder

BFF creates a virtual **vJoy** wheel with force feedback on Windows. Games and emulators send their effects to this wheel, and BFF passes them to the cabinet through an Arduino board (Leonardo or Mega2560), or directly over a serial port.

It also handles:

- 4 analog axes (wheel and 3 pedals) and up to 32 buttons, with calibration from the interface;
- lamps, read from MAME, Supermodel, Model 2 Emulator and OutputBlaster-compatible games;
- per-game profiles, picked automatically from the running game;
- keystrokes triggered by the cabinet's buttons (for example Escape when holding a button).

## Supported drive boards

| Cabinet | Method |
|---|---|
| Sega Model 1 and 2 (Daytona USA, Sega Rally) | PWM2M2 board |
| Indy 500 style Model 2/3 drive boards (Touring Car, Le Mans 24, Super GT…) | Arduino Mega2560, parallel bus |
| Model 3 with Sega Rally 2 EPROM (Scud Race, Daytona USA 2, Sega Rally 2, ECA, Dirt Devils, F355…) | Arduino Mega2560, parallel bus. Best torque control |
| Naomi, Lindbergh, RingEdge, RingWide (Initial D, OutRun 2…) | direct serial link (RS_SEGA mode) with a USB to RS232/RS422 adapter, or Aganyte's FFB Converter board |
| Happ or DC motors (Midway, Sega Rally 3, GRID, Cruis'n…) | L6204, BTS7960 or PWM2HAPP board |

## Two play modes

- **Emulated force feedback**: any emulated game, BFF recreates the effects with fast torque commands. The motor must at least handle constant torque.
- **RAW mode** (M2PAC): the game drives the original drive board directly. Game, motor board, drive board and its EPROM must match.

## Quick setup

1. Install **vJoy 2.2.2** (shipped with BFF), not another version.
2. Configure vJoy with at least 3 axes and 32 buttons.
3. Flash the Arduino board with the code shipped with the same BFF version.
4. Install BFF, open the hardware page, stop the manager, choose your cabinet's mode, then start it again.
5. Calibrate the wheel and pedals.

To enable force feedback in MAME, Model 2 Emulator, Supermodel and TeknoParrot, use Boomslangnz's **FFB Plugin**.

!!! warning "Safety"
    A force feedback wheel can turn suddenly. Keep your hands off the wheel on the first test.

## Common problems

- **No force feedback after reinstalling vJoy**: redo the vJoy configuration (reset, settings, Apply).
- **The wheel oscillates (Daytona USA 1 and 2)**: lower the Global Gain and add a small 0.05 deadband.
- **Slowdowns and wheel lag**: the CPU is probably maxed out. Lower the game quality or use a faster PC (4 cores minimum recommended).
- **Reset the configuration**: delete the XML files in `Documents\BackForceFeeder`.
- **Greyed-out options**: stop the manager first (green status button).

## Links

- [BackForceFeeder on GitHub](https://github.com/njz3/vJoyIOFeederWithFFB)
- [BackForceFeeder thread on Gamoover](https://www.gamoover.net/Forums/index.php?topic=42477.0) (French)
