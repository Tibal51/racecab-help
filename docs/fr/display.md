# Affichage

Écrans CRT et LCD, fréquences, VideoAmp.

??? question "Puis-je brancher mon PC directement sur le CRT de la borne ?"
    - **CRT 31 kHz** : oui, c'est le cas le plus simple. Règle d'abord le PC en 640 × 480 à 60 Hz.
    - **CRT 15 ou 24 kHz** : **non**, pas sans préparation. Une carte graphique sort au minimum du 31 kHz par défaut, ce qui peut endommager l'écran. Il faut une [VideoAmp](#videoamp) ou un pilote adapté (voir plus bas).
    - **LCD** : oui, en réglant le PC sur la résolution native de l'écran.

<a id="videoamp"></a>

??? question "Qu'est-ce que la VideoAmp ?"
    La **VideoAmp**, développée par njz3 et Bandicoot, se place entre le PC et le CRT. Elle amplifie et protège le signal et filtre la synchro.

    Elle émule l'EDID d'un moniteur : elle fait afficher au PC **n'importe quelle résolution et fréquence**, y compris 15, 24 et 31 kHz. Le PC ne propose que les modes que tu y as chargés (générés par exemple avec vmmaker ou Custom Resolution Utility), donc l'écran est protégé. Elle fonctionne avec n'importe quelle carte graphique, sans CRT Emudriver.

    Il faut un câble VGA complet, car l'EDID passe par le câble. Plus d'infos sur le [sujet VideoAmp d'Arcade-Projects](https://arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/) (anglais).

??? question "Faut-il CRT Emudriver ?"
    Pas avec une VideoAmp. Sans elle, il faut un pilote qui sort du 15 ou 24 kHz : **CRT Emudriver** (Windows, cartes AMD Radeon compatibles) ou **Switchres / GroovyMAME**.

??? question "Quelle résolution utiliser sur un CRT 15 kHz ?"
    Le **2560 × 240 à 60 Hz** (« super résolution ») convient à la plupart des jeux. Pour les jeux PC qui n'occupent alors qu'une bande au centre de l'écran, **[SuperResScaler](https://github.com/njz3/superres_scaler)** de njz3 étire la fenêtre du jeu en plein écran (1920 × 240, 2560 × 240…).

??? question "Mon CRT a une entrée RGBS et mon PC sort du VGA, que faire ?"
    Le VGA du PC est en RGBHV (synchros séparées). Il faut un convertisseur RGBHV vers RGBS, proposé en option sur le [Mega Adapter](wiring.md), ou un combineur de synchro.

??? question "Ma carte graphique n'a pas de sortie VGA."
    Utilise un adaptateur **actif** HDMI ou DisplayPort vers VGA. Avec une VideoAmp, l'adaptateur doit laisser passer l'EDID (un adaptateur HDMI peut demander une modification).

??? question "Je remplace le CRT par un LCD, à quoi faire attention ?"
    Règle le PC sur la résolution native de l'écran, choisis un écran avec peu de latence (mode « jeu ») et vérifie ses entrées (HDMI, DVI, VGA). Avec un Mega Adapter, un LCD ne demande qu'un câblage minimal.

??? question "Daytona USA a une petite saccade régulière, pourquoi ?"
    Cette saccade régulière (environ une par seconde) vient probablement de l'affichage en 60 Hz d'un jeu qui tourne d'origine à environ 57,5 Hz. Un mode vidéo à la fréquence d'origine devrait l'éviter.

??? question "Puis-je intervenir sur le châssis du CRT ?"
    !!! danger "Haute tension"
        Un CRT garde une très haute tension même débranché. N'ouvre pas le châssis si tu ne sais pas le décharger.
