**En bref** : ajoute à la console **deux filtres résonants** en série (passe-bas, passe-haut ou passe-bande, 12 ou
24 dB par octave, fréquence, résonance et gain), chacun avec son **kill**, appliqués au son en direct après les
égaliseurs. Pas de page propre : tout se règle dans la console, dans l'[appli Android](Appli-Android) ou avec la
[surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI) (balayage « DJ » compris).

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : la carte **Filtre résonant** apparaît dans la
**Console**, les deux filtres **en bypass** : activer le plugin ne change pas le son tant qu'on ne met pas un filtre en
service.

Chaque filtre (1 en rose, 2 en cyan) a les mêmes commandes :
- **Bypass** : le filtre en service ou non.
- **Type** : passe-bas (coupe les aigus), passe-haut (coupe les graves) ou passe-bande (ne garde qu'une bande autour
  de la fréquence, 0 dB au centre).
- **Pente** : 12 ou 24 dB par octave au-delà de la coupure.
- **Fréquence** : 20 Hz à 20 kHz (au plus 0,45 × la fréquence d'échantillonnage).
- **Résonance** : 0 à 100 %. À 0 %, aucune bosse (réponse de Butterworth, −3 dB à la coupure) ; à 100 %, une bosse
  de **+21,6 dB** à la coupure (Q 12), le « sifflement » des filtres de synthétiseur. En passe-bande, la résonance
  rend la bande plus étroite (Q 0,71 à 12), sans changer le niveau au centre.
- **Gain** : −24 à +12 dB, appliqué au son filtré seulement.
- **KILL** : retire ce que le filtre laisse passer, comme un isolateur de table de mixage DJ. Un passe-bas devient
  passe-haut à la même fréquence (on garde les aigus), un passe-haut devient passe-bas, un passe-bande devient un
  réjecteur de la même largeur (la bande disparaît). **Appui bref** : le kill reste enclenché jusqu'au prochain
  appui ; **appui long** (plus de 0,3 s) : il ne dure que tant qu'on appuie. Sans clic (fondu de 12 ms). Un kill
  sur un filtre en bypass ne fait rien.

**Courbe** : la réponse des deux filtres ensemble (en blanc), et celle de chacun quand les deux sont en service. Le
point de chaque filtre se **glisse** : à l'horizontale la fréquence, à la verticale la résonance (en haut : 100 %).
Le point devient rouge pendant un kill. La carte n'affiche qu'une alerte : le **gain maximal** du réglage quand il
dépasse +6 dB (baisser le gain si la sortie sature).

**↺** (en-tête) : réglages par défaut des deux filtres (filtre 1 passe-bas 1 kHz, filtre 2 passe-haut 150 Hz, 12 dB,
résonance 25 %, gain 0 dB, kills relâchés), bypass gardés ; deux appuis (le premier arme le bouton 3 s).

Tous les changements (bouton tourné, type, pente, bypass, kill) se font **sans clic** : réglages lissés sur 10 ms ;
type ou pente changés et bypass par un fondu de 20 ms.

**Mise à jour depuis la version 1** (un seul filtre) : le filtre 1 reprend le réglage d'avant, le filtre 2 est en
bypass ; les préréglages enregistrés sont repris pour le filtre 1.

## Préréglages

Trois boutons **1** **2** **3** et **Rec** dans l'en-tête de la carte (visibles aussi carte repliée) :
- un appui **rappelle** le préréglage : les **deux filtres** (lesquels sont en service, type, pente, fréquence,
  résonance et gain ; jamais les kills) ; le numéro du préréglage en cours est allumé tant qu'on n'a rien changé ; le
  survol d'un numéro montre son nom et ses réglages ;
- **Rec** puis un numéro **enregistre** le réglage en cours dans ce préréglage (Rec de nouveau, Échap ou 8 s sans
  choix : annulé).

Préréglages d'usine : 1 **Sourdine** (passe-bas 700 Hz, 24 dB), 2 **Téléphone** (passe-bas 3,2 kHz et passe-haut
400 Hz, 24 dB), 3 **Fenêtre DJ** (passe-bas 6 kHz et passe-haut 120 Hz, 24 dB, résonance 55 %). Ils sont gardés sur
le Pi par le plugin (communs à tous les navigateurs). La carte du plugin (onglet *Plugins*) a les mêmes boutons, ainsi
que bypass, kill et type suivant de chaque filtre, **Réglages par défaut** et **Préréglages d'usine**.

## Avec la surface de contrôle MIDI

Le [plugin MIDI](Plugin-Surface-de-contrôle-MIDI) propose, dans le groupe *Filtre résonant* : fréquence, résonance,
gain, bypass, type suivant, pente 24 dB et **kill** de chaque filtre (1.6.0 pour le filtre 2 et les kills), et un
**balayage DJ** sur un seul bouton (filtre 1) :

- au **milieu**, filtre neutre (bypass) ;
- vers la **gauche**, passe-bas de 20 kHz à 60 Hz ;
- vers la **droite**, passe-haut de 20 Hz à 10 kHz.

Le passage du passe-bas au passe-haut au milieu se fait par un fondu, sans clic. La résonance reste celle réglée
(un autre bouton peut la piloter). Un pad de kill réglé sur « suit la commande » ne coupe que tant qu'il est enfoncé.

## BitPerfect

Les deux filtres en bypass (ou le plugin désactivé), les égaliseurs en bypass (ou absents) et le gain d'entrée à 0 dB, la sortie du
moteur est **identique au bit près** aux 24 bits de la carte : le voyant **BitPerfect** de la carte *Niveaux* est
allumé (voir [Page web](Page-web)). Filtre en service, le son est recalculé puis arrondi à 24 bits.

## Désactiver, désinstaller

- **Désactiver** le plugin retire les filtres du son et de la console, en gardant ses réglages.
- Le **désinstaller** remet ses réglages par défaut.

## Mesures

- **Réponse** (tests du moteur, `engine/test_dsp.c`) : 3 types × 2 pentes × 3 résonances × 7 fréquences, écart à la
  réponse théorique au plus **0,014 dB**. Balayage très rapide de la fréquence (20 Hz ↔ 20 kHz en 0,07 s) et de la
  résonance (0 ↔ 100 %), types changés en même temps : stable, sans valeur aberrante.
- **En vrai** (Pi 3, WM8782, disque de signaux de test, pistes de réponse en fréquence) : voir le tableau ci-dessous.
- **Kill** (tests du moteur) : sans clic à l'enclenchement ni au relâchement ; en vrai, sur un sinus de 1 kHz : passe-bas
  12 dB à 250 Hz −24,1 dB, avec kill 0,0 dB ; passe-bande à 1 kHz avec kill **−84,5 dB** (le réjecteur efface le son).
- **Charge, deux filtres** (Pi 3, 96 kHz, moteur 2.7) : **+2,4 %** d'un cœur les deux en 24 dB ; pendant un kill tenu,
  seul le filtre complémentaire est calculé (+0,7 %).
- **Charge, un filtre** (Pi 2, 96 kHz / 24 bits, calcul seul) : **+1,1 %** d'un cœur en 12 dB, **+1,8 %** en 24 dB quand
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

Le kill calcule, à la demande, le filtre complémentaire (Butterworth, ou réjecteur de même Q pour le passe-bande),
préchauffé 6 ms sur le son puis mélangé en 12 ms ; pendant un kill tenu, le filtre principal n'est plus calculé (il
est réchauffé juste avant le relâchement).

Réglages (clés de `/api/eq`) : `flt_bypass`, `flt_type` (0 passe-bas, 1 passe-haut, 2 passe-bande), `flt_slope`
(0 = 12 dB, 1 = 24 dB), `flt_freq` (Hz), `flt_res` (%), `flt_gain` (dB), `flt_kill` ; les mêmes en `flt2_` pour le
filtre 2 ; `flt_on` est écrit par la page seule.

Voir aussi : [Égaliseur](Égaliseur), [Égaliseur 10 bandes](Plugin-Égaliseur-10-bandes), [Plugins](Plugins).
