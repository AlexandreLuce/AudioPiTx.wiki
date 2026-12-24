**En bref** : la carte PCM1802 sans quartz a été mesurée sur un Raspberry Pi 2, branchée **en direct** sur un
lecteur CD (une résistance de 22 kΩ en série sur chaque voie, sans préampli), avec le
[disque de test](Essais-de-qualité) de 71 plages. Dans le médium et l'aigu, la carte est **excellente** : THD de
−92 à −99 dB de 1 à 4 kHz, −83 dB à 20 kHz, réponse plate à 0,07 dB près de 500 Hz à 19 kHz, bruit de −146 dB/Hz
au-dessus de 2 kHz, et une **gigue de 5 à 9 ps** au J-test, dix fois plus faible que celle de la WM8782 à quartz :
l'horloge fournie par le Pi convient très bien.

Trois défauts, tous **hors de la puce** :
- une **boucle de masse** par le câble RCA : raies à 23,4 Hz et ses multiples, et à 375 Hz, qui suivent les réveils
  du Pi ; bruit de fond −71 dBFS RMS (−86,5 dB A) au lieu de −99,6 dBFS câble débranché ;
- des **graves atténués et distordus** : −1,4 dB à 63 Hz, −6,7 dB à 20 Hz, THD de −59 dB à 82 Hz et −46 dB à 21 Hz,
  sans doute les condensateurs de liaison de l'entrée de la carte ;
- une **diaphonie capacitive** qui monte de 6 dB par octave : −76 dB à 1 kHz, −49 dB à 20 kHz.

Un **second bilan**, avec une autre alimentation du Pi, gagne 1 à 2,5 dB sur le bruit (−72 dBFS RMS, −89 dB A) :
la boucle de masse reste. Voir [plus bas](#second-bilan--autre-alimentation-du-pi).

![Bilan sonore de la carte PCM1802 : réponse plate de 200 Hz à 20 kHz mais −6 dB à 20 Hz, bruit au silence fait de raies de 23,4 Hz à 375 Hz et au-delà (boucle de masse), plancher de −145 dB/Hz au-dessus de 2 kHz, THD de −46 dB à 21 Hz qui descend à −97 dB à 2 kHz, diaphonie qui monte de −80 dB à 600 Hz à −50 dB à 20 kHz](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/bilan-pcm1802.png)

## Conditions

| Élément             | Réglage                                                                                   |
|---------------------|-------------------------------------------------------------------------------------------|
| Pi et carte         | Raspberry Pi 2 modèle B, carte PCM1802 sans quartz (esclave), horloge SCKI 24,5761 MHz du Pi (GPIO4, PLLD / 20,345), alimentée par le Pi, Ethernet |
| Format              | 96 kHz / 24 bits, stéréo                                                                   |
| AudioPiTx           | moteur audio 2.7.1, gain d'entrée 0 dB, égaliseurs, filtres et effets coupés, aucun flux envoyé |
| Source              | Lecteur CD Yamaha CD-S300, sortie ligne (2 V à 0 dBFS selon le constructeur)               |
| Liaison             | Câble RCA, **résistance de 22 kΩ en série** sur chaque voie, sans préampli                 |
| Signaux             | [Disque de test](Essais-de-qualité#le-disque-de-test) v1 : 71 plages, 13 min 50 s, CD-R    |

Capture de 1 700 s sur le Pi (`capture_flux.py --tour`), soit deux tours complets, sans paquet perdu, analysée par
`analyser.py` sur un PC. Les deux tours donnent les mêmes valeurs à 0,1 dB près, et à 1 dB près pour la distorsion.
Le bruit de fond de la chaîne étant plus haut que le seuil du silence entre deux tours (−76 dBFS RMS), la capture
a été lancée avec un seuil de −69 dBFS : l'outil a depuis l'option `--seuil` et relève seul son seuil au besoin.

## Résultats

Valeurs gauche / droite, premier tour. Un niveau « dBFS » de sinus est en amplitude (pleine échelle = 0 dBFS) ; un
niveau « dBFS RMS » est en valeur efficace (sinus pleine échelle = −3 dBFS RMS).

### Niveau, bruit, distorsion à 1 kHz

| Mesure                                    | Gauche          | Droite          | Remarque                                       |
|-------------------------------------------|-----------------|-----------------|------------------------------------------------|
| Gain (0 dBFS du CD → AudioPiTx)           | −0,80 dB        | −0,69 dB        | Fixé par la résistance ; écart G/D 0,12 dB      |
| Saturation                                | aucune          | aucune          | Le disque monte à −1 dBFS (−1,8 dBFS à la carte) ; marge faible pour d'autres disques |
| Linéarité de −30 à −1 dBFS                | ±0,003 dB       | ±0,003 dB       | −0,009 dB à −40 dBFS                            |
| Linéarité à −60 / −70 dBFS                | −0,18 / −0,74 dB | −0,18 / −0,73 dB | Comme la WM8782 : le bruit et le disque en 16 bits |
| Bruit de fond, 20 Hz – 20 kHz             | −70,9 dBFS RMS  | −70,9 dBFS RMS  | Boucle de masse : voir plus bas                 |
| Bruit pondéré A                           | −86,5 dBFS      | −86,4 dBFS      | Les raies sont surtout dans le grave            |
| Bruit au-dessus de 2 kHz                  | −101,5 dBFS RMS | −101,3 dBFS RMS | −146 dB/Hz (WM8782 + préampli : −129 dB/Hz)     |
| **Dynamique** (sinus pleine échelle / bruit) | **67,9 dB** (83,5 dB A) | **67,9 dB** (83,4 dB A) | Limitée par la boucle de masse        |
| Composante continue                       | −112 dBFS       | −112 dBFS       |                                                |
| Ronflement : 50 / 100 / 150 Hz            | < −85 / < −88 / −87 dBFS | idem   | Le secteur n'est pas en cause                   |
| Raies au silence                          | 24,1 Hz −77,5 ; 93,8 Hz −75,0 ; 375 Hz −89,4 ; 750 Hz −98 dBFS | idem | Au 2ᵉ tour : 23,4 Hz, 93,4 Hz, 187,3 Hz −83 dBFS |
| Cohérence du bruit entre voies (2 – 20 kHz) | 0,08          |                 |                                                |
| THD, 1 kHz à −20 / −6 / −1 dBFS           | −87,4 / −89,9 / −83,2 dB | −86,9 / −91,5 / −81,6 dB | À 997 Hz, −6 dBFS : −92,2 / −92,8 dB |
| THD+N, 1 kHz à −20 / −6 / −1 dBFS         | −46,7 / −56,3 / −60,0 dB | −46,9 / −56,4 / −59,8 dB | Limitée par le bruit de fond        |
| Corrélation en phase / en opposition      | +1,0000 / −1,0000 |               |                                                |
| Écart de temps entre voies                | −0,12 µs        |                 |                                                |
| Polarité absolue, ordre des voies         | +, dans l'ordre | +               | Aucune « Trame I2S décalée » au journal         |

### Réponse en fréquence

| Fréquence                       | Gauche          | Droite          | Remarque                                       |
|---------------------------------|-----------------|-----------------|------------------------------------------------|
| 20 / 31,5 / 63 / 125 Hz         | −6,69 / −3,96 / −1,40 / −0,39 dB | −6,97 / −4,17 / −1,49 / −0,42 dB | Paliers de sinus à −10 dBFS, par rapport à 1 kHz |
| 500 Hz – 19 kHz                 | ±0,07 dB        | ±0,05 dB        |                                                |
| Balayage, 20 Hz / 20 kHz        | −6,03 / −0,07 dB | −6,29 / −0,02 dB | Par tiers d'octave                            |
| Multiton (31 sinus)             | −7,07 à +0,02 dB | −7,34 à +0,04 dB |                                               |

### THD et diaphonie selon la fréquence

Sinus à −6 dBFS sur une seule voie, l'autre muette. Valeurs en dB par rapport au sinus.

| Fréquence | THD G | H2 G | H3 G | THD D | Diaphonie G → D | Diaphonie D → G |
|-----------|-------|------|------|-------|-----------------|-----------------|
| 21 Hz     | −45,9 | −54,9 | −47,5 | −45,9 | < −83 | < −84 |
| 41 Hz     | −51,9 | −59,3 | −53,5 | −51,6 | < −84 | < −85 |
| 82 Hz     | −58,7 | −64,0 | −60,8 | −58,5 | < −90 | < −88 |
| 159 Hz    | −66,5 | −69,9 | −69,5 | −66,2 | < −93 | < −93 |
| 314 Hz    | −75,5 | −77,3 | −80,6 | −75,4 | −87,0 | −88,9 |
| 628 Hz    | −85,7 | −86,6 | −93,2 | −85,9 | −80,6 | −81,8 |
| 997 Hz    | −92,2 | −92,9 | −101,2 | −92,8 | −76,2 | −77,5 |
| 1 997 Hz  | −97,5 | −99,0 | −104,1 | −99,2 | −69,8 | −71,0 |
| 4 kHz     | −94,6* | −96,0 | −103,3 | −95,2* | −63,5 | −64,6 |
| 8 kHz     | −89,5* | −89,8 | −101,8 | −89,6* | −57,3 | −58,4 |
| 12,5 kHz  | −86,0 | −86,2 | −99,2 | −85,9 | −53,3 | −54,4 |
| 16 kHz    | −84,1 | −84,1 | —    | −84,0 | −51,1 | −52,2 |
| 20 kHz    | −83,3 | −83,3 | —    | −83,3 | −49,1 | −50,2 |

« * » : une raie du silence tombe sur une harmonique ; sa puissance est retirée.

### Intermodulation, gigue, horloge, impulsions

| Mesure                                     | Gauche          | Droite          | Remarque                                  |
|--------------------------------------------|-----------------|-----------------|-------------------------------------------|
| Intermodulation SMPTE (60 Hz + 7 kHz, 4:1) | −88,2 dB (0,004 %) | −88,1 dB (0,004 %) | −87,3 dB au 2ᵉ tour ; WM8782 : −78 dB |
| Intermodulation CCIF (19 + 20 kHz) : d2 à 1 kHz | −93,8 dB   | −93,7 dB        |                                           |
| CCIF : d3 à 18 / 21 kHz                    | −99,0 / −95,0 dB | −100,4 / −95,7 dB |                                        |
| J-test : plus forte raie                   | −134,6 dBc (9 188 Hz) | −135,4 dBc (9 647 Hz) | 2ᵉ tour : −131,8 / −130,6 dBc |
| Gigue correspondante                       | 5 ps crête      | 5 ps crête      | 5 à 9 ps sur les deux tours (WM8782 : 50 à 67 ps) |
| Écart d'horloge entre lecteur et carte     | −16,04 ppm      |                 | −16,05 ppm au 2ᵉ tour                     |
| Pleurage (sinus de 3 150 Hz, par 0,1 s)    | 0,006 ppm RMS, 0,016 ppm crête |  |                                      |
| Multiton : bruit et distorsion entre les sinus | −47,7 dB    | −47,9 dB        | Limité par la boucle de masse             |
| Impulsions : gain, polarité, échos         | −0,82 dB, +, aucun | −0,70 dB, +, aucun | Au-dessus de −65 dB                 |
| Salves de bruit rose : traîne (RT60)       | plus courte que celle du filtre d'octave, de 125 Hz à 8 kHz | | Pas de réverbération |

## Ce que disent les résultats

**Boucle de masse.** Le bruit de fond vient presque tout de raies sous 500 Hz : 23,44 Hz (96 000 / 4 096, la
taille du tampon de capture) et ses multiples, 375 Hz (96 000 / 256, la période de capture) et une raie qui flotte
vers 93 Hz. Elles suivent le rythme des réveils du Pi. Essais faits après le bilan, sur le flux d'écoute, lecteur
en pause :

| Essai                                             | Bruit RMS | Raies                                                |
|---------------------------------------------------|-----------|------------------------------------------------------|
| Câble branché                                     | −75 dBFS  | ~92,7 Hz −80 dBFS, 187,5 et 375 Hz vers −92 dBFS      |
| Période du moteur 512 au lieu de 256              | −74 dBFS  | 187,5 Hz (96 000 / 512) monte à −86 dBFS              |
| Câble débranché côté Pi                           | **−99,6 dBFS** | toutes sous −132 dBFS ; 50 Hz à −122 dBFS        |

Le courant du Pi varie à chaque réveil ; une part revient par la tresse du câble RCA vers le lecteur, et crée une
petite tension dans la masse de la carte, là où l'entrée mesure. Seule, entrée ouverte, la carte est propre :
−99,6 dBFS RMS. Le même parasite avait été vu avec un préampli Rotel entre le lecteur et la carte (−62 dBFS RMS),
et disparaissait lui aussi câble débranché. La charge du processeur n'y change rien : c'est le rythme des réveils
qui compte. Pistes : brancher le Pi et la source sur la même multiprise ; relier la masse de l'entrée RCA à une
broche GND du Pi par un fil court et gros ; ou un isolateur de masse (transformateur) sur la liaison RCA.

**Grave.** La réponse tombe sous 200 Hz (−6,7 dB à 20 Hz), et la THD y monte de 6 à 7 dB par octave vers le grave
(−46 dB à 21 Hz), avec des harmoniques impaires fortes (H3, H5, H7). C'est la signature de petits condensateurs de
liaison, sans doute céramiques, à l'entrée de la carte : la tension à leurs bornes grandit vers le grave, et une
céramique distord sous tension. La résistance en série abaisse la coupure : avec le Rotel (sortie de faible
impédance), la chute atteignait −12,5 dB à 20 Hz. Remplacer ces condensateurs par des modèles à film de 2,2 à 4,7 µF
devrait corriger la réponse et la distorsion.

**Diaphonie.** Elle monte de 6 dB par octave au-dessus de 500 Hz : un couplage capacitif de quelques picofarads
entre les deux voies, côté haute impédance (la résistance de 22 kΩ et l'entrée de la carte). Raccourcir les fils
après les résistances, les écarter, ou attaquer la carte sous plus faible impédance (pont diviseur, par exemple
10 kΩ en série et 10 kΩ vers la masse) la réduirait.

**Médium et aigu.** De 500 Hz à 20 kHz, la carte fait mieux que la WM8782 : THD de −92 à −99 dB de 1 à 4 kHz et
−83 dB à 20 kHz (WM8782 : −71 dB), intermodulation SMPTE −88 dB (−78 dB), bruit blanc de −146 dB/Hz (la chaîne
WM8782 avec préampli : −129 dB/Hz).

**Horloge.** Malgré l'absence de quartz, le J-test ne montre que des raies à −131 – −135 dBc, soit 5 à 9 ps de
gigue : l'horloge SCKI que le Pi tire de sa PLL est propre. L'écart avec le lecteur (−16 ppm) est stable à 0,01 ppm.

**Niveau.** Avec 22 kΩ, le 0 dBFS du CD arrive à −0,75 dBFS (−0,4 dBFS avec la seconde alimentation). Pour la marge habituelle (−2,5 dBFS), il faudrait
environ 30 à 33 kΩ, d'après l'impédance d'entrée de la carte déduite de cette mesure (vers 20 kΩ).

## Second bilan : autre alimentation du Pi

Même chaîne, même méthode, deux tours de plus (0 paquet perdu), une heure plus tard, après avoir changé le bloc
d'alimentation du Pi 2. Seuil du silence entre deux tours : −69 dBFS (`--seuil -69`).

| Mesure                                   | Première alimentation | Seconde alimentation | Remarque                    |
|------------------------------------------|-----------------------|----------------------|-----------------------------|
| Bruit de fond, 20 Hz – 20 kHz            | −70,9 dBFS RMS        | −72,0 / −72,5 dBFS RMS (1ᵉʳ / 2ᵉ tour) | Boucle de masse toujours là |
| Bruit pondéré A                          | −86,5 dBFS            | −89,0 / −89,3 dBFS   |                             |
| **Dynamique**                            | 67,9 dB (83,5 dB A)   | 69,0 dB (86,0 dB A)  |                             |
| Raies : 23,4 / 46,9 / ~93 Hz             | −77,5 / — / −75,0 dBFS | −75,9 / −80,9 / −77,0 dBFS |                     |
| Raies : 187 / 375 / 750 Hz               | −83 / −89,4 / −98,3 dBFS | — / −93,7 / −101,5 dBFS | La part liée à la période baisse |
| Cohérence du bruit entre voies (2 – 20 kHz) | 0,08               | 0,16                 |                             |
| Gain de la chaîne (1 kHz)                | −0,80 / −0,69 dB      | −0,44 / −0,32 dB     | Pleine échelle de la carte = 0,6 × son 5 V : le nouveau bloc donne environ 4 % de moins |
| THD à 997 Hz, −6 dBFS                    | −92,2 / −92,8 dB      | −94,7 / −95,8 dB     |                             |
| THD à 1 kHz, −1 dBFS                     | −83,2 / −81,6 dB      | −81,0 / −79,0 dB     |                             |
| THD+N à 1 kHz, −3 / −1 dBFS              | −60,0 / −60,0 dB      | −62,0 / −58,6 dB     |                             |
| Multiton : bruit et distorsion           | −47,7 dB              | −50,0 dB             |                             |
| Gigue (J-test)                           | 5 à 9 ps              | 4 à 7 ps             |                             |
| Écart d'horloge avec le lecteur          | −16,04 ppm            | −16,18 ppm           | Pi et lecteur un peu plus chauds |
| Réponse, THD selon la fréquence, diaphonie, intermodulation | | identiques à 0,1 dB près (THD dans le grave à 1 dB près) | Propres à la carte |

La seconde alimentation réduit surtout les raies liées à la période de capture (375 Hz, 187 Hz) ; celles de
23,4 Hz et de 93 Hz restent. Le courant du Pi passe toujours en partie par le câble RCA : la solution reste du côté
de la masse (fil de masse direct, multiprise commune, isolateur), pas de l'alimentation.

## Réglages conseillés

Pour brancher une source au niveau ligne sur la carte. Ces réglages découlent des mesures ci-dessus. Ils n'ont pas
encore été refaits et mesurés après correction : les gains annoncés sont des estimations.

| Réglage | Conseil | Ce qu'on peut en attendre |
|---------|---------|---------------------------|
| **Résistance en série** sur chaque voie | **30 à 33 kΩ** pour une source de 2 V à 0 dBFS (lecteur CD) ; l'entrée de la carte fait environ 20 kΩ | 0 dBFS du CD vers −2,5 dBFS, la marge habituelle ; 22 kΩ ne laisse que 0,4 à 0,75 dB |
| **Masse** | Relier la masse de l'entrée RCA à une broche GND du Pi par un fil court et gros ; brancher le Pi et la source sur la même multiprise ; sinon, un isolateur de masse (transformateur) sur la liaison RCA | Supprimer les raies de 23,4 Hz × n, ~93 Hz et 375 Hz : de −72 dBFS RMS vers le −99,6 dBFS de la carte seule |
| **Alimentation du Pi** | Un bloc de bonne qualité, stable : la pleine échelle de la carte suit son 5 V | Baisse des raies liées à la période (375, 187 Hz) ; ne suffit pas contre la boucle de masse |
| **Condensateurs de liaison** de la carte | Les remplacer par des condensateurs à film de 2,2 à 4,7 µF (soudure) | Grave plat dès 20 Hz et THD du grave au niveau du médium, au lieu de −6,7 dB et −46 dB à 20 Hz |
| **Câblage** après les résistances | Fils courts, voies écartées ; ou un pont diviseur (par exemple 10 kΩ en série, 10 kΩ vers la masse) pour attaquer la carte sous plus faible impédance | Diaphonie dans l'aigu plus faible (aujourd'hui −49 dB à 20 kHz) ; avec le pont, recalculer le niveau |
| **Préampli** entre la source et la carte | Inutile avec un lecteur CD ; s'il y en a un, sa masse ajoute un chemin à la boucle | Avec le Rotel : bruit −62 dBFS RMS et −12,5 dB à 20 Hz |
| **Horloge** | Rien à faire : SCKI tirée du Pi convient (4 à 9 ps de gigue) | — |
| **Logiciel** | Gain d'entrée 0 dB, 96 kHz / 24 bits ; rien de plus propre à la carte | — |

Pour vérifier un changement : refaire le bilan avec le [disque de test](Essais-de-qualité#le-disque-de-test) (deux
tours, `capture_flux.py --tour 1700`, puis `analyser.py`), en ne changeant qu'une chose à la fois. Si le bruit de
fond reste au-dessus de −76 dBFS RMS, ajouter `--seuil -69`.

## Fichiers

Captures des deux bilans (FLAC), journaux, sortie d'`analyser.py` (texte et JSON) et essais sur le bruit :
conservés hors du dépôt, avec le fichier du disque de test.

Voir aussi : [Mesures](Mesures) · [Bilan WM8782](Bilan-WM8782) · [Essais de qualité](Essais-de-qualité) ·
[Branchement PCM1802](Branchement-PCM1802)
