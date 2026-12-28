# Branchement

Installer un PC dans la borne, Mega Adapters, bornes JVS.

??? question "Faut-il couper le câblage d'origine ?"
    Non. Sur une borne Sega, le **Mega Adapter** remplace la cage des cartes (stack) et reprend les mêmes connecteurs que la Filterboard. Les autres cartes d'origine, dont celles du retour de force, restent en place. Tu peux revenir en arrière à tout moment.

??? question "Qu'est-ce qu'un Mega Adapter ?"
    Une carte conçue par Tibal pour brancher un PC dans une borne de course Sega en « plug and play ». Elle s'appuie sur les travaux de SailorSat, BigPanik et njz3. Une carte Arduino Mega2560 fait le lien entre le PC et la borne, et [BackForceFeeder](force-feedback.md) gère côté PC les commandes, les lampes et le retour de force.

    Options : convertisseur RGBHV vers RGBS pour un CRT, filtrage des potentiomètres, levier de vitesses par RJ45, pilotage à distance d'une MultiFFB (EPROM multiple pour drive boards Model 1/2/3).

    La version selon la borne est dans [Identifier ma borne](cabinets.md). Les commandes se font par message privé à Tibal sur le [sujet Arcade-Projects](https://www.arcade-projects.com/threads/mega-adapters-plug-and-play-pc-in-sega-racing-cabinets.27891/).

??? question "Comment brancher une borne JVS (Naomi, Chihiro, Lindbergh…) ?"
    Le Mega Adapter existe en plusieurs versions JVS, chacune optimisée pour une borne (ID, OR2, CRAZY, LINDBERGH…), voir [Identifier ma borne](cabinets.md). Pour le retour de force, la servo board de ces bornes se pilote directement par liaison série (mode RS_SEGA de BackForceFeeder) avec un adaptateur USB vers RS232/RS422.

??? question "Quel PC choisir ?"
    Un processeur 4 cœurs minimum est conseillé pour que le retour de force reste réactif. La carte graphique dépend des jeux : les systèmes récents (RingEdge, Nu, ALLS) demandent plus qu'un Model 2 ou 3. Pour un CRT, une sortie VGA ou un adaptateur actif est nécessaire (voir [Affichage](display.md)).

??? question "Où installer le PC dans la borne ?"
    Sur une planche amovible, à la place de la cage d'origine, avec une bonne ventilation. Garde l'installation réversible : ne coupe aucun fil et conserve le matériel d'origine.

??? question "Ma borne a déjà été bricolée, par où commencer ?"
    1. **Écran** : est-ce encore l'écran d'origine ? Quelle fréquence ?
    2. **Câblage** : repère les fils coupés, rallongés ou ajoutés, et note-les.
    3. **Interface** : quelle carte relie le volant et les pédales au PC ?
    4. **Alimentation** : vérifie que tout est alimenté proprement (pas de dominos, terre branchée).
    5. **Logiciels** : quel système et quels émulateurs sont installés ?
