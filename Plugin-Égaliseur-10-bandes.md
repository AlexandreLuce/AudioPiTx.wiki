**En bref** : ajoute à la console, sous l'égaliseur paramétrique, un **égaliseur graphique** de 10 bandes (une par
octave, de 31 Hz à 16 kHz), avec un indicateur de niveau par bande, **À plat** et **Bypass**. Pas de page propre :
tout se règle dans la console.

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : l'égaliseur apparaît dans la **Console**.

- Bandes : 31, 63, 125, 250, 500 Hz, 1, 2, 4, 8 et 16 kHz ; **±12 dB** par pas de 0,5 dB.
- Boutons rotatifs comme ceux du paramétrique : glisser, molette, flèches, double-clic : 0 dB. Changements appliqués
  en direct, sans clic, enregistrés avec le reste de l'égaliseur.
- **Indicateurs** : niveau du son de chaque bande en sortie (après les deux égaliseurs), une octave de large.
  Calculés seulement tant qu'une page les affiche (carte dépliée, onglet *Console* ouvert).
- La carte du plugin (onglet *Plugins*) montre son état (en service, en bypass, bandes réglées) et a deux boutons :
  **Bypass** et **À plat**. Le [plugin MIDI](Plugin-Surface-de-contrôle-MIDI) et l'[appli Android](Appli-Android)
  peuvent aussi le piloter.

## Préréglages

Trois boutons **1** **2** **3** et **Rec** dans l'en-tête de la carte (visibles aussi carte repliée) :
- un appui **rappelle** le préréglage (les dix bandes, sans toucher au bypass) ; le numéro du préréglage en cours est
  allumé tant qu'on n'a rien changé ; le survol d'un numéro montre son nom et ses réglages ;
- **Rec** puis un numéro **enregistre** le réglage en cours dans ce préréglage (Rec de nouveau, Échap ou 8 s sans
  choix : annulé).

Préréglages d'usine : 1 loudness, 2 voix, 3 rock. Ils sont gardés sur le Pi par le plugin (communs à tous les navigateurs). La carte
du plugin (onglet *Plugins*) a les mêmes boutons, ainsi que **Préréglages d'usine** (plugin Égaliseur 10 bandes 1.1.0 ou plus
récent ; avec une version plus ancienne, les boutons de la console restent grisés).

## Avec l'égaliseur paramétrique

Il agit **après** l'égaliseur paramétrique (s'il est installé), et chacun a son bypass : les deux marchent ensemble
ou séparément. Le pied de la console dit lequel agit sur le son.

## Désactiver, désinstaller

- **Désactiver** le plugin retire l'égaliseur du son et de la console, en gardant ses réglages.
- Le **désinstaller** les remet à plat.

## Comment ça marche

Un plugin ne reçoit qu'une copie du son et ne peut pas le modifier : le filtrage est fait par l'**émetteur** (en C,
comme le paramétrique). Le plugin déclare ce traitement dans son `plugin.json` (`"dsp": ["geq10"]`) ; la page web le
met en service tant que le plugin est activé, et le plugin lui-même ne fait que publier son état et répondre à ses
boutons. Bandes à 0 dB et bypass établi : rien n'est calculé. Charge du processeur :
[Mesures](Mesures#processeur).

Voir aussi : [Égaliseur](Égaliseur), [Plugins](Plugins).
