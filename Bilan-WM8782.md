**En bref** : la carte WM8782 a été mesurée sur un Raspberry Pi 3 avec un lecteur CD, un préampli Rotel et un disque
de signaux de test. Le préampli règle le niveau : la carte n'a pas de potentiomètre. La chaîne est **très linéaire,
plate et peu distordue**. Sa réponse varie de moins de 0,7 dB entre 20 Hz et 19 kHz, et sa THD est de −90 dB à fort
niveau. Son **bruit de fond**, −85 dBFS RMS, soit **82 dB de dynamique** (85 dB pondérés A), vient du **préampli** :
c'est la limite de la mesure, pas celle de la carte (100 dB A selon sa fiche technique).

Le bilan a aussi trouvé un **défaut du Raspberry Pi**, corrigé dans l'émetteur 1.13. Le Pi peut prendre la trame I2S
avec un échantillon de décalage, ce qui inverse les voies gauche et droite. Il a aussi conduit à sept corrections du
plugin [Analyse audio](Plugin-Analyse-audio) (1.1.0).

![Bilan sonore de la carte WM8782 : réponse en fréquence plate à 0,7 dB près de 20 Hz à 19 kHz, bruit de fond à −129 dB/Hz avec raies à 50, 100 Hz et 6 kHz, THD+N limitée par le bruit, THD de −90 dB à fort niveau, diaphonie de −88 dB à 1 kHz](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/bilan-wm8782.png)

## Conditions

| Élément             | Réglage                                                                                   |
|---------------------|-------------------------------------------------------------------------------------------|
| Pi et carte         | Raspberry Pi 3 modèle B, carte WM8782 à quartz (maître), alimentée par le Pi, Wi-Fi seul   |
| Format              | 96 kHz / 24 bits, stéréo                                                                   |
| AudioPiTx           | 0.9.0 (émetteur 1.12), gain d'entrée 0 dB, égaliseur et égaliseur 10 bandes en **bypass** : flux transmis au bit près |
| Source              | Lecteur CD Yamaha CD-S300, sortie ligne (2 V à 0 dBFS selon le constructeur)               |
| Préampli            | Rotel, entre le lecteur et la carte : il règle le niveau, la carte n'ayant pas de potentiomètre ; câbles RCA |
| Signaux             | CD-R de 32 plages (44,1 kHz / 16 bits) : silence, sinus de 1 kHz de −70 à −1 dBFS, une seule voie, bruit rose, 14 fréquences de 20 Hz à 19 kHz, intermodulation, opposition de phase |

Le disque tournait en boucle (un tour dure 459,9 s). La mesure couvre plus de deux tours : chaque séquence a été
mesurée deux fois, avec les mêmes résultats à quelques centièmes de dB près.

## Méthode

Disque de test, outils et mode opératoire détaillés : [Essais de qualité](Essais-de-qualité).

1. **Capture sur le Pi** de la copie du flux de l'émetteur : 990 s, aucun paquet perdu, aucun débordement.
2. **Analyse hors ligne**, indépendante du plugin :
   - recalage sur le fichier du disque, et correction de l'écart d'horloge entre le lecteur et la carte (−7,7 ppm) ;
   - sinus mesurés par moindres carrés (fondamental et harmoniques 2 à 10) ;
   - bruit sur 20 Hz – 20 kHz, aussi en pondération A ;
   - diaphonie et réponse en fréquence par interspectres, sur le bruit rose.
3. **Plugin Analyse audio** relevé toutes les 0,5 s pendant la capture, page ouverte, pour comparer ses valeurs à
   l'analyse hors ligne.

Les chiffres décrivent **toute la chaîne**, lecteur et préampli compris. Le fichier du disque lui-même a été vérifié : niveaux
exacts au centième de dB, harmoniques à −136 dBFS.

## Résultats

Valeurs gauche / droite. Un niveau « dBFS » de sinus est en amplitude (pleine échelle = 0 dBFS) ; un niveau
« dBFS RMS » est en valeur efficace, comme les vumètres (sinus pleine échelle = −3 dBFS RMS).

| Mesure                                    | Gauche          | Droite          | Remarque                                       |
|-------------------------------------------|-----------------|-----------------|------------------------------------------------|
| Gain (0 dBFS du CD → AudioPiTx)           | −2,56 dB        | −2,42 dB        | Réglé par le volume du préampli ; écart G/D 0,13 dB |
| Saturation                                | aucune          | aucune          | Jusqu'à −1 dBFS sur le CD (−3,4 dBFS à la carte) |
| Linéarité de −40 à −1 dBFS                | ±0,002 dB       | ±0,002 dB       | Gain identique à chaque marche                  |
| Linéarité à −60 / −70 dBFS                | −0,19 / −0,77 dB | −0,20 / −0,80 dB | Légère compression aux très bas niveaux      |
| Bruit de fond, 20 Hz – 20 kHz             | −84,8 dBFS RMS  | −84,8 dBFS RMS  | Silence numérique du CD, début et fin du tour   |
| Bruit pondéré A                           | −88,0 dBFS      | −88,0 dBFS      |                                                |
| Bruit, 0 – 48 kHz                         | −82,3 dBFS RMS  | −82,4 dBFS RMS  | Plat jusqu'à 45 kHz                             |
| **Dynamique** (sinus pleine échelle / bruit) | **81,8 dB** (85,0 dB A) | **81,8 dB** (85,0 dB A) | Limitée par le préampli ; fiche technique de la carte : 100 dB A |
| Composante continue                       | −127 dBFS       | −127 dBFS       | Négligeable                                     |
| Ronflement : 50 / 100 / 150 / 200 Hz      | −92,7 / −91,4 / −106 / −99 dBFS | −92,8 / −91,4 / −105 / −99 dBFS | Commun aux deux voies |
| Autres raies au silence                   | 6 000,3 Hz à −98,6 dBFS, 16,1 kHz à −101 dBFS, 302 Hz à −99 dBFS | | Parasites de la chaîne      |
| THD, 1 kHz à −20 / −6 / −1 dBFS           | −85,6 / −90,5 / −88,9 dB | −85,1 / −90,6 / −90,1 dB | Fiche technique : −93 dB à −1 dBFS |
| THD+N, 1 kHz à −20 / −6 / −1 dBFS         | −59,2 / −72,9 / −77,5 dB | −59,4 / −73,1 / −77,7 dB | Limitée par le bruit de fond       |
| THD à −10 dBFS : 31,5 Hz – 1 kHz / 4 kHz / 8 kHz | −90 à −95 / −87 / −83 dB | −90 à −96 / −87 / −83 dB | À 8 kHz : 2ᵉ harmonique (16 kHz) |
| Réponse (par rapport à 1 kHz) : 20 / 31,5 / 63 Hz | −0,67 / −0,28 / −0,07 dB | −0,68 / −0,29 / −0,07 dB |                       |
| Réponse : 125 Hz – 8 kHz                  | ±0,04 dB        | ±0,04 dB        |                                                |
| Réponse : 12,5 / 16 / 19 kHz              | −0,13 / −0,23 / −0,40 dB | −0,11 / −0,19 / −0,35 dB |                                |
| Diaphonie à 1 kHz (sinus)                 | G → D −88,3 dB  | D → G −90,9 dB  |                                                |
| Diaphonie par octave (bruit rose)         | G → D : −82 à −88 dB de 250 Hz à 1 kHz, −83 dB à 2 kHz, −81 dB à 4 kHz, −76 dB à 8 kHz, −71 dB à 16 kHz | D → G : −85 à −90 dB, puis −84, −82, −77 et −73 dB | Monte d'environ 5 dB par octave au-dessus de 1 kHz : couplage capacitif |
| Intermodulation SMPTE (60 Hz + 7 kHz, 4:1) | −77,7 dB (0,013 %) | −77,6 dB     |                                                |
| Corrélation en phase / en opposition      | +1,000 / −1,000 |                 | Après correction de la trame                    |
| Écart de temps entre voies                | < 0,03 µs       |                 | Les deux voies sont échantillonnées ensemble   |
| Polarité absolue                          | **inversée**    | **inversée**    | Voir plus bas                                  |
| Horloge de la carte                       | 95 999,53 Hz (−4,9 ppm) |         | Mesurée sur l'horloge du Pi (synchronisée par le réseau) |

## Ce que disent les résultats

**Bruit de fond.** C'est la seule limite, et elle vient du **préampli**. Le bruit est blanc et plat (−129 dB/Hz) de
500 Hz jusqu'à 45 kHz, où le filtre de décimation de l'ADC le coupe. Il ne vient donc pas du signal numérique du CD,
qui s'arrête à 22 kHz. Au-dessus de 2 kHz, il est **indépendant sur chaque voie** (cohérence 0,02) : ni
l'alimentation ni la masse communes ne l'expliquent. C'est le bruit analogique d'un étage de ligne, ici celui du
préampli Rotel. La carte seule fait donc mieux que 82 dB ; sa propre valeur reste à mesurer. La THD+N suit ce
bruit à tous les niveaux. Sur un sinus à −1 dBFS, la chaîne donne −77,5 dB, alors que le
disque permettait −90,5 dB : la limite du 16 bits n'est pas atteinte.

**Distorsion.** La THD de −89 à −91 dB à fort niveau est proche des −93 dB de la fiche technique. Aux bas niveaux,
les harmoniques restent à environ −102 dBFS quel que soit le niveau. Avec la compression de 0,8 dB à −70 dBFS, c'est
un défaut de linéarité de la chaîne : du lecteur, du préampli ou de la carte. Cette mesure seule ne permet pas de
dire lequel.

**Réponse en fréquence.** Plate à ±0,04 dB de 125 Hz à 8 kHz. La légère baisse dans le grave (−0,7 dB à 20 Hz)
correspond à un filtre passe-haut vers 8 Hz, celui des condensateurs de liaison. La baisse de −0,4 dB à 19 kHz est
inaudible.

**Niveau d'entrée.** Le volume du préampli était réglé pour que le 0 dBFS du CD arrive à −2,5 dBFS : aucune
saturation, avec 2,5 dB de marge. La WM8782 seule accepte 1 V eff. à 5 V d'alimentation, et la carte n'a pas de
réglage de niveau. Une source de 2 V branchée directement peut donc saturer : l'escalier du disque (plages 10 et 11,
à −3 et −1 dBFS) le montre. Le gain d'entrée d'AudioPiTx agit après la conversion : il ne peut pas éviter une
saturation de la carte, ni gagner de dynamique.

**Polarité inversée.** Un signal positif sur le disque sort négatif, sur les deux voies. Le lecteur, le préampli
ou la carte peuvent inverser : une mesure sans le préampli dira lequel. La polarité absolue est très peu audible ;
une option pour la remettre pourrait venir plus tard.

**Ronflement.** Les raies de 50 et 100 Hz, à −92 dBFS, sont communes aux deux voies : c'est une boucle de masse
entre les appareils (lecteur, préampli) et le Pi. Elles dépassent de 35 à 40 dB le bruit voisin, mais restent près de 10 dB sous le bruit de
fond total.

## Défauts trouvés et corrigés

### Trame I2S décalée (émetteur 1.13)

Au début de la mesure, les voies étaient **inversées**, et la voie droite avait **un échantillon d'avance** (10,4 µs).
La phase entre voies montait régulièrement de 3,75° à 1 kHz jusqu'à 71° à 19 kHz.

Le Pi est esclave I2S. À l'ouverture de la capture, son contrôleur peut ranger les échantillons en commençant par
celui de droite. Chaque trame reçue devient alors (droite n, gauche n+1). Rien ne le signale à ALSA. Sur 27
démarrages de l'émetteur, un seul était décalé.

L'émetteur 1.13 reconnaît ce décalage sur le signal lui-même. Il compare les dérivées des deux voies pour des
décalages de −1 à 2 échantillons. Quand le pic tombe exactement sur un échantillon, dans 10 fenêtres de 0,5 s sur
les 30 dernières secondes, sans fenêtre contraire, il remet les voies en ordre avec un fondu de 20 ms. Un vrai écart
d'une fraction d'échantillon, des voies sans rapport ou une seule voie ne déclenchent rien.
- **Sur le Pi 3** : trame décalée simulée, corrigée en 12 s ; aucun déclenchement en plus de deux tours du disque.
- **Tests** : `emitter/test_dsp.c`.

L'état est dans `/api/status` (`lr_fix`, `lr_switches`) et dans le journal de l'émetteur.

### Plugin Analyse audio 1.1.0

| Défaut                                                                 | Avant                         | Après                   |
|------------------------------------------------------------------------|-------------------------------|-------------------------|
| THD gonflée par le bruit tombé dans les cases des harmoniques          | −70 dB lus pour −85,6 dB réels (−20 dBFS) | « < −76,6 dB » (au plus) ; −90,1 dB lus pour −90,5 dB réels à −6 dBFS |
| THD+N gardant la trace du palier précédent                             | −42 dB pendant les paliers de fréquence | −69,5 dB (réel −69,0) |
| Faux sinus en bord de bande                                            | 76 Hz annoncés pour un sinus de 20 Hz | rien (sous 70 Hz, lire le niveau RMS) |
| Faux continu sur un sinus grave ou du bruit rose (moyenne sur 1 s)     | −60 dBFS (alerte à −60)       | −86 dBFS (moyenne sur 10 s) |
| Sinus de 1 kHz trop faible pris pour la 20ᵉ raie du secteur            | « Ronflement secteur : −46 dBFS » | ronflement réel : −91 dBFS |
| Déséquilibre mesuré pendant les plages « un seul canal »               | alertes de 1 à 7 dB           | « un seul canal », pas d'alerte |
| THD à −200 dB pour un sinus au-dessus de 10 kHz (aucune harmonique sous 20 kHz) | −200 dB             | « — »                   |

La THD tient encore compte des raies parasites qui tombent sur une harmonique. Par exemple, la raie de 6 000,3 Hz
compte comme 6ᵉ harmonique d'un sinus de 1 kHz : avec une résolution de 11,7 Hz, le plugin ne peut pas les séparer.

## Réglages conseillés

- **Émetteur 1.13 ou plus**, pour la remise en ordre automatique des voies.
- **Niveau** : régler celui de la source (préampli, sortie à volume variable) pour que ses pointes restent sous
  −1 dBFS, et laisser le gain d'entrée à 0 dB. Le gain d'entrée ne protège pas la carte de la saturation.
- **Format du flux** : avec ce bruit de fond, le 16 bits par défaut suffit. Tronquer la capture à 16 bits ne change
  ni le bruit (+0,04 dB) ni la THD : le bruit de la chaîne (deux pas du 16 bits) sert de dither. Avec une source
  moins bruyante que ce préampli, le 24 bits (`VBAN_FORMAT=24I`) garde toute la dynamique de la carte.
- Contre le ronflement de 50 et 100 Hz : tous les appareils et le Pi sur la même multiprise, câbles RCA courts, et pas
  de câble d'antenne ou de terre sur le lecteur.

## Reste à mesurer

- **Bruit de la carte seule**, entrée court-circuitée, pour connaître sa propre dynamique : le préampli limite cette
  mesure à 82 dB.
- **Sans le préampli** (source au bon niveau, ou atténuateur passif), pour attribuer la polarité inversée et la
  compression aux bas niveaux.
- **Carte PCM1802** (chantier 2 de la [feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md))
  avec le même disque et la même méthode, pour comparer les deux cartes.

Voir aussi : [Mesures](Mesures), [Plugin Analyse audio](Plugin-Analyse-audio), [Matériel](Matériel).
