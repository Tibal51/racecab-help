# Wiring

Fitting a PC in the cabinet, Mega Adapters, JVS cabinets.

??? question "Do I have to cut the original wiring?"
    No. On a Sega cabinet, the **Mega Adapter** replaces the board stack cage and uses the same connectors as the Filterboard. The other original boards, including the force feedback ones, stay in place. You can go back at any time.

??? question "What is a Mega Adapter?"
    A board designed by Tibal to plug a PC into a Sega racing cabinet, plug and play. It builds on work by SailorSat, BigPanik and njz3. An Arduino Mega2560 links the PC and the cabinet, and [BackForceFeeder](force-feedback.md) handles controls, lamps and force feedback on the PC side.

    Options: RGBHV to RGBS converter for a CRT, potentiometer filtering, shifter over RJ45, remote control of a MultiFFB (multi-EPROM for Model 1/2/3 drive boards).

    The version for each cabinet is in [Identify my cabinet](cabinets.md). Orders are by private message to Tibal on the [Arcade-Projects thread](https://www.arcade-projects.com/threads/mega-adapters-plug-and-play-pc-in-sega-racing-cabinets.27891/).

??? question "How do I connect a JVS cabinet (Naomi, Chihiro, Lindbergh…)?"
    The Mega Adapter comes in several JVS versions, each optimized for one cabinet (ID, OR2, CRAZY, LINDBERGH…), see [Identify my cabinet](cabinets.md). For force feedback, these cabinets' servo board is driven directly over serial (BackForceFeeder's RS_SEGA mode) with a USB to RS232/RS422 adapter.

??? question "Which PC should I pick?"
    A CPU with at least 4 cores is recommended to keep force feedback responsive. The graphics card depends on the games: recent systems (RingEdge, Nu, ALLS) need more than Model 2 or 3. For a CRT, you need a VGA output or an active adapter (see [Display](display.md)).

??? question "Where should I put the PC in the cabinet?"
    On a removable board, in place of the original cage, with good ventilation. Keep the install reversible: don't cut any wire and keep the original hardware.

??? question "My cabinet was already modified, where do I start?"
    1. **Screen**: is it still the original one? Which frequency?
    2. **Wiring**: find cut, extended or added wires, and write them down.
    3. **Interface**: which board connects the wheel and pedals to the PC?
    4. **Power**: check that everything is powered safely (no loose terminal blocks, earth connected).
    5. **Software**: which system and emulators are installed?
