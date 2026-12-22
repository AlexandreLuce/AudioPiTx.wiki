**En bref** : ajoute à la console un **filtre passe-bas, passe-haut ou passe-bande**, de 12 ou 24 dB par octave,
avec **fréquence**, **résonance** et **gain** réglables, appliqué au son en direct après les égaliseurs. Pas de page
propre : tout se règle dans la console, dans l'[appli Android](Appli-Android) ou avec la
[surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI) (balayage « DJ » compris).

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : la carte **Filtre résonant** apparaît dans la
**Console**, **en bypass** : activer le plugin ne change pas le son tant qu'on ne met pas le filtre en service.

- **Type** : passe-bas (coupe les aigus), passe-haut (coupe les graves) ou passe-bande (ne garde qu'une bande autour
  de la fréquence, 0 dB au centre).
- **Pente** : 12 ou 24 dB par octave au-delà de la coupure.
- **Fréquence** : 20 Hz à 20 kHz (au plus 0,45 × la fréquence d'échantillonnage).
- **Résonance** : 0 à 100 %. À 0 %, aucune bosse (réponse de Butterworth, −3 dB à la coupure) ; à 100 %, une bosse
  de **+21,6 dB** à la coupure (Q 12), le « sifflement » des filtres de synthétiseur. En passe-bande, la résonance
  rend la bande plus étroite (Q 0,71 à 12), sans changer le niveau au centre.
- **Gain** : −24 à +12 dB, appliqué au son filtré seulement. La carte affiche le **gain maximal** du réglage : au-delà
  de +6 dB, baisser le gain si la sortie sature (voyant de saturation des vumètres de sortie).
- **Courbe** : réponse du filtre réglé ; la **glisser** règle la fréquence (à l'horizontale) et la résonance (à la
  verticale, en haut : 100 %).
- La carte du plugin (onglet *Plugins*) montre son réglage et a trois boutons : **Bypass**, **Type suivant** et
  **Réglages par défaut** (passe-bas 1 kHz, 12 dB, résonance 25 %, gain 0 dB, bypass).

Tous les changements (bouton tourné, type, pente, bypass) se font **sans clic** : réglages lissés sur 10 ms ; type
ou pente changés et bypass par un fondu de 20 ms.

## Préréglages

Trois boutons **1** **2** **3** et **Rec** dans l'en-tête de la carte (visibles aussi carte repliée) :
- un appui **rappelle** le préréglage (type, pente, fréquence, résonance et gain, sans toucher au bypass) ; le numéro du préréglage en cours est
  allumé tant qu'on n'a rien changé ; le survol d'un numéro montre son nom et ses réglages ;
- **Rec** puis un numéro **enregistre** le réglage en cours dans ce préréglage (Rec de nouveau, Échap ou 8 s sans
  choix : annulé).

Préréglages d'usine : 1 sourdine (passe-bas 700 Hz, 24 dB), 2 téléphone (passe-bande 1,5 kHz), 3 coupe-graves (passe-haut 200 Hz, 24 dB). Ils sont gardés sur le Pi par le plugin (communs à tous les navigateurs). La carte
du plugin (onglet *Plugins*) a les mêmes boutons, ainsi que **Préréglages d'usine** (plugin Filtre résonant 1.1.0 ou plus
récent ; avec une version plus ancienne, les boutons de la console restent grisés).

## Avec la surface de contrôle MIDI

Le [plugin MIDI](Plugin-Surface-de-contrôle-MIDI) (1.2.0 ou plus) propose, dans le groupe *Filtre résonant* :
fréquence, résonance, gain, bypass, type suivant, pente 24 dB, et un **balayage DJ** sur un seul bouton :

- au **milieu**, filtre neutre (bypass) ;
- vers la **gauche**, passe-bas de 20 kHz à 60 Hz ;
- vers la **droite**, passe-haut de 20 Hz à 10 kHz.

Le passage du passe-bas au passe-haut au milieu se fait par un fondu, sans clic. La résonance reste celle réglée
(un autre bouton peut la piloter).

## BitPerfect

Le filtre en bypass (ou le plugin désactivé), les égaliseurs en bypass (ou absents) et le gain d'entrée à 0 dB, la sortie du
moteur est **identique au bit près** aux 24 bits de la carte : le voyant **BitPerfect** de la carte *Niveaux* est
allumé (voir [Page web](Page-web)). Filtre en service, le son est recalculé puis arrondi à 24 bits.

## Désactiver, désinstaller

- **Désactiver** le plugin retire le filtre du son et de la console, en gardant ses réglages.
- Le **désinstaller** remet ses réglages par défaut.

## Mesures

- **Réponse** (tests du moteur, `engine/test_dsp.c`) : 3 types × 2 pentes × 3 résonances × 7 fréquences, écart à la
  réponse théorique au plus **0,014 dB**. Balayage très rapide de la fréquence (20 Hz ↔ 20 kHz en 0,07 s) et de la
  résonance (0 ↔ 100 %), types changés en même temps : stable, sans valeur aberrante.
- **En vrai** (Pi 3, WM8782, disque de signaux de test, pistes de réponse en fréquence) : voir le tableau ci-dessous.
- **Charge** (Pi 2, 96 kHz / 24 bits, calcul seul) : **+1,1 %** d'un cœur en 12 dB, **+1,8 %** en 24 dB quand
  l'égaliseur paramétrique est réglé ; au plus +3,3 % s'il est en bypass. Plugin lui-même : négligeable (il ne fait
  que publier son état).

**Mesure en vrai** (Pi 3, carte WM8782, 96 kHz / 24 bits, sons purs du disque de test, outil
`tools/bilan-sonore/mesure_filtre.py` : niveau de sortie moins niveau d'entrée de chaque son, 1 768 relevés en 8 min).
Tous les points sont à **±0,1 dB** de la théorie, sauf ceux noyés dans le bruit de fond (au-delà de −80 dB) et un point
du passe-bande à +0,2 dB :

| Réglage                                              | Mesuré (théorie), dB                                                      |
|------------------------------------------------------|---------------------------------------------------------------------------|
| Passe-bas 12 dB, 1 kHz, résonance 0                  | 1 kHz −3,00 (−3,01) · 2 kHz −12,35 (−12,32) · 4 kHz −24,20 (−24,19) · 19 kHz −53,55 (−53,61) |
| Passe-haut 24 dB, 1 kHz, résonance 50 %, gain −12 dB | 1 kHz −5,35 (−5,38) · 500 Hz −35,20 (−35,23) · 250 Hz −59,90 (−60,02)     |
| Passe-bande 12 dB, 2 kHz, résonance 50 %             | 2 kHz 0,00 (0,00) · 1 kHz −13,05 (−13,04) · 20 Hz −49,35 (−49,30)          |
| Passe-bas 24 dB, 4 kHz, résonance 100 %, gain −24 dB | 4 kHz −7,75 (−7,75) · 8 kHz −47,75 (−47,76) · 16 kHz −75,15 (−75,22)      |

## Comment ça marche

Un plugin ne reçoit qu'une copie du son et ne peut pas le modifier : le filtrage est fait par le **moteur audio** (en
C, comme les égaliseurs), après l'égaliseur 10 bandes. Le plugin déclare ce traitement dans son `plugin.json`
(`"dsp": ["filter"]`) ; la page web le met en service tant que le plugin est activé (`FLT_ON`).

Le filtre est un **filtre à variables d'état** à intégrateurs trapézoïdaux (A. Simper) : même réponse que les filtres
du « Audio EQ Cookbook », mais son état reste juste quand les coefficients changent à chaque instant. Balayer la
fréquence ou la résonance ne fait ni clic ni « zip », même à Q 12. Coefficients recalculés toutes les 32 trames,
seulement quand un réglage bouge. En 24 dB par octave : deux étages, Q de Butterworth (0,54) pour le premier et
résonance sur le second (de 1,31 à 12).

Réglages (clés de `/api/eq`) : `flt_bypass`, `flt_type` (0 passe-bas, 1 passe-haut, 2 passe-bande), `flt_slope`
(0 = 12 dB, 1 = 24 dB), `flt_freq` (Hz), `flt_res` (%), `flt_gain` (dB) ; `flt_on` est écrit par la page seule.

Voir aussi : [Égaliseur](Égaliseur), [Égaliseur 10 bandes](Plugin-Égaliseur-10-bandes), [Plugins](Plugins).
