**En bref** : quatre bandes paramétriques (gain, fréquence, largeur), chacune avec un **Kill**, un interrupteur
**ON/BYP** et un **indicateur de niveau**, plus un gain général et un **bypass** au bit près. Réglages en direct,
sans clic, enregistrés automatiquement. Un égaliseur graphique 10 bandes peut s'y ajouter
([plugin](Plugin-Égaliseur-10-bandes)).

## Les bandes

| Bande               | Forme             | Gain         | Fréquence       | Largeur Q                    |
|---------------------|-------------------|--------------|-----------------|------------------------------|
| **1 · Graves**      | plateau ou cloche | −12 à +12 dB | 20 Hz à 2 kHz   | 0,3 à 5 (0,3 à 2 en plateau) |
| **2 · Bas-médium**  | cloche            | −12 à +12 dB | 40 Hz à 8 kHz   | 0,3 à 5                      |
| **3 · Haut-médium** | cloche            | −12 à +12 dB | 200 Hz à 16 kHz | 0,3 à 5                      |
| **4 · Aigus**       | plateau ou cloche | −12 à +12 dB | 1 à 20 kHz      | 0,3 à 5 (0,3 à 2 en plateau) |
| **Gain général**    |                   | −24 à +12 dB |                 |                              |

Une **cloche** agit autour de sa fréquence ; sa largeur Q dit sur quelle étendue (Q petit : large). Un **plateau**
relève ou baisse tout ce qui est en dessous (bande 1) ou au-dessus (bande 4) de sa fréquence. Passer de l'un à
l'autre ne fait pas de clic : la bande repasse par 0 dB.

## Les commandes

- **Boutons rotatifs** : glisser vers le haut ou le bas, molette, flèches du clavier (Maj : réglage fin),
  double-clic pour revenir à la valeur par défaut.
- **Courbe de réponse** : les pastilles **1** à **4** se déplacent à la souris ou au doigt (molette : gain,
  Maj + molette : largeur Q). La courbe montre la réponse totale et, en trait fin, celle de chaque bande ; elle
  n'inclut pas le gain général.
- **Kill** : coupe la zone de fréquences de la bande (−40 dB), comme le *kill* d'une table de mixage ; ses réglages
  sont conservés. Une cloche très creusée a des flancs larges (environ −0,4 dB cinq octaves plus loin pour Q = 1) ;
  un plateau coupé supprime tout le grave (ou l'aigu) au-delà de sa fréquence.
- **ON/BYP** : met la bande hors service (0 dB) sans perdre ses réglages.
- **Indicateur** à côté du gain de chaque bande : niveau du son en sortie autour de la bande (une octave autour de
  sa fréquence ; en plateau, tout ce que couvre le plateau). Il montre ce qu'un réglage change vraiment : une bande
  coupée voit son indicateur tomber. Calculé seulement tant qu'une page l'affiche.
- **Bypass** : le son passe sans égaliseur paramétrique ni gain général (le gain d'entrée reste appliqué), avec un
  fondu de 20 ms. Identique au bit près à ce que fournit la carte si le gain d'entrée est à 0 dB et si l'égaliseur
  10 bandes est absent, à plat ou lui aussi en bypass.
- **Remise à zéro** : bandes et gain général à 0 dB, kill et bypass des bandes relâchés (fréquences, largeurs et
  formes conservées).

## Enregistrement des réglages

Les changements s'appliquent **en direct** (moins de 100 ms, transitions lissées) et sont **enregistrés
automatiquement** 2 s après le dernier réglage, dans `/etc/default/audiopitx-eq` : ils sont conservés au
redémarrage et compris dans la [sauvegarde de la configuration](Sauvegarde-et-entretien).

Plusieurs commandes à la fois (deux navigateurs, l'appli, le plugin MIDI) : chacune n'envoie que le réglage touché,
sans écraser ceux des autres, et reprend leurs changements dès qu'on ne la touche plus.

Mise à jour depuis l'ancien égaliseur 3 bandes (vban-pi) : `install.sh` conserve l'ancien réglage dans
`/etc/default/audiopitx-eq.3bandes` et remet l'égaliseur à plat.

## Conseils

- Commencez **à plat** et corrigez par petites touches (±3 dB) : un égaliseur rattrape un défaut, il ne remplace pas
  une bonne source.
- Si vous relevez des bandes, **baissez le gain général** d'autant : le voyant de saturation de sortie ne doit pas
  s'allumer.
- Pour mesurer la carte ADC seule (plugin [Analyse audio](Plugin-Analyse-audio)), mettez l'égaliseur en **bypass**
  et le gain d'entrée à 0 dB.

Détails du calcul (filtres, charge du processeur) : [Fonctionnement interne](Fonctionnement-interne#émetteur).
