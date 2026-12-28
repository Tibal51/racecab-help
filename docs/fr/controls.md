# Commandes

Volant, pédales, boutons, levier de vitesses, lampes.

??? question "Comment relier volant, pédales et boutons au PC ?"
    Sur une borne Sega, le [Mega Adapter](wiring.md) s'en charge sans toucher au câblage. Sinon, une carte Arduino Leonardo ou Mega2560 avec [BackForceFeeder](force-feedback.md) : le volant et les pédales sont lus sur les entrées analogiques, les boutons sur les entrées numériques, et le tout apparaît comme un volant vJoy.

??? question "Quel brochage sur l'Arduino ?"
    Brochage conseillé par BackForceFeeder :

    | Broche | Fonction |
    |---|---|
    | A0 | Volant |
    | A1 | Accélérateur |
    | A2 | Frein |
    | A3 | Embrayage |
    | D2 | Monnayeur / crédit |
    | D3 | Test |
    | D4 | Service |
    | D5 | Start |
    | D6, D7, D8, D12 | Boutons de vue 1 à 4 |
    | D38 à D41 (Mega2560) | Levier de vitesses, bouton musique |

    Le détail complet (lampes, levier H, drive board) est dans le [README de BackForceFeeder](https://github.com/njz3/vJoyIOFeederWithFFB).

??? question "Comment calibrer le volant et les pédales ?"
    Dans BackForceFeeder, avec les assistants de calibrage : ils associent l'amplitude réelle de ton volant et de tes pédales à l'amplitude maximale de vJoy.

??? question "Mes potentiomètres sont bruités, le volant tremble à l'arrêt."
    Le Mega Adapter propose en option un filtrage du bruit sur le volant, l'accélérateur et le frein. Une petite zone morte dans BFF peut aussi aider.

??? question "Quels leviers de vitesses sont pris en charge ?"
    Le Mega Adapter accepte en option les shifters Delo H4 + séquentiel et Evo H4 + H6 + séquentiel, par RJ45. Dans BFF, les rapports N, R et 1 à 6 sont associés aux boutons vJoy 17 à 24.

??? question "Il me manque le panel des boutons de vue."
    Tibal a conçu un panel de remplacement, avec des versions 4 vues (boutons ronds ou rectangulaires) et 2 vues + action. Les fichiers sont sur [GitHub](https://github.com/Tibal51/VIRTUAL-BUTTON-PANEL-Replacement) et le projet est présenté [sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=45488.0). Avec un PC, un seul bouton de vue suffit : BackForceFeeder peut faire défiler les vues.

??? question "Comment faire fonctionner les lampes (start, vues, leader) ?"
    BackForceFeeder récupère l'état des lampes et les allume par les sorties de l'Arduino (avec un ULN2003 ou une carte relais).

    - **MAME** : option `-output windows` ou `-output network`.
    - **Supermodel** : option `-outputs=win`.
    - **Model 2 Emulator et TeknoParrot** : plugin OutputBlaster de Boomslangnz.
    - **Daytona USA (Model 2)** : script Lua de SailorSat.

??? question "Comment quitter un jeu avec les boutons de la borne ?"
    BackForceFeeder peut envoyer des touches clavier selon les boutons, y compris des combinaisons (par exemple Échap ou Alt+F4 en maintenant un bouton). Dans MAME, utilise `-keyboardprovider dinput` pour qu'il les reçoive.

??? question "Un jeu PC ne reconnaît pas vJoy comme un volant."
    Certains jeux PC (comme Crazy Taxi 3) cherchent un volant et ignorent une manette. Une modification du registre permet à vJoy d'être vu comme un volant, voir [ce message sur Gamoover](https://www.gamoover.net/Forums/index.php?topic=42310.msg669263#msg669263).
