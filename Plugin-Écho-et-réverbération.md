**En bref** : ajoute à la console un **écho** (temps, répétitions, tonalité, ping-pong, tap tempo) et une
**réverbération** (taille, durée, amortissement, pré-délai), appliqués au son en direct après le filtre résonant, avec
**cinq préréglages**. Pas de page propre : tout se règle dans la console ou avec la
[surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI).

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : la carte **Écho et réverbération** apparaît dans la
**Console**, **en bypass** : activer le plugin ne change pas le son tant qu'on ne retire pas le bypass.

Le son direct passe toujours à 0 dB ; l'écho puis la réverbération y ajoutent leur « retour » (l'écho est donc
réverbéré, comme avec deux pédales en série).

**Écho**
- **Niveau** : 0 à 100 % (100 % : premier écho aussi fort que le son). À 0 %, l'écho est éteint.
- **Temps** : 10 ms à 2 s entre deux échos. La carte donne aussi le tempo correspondant (BPM à la noire). Tourner le
  bouton fait **glisser** la tête de lecture, comme sur un écho à bande : la hauteur des répétitions change pendant le
  mouvement, sans clic, puis le temps se fixe exactement.
- **Tap** : taper sur le bouton au rythme de la musique (deux fois ou plus) règle le temps sur l'intervalle moyen.
- **Répétitions** : 0 à 95 %, le niveau de chaque répétition par rapport à la précédente. Au-delà de 85 %, la carte
  prévient que la sortie peut saturer.
- **Tonalité** : 500 Hz à 20 kHz, passe-bas appliqué à chaque répétition : elles deviennent de plus en plus sombres.
- **Stéréo** ou **Ping-pong** : en ping-pong, le son (mis en mono) part à gauche, puis les répétitions alternent
  gauche, droite, gauche…

**Réverbération**
- **Niveau** : 0 à 100 % (100 % : traîne de même énergie que le son). À 0 %, la réverbération est éteinte.
- **Taille** : de la petite pièce (0 %) à la grande salle (100 %).
- **Durée** : 0,2 à 10 s, la durée réelle de la traîne (RT60 : temps pour baisser de 60 dB), dans les graves et les
  médiums. Changer la durée ne change pas le niveau de la traîne.
- **Amortissement** : 0 à 100 %, raccourcit la traîne dans les aigus (à 100 %, la durée à 4 kHz n'est plus que 8 % de
  la durée réglée). Le graphique la montre en pointillés.
- **Pré-délai** : 0 à 250 ms entre le son et le début de la traîne.

**Graphique** : son direct (gris), échos (bleus ; en ping-pong, bleus à gauche et roses à droite) et enveloppe de la
traîne, de 0 à −60 dB.

**Bypass** : il coupe les **envois**, pas les retours : les répétitions de l'écho et la traîne de la réverbération déjà
lancées s'éteignent d'elles-mêmes (pastille **TRAÎNE** dans la carte tant qu'elles durent). Une fois la traîne passée
sous le dernier bit des 24, le moteur ne calcule plus rien et la sortie redevient identique au bit près (au plus 30 s
après le bypass : au-delà, la traîne est coupée par un fondu). Ramener un niveau à 0 % fait de même pour cet effet.

Tous les changements se font sans clic : réglages lissés sur 10 ms, ping-pong par un fondu de 20 ms ; taille et
pré-délai glissent comme le temps de l'écho.

## Préréglages

Cinq boutons **1** à **5** sous les réglages :
- un appui **rappelle** le préréglage (écho et réverbération, sans toucher au bypass) ; le numéro du préréglage en
  cours est allumé tant qu'on n'a rien changé ;
- **Rec** puis un numéro **enregistre** le réglage en cours dans ce préréglage (Rec de nouveau, Échap ou 8 s sans
  choix : annulé).

Préréglages d'usine : 1 petite pièce, 2 grande salle, 3 cathédrale, 4 écho à bande, 5 ping-pong. Ils sont gardés sur
le Pi par le plugin (communs à tous les navigateurs et à la surface MIDI). La carte du plugin (onglet *Plugins*) a les
mêmes boutons, ainsi que **Préréglages d'usine**, **Bypass**, **Ping-pong** et **Réglages par défaut**.

## Avec la surface de contrôle MIDI

Le [plugin MIDI](Plugin-Surface-de-contrôle-MIDI) (1.3.0 ou plus) propose, dans le groupe *Écho et réverbération* :
- boutons rotatifs : niveau, temps, répétitions et tonalité de l'écho ; niveau, taille, durée, amortissement et
  pré-délai de la réverbération ;
- pads : bypass, ping-pong, **tap tempo**, **préréglages 1 à 5** et **Rec** (Rec puis un pad de préréglage :
  enregistrement).

Les niveaux étant des envois, un bouton de niveau ramené à zéro laisse finir les échos en cours (« echo out » des
mixages DJ).

## BitPerfect

Plugin désactivé, ou en bypass une fois la traîne finie (ou niveaux à 0 %), avec les égaliseurs et le filtre en bypass
et le gain d'entrée à 0 dB : la sortie du moteur est **identique au bit près** aux 24 bits de la carte (voyant
**BitPerfect** de la carte *Niveaux*, voir [Page web](Page-web)).

## Désactiver, désinstaller

- **Désactiver** le plugin coupe les retours en 20 ms et retire la carte de la console, en gardant les réglages.
- Le **désinstaller** remet ses réglages par défaut.

## Mesures

Tests du moteur (`engine/test_dsp.c`, `FX_ONLY=1` pour ceux-là seuls), Pi 2, 96 kHz :

| Mesure | Résultat |
|---|---|
| Temps de l'écho | à la trame près (le filtre de tonalité ajoute moins d'une trame de retard de phase) |
| Niveau des répétitions | à 0,01 dB de la théorie ; tonalité : −1,94 dB mesuré pour −1,93 dB attendu |
| RT60 réglée 0,5 / 2 / 6 s | 0,510 / 2,004 / 5,999 s ; tailles 0 et 100 % : 1,001 et 3,002 s pour 1 et 3 s |
| RT60 à 4 kHz, amortissement | 1,18 s pour 1,08 s attendu (12 % près) ; 250 Hz : 1,99 s pour 2 s |
| Énergie de la traîne | à ±0,5 dB du son qui entre, quelles que soient la durée et la taille |
| Bypass | répétitions et traîne s'éteignent, puis sortie identique au bit près |

Sur le signal réel (Pi 3, WM8782, sons purs du disque de [Essais de qualité](Essais-de-qualité)) : l'écho
mesuré au début de chaque son, de 4 à 19 kHz, donne une **1re répétition à 0,1 % près** du niveau réglé (0,5003
pour 0,5 ; 0,2504 pour 0,25), un déphasage de moins de 0,05° (retard exact), et une 2e répétition de 0,2501 pour
0,25 avec 50 % de répétitions. La décroissance de la réverbération après un son pur est cohérente avec la durée
réglée (0,53 s pour 0,5 s), mais un sinus seul n'excite que quelques modes : leurs battements rendent cette mesure
imprécise (±20 %, même sur le moteur seul). Les salves de bruit rose et les impulsions du [disque de test](Essais-de-qualité#les-71-plages) sont faites
pour la mesurer précisément.

Charge du moteur en service, Pi 2 à 96 kHz / 24 bits (part d'un cœur) :

| Réglage | Charge |
|---|---|
| Plugin en bypass, traîne finie | 15,5 % (rien de plus que sans le plugin) |
| Écho | 21,2 % |
| Écho et réverbération | 35,2 % |

Le calcul seul (banc des tests) coûte 4 % d'un cœur pour l'écho et 12 % pour la réverbération.

## Comment ça marche

Un plugin ne reçoit qu'une copie du son et ne peut pas le modifier : l'écho et la réverbération sont calculés par le
**moteur audio** (en C), après le filtre résonant. Le plugin déclare ce traitement dans son `plugin.json`
(`"dsp": ["echo"]`) ; la page web le met en service tant que le plugin est activé (`FX_ON`).

- **Écho** : une ligne à retard par voie (2 s au plus), contre-réaction avec un passe-bas à un pôle (trapézoïdal) pour
  la tonalité. Temps arrêté : retard entier, sans interpolation ; temps changé : la longueur rejoint la nouvelle valeur
  en ~50 ms, vitesse de lecture tenue entre 0,5 et 1,5 fois la normale.
- **Réverbération** : pré-délai, 4 diffuseurs passe-tout par voie, puis un **réseau de 8 lignes bouclées** par une
  matrice de Hadamard (sans perte), de 37 à 85 ms à taille 100 % (20 % de cela à taille 0). Le gain de chaque ligne
  est calculé d'après sa longueur pour que la durée réglée soit la vraie RT60 ; un passe-bas à un pôle par ligne fixe
  la durée à 4 kHz (amortissement). La gauche entre dans les lignes paires et en ressort, la droite dans les
  impaires : l'image stéréo est gardée au début de la traîne. Calcul par tranches de 32 trames, ligne par ligne.
- Lignes à retard en nombres à virgule de 32 bits, réservées au démarrage du moteur (environ 3 Mo à 96 kHz, mémoire
  réellement occupée seulement une fois l'effet en service).

Réglages (clés de `/api/eq`) : `fx_bypass` ; `echo_level` (%), `echo_time` (ms), `echo_fb` (%), `echo_tone` (Hz),
`echo_ping` (0 ou 1) ; `rev_level` (%), `rev_size` (%), `rev_time` (s), `rev_damp` (%), `rev_pre` (ms) ; `fx_on` est
écrit par la page seule. Le relevé des niveaux du moteur (`/api/level`) indique dans `fx` si l'écho et la
réverbération sont en calcul (traîne comprise). Préréglages : actions `preset1` à `preset5`, `save1` à `save5` et
`factory` du plugin (`POST /api/plugins`, `{"action": "command", "id": "echo", "command": "preset2"}`).

Voir aussi : [Filtre résonant](Plugin-Filtre-résonant), [Égaliseur](Égaliseur), [Plugins](Plugins).
