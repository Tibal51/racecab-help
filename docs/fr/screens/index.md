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

La **VideoAmp** de njz3 (assemblée à la demande par Bandicoot et njz3) se place entre le PC et le CRT. Elle amplifie et protège le signal, filtre la synchro et accepte le 15, 24 et 31 kHz.

Elle émule l'EDID d'un moniteur : le PC ne propose que les résolutions que tu y as chargées (jusqu'à 20, générées avec vmmaker ou Custom Resolution Utility). Un écran 31 kHz seul est ainsi protégé, et il n'y a plus besoin de CRT Emudriver, avec n'importe quelle carte graphique.

- Il faut un câble VGA complet (l'EDID passe par le câble). Depuis une sortie HDMI, DVI ou DisplayPort, l'adaptateur doit laisser passer l'EDID.
- Le 2560 × 240 à 60 Hz convient à la plupart des jeux en 15 kHz.
- [Sujet VideoAmp sur Arcade-Projects](https://arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/) (anglais).
