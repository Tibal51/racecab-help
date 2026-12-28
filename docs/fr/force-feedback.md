# Retour de force (FFB)

BackForceFeeder, drive boards, réglages.

??? question "Comment fonctionne le retour de force avec un PC ?"
    Le logiciel de référence est **BackForceFeeder** (BFF), de njz3. Il crée un volant virtuel **vJoy** avec retour de force sous Windows. Les jeux et émulateurs envoient leurs effets à ce volant, et BFF les transmet à la drive board de la borne par une carte Arduino (Leonardo ou Mega2560) ou directement par port série.

    Liens : [BackForceFeeder sur GitHub](https://github.com/njz3/vJoyIOFeederWithFFB), [sujet sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=42477.0).

??? question "Quelles drive boards sont prises en charge ?"
    | Borne | Méthode |
    |---|---|
    | Sega Model 1 et 2 (Daytona USA, Sega Rally) | Arduino, mode PWM |
    | Drive boards Model 2/3 de type Indy 500 (Touring Car, Le Mans 24, Super GT…) | Arduino Mega2560, bus parallèle |
    | Model 3 avec EPROM Sega Rally 2 (Scud Race, Daytona USA 2, Sega Rally 2, ECA, Dirt Devils, F355…) | Arduino Mega2560, bus parallèle. Meilleur contrôle du couple |
    | Naomi, Lindbergh, RingEdge, RingWide (Initial D, OutRun 2…) | liaison série directe (mode RS_SEGA) avec un adaptateur USB vers RS232/RS422 |
    | Moteurs Happ ou à courant continu (Midway, Sega Rally 3, GRID, Cruis'n…) | pont en H L6204 ou BTS7960 |

??? question "Quelle différence entre le FFB émulé et le mode RAW ?"
    - **FFB émulé** : fonctionne avec n'importe quel jeu émulé. BFF recrée les effets avec des commandes de couple rapides. Le moteur doit au moins savoir appliquer un couple constant (un simple vibreur ne suffit pas).
    - **Mode RAW** (ou M2PAC) : le jeu pilote directement la drive board d'origine, pour un ressenti fidèle. Le jeu, la carte moteur, la drive board et son EPROM doivent correspondre.

??? question "Comment installer BackForceFeeder ?"
    1. Installer **vJoy 2.2.2** (fourni avec BFF), pas une autre version.
    2. Configurer vJoy avec au moins 3 axes et 32 boutons.
    3. Flasher la carte Arduino avec le code fourni avec la même version de BFF.
    4. Installer BFF, ouvrir la page matériel, arrêter le manager, choisir le mode de ta borne, puis le relancer.
    5. Calibrer le volant et les pédales avec les assistants de BFF.

??? question "Comment activer le retour de force dans MAME, Model 2 Emulator, Supermodel ou TeknoParrot ?"
    Utilise le **FFB Plugin** de Boomslangnz et coche le mode « Alternative FFB ».

??? question "Puis-je jouer à F355 Challenge avec le FFB d'origine ?"
    Oui : avec les mises à jour récentes de Flycast et de BFF, F355 se joue en retour de force RAW avec des cartes FFB Model 3 d'origine.

??? question "Je n'ai plus de retour de force après avoir réinstallé vJoy."
    Refais la configuration de vJoy avec l'outil Configure vJoy : reset, remets les réglages, puis Apply.

??? question "Le volant oscille de gauche à droite (Daytona USA 1 et 2)."
    Baisse le Global Gain et ajoute une petite zone morte (deadband) de 0,05.

??? question "Le volant et les effets sont en retard, ou ça ralentit."
    Le processeur est sans doute saturé et les échanges avec l'Arduino prennent du retard. Baisse la qualité graphique du jeu ou prends un PC plus puissant (4 cœurs minimum conseillés).

??? question "Comment réinitialiser la configuration de BFF ?"
    Supprime les fichiers XML dans `Documents\BackForceFeeder`.

??? question "Des options sont grisées dans BFF."
    Arrête d'abord le manager en cliquant sur le bouton d'état (vert). À l'inverse, certaines options ne sont actives que manager lancé.

??? question "Virtua Racing n'a pas de retour de force dans MAME."
    Dans le menu de service du jeu, règle le type de borne sur « upright ».

??? question "Ma drive board Model 3 est en panne."
    Tibal a documenté des réparations dans le sujet [Réparation Driveboard SEGA Model 3 sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=44778).

??? question "Précaution au premier essai"
    !!! warning "Sécurité"
        Un volant à retour de force peut tourner brusquement. Garde les mains hors du volant au premier essai.
