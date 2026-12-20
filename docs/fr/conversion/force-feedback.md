# Retour de force

Le retour de force d'une borne passe par sa carte de pilotage du volant (drive board ou servo board). Sur PC, le logiciel de référence est **BackForceFeeder** (BFF), de njz3.

## BackForceFeeder

BFF crée un volant virtuel **vJoy** avec retour de force sous Windows. Les jeux et émulateurs envoient leurs effets à ce volant, et BFF les transmet à la borne par une carte Arduino (Leonardo ou Mega2560), ou directement par port série.

Il gère aussi :

- 4 axes analogiques (volant et 3 pédales) et jusqu'à 32 boutons, avec calibrage depuis l'interface ;
- les lampes, récupérées depuis MAME, Supermodel, Model 2 Emulator et les jeux compatibles OutputBlaster ;
- des profils par jeu, choisis automatiquement selon le jeu lancé ;
- des raccourcis clavier déclenchés par les boutons de la borne (par exemple Échap en maintenant un bouton).

## Drive boards prises en charge

| Borne | Méthode |
|---|---|
| Sega Model 1 et 2 (Daytona USA, Sega Rally) | carte PWM2M2 |
| Drive boards Model 2/3 de type Indy 500 (Touring Car, Le Mans 24, Super GT…) | Arduino Mega2560, bus parallèle |
| Model 3 avec EPROM Sega Rally 2 (Scud Race, Daytona USA 2, Sega Rally 2, ECA, Dirt Devils, F355…) | Arduino Mega2560, bus parallèle. Meilleur contrôle du couple |
| Naomi, Lindbergh, RingEdge, RingWide (Initial D, OutRun 2…) | liaison série directe (mode RS_SEGA) avec un adaptateur USB vers RS232/RS422, ou carte FFB Converter d'Aganyte |
| Moteurs Happ ou à courant continu (Midway, Sega Rally 3, GRID, Cruis'n…) | L6204, BTS7960 ou carte PWM2HAPP |

## Deux modes de jeu

- **Retour de force émulé** : n'importe quel jeu émulé, BFF recrée les effets avec des commandes de couple rapides. Il faut que le moteur sache au moins appliquer un couple constant.
- **Mode RAW** (M2PAC) : le jeu pilote directement la drive board d'origine. Le jeu, la carte moteur, la drive board et son EPROM doivent correspondre.

## Installation rapide

1. Installer **vJoy 2.2.2** (fourni avec BFF), pas une autre version.
2. Configurer vJoy avec au moins 3 axes et 32 boutons.
3. Flasher la carte Arduino avec le code fourni avec la même version de BFF.
4. Installer BFF, ouvrir la page matériel, arrêter le manager, choisir le mode de ta borne, puis le relancer.
5. Calibrer le volant et les pédales.

Pour activer le retour de force dans MAME, Model 2 Emulator, Supermodel et TeknoParrot, utilise le **FFB Plugin** de Boomslangnz.

!!! warning "Sécurité"
    Un volant à retour de force peut tourner brusquement. Garde les mains hors du volant au premier essai.

## Problèmes fréquents

- **Plus de retour de force après une réinstallation de vJoy** : refais la configuration vJoy (reset, réglages, Apply).
- **Le volant oscille (Daytona USA 1 et 2)** : baisse le Global Gain et ajoute une petite zone morte de 0,05.
- **Ralentissements et décalage du volant** : le processeur est sans doute saturé. Baisse la qualité du jeu ou prends un PC plus puissant (4 cœurs minimum conseillés).
- **Réinitialiser la configuration** : supprime les fichiers XML dans `Documents\BackForceFeeder`.
- **Options grisées** : arrête d'abord le manager (bouton d'état vert).

## Liens

- [BackForceFeeder sur GitHub](https://github.com/njz3/vJoyIOFeederWithFFB)
- [Sujet BackForceFeeder sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=42477.0)
