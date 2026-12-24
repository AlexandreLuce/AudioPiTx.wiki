**En bref** : quatre bandes paramétriques (gain, fréquence, largeur), chacune avec un **Kill**, un interrupteur
**ON/BYP** et un **indicateur de niveau**, et un **bypass** au bit près. Réglages en direct,
sans clic, enregistrés automatiquement. Depuis la 0.9.2, c'est un **plugin**, *Égaliseur paramétrique* ; un
[égaliseur graphique 10 bandes](Plugin-Égaliseur-10-bandes) et un [filtre résonant](Plugin-Filtre-résonant) peuvent
s'y ajouter, eux aussi en plugins.

## Installer, désactiver, désinstaller

- **Installation neuve** : la console ne montre que les vumètres et le gain d'entrée. Ajouter le plugin
  *Égaliseur paramétrique* depuis l'onglet *Plugins*, puis l'**activer** : la carte **Égaliseur paramétrique**
  apparaît dans la **Console**.
- **Mise à jour** depuis une version où l'égaliseur faisait partie de la console : le plugin est
  installé et activé tout seul au premier démarrage de la page, **réglages conservés** : rien ne change pour le son.
- **Désactiver** le plugin retire l'égaliseur du son et de la console, en gardant ses réglages ; le moteur ne le
  calcule plus. Le **désinstaller** remet les bandes à zéro.
- La carte du plugin (onglet *Plugins*) montre les bandes en service, avec deux boutons :
  **Bypass** et **Remise à zéro**.

## Les bandes

| Bande               | Forme             | Gain         | Fréquence       | Largeur Q                    |
|---------------------|-------------------|--------------|-----------------|------------------------------|
| **1 · Graves**      | plateau ou cloche | −12 à +12 dB | 20 Hz à 2 kHz   | 0,3 à 5 (0,3 à 2 en plateau) |
| **2 · Bas-médium**  | cloche            | −12 à +12 dB | 40 Hz à 8 kHz   | 0,3 à 5                      |
| **3 · Haut-médium** | cloche            | −12 à +12 dB | 200 Hz à 16 kHz | 0,3 à 5                      |
| **4 · Aigus**       | plateau ou cloche | −12 à +12 dB | 1 à 20 kHz      | 0,3 à 5 (0,3 à 2 en plateau) |

Une **cloche** agit autour de sa fréquence ; sa largeur Q dit sur quelle étendue (Q petit : large). Un **plateau**
relève ou baisse tout ce qui est en dessous (bande 1) ou au-dessus (bande 4) de sa fréquence. Passer de l'un à
l'autre ne fait pas de clic : la bande repasse par 0 dB.

## Les commandes

- **Boutons rotatifs** : glisser vers le haut ou le bas, molette, flèches du clavier (Maj : réglage fin),
  double-clic pour revenir à la valeur par défaut.
- **Courbe de réponse** : les pastilles **1** à **4** se déplacent à la souris ou au doigt (molette : gain,
  Maj + molette : largeur Q). La courbe montre la réponse totale et, en trait fin, celle de chaque bande.
- **Kill** : coupe la zone de fréquences de la bande (−40 dB), comme le *kill* d'une table de mixage ; ses réglages
  sont conservés. Une cloche très creusée a des flancs larges (environ −0,4 dB cinq octaves plus loin pour Q = 1) ;
  un plateau coupé supprime tout le grave (ou l'aigu) au-delà de sa fréquence.
- **ON/BYP** : met la bande hors service (0 dB) sans perdre ses réglages.
- **Indicateur** à côté du gain de chaque bande : niveau du son en sortie autour de la bande (une octave autour de
  sa fréquence ; en plateau, tout ce que couvre le plateau). Il montre ce qu'un réglage change vraiment : une bande
  coupée voit son indicateur tomber. Calculé seulement tant qu'une page l'affiche (carte dépliée, onglet *Console*
  ouvert).
- **Bypass** : le son passe sans égaliseur paramétrique (les gains d'entrée et de sortie restent appliqués), avec un
  fondu de 20 ms. Identique au bit près à ce que fournit la carte (voyant **BitPerfect** allumé) si les gains d'entrée
  et de sortie sont à 0 dB, si l'égaliseur 10 bandes est absent, à plat ou lui aussi en bypass, et le filtre résonant absent ou en
  bypass.
- **↺** (icône de l'en-tête de la carte, deux appuis : le premier arme le bouton 3 s) : bandes à 0 dB, kill et bypass des bandes relâchés (fréquences, largeurs et
  formes conservées).

## Préréglages

Trois boutons **1** **2** **3** et **Rec** dans l'en-tête de la carte (visibles aussi carte repliée) :
- un appui **rappelle** le préréglage (pour chaque bande : forme, gain, fréquence, largeur, kill et bypass, sans toucher au bypass) ; le numéro du préréglage en cours est
  allumé tant qu'on n'a rien changé ; le survol d'un numéro montre son nom et ses réglages ;
- **Rec** puis un numéro **enregistre** le réglage en cours dans ce préréglage (Rec de nouveau, Échap ou 8 s sans
  choix : annulé).

Préréglages d'usine : 1 loudness, 2 voix, 3 chaleur. Ils sont gardés sur le Pi par le plugin (communs à tous les navigateurs). La carte
du plugin (onglet *Plugins*) a les mêmes boutons, ainsi que **Préréglages d'usine** (plugin Égaliseur paramétrique 1.1.0 ou plus
récent ; avec une version plus ancienne, les boutons de la console restent grisés).

Jusqu'à la page 2.33 (moteur 2.7), le **gain général** faisait partie de cet égaliseur : bouton *Sortie* de la carte,
rangé dans les préréglages, sans effet plugin désactivé ou en bypass. C'est maintenant le gain de sortie de la carte
*Niveaux* ([Page web](Page-web#gain-dentrée-et-gain-général)) ; un préréglage enregistré avant le garde sans le rappeler.

## Enregistrement des réglages

Les changements s'appliquent **en direct** (environ 20 ms entre le geste et le son sur un Pi 2, transitions lissées) et sont **enregistrés
automatiquement** 2 s après le dernier réglage, dans `/etc/default/audiopitx-eq` : ils sont conservés au
redémarrage et compris dans la [sauvegarde de la configuration](Sauvegarde-et-entretien).

Plusieurs commandes à la fois (deux navigateurs, l'appli, le plugin MIDI) : chacune n'envoie que le réglage touché,
sans écraser ceux des autres, et reprend leurs changements dès qu'on ne la touche plus.

Mise à jour depuis l'ancien égaliseur 3 bandes (vban-pi) : `install.sh` conserve l'ancien réglage dans
`/etc/default/audiopitx-eq.3bandes` et remet l'égaliseur à plat.

## Conseils

- Commencez **à plat** et corrigez par petites touches (±3 dB) : un égaliseur rattrape un défaut, il ne remplace pas
  une bonne source.
- Si vous relevez des bandes, **baissez le gain général** d'autant (carte *Niveaux*, à droite) : le voyant de
  saturation de sortie ne doit pas s'allumer.
- Pour mesurer la carte ADC seule (plugin [Analyse audio](Plugin-Analyse-audio)), mettez l'égaliseur en **bypass**
  et le gain d'entrée à 0 dB.

Détails du calcul (filtres, charge du processeur) : [Fonctionnement interne](Fonctionnement-interne#moteur-audio).
