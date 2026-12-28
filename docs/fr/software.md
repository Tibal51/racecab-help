# Logiciels

Émulateurs, lanceurs et astuces par jeu.

??? question "Quel émulateur ou lanceur pour quel système ?"
    | Système | Logiciel | Jeux |
    |---|---|---|
    | Sega Model 1, Namco System 22, anciens jeux | **MAME** | Virtua Racing, Ridge Racer, Rave Racer, Pole Position… |
    | Sega Model 2 | **Model 2 Emulator**, ou le fork **sm2** de njz3 (mode Link, sorties drive board et lampes) | Daytona USA, Sega Rally, Indy 500… |
    | Sega Model 3 | **Supermodel** (njz3 en maintient un fork) | Scud Race, Daytona USA 2, Sega Rally 2… |
    | Sega Naomi | **Flycast** | F355 Challenge, Crazy Taxi, Initial D 1 à 3… |
    | Sega Hikaru | **[Hikaruloader](https://github.com/njz3/hikaruloader)** (njz3) | NASCAR Arcade, Star Wars Racer Arcade… |
    | Sega Lindbergh | **[Linux Loader](https://github.com/njz3/linuxloader)** | OutRun 2 SP SDX, Initial D 4 et 5, Sega Race TV… |
    | Systèmes PC Windows (Europa-R, RingEdge, RingWide, Nu, ALLS, Namco ES3, Raw Thrills…) | **[windowsloader](https://github.com/njz3/windowsloader)** (njz3) | Sega Rally 3, Initial D 6 à 8, Daytona Championship USA, Wangan Midnight 5 et 6, Mario Kart Arcade GP DX, jeux Raw Thrills… |

??? question "Quels réglages pour Supermodel ?"
    Options conseillées par njz3 : `-wide-screen -no-throttle -show-fps -input-system=dinput -outputs=win`. Les deux dernières permettent à BackForceFeeder de lire les commandes et les lampes.

??? question "Existe-t-il des versions PC natives de jeux Model 2 ou 3 ?"
    Oui, des projets de recompilation existent : **daytona-arcade-recomp** d'alphanu1 pour Daytona USA, et un portage natif de Scud Race présenté [sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=45972) (mets `ui=0` dans `scudrace.ini`).

??? question "Sega Rally 2 a-t-il vraiment un circuit caché ?"
    Oui, un 5e circuit (Forest) est présent dans les ROM d'origine. Un patch dans le fork de Supermodel de njz3 l'active en mode Practice, sans modifier la ROM. Voir [le sujet sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=45981).
