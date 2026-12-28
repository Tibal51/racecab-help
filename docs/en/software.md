# Software

Emulators, loaders and per-game tips.

??? question "Which emulator or loader for which system?"
    | System | Software | Games |
    |---|---|---|
    | Sega Model 1, Namco System 22, older games | **MAME** | Virtua Racing, Ridge Racer, Rave Racer, Pole Position… |
    | Sega Model 2 | **Model 2 Emulator**, or njz3's **sm2** fork (Link mode, drive board and lamp outputs) | Daytona USA, Sega Rally, Indy 500… |
    | Sega Model 3 | **Supermodel** (njz3 maintains a fork) | Scud Race, Daytona USA 2, Sega Rally 2… |
    | Sega Naomi | **Flycast** | F355 Challenge, Crazy Taxi, Initial D 1 to 3… |
    | Sega Hikaru | **[Hikaruloader](https://github.com/njz3/hikaruloader)** (njz3) | NASCAR Arcade, Star Wars Racer Arcade… |
    | Sega Lindbergh | **[Linux Loader](https://github.com/njz3/linuxloader)** | OutRun 2 SP SDX, Initial D 4 and 5, Sega Race TV… |
    | Windows PC systems (Europa-R, RingEdge, RingWide, Nu, ALLS, Namco ES3, Raw Thrills…) | **[windowsloader](https://github.com/njz3/windowsloader)** (njz3) | Sega Rally 3, Initial D 6 to 8, Daytona Championship USA, Wangan Midnight 5 and 6, Mario Kart Arcade GP DX, Raw Thrills games… |

??? question "Which settings for Supermodel?"
    Options recommended by njz3: `-wide-screen -no-throttle -show-fps -input-system=dinput -outputs=win`. The last two let BackForceFeeder read the controls and lamps.

??? question "Are there native PC versions of Model 2 or 3 games?"
    Yes, recompilation projects exist: alphanu1's **daytona-arcade-recomp** for Daytona USA, and a native Scud Race port presented [on Gamoover](https://www.gamoover.net/Forums/index.php?topic=45972) (French; set `ui=0` in `scudrace.ini`).

??? question "Does Sega Rally 2 really have a hidden track?"
    Yes, a 5th track (Forest) is in the original ROMs. A patch in njz3's Supermodel fork enables it in Practice mode, without changing the ROM. See [the Gamoover thread](https://www.gamoover.net/Forums/index.php?topic=45981) (French).
