# Mega Adapters

Mega Adapters are boards designed by Tibal to plug a PC into a Sega racing cabinet **without changing the original wiring**. They replace the board stack cage and use the same connectors as the Filterboard. The other original boards, including the force feedback ones, stay in place.

They build on work by SailorSat, BigPanik and njz3. An **Arduino Mega2560** links the PC and the cabinet, hence the name. On the PC side, [BackForceFeeder](force-feedback.md) handles controls, lamps and force feedback.

## Which version for my cabinet?

| Version | Cabinets |
|---|---|
| **M1** | Virtua Racing |
| **M2** | Daytona USA |
| **M2A** | Sega Rally Championship, Manx TT Superbike, Motor Raid |
| **M2B.C** | Indy 500, Sega Touring Car, Over Rev |
| **M3** | Scud Race / Super GT, Daytona USA 2, Sega Rally 2, Le Mans 24, Dirt Devils, Emergency Call Ambulance, Harley-Davidson & L.A. Riders |
| **F355** | F355 Challenge 1 and 2, NASCAR Arcade, 18 Wheeler |
| **JVS** | Initial D, OutRun 2, R-Tuned, Sega Race TV, Hummer, Star Wars Racer Arcade, Crazy Taxi… |

The [wizard](../wizard.md) shows the right version when you pick your cabinet.

## What they handle

- **Controls**: wheel, accelerator and brake, with optional potentiometer noise filtering. Configurable buttons and lamps.
- **Shifter**: Delo H4 + sequential and Evo H4 + H6 + sequential shifters over RJ45, as an option.
- **Force feedback**: two modes, see [Force feedback](force-feedback.md).
- **Video**: optional RGBHV to RGBS converter for a CRT's RGBS input, or a [VideoAmp](../screens/index.md#videoamp). An LCD needs only minimal wiring.
- **Hard-to-reach drive board**: the MultiFFB (multi-EPROM for Model 1/2/3 drive boards) can be controlled remotely.

## Learn more

- [MEGA ADAPTERS thread on Arcade-Projects](https://www.arcade-projects.com/threads/mega-adapters-plug-and-play-pc-in-sega-racing-cabinets.27891/): versions, videos and installation guides. Orders are by private message to Tibal.

!!! note "To do"
    Step-by-step installation guide for each version.
