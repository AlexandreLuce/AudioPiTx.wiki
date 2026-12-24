**En bref** : pour mesurer une carte ADC, on lit un disque de signaux de test sur un lecteur CD branché à l'entrée
ligne du Pi. On lit ensuite les résultats sur la page du plugin [Analyse audio](Plugin-Analyse-audio). Pour un bilan
complet, on enregistre aussi le flux pour l'analyser sur un PC. Les fichiers de test et les outils sont dans le dépôt,
dossier [`tools/bilan-sonore`](https://github.com/AlexandreLuce/AudioPiTx/tree/main/tools/bilan-sonore). Le premier
bilan publié est celui de la [carte WM8782](Bilan-WM8782), fait avec ce disque.

## Ce qu'il faut

| Élément                 | Détail                                                                                     |
|-------------------------|--------------------------------------------------------------------------------------------|
| AudioPiTx               | moteur audio 2.4.1 ou plus (voies remises en ordre, sans fausse correction, voir plus bas), plugin Analyse audio 1.2.0 |
| Source                  | Un lecteur CD avec une sortie ligne (2 V à 0 dBFS en général), et un câble RCA court        |
| Disque de test          | Un CD-R gravé à partir des fichiers de test, ou une clé USB avec le MP3                     |
| Pour le bilan complet   | Un PC avec Python 3 et `numpy`, et `flac` pour décoder la capture (`matplotlib` pour les figures) |

Ce qu'on mesure est **toute la chaîne** : lecteur, câble, carte et Pi. Un bon lecteur CD fait mieux que les cartes ADC
courantes, mais il n'est pas parfait. Un second lecteur aide à savoir d'où vient un défaut.

**Niveau** : une carte sans réglage de niveau peut saturer avec les 2 V d'un lecteur CD (la WM8782 accepte 1 V eff.).
Un préampli entre les deux règle le niveau, mais son bruit et sa distorsion s'ajoutent à la mesure. Pour le bilan
de la WM8782, c'est le bruit du préampli qui limite la dynamique à 81,5 dB ; la carte seule fait 91 dB. Un atténuateur passif (deux résistances
par voie) ajoute moins de bruit.

## Le disque de test

`generer_bilan.py` crée le disque de test, en 44,1 kHz / 16 bits stéréo : 71 plages, 13 min 50 s.

```
python generer_bilan.py AudioPiTx_bilan_sonore.wav plan.tsv  # CD audio : WAV + CUE (une plage par séquence)
python generer_bilan.py AudioPiTx_bilan_sonore.mp3 plan.tsv  # clé USB : MP3 320 kbit/s (il faut lameenc)
```

Il faut `numpy`, et 1,5 à 2 Go de mémoire : le générateur se lance sur un PC, **pas sur le Pi** (un Pi 3 n'a
que 906 Mo, et il redémarre quand la mémoire sature).

- **Toujours le même fichier.** Le tirage du bruit et du dither part d'une graine fixe : le WAV est identique octet pour
  octet à chaque génération. MD5 du WAV : `5e4267792465f224027c1ac52420a676`. Une capture peut donc toujours être
  comparée au fichier d'origine.
- **`plan.tsv`** donne pour chaque séquence son début, sa durée, son titre et ce qu'il faut relever.
- **Dither** : 16 bits avec un dither triangulaire (bruit d'environ −96 dBFS RMS). Le silence et le canal muet restent
  à zéro numérique : le lecteur ne sort alors que son propre bruit. Le J-test seul n'a pas de dither (valeurs exactes).
- Le premier bilan de la WM8782 a été fait avec un disque plus ancien, de 32 plages. Ses signaux sont repris ici
  (plages 1 et 3 à 32), avec des paliers de fréquence de 6 s au lieu de 10 s et une opposition de phase de 15 s au
  lieu de 35 s. Le [bilan WM8782](Bilan-WM8782) actuel est fait avec ce disque.

### Les 71 plages

Deux secondes de silence séparent les séquences. Sur le CD, chaque séquence est une plage. Les temps sont ceux de
l'afficheur du lecteur.

| Plages  | Début        | Signal                                                                        | Sert à mesurer                          |
|---------|--------------|-------------------------------------------------------------------------------|-----------------------------------------|
| 1       | 0:00         | Silence numérique, 20 s                                                       | Bruit de fond, ronflement, continu      |
| 2       | 0:22         | **Repère de synchro** : 1 s de bruit blanc (40 Hz à 16 kHz, −20 dBFS RMS), voies indépendantes, puis 2 s de silence | Recaler une capture à l'échantillon près (`recaler.py`) ; ordre, polarité et décalage des voies |
| 3       | 0:27         | 1 kHz à −20 dBFS, deux voies, 20 s                                             | Gain, équilibre, THD, THD+N             |
| 4 à 12  | 0:49 → 2:25  | Escalier de 1 kHz : −70, −60, −40, −30, −20, −12, −6, −3, −1 dBFS (10 s chacun) | Linéarité, THD+N, marge avant saturation |
| 13, 14  | 2:37, 2:54   | 1 kHz à −10 dBFS sur la voie gauche seule, puis la droite seule (15 s)         | Câblage, diaphonie à 1 kHz              |
| 15, 16  | 3:11, 3:28   | Bruit rose à −20 dBFS RMS, gauche seule puis droite seule (15 s)               | Diaphonie par octave                    |
| 17 à 30 | 3:45 → 5:29  | Sinus à −10 dBFS, 6 s chacun : 20, 31,5, 63, 125, 250, 500 Hz, 1, 2, 4, 8, 12,5, 16, 18, 19 kHz | Réponse en fréquence ; filtre et égaliseurs (`mesure_filtre.py`) |
| 31      | 5:37         | 60 Hz + 7 kHz (4:1), crête à −6 dBFS, 15 s                                    | Intermodulation SMPTE                   |
| 32      | 5:54         | 1 kHz à −20 dBFS, voies en opposition de phase, 15 s                           | Corrélation −1, polarité                |
| 33 à 35 | 6:11 → 6:45  | **Balayage** sinusoïdal exponentiel de 20 Hz à 20 kHz, −10 dBFS, 10 s, puis 5 s de silence : deux voies, gauche seule, droite seule | Réponse impulsionnelle : réponse en fréquence et phase, harmoniques séparées, diaphonie selon la fréquence, retard ; écho, réverbération, filtre et égaliseurs du moteur |
| 36      | 7:02         | **J-test** 16 bits : 11 025 Hz à −3 dBFS (crête lue −6 dBFS) + carré de 1 LSB à 229,7 Hz, valeurs exactes sans dither, 15 s | Gigue de l'horloge de l'ADC : raies autour de 11 025 Hz |
| 37      | 7:19         | **Sinus long** de 3 150 Hz à −10 dBFS, 30 s                                    | Écart et stabilité de l'horloge (ppm, pleurage) |
| 38      | 7:51         | **Salves de bruit rose** : 1 s à −20 dBFS RMS, puis 4 s de silence, cinq fois    | Temps de réponse, retard, traîne d'une réverbération (RT60 par octave) |
| 39      | 8:18         | **Multiton** : 31 raies au tiers d'octave (19,5 Hz à 20,2 kHz), −20 dBFS RMS, 10 s | Réponse, bruit et distorsion du signal complet en une mesure |
| 40      | 8:30         | **Musique synthétisée** : 16 mesures, batterie, basse, nappe, mélodie, réverbération ; crête −1 dBFS, 30 s | Écoute des effets, des codecs, du rééchantillonnage |
| 41 à 53 | 9:02 → 10:38 | **THD et diaphonie**, voie gauche seule : sinus à −6 dBFS, 6 s chacun : 21, 41, 82, 159, 314, 628, 997 Hz, 1 997 Hz, 4, 8, 12,5, 16, 20 kHz | THD de la voie gauche et diaphonie G → D, de 21 Hz à 20 kHz |
| 54 à 66 | 10:46 → 12:22 | Les mêmes, voie droite seule                                                 | THD de la voie droite et diaphonie D → G |
| 67      | 12:30        | **Intermodulation CCIF** : 19 kHz + 20 kHz (1:1), crête à −6 dBFS, 10 s         | Distorsion dans l'aigu : raies à 1 kHz, 18 et 21 kHz |
| 68      | 12:42        | **Impulsions** : quatre impulsions positives (2,2 ms, jusqu'à 20 kHz, crête −3 dBFS), une toutes les 6 s : gauche, droite, gauche, droite | Écho (temps et niveau de chaque répétition, ping-pong), traîne de la réverbération, retard, polarité absolue |
| 69      | 13:08        | **Musique sans réverbération** : les notes de la plage 40, sans sa réverbération, 20 s | Écoute de l'écho et de la réverbération du moteur |
| 70      | 13:30        | **Repère de synchro** de fin (autre tirage), puis 2 s de silence                | Avec celui du début : écart d'horloge entre le lecteur et l'ADC |
| 71      | 13:35        | Silence numérique, 15 s                                                       | Bruit de fond en fin de disque          |

- **Repères** : placés après le silence du début, car un lecteur coupe souvent le son quelques dixièmes de seconde
  au retour à la plage 1. Leur bruit dépend de la version du disque : `recaler.py` reconnaît ce disque.
- **THD et diaphonie selon la fréquence** (plages 41 à 66) : une voie à la fois, à fort niveau. Sur chaque plage, la
  voie alimentée donne sa THD, et l'autre voie, laissée à zéro numérique, donne la diaphonie à cette fréquence.
  Les fréquences basses évitent les raies du secteur : aucune harmonique sous 2 kHz (jusqu'à la 10e) ne tombe à moins
  de 3 Hz d'un multiple de 50 ou de 60 Hz. Le ronflement d'une chaîne (−92 dBFS à 50 et 100 Hz pour le bilan WM8782)
  ne compte donc ni comme distorsion ni comme diaphonie. 997 Hz remplace 1 kHz, comme dans la norme AES17.
- **Jusqu'où va la THD.** Sur la page du plugin, la THD se lit de 165 Hz à 10 kHz : plus haut, la 2e harmonique
  dépasse 20 kHz. Sur une capture à 96 kHz, les harmoniques se mesurent hors ligne jusqu'à 43 kHz, la bande de
  l'ADC : la THD va alors jusqu'à 20 kHz. Dans l'aigu, l'intermodulation CCIF (plage 67) complète la mesure : deux
  sinus proches font apparaître la distorsion dans la bande audio, même en 44,1 ou 48 kHz.
- **Multiton** : chaque raie tombe sur une raie impaire d'une FFT de 65 536 points (une harmonique 2 ne tombe jamais
  sur une autre raie), avec des phases de Schroeder (crête à −7,7 dBFS). Le signal est périodique : une FFT sur
  n'importe quelle période entière suffit.
- **Vérifié** sur le WAV : niveaux exacts au centième de dB, réponse plate à ±0,01 dB de 20 Hz à 19 kHz, harmoniques
  à −136 dBFS, canaux muets à zéro numérique ; repères à −20,0 dBFS RMS ; J-test identique aux valeurs attendues hors
  fondus ; 31 raies du multiton au même niveau à 0,01 dB près, bruit entre les raies sous −129 dBFS ; plages 41 à 66 à
  −6,00 dBFS ; CCIF à −6,0 dBFS de crête ; impulsions positives à −3,0 dBFS de crête ; musiques à −1,0 dBFS de crête.
- **Vérifié avec de fausses captures.** `recaler.py` (48 et 96 kHz, 24 et 32 bits, écart d'horloge de +10 et
  −7,7 ppm, trame I2S décalée, voies inversées, voie à l'envers, bruit) retrouve les positions à 0,1 ms près, l'écart
  d'horloge au centième de ppm et le décalage des voies au millième de trame. Le plugin Analyse audio, sur les
  plages 41 à 66 en 96 kHz avec diaphonie, harmoniques, bruit (−85 dBFS RMS) et ronflement connus, lit la diaphonie à
  0,4 dB près de 82 Hz à 20 kHz, et la THD de 314 Hz à 8 kHz (donnée « au plus » quand elle est sous le bruit).

### CD ou clé USB

- **CD (WAV)** : le meilleur choix. Seule limite : le bruit du 16 bits. Le fichier permet une THD+N de −90,5 dB à
  −1 dBFS, −87 dB à −6 dBFS et −74 dB à −20 dBFS.
- **Clé USB (MP3)** : le codage n'ajoute pas d'harmoniques. La THD reste juste, mais la THD+N plafonne vers −80 dB
  pour les sinus forts. Une valeur proche de ce plafond veut dire « au moins aussi bon ». Le bruit de fond, mesuré
  sur le silence numérique, n'est pas touché.

### Graver le CD

- Graver à partir du **fichier `.cue`**, en mode « Disc At Once » : on obtient 71 plages sans pause ajoutée. Chaque plage dure au moins 4 s, comme l'exige le format du CD audio. ImgBurn
  (« Écrire une image sur un disque »), CDBurnerXP, Nero ou Exact Audio Copy savent le faire. Garder le `.cue` et le
  `.wav` dans le même dossier.
- Sans ces logiciels, graver le `.wav` seul en CD audio : une seule plage de 13 min 50 s, aux mêmes temps.
- Un CD-R neuf, à 16x ou moins. Pas de « CD de données » : un lecteur de salon n'y lirait pas le WAV.

## Préparer AudioPiTx

1. **Noter les réglages** de la page web, pour les remettre après le bilan.
2. **Gain d'entrée à 0 dB**, **égaliseur en bypass**, **égaliseur 10 bandes en bypass** (s'il est installé). Le flux
   passe alors au bit près. Sinon, ce sont les réglages qu'on mesure.
3. **Onglet Système** : la ligne « Trame I2S » doit dire « alignée ». Avec une version plus ancienne que l'émetteur
   1.13, vérifier que le son de la plage 13 sort bien à gauche. Avec le moteur 2.4, passer en 2.4.1 : il croyait
   voir une trame décalée sur la plage 66 et inversait les voies pendant 30 s (voir les pièges).
4. **Format du flux** : `VBAN_FORMAT=24I` dans `/etc/default/audiopitx-emitter` pour un bilan complet. Pour le
   reste, le 16 bits par défaut suffit tant que le bruit de la chaîne reste vers −85 dBFS. Lors du bilan de la
   WM8782, il ne changeait ni le bruit (+0,04 dB) ni la THD : ce bruit (deux pas du 16 bits) servait de dither.
5. **Plugin Analyse audio** en marche, et sa **page ouverte** pendant tout le bilan (port 8941). Page fermée,
   l'analyse ne se fait qu'une fois par seconde, et les valeurs n'ont pas le temps de se stabiliser sur un palier de
   6 s.
6. **Lecteur** : lecture aléatoire coupée. La répétition du disque permet de faire plusieurs tours. La répétition
   d'une plage garde un signal autant qu'on veut.
7. **Volume de la source** réglé pour un gain de −2,5 dB : voir [Régler le niveau](#régler-le-niveau). Ne plus y
   toucher ensuite.

## Régler le niveau

Le **gain de la chaîne** est le niveau qui arrive sur la carte pour un 0 dBFS du disque. Il se règle avec le volume
de la source ou du préampli, **avant tout relevé**. Cible : **−2,5 dB**, à ±0,2 dB près sur chaque voie.

- **Pourquoi −2,5 dB.** Le disque monte jusqu'à −1 dBFS (escalier, musiques) : il reste 1,5 dB avant la saturation
  de la carte. Plus haut, la marche à −1 dBFS sature, et la THD à fort niveau ne veut plus rien dire. Au même gain,
  les bilans se comparent entre eux.
- **Un volume se déplace vite.** Entre les deux bilans de la WM8782, le volume du préampli avait bougé de 5 dB :
  gain de +2,4 dB, carte saturée sur la marche à −1 dBFS. Le régler à chaque bilan.

`regler_niveau.py` écoute le flux du Pi (`/api/listen`) et reconnaît chaque sinus du disque d'après sa fréquence,
ses voies et sa phase : il connaît son niveau gravé et donne le gain de chaque voie, une fois par seconde. Le disque
se lit normalement, en répétition du disque entier : il n'y a rien à mettre en répétition (un disque gravé d'un seul
fichier n'a qu'une plage). Il tourne sur le PC ou sur le Pi, sans module à installer (17 % d'un cœur sur un Pi 2).

1. Lancer la lecture du disque, puis `python regler_niveau.py <pi>`. Exemple de lignes :
   ```
   04:16:21  1000 Hz G seul (-10 dBFS) : G  -2.67 dB  →  bon
   04:16:38  1000 Hz D seul (-10 dBFS) : D  -2.51 dB  (G -2.67 dB il y a 17 s)  →  bon
   04:17:18  20 Hz G+D (-10 dBFS) : G -15.21 dB  D -15.38 dB  (écart G/D 0.17 dB)  →  réponse G -12.5 dB  D -12.9 dB  (hors de 400 Hz – 5 kHz : pas de réglage)
   ```
2. Tourner le volume **par petits pas** pendant un sinus du milieu de bande, lâcher le bouton, attendre 2 s : un
   niveau qui bouge n'est pas lu. Le premier pas dit combien de dB vaut un mouvement : pour le second bilan WM8782,
   un petit mouvement du Rotel a retiré 4,1 dB, puis un très petit 0,8 dB.
3. Quand la ligne dit **bon** sur les deux voies, ne plus toucher au volume.

Le gain se lit sur les sinus de **400 Hz à 5 kHz**, où la réponse de la chaîne est plate. Il en passe au moins un
toutes les deux minutes :

| Disque       | Sinus qui donnent le gain                                           |
| ------------ | ------------------------------------------------------------------- |
| 0:27         | 1 kHz −20 dBFS, deux voies (plage 3) : lu passé 11 s de son         |
| 2:37 – 3:09  | 1 kHz −10 dBFS, gauche seule puis droite seule                      |
| 4:25 – 4:57  | 500 Hz, 2 et 4 kHz −10 dBFS, deux voies                             |
| 5:54         | 1 kHz −20 dBFS en opposition de phase                               |
| 7:19         | 3 150 Hz −10 dBFS, deux voies, 30 s                                 |
| 9:42 – 11:58 | 628, 997, 1 997 et 4 000 Hz −6 dBFS, gauche seule puis droite seule |

- **Autres sinus** (20 Hz à 20 kHz, J-test à 11 025 Hz) : la ligne donne la **réponse de la chaîne**, écart au gain
  de la même voie. Elle montre tout de suite une chute dans le grave ou l'aigu.
- **Non lus** : le 1 kHz des deux voies de l'escalier (−70 à −1 dBFS) et de la réponse en fréquence (−10 dBFS),
  au niveau gravé ambigu (« niveau gravé ambigu ») ; musique, bruit, balayages, intermodulation et multiton (« pas
  de sinus stable »).
- **Autre source** (générateur, autre disque) : `python regler_niveau.py <pi> -12` prend tout sinus stable au niveau
  donné (dBFS crête). La cible se donne en troisième : `python regler_niveau.py <pi> auto -2.5`.
- **Après coup** : `python regler_niveau.py --wav capture.wav` relit une capture de `capture_flux.py`.
- **Wi-Fi faible** : le flux fait 4,6 Mbit/s en 96 kHz / 24 bits ; lancer l'outil sur le Pi (`127.0.0.1`).
- **Sans le script** : sur la plage 3, le vumètre de la page web doit lire **−25,5 dBFS RMS** (−20 − 3,01 − 2,5),
  et −22,5 dBFS de crête. La page du plugin Analyse audio donne le niveau du sinus : −22,5 dBFS.
- **Vérifier** : pendant l'escalier, le voyant de saturation reste éteint à −1 dBFS. `analyser.py` redonne le gain
  de chaque tour (plage 3).

## Premier niveau : relever la page du plugin

1. Au début de la lecture : **Remise à zéro**.
2. Pendant le silence du début (0:05 à 0:15) : **Mesurer le bruit de fond** (5 s de mesure).
3. Lire chaque valeur **à la fin du palier** : le plugin reconnaît un sinus après environ 5 s de signal stable.

| Plages                 | À relever                                                                                    |
|------------------------|----------------------------------------------------------------------------------------------|
| 1 et 71 (silence)      | Bruit de fond G/D (dBFS RMS), ronflement 50 Hz et harmoniques, composante continue             |
| 3 (1 kHz −20 dBFS)     | Niveau du sinus : gain = niveau lu + 20 dB. Équilibre G/D, THD, THD+N, corrélation proche de +1 |
| 4 à 12 (escalier)      | Niveau de chaque marche : l'écart avec le fichier doit rester constant. Voyant **saturation** à −3 et −1 dBFS. À −70 dBFS, lire le niveau RMS |
| 13, 14 (une voie)      | Le son est du bon côté ; diaphonie à 1 kHz                                                    |
| 15, 16 (bruit rose)    | Diaphonie par octave ; l'équilibre affiche « un seul canal »                                  |
| 17 à 30 (fréquences)   | Niveau RMS de chaque palier, comparé à celui de 1 kHz (−13,0 dBFS pour une chaîne parfaite)   |
| 31 (SMPTE)             | Spectre autour de 7 kHz : raies à ± 60 et ± 120 Hz, très basses                              |
| 32 (opposition)        | La corrélation descend vers −1 : c'est normal ici. L'alerte « opposition de phase » aussi    |
| 41 à 66 (une voie, −6 dBFS) | Le son est du bon côté. THD de la voie alimentée (de 165 Hz à 10 kHz). Tuile **Diaphonie** : « G→D à 997 Hz : … dB » (au-dessus de 70 Hz ; plus bas, la fréquence affichée n'est pas celle du sinus) |
| 67 (CCIF)              | Spectre : raies à 1 kHz, 18 et 21 kHz, très basses                                          |

Feuille de relevé :

| Mesure                                       | Gauche | Droite |
|----------------------------------------------|--------|--------|
| Bruit de fond (dBFS RMS)                     |        |        |
| Ronflement 50 Hz (dBFS)                      |        |        |
| Niveau lu pour 1 kHz à −20 dBFS              |        |        |
| THD / THD+N à 1 kHz −1 dBFS                  |        |        |
| Première marche avec saturation              |        |        |
| Diaphonie à 1 kHz (dB)                       |        |        |
| Réponse à 20 Hz / 19 kHz (écart à 1 kHz, dB) |        |        |
| Dynamique (dB)                               |        |        |

THD et diaphonie selon la fréquence (plages 41 à 66, sinus à −6 dBFS). La page ne donne pas la diaphonie sous 70 Hz,
ni la THD sous 165 Hz et au-dessus de 10 kHz : ces cases se remplissent avec l'analyse hors ligne.

| Fréquence | THD gauche (plages 41 à 53) | Diaphonie G → D | THD droite (plages 54 à 66) | Diaphonie D → G |
|-----------|-----------------------------|-----------------|-----------------------------|-----------------|
| 21 Hz     |                             |                 |                             |                 |
| 41 Hz     |                             |                 |                             |                 |
| 82 Hz     |                             |                 |                             |                 |
| 159 Hz    |                             |                 |                             |                 |
| 314 Hz    |                             |                 |                             |                 |
| 628 Hz    |                             |                 |                             |                 |
| 997 Hz    |                             |                 |                             |                 |
| 1 997 Hz  |                             |                 |                             |                 |
| 4 kHz     |                             |                 |                             |                 |
| 8 kHz     |                             |                 |                             |                 |
| 12,5 kHz  |                             |                 |                             |                 |
| 16 kHz    |                             |                 |                             |                 |
| 20 kHz    |                             |                 |                             |                 |

**Lire les valeurs**

- **Deux façons de donner un niveau.** Le niveau d'un sinus est donné en amplitude (−20 dBFS dans le fichier → −20,0).
  Le niveau RMS des vumètres est 3 dB plus bas pour un sinus.
- **Dynamique** = niveau RMS d'un sinus pleine échelle (−3,01 dBFS) moins le bruit de fond. La page la calcule.
- **THD « < »** : les harmoniques sont sous le bruit de fond. La THD vaut au plus cette valeur.
- **« — » pour la THD** sous 165 Hz et au-dessus de 10 kHz : les harmoniques tombent dans le lobe du sinus, ou
  au-delà de 20 kHz. Sous 70 Hz, le plugin ne cherche pas de sinus : à 20 et 31,5 Hz, lire le niveau RMS ; à 21 et
  41 Hz (plages 41, 42, 54, 55), la THD et la diaphonie ne se mesurent que hors ligne.
- **THD+N** : avec une carte ADC courante, elle suit le bruit de fond, et non la distorsion. Comparer aux limites du
  fichier (plus haut).

## Second niveau : capture et analyse hors ligne

Le plugin lit le spectre en direct, avec une résolution de 11,7 Hz. L'analyse hors ligne va plus loin : elle
travaille sur des minutes de signal, compare chaque échantillon au fichier d'origine, et sépare le bruit de la
distorsion.

### Enregistrer le flux

`capture_flux.py` enregistre la copie d'écoute de l'émetteur (`/api/listen`) au bit près, et note chaque paquet perdu.
Il est fait pour tourner **sur le Pi** : ainsi, rien ne se perd sur le Wi-Fi. Sans module à installer.

```
scp tools/bilan-sonore/capture_flux.py audiopitx@<pi>:/tmp/
ssh audiopitx@<pi>
cd /tmp && nohup sh -c 'python3 capture_flux.py --tour 1700 - 2>capture.log | flac --silent --force-raw-format \
    --endian=little --sign=signed --channels=2 --bps=24 --sample-rate=96000 -o ~/cap.flac -' >/dev/null 2>&1 &
tail -f /tmp/capture.log
```

- **`--tour`** : la capture attend le passage d'un tour au suivant, puis part du début de ce silence. Elle se lance
  à n'importe quel moment du disque, et attend au plus un tour. 860 s donnent un tour complet, avec ses deux repères
  et ses deux silences ; 1 700 s, deux tours. Un tour dure 830 s, plus le retour au début (environ 3 s sur un
  CD-S300).
- **Le passage d'un tour au suivant** est le seul silence d'au moins 16 s, sous −76 dBFS RMS : environ 41 s, fin et
  début du disque. Dans un tour, le plus long dure 14 s : le sinus à −70 dBFS de l'escalier et les silences qui
  l'entourent, quand le gain est sous −2,5 dB. Le silence se mesure sur le flux reçu, par blocs de 100 ms. Un
  vumètre relu toutes les 0,2 s, lui, manque les impulsions de la plage 68 (2 ms toutes les 6 s) : il y voit un
  silence de 26 s.
- **`--seuil DB`** : pour une chaîne au bruit de fond plus haut que −76 dBFS RMS (boucle de masse, par exemple),
  le silence se compte sous DB dBFS RMS, par exemple `--seuil -69`. Sans cette option, après 900 s sans silence,
  la capture relève seule son seuil à 3 dB au-dessus du plus bas niveau vu (celui du passage d'un tour au suivant)
  et le dit dans son journal : elle part alors au passage suivant.
- **FLAC sur la carte SD.** `/tmp` est en mémoire sur le Pi (450 Mo sur un Pi 3), et un tour en WAV pèse 495 Mo.
  En FLAC, un tour pèse environ 250 Mo (`sudo apt install flac`) : deux tours s'écrivent dans le dossier personnel
  (`~/cap.flac`), sur la carte SD.
- **`nohup`** : la capture continue si la session SSH se coupe (Wi-Fi). Pas dans `/dev/shm` : systemd efface les
  fichiers de l'utilisateur à la fin de la session SSH.
- La dernière ligne du journal doit indiquer **0 paquet perdu**. Dans l'onglet Statut, le détail des erreurs doit
  aussi rester à « 0 débordement(s) ALSA ».

`releve_analyse.py` relève en même temps la page du plugin toutes les 0,5 s, en lignes JSON. Il tourne sur le PC :

```
python releve_analyse.py <pi> 860 releve.jsonl
```

Il remet les compteurs à zéro, puis lance la mesure du bruit de fond au passage d'un tour au suivant (16 s de
silence). Comparer ses valeurs
à l'analyse hors ligne permet de vérifier le plugin lui-même : c'est ainsi que les sept défauts du plugin 1.0 ont été
trouvés.

### Méthode d'analyse

`analyser.py` fait tout le bilan d'une capture, plage par plage. Il demande Python et `numpy`, environ 2 Go de
mémoire et 3 min par tour : le lancer sur le PC, pas sur le Pi.

```
python analyser.py cap.wav [--ref cap_bypass.wav] [--json resultats.json]
```

Il recale la capture, analyse chaque tour complet et affiche le bilan ; `--json` garde tous les résultats. Une
valeur sous le bruit est donnée comme limite (« < »). Une harmonique ou une diaphonie qui tombe sur une raie déjà
présente au silence est marquée « * » : la puissance de cette raie est retirée de la sienne. Pile à 1 kHz, les
harmoniques 3, 6 et 9 peuvent tomber sur des raies parasites de la chaîne : les sinus de 997 Hz (plages 47 et 60) les
évitent. Les étapes valent pour toute carte :

1. **Recaler la capture sur le fichier.** `recaler.py` le fait, seul ou appelé par `analyser.py` :
   `python recaler.py cap.wav plan.tsv` (WAV 16, 24 ou 32 bits ; un FLAC se décode d'abord avec `flac -d`, dont le
   WAV 24 bits à en-tête « extensible » se lit tel quel).
   Il donne la position de chaque repère à une fraction d'échantillon près, l'ordre et la polarité des voies, leur
   décalage, l'écart d'horloge sur un tour complet, et l'heure de chaque plage dans la capture. Chaque plage est
   découpée avec 1 s de marge au début et 0,5 s à la fin, pour ignorer les fondus.
2. **Mesurer l'écart d'horloge.** Les deux repères le donnent sur un tour complet ; le sinus long (plage 37) le
   confirme : 3 150 Hz × (1 + écart), et son pleurage. Pour le bilan WM8782, l'écart entre le lecteur et la carte
   était de −7,7 ppm. Chaque fréquence du fichier est lue à f × (1 + écart) dans la capture.
3. **Sinus** : on ajuste par moindres carrés, sur toute la durée du palier, le fondamental et les harmoniques 2 à 10,
   à leur fréquence exacte. On obtient le niveau, la THD (harmoniques) et la THD+N (le reste, de 20 Hz à 20 kHz). Sur
   6 s, une harmonique se lit à plus de 40 dB sous le bruit de fond. Sur une capture à 96 kHz, la THD prend les
   harmoniques jusqu'à la bande de l'ADC (43 kHz) : celle des plages 41 à 66 va alors jusqu'à 20 kHz. La THD
   « jusqu'à 20 kHz » est donnée aussi.
4. **Bruit** : sur le silence numérique, valeur RMS de 20 Hz à 20 kHz, avec la pondération A et sur toute la bande.
   Ronflement et raies parasites sont lus sur une densité spectrale fine (cases de 0,37 Hz), qui tolère la dérive du
   secteur. La cohérence entre voies dit si le bruit est commun (masse, alimentation) ou propre à chaque voie.
5. **Diaphonie** : sur les sinus d'une seule voie (plages 13, 14 et 41 à 66), on ajuste sur l'autre voie un sinus à
   la fréquence exacte du signal : le rapport des amplitudes donne la diaphonie à cette fréquence, bien sous le bruit
   de fond. Sur les balayages d'une voie (34, 35), par tiers d'octave ; le bruit est mesuré sur la même réponse,
   2,5 s plus loin (« < » : sous ce bruit).
6. **Réponse en fréquence et polarité** : niveau de chaque palier de fréquence, et balayage des deux voies (33)
   déconvolué (méthode de Farina). La réponse impulsionnelle est prise de 0,25 s avant à 0,5 s après son pic : une
   fenêtre plus courte avant le pic fausse le grave. Elle est rapportée à la même déconvolution du balayage du
   fichier, qui corrige les bords de bande et les fondus. Le signe du pic donne la polarité, la pente de la phase
   l'écart de temps entre les voies.
7. **Intermodulation et gigue** : SMPTE, raies à 7 kHz ± 60 Hz, ± 120 Hz… sur la plage 31, rapportées à la raie de
   7 kHz ; CCIF, raies à 1 kHz, 18 et 21 kHz sur la plage 67, rapportées à l'un des deux sinus. J-test (36) : le
   carré de 1 LSB du signal a lui-même des harmoniques sur 11 025 Hz ± k × 229,7 Hz, vers −122 dBc. Seule une
   raie de la capture plus forte de 6 dB que celle du disque compte comme gigue.
8. **Impulsions et traîne** : filtre adapté à l'impulsion, au-dessus de 300 Hz pour écarter le passe-haut de la
   chaîne et le ronflement, crête interpolée entre les échantillons. Donne le gain et la polarité du son direct, puis
   chaque écho : temps, niveau, voie, au-dessus de 6 fois le bruit (vers −64 dB). Salves de bruit rose : décroissance
   par octave, moyenne des cinq salves, RT60 par la pente de −5 à −25 dB. La même mesure sur le fichier donne la
   limite : sans réverbération, on lit « < » la décroissance du filtre d'octave seul (15 à 50 ms).
9. **Deux tours** : chaque mesure est faite sur chacun des tours. Les deux résultats doivent concorder à quelques
   centièmes de dB.

`analyser.py` a été vérifié sur une fausse capture d'une chaîne connue :

- gain, passe-haut de 8 Hz, coupure à 60 kHz ;
- diaphonie qui monte de 6 dB par octave ;
- distorsion d'ordres 2 et 3 ;
- ronflement, raie parasite, bruit ;
- −7,7 ppm d'écart d'horloge, polarité inversée.

Il retrouve chaque valeur à 0,1 dB près, et la diaphonie jusqu'à −93 dB. Sur des effets simulés, il a donné :

- l'écho de 120 ms à −12 dB et l'écho croisé de 240 ms à −18 dB, sans faux écho sur la chaîne seule ;
- une réverbération de RT60 0,8 s et 2 s à 10 % près.

### Bruit de la carte seule

Le silence du disque donne le bruit de toute la chaîne, lecteur compris. Pour celui de la carte seule :

1. **Débrancher la source**, puis court-circuiter l'entrée de la carte : gauche et droite reliées à la masse (fiche
   RCA court-circuitée, ou cavalier).
2. Garder les réglages du bilan (gain d'entrée 0 dB, traitements en bypass, 24 bits) et enregistrer deux minutes :

   ```
   cd /tmp && nohup sh -c 'python3 capture_flux.py 120 - 2>court.log | flac --silent --force-raw-format \
       --endian=little --sign=signed --channels=2 --bps=24 --sample-rate=96000 -o ~/cap_court.flac -' >/dev/null 2>&1 &
   ```

3. Sur le PC : `flac -d cap_court.flac`, puis `python analyser.py --silence cap_court.wav`. Il donne les mêmes
   mesures que pour le silence du disque : bruit (20 Hz – 20 kHz, pondéré A, toute la bande), dynamique, continu,
   ronflement, raies et cohérence entre voies.

Une raie présente avec la chaîne et absente ici vient de la source. Pour la WM8782 : 91 dB de dynamique (94,9 dB A),
contre 81,5 dB pour la chaîne.

### Pièges

- **Voies inversées, droite en avance d'un échantillon** : c'est la [trame I2S décalée](Bilan-WM8782#trame-i2s-décalée-émetteur-113)
  du Pi esclave. L'émetteur 1.13 la corrige. Sur une capture plus ancienne, il faut remettre en ordre :
  gauche(n) = droite(n − 1), droite(n) = gauche(n). Sinon, la diaphonie, la phase et la réponse en fréquence sont
  fausses.
- **Voies inversées pendant 30 s, de la plage 66 aux impulsions** : fausse correction du moteur 2.4, trompé par la
  diaphonie du sinus de 20 kHz d'une seule voie (« Trame I2S décalée… corrigée » puis « …retour » dans le journal).
  Le moteur 2.4.1 ne le fait plus. Sur une capture faite avec la 2.4, les plages 67 et 68 sont faussées : refaire un
  tour, ou annuler la correction comme décrit dans le [bilan WM8782](Bilan-WM8782#fausse-correction-de-trame-moteur-241).
- **Fonction de transfert à −70 dB, ou cohérence nulle** : écart d'horloge pris avec le mauvais signe, ou voies
  inversées.
- **Comparer au bon fichier** : le MD5 du WAV doit être celui donné plus haut.
- **Plugin 1.0** : THD gonflée par le bruit et THD+N fausse sur les paliers de fréquence. Utiliser la 1.1.0.

## Filtres et effets du moteur

Le disque sert aussi à essayer le traitement d'AudioPiTx plutôt que la chaîne :

- **Filtre résonant, sur le Pi** : `mesure_filtre.py` fait tourner quatre réglages du filtre pendant les paliers de
  fréquence (plages 17 à 30) et compare la sortie du moteur à la théorie
  (voir [Plugin Filtre résonant](Plugin-Filtre-résonant)) : `python3 mesure_filtre.py` (deux tours par défaut).
  Les plages d'une seule voie (41 à 66) sont écartées.
- **Filtre et égaliseurs, hors ligne** : capturer un tour en bypass, puis un tour avec le réglage à essayer.
  `python analyser.py reglage.wav --ref bypass.wav` donne la réponse du moteur seul, rapport des deux captures sur
  le balayage (plage 33) et sur chaque palier de fréquence : celle de la chaîne s'annule.
- **Écho et réverbération** : avec `analyser.py`, les impulsions (plage 68) donnent le temps et le niveau de chaque
  répétition de l'écho, et le ping-pong (une voie à la fois). Les salves de bruit rose (38) donnent la durée de la traîne (RT60) par octave.
  La musique sans réverbération (69) sert à l'écoute. Les impulsions sont espacées de 6 s : au-delà d'une traîne de
  6 s environ, la réverbération déborde sur l'impulsion suivante.

## Après le bilan

- Remettre le gain d'entrée, les égaliseurs et `VBAN_FORMAT` comme avant.
- Sur la page du plugin, revenir à **Bruit : estimation auto**. Arrêter le plugin s'il ne sert pas.
- Effacer les captures sur le Pi (`~/cap.flac`, `/tmp/capture.log`).

## Bilans publiés

| Carte   | Pi   | Source          | Dynamique de la chaîne | THD à −1 dBFS | Page                  |
|---------|------|-----------------|-------------------|---------------|----------------------------|
| WM8782  | Pi 3 | Yamaha CD-S300 + préampli Rotel | 81,5 dB (85,0 dB A), limitée par le préampli ; carte seule 91,0 dB (94,9 dB A) | −89 à −90 dB | [Bilan WM8782](Bilan-WM8782) |
| PCM1802 | Pi 2 | —               | à mesurer         |               | [Feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md) |

Un bilan d'une autre carte ou d'un autre lecteur est bienvenu : voir [Participer](Participer). Joindre le relevé, le
modèle de la carte et de la source, et si possible le fichier `cap.flac`.

Voir aussi : [Mesures](Mesures), [Plugin Analyse audio](Plugin-Analyse-audio), [Matériel](Matériel).
