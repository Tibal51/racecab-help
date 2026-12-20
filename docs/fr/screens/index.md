# Écrans

Le type d'écran décide de la façon de brancher le PC. **Un mauvais signal peut endommager un écran CRT d'arcade.**

| Écran | Signal attendu | Page |
|---|---|---|
| CRT basse résolution | 15 kHz (comme une télé) | [CRT 15 kHz](crt-15khz.md) |
| CRT moyenne résolution | 24 kHz | [CRT 24 kHz](crt-24khz.md) |
| CRT haute résolution | 31 kHz (comme un écran VGA) | [CRT 31 kHz](crt-31khz.md) |
| Écran plat | HDMI, DVI ou VGA | [Écran LCD](lcd.md) |

!!! danger "Sécurité"
    Un écran CRT garde une très haute tension même débranché. N'ouvre pas le châssis si tu ne sais pas le décharger.

!!! tip "Comment savoir ?"
    La fréquence est souvent écrite sur l'étiquette du châssis de l'écran. Un écran multifréquence (« tri-sync ») accepte 15, 24 et 31 kHz.

## VideoAmp {#videoamp}

La **VideoAmp**, développée par njz3 et Bandicoot, se place entre le PC et le CRT. Elle amplifie et protège le signal et filtre la synchro.

Elle émule l'EDID d'un moniteur : elle fait afficher au PC **n'importe quelle résolution et fréquence**, y compris 15, 24 et 31 kHz. Le PC ne propose que les modes que tu y as chargés (générés par exemple avec vmmaker ou Custom Resolution Utility), donc l'écran est protégé. Plus besoin de CRT Emudriver, avec n'importe quelle carte graphique.

- Il faut un câble VGA complet (l'EDID passe par le câble). Depuis une sortie HDMI, DVI ou DisplayPort, l'adaptateur doit laisser passer l'EDID.
- Le 2560 × 240 à 60 Hz convient à la plupart des jeux en 15 kHz.
- [Sujet VideoAmp sur Arcade-Projects](https://arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/) (anglais).
