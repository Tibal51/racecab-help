# Mega Adapters

Les Mega Adapters sont des cartes conçues par Tibal pour brancher un PC dans une borne de course Sega **sans modifier le câblage d'origine**. Elles remplacent la cage des cartes (stack) et reprennent les mêmes connecteurs que la Filterboard. Les autres cartes d'origine, dont celles du retour de force, restent en place.

Elles s'appuient sur les travaux de SailorSat, BigPanik et njz3. Une carte **Arduino Mega2560** fait le lien entre le PC et la borne, d'où le nom. Côté PC, c'est [BackForceFeeder](force-feedback.md) qui gère les commandes, les lampes et le retour de force.

## Quelle version pour ma borne ?

| Version | Bornes |
|---|---|
| **M1** | Virtua Racing |
| **M2** | Daytona USA |
| **M2A** | Sega Rally Championship, Manx TT Superbike, Motor Raid |
| **M2B.C** | Indy 500, Sega Touring Car, Over Rev |
| **M3** | Scud Race / Super GT, Daytona USA 2, Sega Rally 2, Le Mans 24, Dirt Devils, Emergency Call Ambulance, Harley-Davidson & L.A. Riders |
| **F355** | F355 Challenge 1 et 2, NASCAR Arcade, 18 Wheeler |
| **JVS** | Initial D, OutRun 2, R-Tuned, Sega Race TV, Hummer, Star Wars Racer Arcade, Crazy Taxi… |

L'[assistant](../wizard.md) indique la bonne version quand tu choisis ta borne.

## Ce qu'elles gèrent

- **Commandes** : volant, accélérateur et frein, avec filtrage du bruit des potentiomètres en option. Boutons et lampes configurables.
- **Levier de vitesses** : shifters Delo H4 + séquentiel et Evo H4 + H6 + séquentiel par RJ45, en option.
- **Retour de force** : deux modes, voir [Retour de force](force-feedback.md).
- **Vidéo** : convertisseur RGBHV vers RGBS en option pour l'entrée RGBS d'un CRT, ou [VideoAmp](../screens/index.md#videoamp). Un écran LCD ne demande qu'un câblage minimal.
- **Drive board difficile d'accès** : la MultiFFB (EPROM multiple pour drive boards Model 1/2/3) peut être pilotée à distance.

## En savoir plus

- [Sujet MEGA ADAPTERS sur Arcade-Projects](https://www.arcade-projects.com/threads/mega-adapters-plug-and-play-pc-in-sega-racing-cabinets.27891/) (anglais) : versions, vidéos et guides d'installation. Les commandes se font par message privé à Tibal.

!!! note "À compléter"
    Guide d'installation pas à pas par version.
