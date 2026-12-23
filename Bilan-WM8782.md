**En bref** : la carte WM8782 a été mesurée sur un Raspberry Pi 3 avec un lecteur CD, un préampli Rotel et le
[disque de test](Essais-de-qualité) de 71 plages. Le préampli règle le niveau : la carte n'a pas de potentiomètre. La
chaîne est **très linéaire, plate et peu distordue**. Sa réponse varie de moins de 0,7 dB entre 20 Hz et 19 kHz,
et sa THD est de −89 à −95 dB à fort niveau dans le grave et le médium. Son **bruit de fond**, −84,5 dBFS RMS, soit
**81,5 dB de dynamique** (85 dB pondérés A), vient de l'amont de la carte : préampli ou lecteur. La **carte seule**,
entrée court-circuitée, fait **91 dB de dynamique** (94,9 dB pondérés A), 5 dB sous sa fiche technique (100 dB A).

Dans l'aigu, la 2ᵉ harmonique et la diaphonie montent d'environ 6 dB par octave, jusqu'à −71 et −69 dB à 20 kHz.
L'intermodulation CCIF reste vers −100 dB, et la gigue du J-test à 50 – 67 ps crête. L'écart d'horloge entre le
lecteur et la carte est stable à 0,01 ppm près.

Le bilan a trouvé deux défauts, corrigés :
- une **fausse correction de la trame I2S** par le moteur audio 2.4, pendant 30 s à chaque tour du disque (moteur 2.4.1) ;
- une **THD trop optimiste** dans l'outil d'analyse, qui écartait des harmoniques réelles (`analyser.py`).

Un premier bilan, fait avec un disque de 32 plages, avait trouvé la **trame I2S décalée** du Raspberry Pi (émetteur
1.13) et sept défauts du plugin [Analyse audio](Plugin-Analyse-audio) (1.1.0). Ses résultats sont confirmés.

![Bilan sonore de la carte WM8782 : réponse plate à 0,7 dB près de 20 Hz à 19 kHz, bruit de fond vers −129 dB/Hz avec raies à 50, 100 Hz et 6 kHz, THD+N limitée par le bruit, THD de −90 dB à fort niveau, bruit de la carte seule 10 dB plus bas, THD et diaphonie qui montent de 6 dB par octave au-dessus de 1 kHz, raies du J-test à −113 – −115 dBc](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/bilan-wm8782.png)

## Conditions

| Élément             | Réglage                                                                                   |
|---------------------|-------------------------------------------------------------------------------------------|
| Pi et carte         | Raspberry Pi 3 modèle B, carte WM8782 à quartz (maître), alimentée par le Pi, Wi-Fi seul   |
| Format              | 96 kHz / 24 bits, stéréo                                                                   |
| AudioPiTx           | moteur audio 2.4, gain d'entrée 0 dB, égaliseurs, filtre et effets en **bypass** : flux transmis au bit près |
| Source              | Lecteur CD Yamaha CD-S300, sortie ligne (2 V à 0 dBFS selon le constructeur)               |
| Préampli            | Rotel, entre le lecteur et la carte, câbles RCA. Volume réglé pour que le 0 dBFS du CD arrive à −2,5 dBFS |
| Signaux             | [Disque de test](Essais-de-qualité#le-disque-de-test) v1 : 71 plages, 13 min 50 s, CD-R (44,1 kHz / 16 bits) |

Le disque tournait en boucle : un tour dure 833,5 s, retour du lecteur au début compris. La capture dure 29 min 45 s,
soit deux tours complets et le début d'un troisième. Les deux tours donnent les mêmes valeurs à quelques centièmes
de dB près, et à 1 dB près pour la distorsion.

## Méthode

Disque de test, outils et mode opératoire détaillés : [Essais de qualité](Essais-de-qualité).

1. **Niveau** réglé avec `regler_niveau.py` (voir [Régler le niveau](Essais-de-qualité#régler-le-niveau)). Le
   volume du préampli avait bougé de 5 dB depuis le premier bilan : la chaîne amplifiait de 2,4 dB, et la marche à
   −1 dBFS saturait. Deux gestes sur le bouton ont ramené le gain à −2,6 dB.
2. **Capture sur le Pi** de la copie du flux du moteur (`capture_flux.py`), en FLAC 24 bits. Deux enregistrements
   qui se recouvrent sur 115 s, identiques au bit près sur ce recouvrement, ont été mis bout à bout.
3. **Fausse correction de trame annulée** sur la capture : le moteur 2.4 avait inversé les voies pendant 30 s à
   chaque tour (voir [plus bas](#fausse-correction-de-trame-moteur-241)).
4. **Analyse hors ligne** par `analyser.py`, sur un PC :
   - recalage sur le fichier du disque, à l'échantillon près, et correction de l'écart d'horloge entre le lecteur et
     la carte (−7,7 ppm) ;
   - sinus mesurés par moindres carrés (fondamental et harmoniques 2 à 10) ; la puissance d'une raie déjà présente au
     silence est retirée de l'harmonique qui tombe dessus (valeurs marquées « * ») ;
   - bruit sur 20 Hz – 20 kHz, aussi en pondération A ;
   - réponse et diaphonie par les balayages, intermodulation, J-test, impulsions.
5. **Bruit de la carte seule** : entrée de la carte court-circuitée (gauche et droite reliées à la masse), mêmes
   réglages d'AudioPiTx, 120 s du flux en 24 bits, analysées par `analyser.py --silence`.

Les chiffres décrivent **toute la chaîne**, lecteur et préampli compris, sauf ceux de la carte seule.

## Résultats

Valeurs gauche / droite, premier tour. Un niveau « dBFS » de sinus est en amplitude (pleine échelle = 0 dBFS) ; un
niveau « dBFS RMS » est en valeur efficace, comme les vumètres (sinus pleine échelle = −3 dBFS RMS).

### Niveau, bruit, distorsion à 1 kHz

| Mesure                                    | Gauche          | Droite          | Remarque                                       |
|-------------------------------------------|-----------------|-----------------|------------------------------------------------|
| Gain (0 dBFS du CD → AudioPiTx)           | −2,56 dB        | −2,42 dB        | Réglé par le volume du préampli ; écart G/D 0,13 dB |
| Saturation                                | aucune          | aucune          | Jusqu'à −1 dBFS sur le CD (−3,6 dBFS à la carte) |
| Linéarité de −30 à −1 dBFS                | ±0,001 dB       | ±0,001 dB       | Gain identique à chaque marche ; −0,008 dB à −40 dBFS |
| Linéarité à −60 / −70 dBFS                | −0,20 / −0,75 dB | −0,20 / −0,74 dB | Légère compression aux très bas niveaux (−0,17 / −0,71 dB au 2ᵉ tour) |
| Bruit de fond, 20 Hz – 20 kHz             | −84,5 dBFS RMS  | −84,6 dBFS RMS  | Silence numérique du CD, début et fin du tour   |
| Bruit pondéré A                           | −88,0 dBFS      | −88,0 dBFS      |                                                |
| Bruit, 0 – 48 kHz                         | −82,2 dBFS RMS  | −82,3 dBFS RMS  |                                                |
| **Dynamique** (sinus pleine échelle / bruit) | **81,5 dB** (85,0 dB A) | **81,6 dB** (85,0 dB A) | Limitée par le préampli ; fiche technique de la carte : 100 dB A |
| Composante continue                       | −129 dBFS       | −128 dBFS       | Négligeable                                     |
| Ronflement : 50 / 100 / 150 / 200 Hz      | −93,6 / −89,9 / −103 / −96 dBFS | −94,0 / −90,0 / −103 / −96 dBFS | Commun aux deux voies |
| Autres raies au silence                   | 302 Hz : −94,6 dBFS ; 604 Hz, 1 974 Hz, 3, 6 et 9 kHz : −104 à −109 dBFS | | Du lecteur ou du préampli : absentes de la carte seule |
| THD, 1 kHz à −20 / −6 / −1 dBFS           | −86,8 / −93,1 / −89,3 dB * | −86,2 / −93,1 / −90,3 dB * | Fiche technique : −93 dB à −1 dBFS ; à 997 Hz, −6 dBFS : −91,5 / −91,4 dB |
| THD+N, 1 kHz à −20 / −6 / −1 dBFS         | −58,8 / −72,7 / −77,1 dB | −59,0 / −72,9 / −77,3 dB | Limitée par le bruit de fond       |
| Corrélation en phase / en opposition      | +1,0000 / −1,0000 |               |                                                |
| Écart de temps entre voies                | 0,024 µs        |                 | Les deux voies sont échantillonnées ensemble   |
| Polarité absolue                          | **inversée**    | **inversée**    | Voir plus bas                                  |

### Carte seule, entrée court-circuitée

| Mesure                                    | Gauche          | Droite          | Remarque                                       |
|-------------------------------------------|-----------------|-----------------|------------------------------------------------|
| Bruit de fond, 20 Hz – 20 kHz             | −94,0 dBFS RMS  | −93,7 dBFS RMS  | 9,5 dB sous celui de la chaîne                  |
| Bruit pondéré A                           | −97,9 dBFS      | −97,7 dBFS      |                                                |
| Bruit, 0 – 48 kHz                         | −91,5 dBFS RMS  | −91,3 dBFS RMS  |                                                |
| **Dynamique** (sinus pleine échelle / bruit) | **91,0 dB** (94,9 dB A) | **90,7 dB** (94,7 dB A) | Fiche technique : 100 dB A |
| Bruit par bande : 20 – 200 Hz / 0,2 – 2 kHz / 2 – 20 kHz / 20 – 43 kHz | −98,4 / −103,4 / −96,8 / −96,0 dBFS RMS | −98,0 / −103,1 / −96,6 / −95,9 dBFS RMS | Blanc au-dessus de 2 kHz : −139,5 dB/Hz |
| Ronflement : 50 / 100 Hz                  | −97,5 / −103,2 dBFS | −97,1 / −102,8 dBFS | Avec la chaîne : −93,6 / −89,9 dBFS      |
| Autres raies                              | aucune          | aucune          | Celles de la chaîne (302 Hz, 3, 6, 9 kHz…) restent sous −123 dBFS |
| Composante continue                       | −127 dBFS       | −127 dBFS       |                                                |
| Cohérence du bruit entre voies (2 – 20 kHz) | 0,07          |                 | Bruit presque indépendant d'une voie à l'autre |
| Ondulation du bruit au-dessus de 3 kHz    | ±0,7 dB, période 3,3 kHz | ±0,7 dB  | Une part du bruit se répète 0,30 ms plus tard |
| Flux tronqué à 16 bits                    | +0,3 dB (+0,5 dB A) | +0,3 dB (+0,5 dB A) | Le bruit vaut 0,9 pas du 16 bits RMS      |

### Réponse en fréquence

| Fréquence                       | Gauche          | Droite          | Remarque                                       |
|---------------------------------|-----------------|-----------------|------------------------------------------------|
| 20 / 31,5 / 63 Hz               | −0,67 / −0,28 / −0,07 dB | −0,68 / −0,29 / −0,07 dB | Paliers de sinus à −10 dBFS, par rapport à 1 kHz |
| 125 Hz – 8 kHz                  | ±0,04 dB        | ±0,04 dB        |                                                |
| 12,5 / 16 / 19 kHz              | −0,13 / −0,23 / −0,40 dB | −0,11 / −0,19 / −0,35 dB |                                |
| Balayage, 20 Hz / 20 kHz        | −0,57 / −0,38 dB | −0,58 / −0,33 dB | Par tiers d'octave                            |
| Multiton (31 sinus)             | −0,70 à +0,01 dB | −0,71 à +0,01 dB | Même courbe                                   |

### THD et diaphonie selon la fréquence

Sinus à −6 dBFS sur une seule voie, l'autre muette. La THD compte les harmoniques jusqu'à 43 kHz (0,45 fois la
fréquence d'échantillonnage). Valeurs en dB par rapport au sinus.

| Fréquence | THD G | H2 G | H3 G | THD D | Diaphonie G → D | Diaphonie D → G |
|-----------|-------|------|------|-------|-----------------|-----------------|
| 21 Hz     | −94,0 | −107,8 | −94,6 | −94,0 | −89,3 | −90,6 |
| 82 Hz     | −94,4 | −110,0 | −95,0 | −93,3 | −87,4 | −89,0 |
| 314 Hz    | −94,9 | −109,7 | −95,5 | −94,0 | −89,2 | −91,3 |
| 997 Hz    | −91,5* | −95,7 | −94,1 | −91,4* | −88,3 | −90,6 |
| 1 997 Hz  | −89,8 | −91,4 | −95,8 | −89,2 | −86,2 | −87,8 |
| 4 kHz     | −85,1* | −85,6 | −95,7 | −84,6* | −82,4 | −84,6 |
| 8 kHz     | −79,2 | −79,5 | −92,7 | −79,3 | −77,4 | −79,6 |
| 12,5 kHz  | −75,7 | −75,8 | −92,9 | −75,6 | −73,2 | −75,6 |
| 16 kHz    | −73,5 | −73,5 | —    | −73,4 | −71,0 | −73,5 |
| 20 kHz    | −71,4 | −71,4 | —    | −71,5 | −68,8 | −71,4 |

Le disque a aussi 41, 159 et 628 Hz : mêmes valeurs que leurs voisines. Les balayages passent vite sur chaque
fréquence : leur diaphonie est surtout sous le bruit de fond, puis −71 dB à 16 kHz et −70 dB à 20 kHz (G → D).

### Intermodulation, gigue, horloge, impulsions

| Mesure                                     | Gauche          | Droite          | Remarque                                  |
|--------------------------------------------|-----------------|-----------------|-------------------------------------------|
| Intermodulation SMPTE (60 Hz + 7 kHz, 4:1) | −77,8 dB (0,013 %) | −78,0 dB (0,013 %) |                                    |
| Intermodulation CCIF (19 + 20 kHz) : d2 à 1 kHz | −109 dB    | −102 dB         | −104,5 / −99,4 dB au 2ᵉ tour ; par rapport à l'un des sinus |
| CCIF : d3 à 18 / 21 kHz                    | −100 / −104 dB  | −102 / −109 dB  |                                           |
| J-test : plus forte raie (10 795 Hz)       | −115,2 dBc      | −112,8 dBc      | −123,8 dBc sur le disque ; 2ᵉ tour : −112,6 / −113,0 dBc |
| Gigue correspondante                       | 50 ps crête     | 66 ps crête     | 50 à 67 ps sur les deux tours             |
| Écart d'horloge entre lecteur et carte     | −7,69 ppm       |                 | −7,70 ppm au 2ᵉ tour                      |
| Pleurage (sinus de 3 150 Hz, par 0,1 s)    | 0,008 ppm RMS, 0,020 ppm crête |  |                                      |
| Multiton : bruit et distorsion entre les sinus | −61,3 dB    | −61,5 dB        | Par rapport à la puissance des 31 sinus   |
| Impulsions : gain, polarité                | −2,67 dB, −     | −2,52 dB, −     |                                           |
| Impulsions : échos                         | aucun au-dessus de −65 dB | aucun   | La chaîne n'ajoute pas d'écho             |
| Salves de bruit rose : traîne (RT60)       | plus courte que celle du filtre d'octave, de 125 Hz à 8 kHz | | Pas de réverbération |

## Ce que disent les résultats

**Bruit de fond.** C'est la limite principale de la chaîne, et il vient de l'amont de la carte. Avec le lecteur et
le préampli, le bruit est blanc et plat (−129 dB/Hz) de 500 Hz jusqu'à 45 kHz, où le filtre de décimation de l'ADC
le coupe. Il ne vient donc pas du signal numérique du CD, qui s'arrête à 22 kHz. Au-dessus de 2 kHz, il est
**indépendant sur chaque voie** (cohérence 0,013) : c'est le bruit analogique d'un étage de ligne, celui du préampli
ou du lecteur. La THD+N suit ce bruit à tous les niveaux. Sur un sinus à −1 dBFS, la chaîne donne −77 dB, alors que
le disque permettait −90,5 dB : la limite du 16 bits n'est pas atteinte.

**Carte seule.** Entrée court-circuitée, la carte a un bruit blanc de −139,5 dB/Hz au-dessus de 2 kHz, 10 dB sous
celui de la chaîne : **91 dB de dynamique, 94,9 dB pondérés A**. C'est 5 dB sous les 100 dB A de la fiche technique,
qui décrit la puce dans les conditions du fabricant ; ici s'ajoutent la carte et son alimentation par le Pi. Ce
bruit reste presque indépendant d'une voie à l'autre (cohérence 0,07). Dans le grave, le ronflement en fait une bonne
part : sans les raies de 50 et 100 Hz, le bruit de 20 Hz à 20 kHz serait de −95,5 dBFS RMS. Les raies de 302 Hz, de
3, 6 et 9 kHz et de 1 974 Hz disparaissent : elles venaient du lecteur ou du préampli.

Au-dessus de 3 kHz, ce bruit ondule de ±0,7 dB, avec une période de 3,3 kHz : une part du bruit (corrélation 0,15) se
répète 0,30 ms plus tard. Ce n'est pas un écho du signal, puisque les impulsions du disque n'en montrent aucun : c'est
une perturbation de rythme régulier, dont la source reste à trouver. Elle compte pour moins de 1 dB du bruit.

**Distorsion selon le niveau.** À −1 dBFS, la THD de −89 à −90 dB est proche des −93 dB de la fiche technique ; la
2ᵉ harmonique domine. De −20 à −1 dBFS, elle reste entre −86 et −93 dB, et les deux tours concordent à 1 dB près.
De −70 à −40 dBFS, les harmoniques impaires (3, 5 et 7) gardent la même amplitude quel que soit le niveau, entre −105
et −111 dBFS : la THD lue monte à −59 dB à −40 dBFS et à −30 dB à −70 dBFS. Ces harmoniques d'amplitude fixe, avec la
compression de 0,7 dB à −70 dBFS, montrent un défaut de linéarité de la chaîne près du zéro, déjà vu au premier
bilan : du lecteur, du préampli ou de la carte. Elles restent plus de 20 dB sous le bruit de fond.

Pile à 1 kHz, les harmoniques 3, 6 et 9 tombent sur des raies parasites du lecteur ou du préampli (absentes de la
carte seule), à 3, 6 et 9 kHz. Pendant la
lecture, celle de 3 kHz monte vers −105 dBFS, contre −108 dBFS au silence : la soustraire ne suffit pas tout à fait.
Le sinus de 997 Hz évite ces raies et donne la valeur la plus sûre : −91,5 dB à −6 dBFS (H2 −95,7 dB, H3 −94,1 dB).

**Distorsion selon la fréquence.** Jusqu'à 600 Hz, la THD est plate, vers −94 dB, et la 3ᵉ harmonique domine.
Au-dessus de 1 kHz, la 2ᵉ harmonique monte d'environ 6 dB par octave, jusqu'à −71 dB à 20 kHz. Une simple courbure
de la caractéristique donnerait une intermodulation CCIF du même ordre que cette 2ᵉ harmonique, vers −71 dB. Elle
est à −100 à −109 dB, 30 dB plus bas. C'est le comportement d'une **capacité qui varie avec la tension** (condensateur
céramique de filtrage, ou entrée de l'ADC vue à travers une résistance) : le défaut est proportionnel à la fréquence
du produit, 40 kHz pour la 2ᵉ harmonique d'un sinus de 20 kHz, 1 kHz pour le produit CCIF. Ce modèle prévoit
−103 dB. Le lecteur, le préampli ou la carte peuvent en être la cause : la mesure sans préampli le dira. Les produits
audibles, eux, restent vers −100 dB.

**Diaphonie.** De −87 à −91 dB jusqu'à 1 kHz, puis elle monte d'environ 6 dB par octave jusqu'à −69 dB (G → D) et
−71 dB (D → G) à 20 kHz : c'est un couplage capacitif entre les voies. La gauche passe dans la droite 1,5 à 2,5 dB
plus fort que l'inverse. L'image stéréo ne demande que quelques dizaines de dB de séparation.

**Réponse en fréquence.** Plate à ±0,04 dB de 125 Hz à 8 kHz. La légère baisse dans le grave (−0,7 dB à 20 Hz)
correspond à un filtre passe-haut vers 8 Hz, celui des condensateurs de liaison. La baisse de −0,4 dB à 19 kHz est
inaudible. Les paliers de sinus, les balayages et le multiton donnent la même courbe.

**Gigue.** Les raies du J-test à 11 025 ± 229,7 Hz dépassent de 7 à 11 dB celles que porte déjà le disque (le carré
de 1 bit du signal a lui-même des harmoniques à ces fréquences). Elles valent une gigue de 50 à 67 ps crête, liée aux
données du disque. La carte a son propre quartz, sans lien avec ces données : ces raies viennent très probablement
de la conversion du lecteur. C'est une valeur faible pour un lecteur CD.

**Horloge.** L'écart entre le lecteur et la carte, −7,7 ppm, est le même qu'au premier bilan, et ne varie pas sur
30 min (−7,69 et −7,70 ppm). Le pleurage, 0,008 ppm RMS, est nul en pratique : deux horloges à quartz.

**Niveau d'entrée.** Le volume du préampli était réglé pour que le 0 dBFS du CD arrive à −2,5 dBFS : aucune
saturation, avec 2,5 dB de marge. La WM8782 seule accepte 1 V eff. à 5 V d'alimentation, et la carte n'a pas de
réglage de niveau. Une source de 2 V branchée directement peut donc saturer : l'escalier du disque (plages 11 et 12,
à −3 et −1 dBFS) le montre. Le gain d'entrée d'AudioPiTx agit après la conversion : il ne peut pas éviter une
saturation de la carte, ni gagner de dynamique.

**Polarité inversée.** Un signal positif sur le disque sort négatif, sur les deux voies : sinus, balayages et
impulsions le confirment. Le lecteur, le préampli ou la carte peuvent inverser : une mesure sans le préampli dira
lequel. La polarité absolue est très peu audible ; une option pour la remettre pourrait venir plus tard.

**Ronflement.** Les raies de 50 et 100 Hz, vers −90 dBFS crête, sont communes aux deux voies. La carte seule en a
déjà un peu (−97,5 dBFS à 50 Hz, −103 dBFS à 100 Hz) ; le reste, surtout à 100 Hz, vient d'une boucle de masse entre
les appareils (lecteur, préampli) et le Pi. Ensemble, elles restent environ 8 dB sous le bruit de fond total.

**Écho et réverbération.** Les impulsions ne montrent aucun écho au-dessus de −65 dB, et les salves de bruit rose
s'arrêtent net. La chaîne seule n'ajoute rien : les essais du plugin [Écho et réverbération](Plugin-Écho-et-réverbération)
partent d'une base propre.

### Par rapport au premier bilan

| Mesure                         | Premier bilan (32 plages) | Ce bilan (71 plages) |
|--------------------------------|---------------------------|----------------------|
| Gain G / D                     | −2,56 / −2,42 dB          | −2,56 / −2,42 dB     |
| Bruit, 20 Hz – 20 kHz          | −84,8 dBFS RMS            | −84,5 dBFS RMS       |
| Bruit pondéré A                | −88,0 dBFS                | −88,0 dBFS           |
| Ronflement 50 / 100 Hz         | −92,7 / −91,4 dBFS        | −93,6 / −89,9 dBFS   |
| Raie de 6 kHz                  | −98,6 dBFS                | −104,8 dBFS          |
| THD à 1 kHz, −6 dBFS (G)       | −90,5 dB                  | −93,1 dB *           |
| Linéarité à −70 dBFS (G)       | −0,77 dB                  | −0,75 dB             |
| SMPTE (G)                      | −77,7 dB                  | −77,8 dB             |
| Diaphonie à 1 kHz (G → D)      | −88,3 dB                  | −88,3 dB             |
| Écart d'horloge                | −7,7 ppm                  | −7,7 ppm             |

\* La raie parasite de 6 kHz tombe sur la 6ᵉ harmonique du sinus de 1 kHz. Au premier bilan, elle était 6 dB plus
forte et comptait entière dans la THD : à elle seule, elle valait −90 dB. Sa puissance mesurée au silence en est
maintenant retirée.

## Défauts trouvés et corrigés

### Fausse correction de trame (moteur 2.4.1)

Le moteur audio 2.4 a inversé les voies, en décalant la droite d'un échantillon, pendant 31 s à **chaque tour** du
disque : « Trame I2S décalée… corrigée », puis retour à la normale. Cela commençait sur la plage 66 (sinus de
20 kHz sur la voie droite seule) et durait jusqu'aux impulsions (plage 68).

Sur la voie gauche ne restait que la diaphonie, à −70 dB. À 20 kHz, cette diaphonie déphasée ressemblait, pour le
détecteur, au même signal décalé d'un échantillon. Le détecteur compare les dérivées des deux voies, normalisées,
sans regarder leur niveau. Il a vu 10 fenêtres concordantes et a « corrigé ».

Le moteur 2.4.1 ne donne plus d'avis quand les énergies des deux voies diffèrent de plus de 20 dB.
- **Tests** : `engine/test_dsp.c`, sinus de 20 kHz et de 12,5 kHz sur une voie, avec la diaphonie à −70 dB en retard
  d'un échantillon sur l'autre. Le moteur 2.4 échoue ; le 2.4.1 passe tous les tests sur le Pi 3.
- **Sur la capture**, la correction a été annulée hors ligne. Le fondu de 20 ms a été inversé par moindres carrés,
  puis gauche(n) = droite(n), droite(n) = gauche(n + 1). Le sinus de 20 kHz qui reste dans la voie gauche
  reconstruite est 72 dB sous le sinus, au niveau de la diaphonie elle-même.

### Raies parasites et THD (`analyser.py`)

La première version de l'outil retirait de la THD toute harmonique qui tombait sur une raie déjà présente au silence.
Pour un sinus de 1 kHz, cela écartait les harmoniques 3, 6, 8 et 9, à cause des raies de 3, 6, 8 et 9 kHz, et la
vraie distorsion avec elles. Résultats :
- la THD à 1 kHz, −6 dBFS, paraissait 3 dB meilleure que celle du sinus de 997 Hz, qui évite ces raies ;
- les deux tours différaient jusqu'à 10 dB, à −20 dBFS.

Désormais, la puissance de la raie mesurée au silence est retirée de celle de l'harmonique, sans retirer
l'harmonique ; la valeur reste marquée « * ». Les deux tours concordent à 1 dB près, et l'écart avec 997 Hz tombe à
1,5 dB.

### Trame I2S décalée (émetteur 1.13)

Trouvé au premier bilan. Au début de la mesure, les voies étaient **inversées**, et la voie droite avait **un
échantillon d'avance** (10,4 µs). La phase entre voies montait régulièrement de 3,75° à 1 kHz jusqu'à 71° à 19 kHz.

Le Pi est esclave I2S. À l'ouverture de la capture, son contrôleur peut ranger les échantillons en commençant par
celui de droite. Chaque trame reçue devient alors (droite n, gauche n+1). Rien ne le signale à ALSA. Sur 27
démarrages de l'émetteur, un seul était décalé.

L'émetteur 1.13 reconnaît ce décalage sur le signal lui-même. Il compare les dérivées des deux voies pour des
décalages de −1 à 2 échantillons. Quand le pic tombe exactement sur un échantillon, dans 10 fenêtres de 0,5 s sur
les 30 dernières secondes, sans fenêtre contraire, il remet les voies en ordre avec un fondu de 20 ms. Un vrai écart
d'une fraction d'échantillon, des voies sans rapport ou (depuis le moteur 2.4.1) une seule voie ne déclenchent rien.
- **Sur le Pi 3** : trame décalée simulée, corrigée en 12 s.
- **Tests** : `engine/test_dsp.c`.

L'état est dans `/api/status` (`lr_fix`, `lr_switches`) et dans le journal du moteur.

### Plugin Analyse audio 1.1.0

Trouvé au premier bilan, en relevant les valeurs du plugin pendant la capture :

| Défaut                                                                 | Avant                         | Après                   |
|------------------------------------------------------------------------|-------------------------------|-------------------------|
| THD gonflée par le bruit tombé dans les cases des harmoniques          | −70 dB lus pour −85,6 dB réels (−20 dBFS) | « < −76,6 dB » (au plus) ; −90,1 dB lus pour −90,5 dB réels à −6 dBFS |
| THD+N gardant la trace du palier précédent                             | −42 dB pendant les paliers de fréquence | −69,5 dB (réel −69,0) |
| Faux sinus en bord de bande                                            | 76 Hz annoncés pour un sinus de 20 Hz | rien (sous 70 Hz, lire le niveau RMS) |
| Faux continu sur un sinus grave ou du bruit rose (moyenne sur 1 s)     | −60 dBFS (alerte à −60)       | −86 dBFS (moyenne sur 10 s) |
| Sinus de 1 kHz trop faible pris pour la 20ᵉ raie du secteur            | « Ronflement secteur : −46 dBFS » | ronflement réel : −91 dBFS |
| Déséquilibre mesuré pendant les plages « un seul canal »               | alertes de 1 à 7 dB           | « un seul canal », pas d'alerte |
| THD à −200 dB pour un sinus au-dessus de 10 kHz (aucune harmonique sous 20 kHz) | −200 dB             | « — »                   |

Le plugin, lui, compte encore dans la THD les raies parasites qui tombent sur une harmonique. Par exemple, la raie de
6 000 Hz compte comme 6ᵉ harmonique d'un sinus de 1 kHz : avec une résolution de 11,7 Hz, il ne peut pas les séparer.

La version 1.2.0 mesure aussi le bruit selon AES17. Installée sur ce Pi 3, entrée court-circuitée, elle lit
−94,1 / −94,0 dBFS (20 Hz – 20 kHz), −97,9 / −97,8 dBFS (A), une plage dynamique de 91,1 / 91,0 dB et une raie de
50 Hz à −97,8 dBFS : à 0,3 dB près les valeurs de la [carte seule](#carte-seule-entrée-court-circuitée).

## Réglages conseillés

- **Moteur audio 2.4.1 ou plus** : remise en ordre automatique des voies, sans fausse correction.
- **Niveau** : régler celui de la source (préampli, sortie à volume variable) pour que ses pointes restent sous
  −1 dBFS, avec `regler_niveau.py` et le disque de test, et laisser le gain d'entrée à 0 dB. Le gain d'entrée ne
  protège pas la carte de la saturation. Revérifier le niveau avant chaque bilan : un bouton de volume bouge.
- **Format du flux** : le 16 bits par défaut suffit. Avec cette chaîne, tronquer la capture à 16 bits ne change ni
  le bruit (+0,04 dB) ni la THD : le bruit de la chaîne (deux pas du 16 bits) sert de dither. Même pour la carte
  seule, le flux 16 bits (bits de poids fort gardés) n'ajoute que 0,3 dB de bruit (0,5 dB A) : son propre bruit
  (0,9 pas du 16 bits) sert encore de dither. Le 24 bits (`VBAN_FORMAT=24I`) garde ces derniers dixièmes.
- Contre le ronflement de 50 et 100 Hz : tous les appareils et le Pi sur la même multiprise, câbles RCA courts, et pas
  de câble d'antenne ou de terre sur le lecteur.

## Reste à mesurer

- **Sans le préampli** (source au bon niveau, ou atténuateur passif), pour attribuer la polarité inversée, la
  compression aux bas niveaux et la 2ᵉ harmonique qui monte dans l'aigu.
- **Source de la perturbation de 0,30 ms** dans le bruit de la carte seule (Pi, alimentation, Wi-Fi) : par exemple
  carte alimentée à part, ou Pi en Ethernet.
- **Horloge de la carte** par rapport à une référence (95 999,53 Hz, soit −4,9 ppm, au premier bilan, mesurés sur
  l'horloge du Pi synchronisée par le réseau).
- **Carte PCM1802** (chantier 2 de la [feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md))
  avec le même disque et la même méthode, pour comparer les deux cartes.

Voir aussi : [Mesures](Mesures), [Plugin Analyse audio](Plugin-Analyse-audio), [Matériel](Matériel).
