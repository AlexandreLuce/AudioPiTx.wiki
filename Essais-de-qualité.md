**En bref** : pour mesurer une carte ADC, on lit un disque de signaux de test sur un lecteur CD branché à l'entrée
ligne du Pi. On lit ensuite les résultats sur la page du plugin [Analyse audio](Plugin-Analyse-audio). Pour un bilan
complet, on enregistre aussi le flux pour l'analyser sur un PC. Les fichiers de test et les outils sont dans le dépôt,
dossier [`tools/bilan-sonore`](https://github.com/AlexandreLuce/AudioPiTx/tree/main/tools/bilan-sonore). Le premier
bilan publié est celui de la [carte WM8782](Bilan-WM8782).

## Ce qu'il faut

| Élément                 | Détail                                                                                     |
|-------------------------|--------------------------------------------------------------------------------------------|
| AudioPiTx               | émetteur 1.13 ou plus (voies remises en ordre, voir plus bas), plugin Analyse audio 1.1.0 |
| Source                  | Un lecteur CD avec une sortie ligne (2 V à 0 dBFS en général), et un câble RCA court        |
| Disque de test          | Un CD-R gravé à partir des fichiers de test, ou une clé USB avec le MP3                     |
| Pour le bilan complet   | Un PC avec Python 3 et `numpy` (`scipy`, `soundfile` et `matplotlib` pour l'analyse)        |

Ce qu'on mesure est **toute la chaîne** : lecteur, câble, carte et Pi. Un bon lecteur CD fait mieux que les cartes ADC
courantes, mais il n'est pas parfait. Un second lecteur aide à savoir d'où vient un défaut.

**Niveau** : une carte sans réglage de niveau peut saturer avec les 2 V d'un lecteur CD (la WM8782 accepte 1 V eff.).
Un préampli entre les deux règle le niveau, mais son bruit et sa distorsion s'ajoutent à la mesure. Pour le bilan
de la WM8782, c'est le bruit du préampli qui limite la dynamique à 82 dB. Un atténuateur passif (deux résistances
par voie) ajoute moins de bruit.

## Les fichiers de test

`generer_bilan.py` crée le disque de test, en 44,1 kHz / 16 bits stéréo, en deux versions :

- **v1** : 32 séquences, 7 min 37 s. C'est le disque du [bilan WM8782](Bilan-WM8782).
- **v2** (`--v2`, recommandée) : la v1, plus des repères de synchro, des balayages, le J-test, un sinus long, des
  salves de bruit rose, un multiton et de la musique. 42 plages, 9 min 22 s. Voir [Disque v2](#disque-v2).

```
python generer_bilan.py --v2 AudioPiTx_bilan_sonore_v2.wav plan_v2.tsv  # CD audio : WAV + CUE (une plage par séquence)
python generer_bilan.py --v2 AudioPiTx_bilan_sonore_v2.mp3 plan_v2.tsv  # clé USB : MP3 320 kbit/s (il faut lameenc)
python generer_bilan.py AudioPiTx_bilan_sonore.wav plan.tsv            # disque v1
```

Il faut `numpy`, et 1,5 à 2 Go de mémoire : le générateur se lance sur un PC, **pas sur le Pi** (un Pi 3 n'a
que 906 Mo, et il redémarre quand la mémoire sature).

- **Toujours le même fichier.** Le tirage du bruit et du dither part d'une graine fixe : le WAV est identique octet pour
  octet à chaque génération. MD5 du WAV v1 : `e083f4dc093932ca957016cb2e91db44` ; du WAV v2 :
  `07b097bebe66791ce8074681a1738f62`. Une capture peut donc toujours être comparée au fichier d'origine.
- **`plan.tsv`** donne pour chaque séquence son début, sa durée, son titre et ce qu'il faut relever.
- **Dither** : 16 bits avec un dither triangulaire (bruit d'environ −96 dBFS RMS). Le silence et le canal muet restent
  à zéro numérique : le lecteur ne sort alors que son propre bruit.
- **Vérifié** : niveaux exacts au centième de dB, réponse plate à ±0,01 dB de 20 Hz à 19 kHz, harmoniques à
  −136 dBFS, aucun son d'un canal dans l'autre.

### Les 32 séquences (disque v1)

Deux secondes de silence séparent les séquences. Sur le CD, chaque séquence est une plage. Les temps sont ceux de
l'afficheur du lecteur.

| Plages  | Début        | Signal                                                                        | Sert à mesurer                          |
|---------|--------------|-------------------------------------------------------------------------------|-----------------------------------------|
| 1       | 0:00         | Silence numérique, 20 s                                                       | Bruit de fond, ronflement, continu      |
| 2       | 0:22         | 1 kHz à −20 dBFS, deux voies, 20 s                                             | Gain, équilibre, THD, THD+N             |
| 3 à 11  | 0:44 → 2:20  | Escalier de 1 kHz : −70, −60, −40, −30, −20, −12, −6, −3, −1 dBFS (10 s chacun) | Linéarité, THD+N, marge avant saturation |
| 12, 13  | 2:32, 2:49   | 1 kHz à −10 dBFS sur la voie gauche seule, puis la droite seule (15 s)         | Câblage, diaphonie à 1 kHz              |
| 14, 15  | 3:06, 3:23   | Bruit rose à −20 dBFS RMS, gauche seule puis droite seule (15 s)               | Diaphonie par octave                    |
| 16 à 29 | 3:40 → 6:16  | Sinus à −10 dBFS, 10 s chacun : 20, 31,5, 63, 125, 250, 500 Hz, 1, 2, 4, 8, 12,5, 16, 18, 19 kHz | Réponse en fréquence, THD selon la fréquence |
| 30      | 6:28         | 60 Hz + 7 kHz (4:1), crête à −6 dBFS, 15 s                                    | Intermodulation SMPTE                   |
| 31      | 6:45         | 1 kHz à −20 dBFS, voies en opposition de phase, 35 s                           | Corrélation −1, polarité                |
| 32      | 7:22         | Silence numérique, 15 s                                                       | Bruit de fond en fin de disque          |

### Disque v2

Le disque v2 reprend la v1, avec ces changements :
- paliers de fréquence de 6 s au lieu de 10 s, et opposition de phase de 15 s au lieu de 35 s : les balayages
  donnent la réponse en fréquence complète ;
- deux **repères de synchro**, et sept séquences nouvelles, après l'opposition de phase.

| Plages  | Début        | Signal                                                                        | Sert à mesurer                          |
|---------|--------------|-------------------------------------------------------------------------------|-----------------------------------------|
| 1       | 0:00         | Silence numérique, 20 s                                                       | Bruit de fond, ronflement, continu      |
| 2       | 0:22         | **Repère de synchro** : 1 s de bruit blanc (40 Hz à 16 kHz, −20 dBFS RMS), voies indépendantes, puis 2 s de silence | Recaler une capture à l'échantillon près (`recaler.py`) ; ordre, polarité et décalage des voies |
| 3 à 32  | 0:27 → 5:54  | Séquences 2 à 31 de la v1 (paliers de fréquence de 6 s, opposition de phase de 15 s) | Comme la v1                      |
| 33 à 35 | 6:11 → 6:45  | **Balayage** sinusoïdal exponentiel de 20 Hz à 20 kHz, −10 dBFS, 10 s, puis 5 s de silence : deux voies, gauche seule, droite seule | Réponse impulsionnelle : réponse en fréquence et phase, harmoniques séparées, diaphonie selon la fréquence, retard ; écho, réverbération, filtre et égaliseurs du moteur |
| 36      | 7:02         | **J-test** 16 bits : 11 025 Hz à −3 dBFS (crête lue −6 dBFS) + carré de 1 LSB à 229,7 Hz, valeurs exactes sans dither, 15 s | Gigue de l'horloge de l'ADC : raies autour de 11 025 Hz |
| 37      | 7:19         | **Sinus long** de 3 150 Hz à −10 dBFS, 30 s                                    | Écart et stabilité de l'horloge (ppm, pleurage) |
| 38      | 7:51         | **Salves de bruit rose** : 1 s à −20 dBFS RMS, puis 4 s de silence, cinq fois    | Temps de réponse, retard, traîne d'une réverbération (RT60 par octave) |
| 39      | 8:18         | **Multiton** : 31 raies au tiers d'octave (19,5 Hz à 20,2 kHz), −20 dBFS RMS, 10 s | Réponse, bruit et distorsion du signal complet en une mesure |
| 40      | 8:30         | **Musique synthétisée** : 16 mesures, batterie, basse, nappe, mélodie, réverbération ; crête −1 dBFS, 30 s | Écoute des effets, des codecs, du rééchantillonnage |
| 41      | 9:02         | **Repère de synchro** de fin (autre tirage), puis 2 s de silence                | Avec celui du début : écart d'horloge entre le lecteur et l'ADC |
| 42      | 9:07         | Silence numérique, 15 s                                                       | Bruit de fond en fin de disque          |

- **Repères** : placés après le silence du début, car un lecteur coupe souvent le son quelques dixièmes de seconde
  au retour à la plage 1. Leur bruit dépend de la version du disque : `recaler.py` reconnaît donc la v2.
- **Multiton** : chaque raie tombe sur une raie impaire d'une FFT de 65 536 points (une harmonique 2 ne tombe jamais
  sur une autre raie), avec des phases de Schroeder (crête à −7,7 dBFS). Le signal est périodique : une FFT sur
  n'importe quelle période entière suffit.
- **Vérifié** sur le WAV : repères à −20,0 dBFS RMS ; J-test identique aux valeurs attendues hors fondus ; 31 raies du
  multiton au même niveau à 0,01 dB près, bruit entre les raies sous −129 dBFS ; musique à −1,0 dBFS de crête et
  −19 dBFS RMS ; canaux muets à zéro numérique. Avec de fausses captures (48 et 96 kHz, 24 et 32 bits, écart d'horloge
  de +10 et −7,7 ppm, trame I2S décalée, voies inversées, voie à l'envers, bruit), `recaler.py` retrouve les positions à
  0,1 ms près, l'écart d'horloge au centième de ppm et le décalage des voies au millième de trame.

### CD ou clé USB

- **CD (WAV)** : le meilleur choix. Seule limite : le bruit du 16 bits. Le fichier permet une THD+N de −90,5 dB à
  −1 dBFS, −87 dB à −6 dBFS et −74 dB à −20 dBFS.
- **Clé USB (MP3)** : le codage n'ajoute pas d'harmoniques. La THD reste juste, mais la THD+N plafonne vers −80 dB
  pour les sinus forts. Une valeur proche de ce plafond veut dire « au moins aussi bon ». Le bruit de fond, mesuré
  sur le silence numérique, n'est pas touché.

### Graver le CD

- Graver à partir du **fichier `.cue`**, en mode « Disc At Once » : on obtient 32 plages (42 pour la v2) sans pause
  ajoutée. Chaque plage dure au moins 4 s, comme l'exige le format du CD audio. ImgBurn
  (« Écrire une image sur un disque »), CDBurnerXP, Nero ou Exact Audio Copy savent le faire. Garder le `.cue` et le
  `.wav` dans le même dossier.
- Sans ces logiciels, graver le `.wav` seul en CD audio : une seule plage de 7 min 37 s (9 min 22 s pour la v2), aux
  mêmes temps.
- Un CD-R neuf, à 16x ou moins. Pas de « CD de données » : un lecteur de salon n'y lirait pas le WAV.

## Préparer AudioPiTx

1. **Noter les réglages** de la page web, pour les remettre après le bilan.
2. **Gain d'entrée à 0 dB**, **égaliseur en bypass**, **égaliseur 10 bandes en bypass** (s'il est installé). Le flux
   passe alors au bit près. Sinon, ce sont les réglages qu'on mesure.
3. **Onglet Système** : la ligne « Trame I2S » doit dire « alignée ». Avec une version plus ancienne que l'émetteur
   1.13, vérifier que le son de la plage 12 sort bien à gauche.
4. **Format du flux** : `VBAN_FORMAT=24I` dans `/etc/default/audiopitx-emitter` pour un bilan complet. Pour le
   reste, le 16 bits par défaut suffit tant que le bruit de la chaîne reste vers −85 dBFS. Lors du bilan de la
   WM8782, il ne changeait ni le bruit (+0,04 dB) ni la THD : ce bruit (deux pas du 16 bits) servait de dither.
5. **Plugin Analyse audio** en marche, et sa **page ouverte** pendant tout le bilan (port 8941). Page fermée,
   l'analyse ne se fait qu'une fois par seconde, et les valeurs n'ont pas le temps de se stabiliser sur un palier de
   10 s.
6. **Lecteur** : lecture aléatoire coupée. La répétition du disque permet de faire plusieurs tours. La répétition
   d'une plage garde un signal autant qu'on veut.

## Premier niveau : relever la page du plugin

1. Au début de la lecture : **Remise à zéro**.
2. Pendant le silence du début (0:05 à 0:15) : **Mesurer le bruit de fond** (5 s de mesure).
3. Lire chaque valeur **à la fin du palier** : le plugin reconnaît un sinus après environ 5 s de signal stable.

| Plages                 | À relever                                                                                    |
|------------------------|----------------------------------------------------------------------------------------------|
| 1 et 32 (silence)      | Bruit de fond G/D (dBFS RMS), ronflement 50 Hz et harmoniques, composante continue             |
| 2 (1 kHz −20 dBFS)     | Niveau du sinus : gain = niveau lu + 20 dB. Équilibre G/D, THD, THD+N, corrélation proche de +1 |
| 3 à 11 (escalier)      | Niveau de chaque marche : l'écart avec le fichier doit rester constant. Voyant **saturation** à −3 et −1 dBFS. À −70 dBFS, lire le niveau RMS |
| 12, 13 (une voie)      | Le son est du bon côté ; diaphonie à 1 kHz                                                    |
| 14, 15 (bruit rose)    | Diaphonie par octave ; l'équilibre affiche « un seul canal »                                  |
| 16 à 29 (fréquences)   | Niveau RMS de chaque palier, comparé à celui de 1 kHz (−13,0 dBFS pour une chaîne parfaite)   |
| 30 (SMPTE)             | Spectre autour de 7 kHz : raies à ± 60 et ± 120 Hz, très basses                              |
| 31 (opposition)        | La corrélation descend vers −1 : c'est normal ici. L'alerte « opposition de phase » aussi    |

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

**Lire les valeurs**

- **Deux façons de donner un niveau.** Le niveau d'un sinus est donné en amplitude (−20 dBFS dans le fichier → −20,0).
  Le niveau RMS des vumètres est 3 dB plus bas pour un sinus.
- **Dynamique** = niveau RMS d'un sinus pleine échelle (−3,01 dBFS) moins le bruit de fond. La page la calcule.
- **THD « < »** : les harmoniques sont sous le bruit de fond. La THD vaut au plus cette valeur.
- **« — » pour la THD** sous 165 Hz et au-dessus de 10 kHz : les harmoniques tombent dans le lobe du sinus, ou
  au-delà de 20 kHz. Sous 70 Hz, le plugin ne cherche pas de sinus : à 20 et 31,5 Hz, lire le niveau RMS.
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
python3 /tmp/capture_flux.py 990 - | flac --force-raw-format --endian=little --sign=signed --channels=2 \
    --bps=24 --sample-rate=96000 -o /tmp/cap.flac -
```

- **990 s** couvrent deux tours complets du disque, quel que soit le moment du départ. Un tour du CD-S300 dure
  459,9 s : les 457 s du disque, plus le retour au début.
- **FLAC plutôt que WAV** au-delà d'un tour. `/tmp` est en mémoire sur le Pi (450 Mo sur un Pi 3), et 990 s en WAV
  pèsent 570 Mo. Le FLAC de 990 s pèse 285 Mo (`sudo apt install flac`). Pour un seul tour, `capture_flux.py 470
  cap.wav` suffit.
- **Pas dans `/dev/shm`** : systemd efface les fichiers de l'utilisateur à la fin de la session SSH. Pour une longue
  capture, la lancer avec `nohup`, ou dans `screen`.
- **Disque v2** : un tour dure environ 565 s (562 s de disque, plus le retour au début). `capture_flux.py 600 -`
  en couvre un, quel que soit le moment du départ, avec ses deux repères (FLAC d'environ 175 Mo). Deux tours
  demandent 1 200 s, soit un FLAC de 345 Mo : c'est trop pour `/tmp` sur un Pi 3, dont la mémoire est en jeu. Faire
  alors deux captures d'un tour.
- La dernière ligne du journal doit indiquer **0 paquet perdu**. Dans l'onglet Statut, le détail des erreurs doit
  aussi rester à « 0 débordement(s) ALSA ».

`releve_analyse.py` relève en même temps la page du plugin toutes les 0,5 s, en lignes JSON. Il tourne sur le PC :

```
python releve_analyse.py <pi> 990 releve.jsonl
```

Il remet les compteurs à zéro, puis lance la mesure du bruit de fond au premier long silence. Comparer ses valeurs
à l'analyse hors ligne permet de vérifier le plugin lui-même : c'est ainsi que les sept défauts du plugin 1.0 ont été
trouvés.

### Méthode d'analyse

Le bilan de la WM8782 a suivi ces étapes, avec Python, `numpy` et `scipy`. Elles valent pour toute carte.

1. **Recaler la capture sur le fichier.** Avec le disque v2, `recaler.py` le fait :
   `python recaler.py cap.wav plan_v2.tsv` (WAV 16, 24 ou 32 bits ; un FLAC se décode d'abord avec `flac -d`).
   Il donne la position de chaque repère à une fraction d'échantillon près, l'ordre et la polarité des voies, leur
   décalage, l'écart d'horloge sur un tour complet, et l'heure de chaque plage dans la capture. Il lit le WAV par
   morceaux (quelques dizaines de Mo de mémoire), mais une capture décodée est grosse : le lancer sur le PC. Avec le
   disque v1, on cherche le début de chaque tour par
   intercorrélation des enveloppes de niveau (capture et fichier). Chaque plage se découpe ensuite à partir du plan, avec 1 s de marge au début et 0,5 s
   à la fin, pour ignorer les fondus.
2. **Mesurer l'écart d'horloge.** On lit la fréquence du sinus de 1 kHz (plage 2) par moindres carrés : 1 kHz
   × (1 + écart). L'écart entre le lecteur et la carte était de −7,7 ppm. On en tient compte partout où l'on compare au
   fichier : rapport de rééchantillonnage = 96 000 / 44 100 / (1 + écart).
3. **Sinus** : on ajuste par moindres carrés, sur toute la durée du palier, le fondamental et les harmoniques 2 à 10,
   à leur fréquence exacte. On obtient le niveau, la THD (harmoniques) et la THD+N (le reste, filtré de 20 Hz à
   20 kHz). Sur 8 s, une harmonique se lit à plus de 40 dB sous le bruit de fond.
4. **Bruit** : sur le silence numérique, valeur RMS après un filtre de 20 Hz à 20 kHz, puis avec la pondération A.
   Le spectre (Welch, 16 384 points) montre la forme du bruit et les raies parasites. La cohérence entre voies dit si
   le bruit est commun (masse, alimentation) ou propre à chaque voie.
5. **Diaphonie** : sur le bruit rose d'une seule voie, interspectre entre la voie alimentée et l'autre. Seule la part
   cohérente compte : le bruit de fond de l'autre voie ne fausse pas le résultat.
6. **Réponse en fréquence et polarité** : fonction de transfert entre le fichier rééchantillonné et la capture
   (interspectre sur le bruit rose), et niveau de chaque palier de fréquence. Le signe du gain donne la polarité ; la
   pente de la phase donne l'écart de temps entre les voies.
7. **Intermodulation** : raies à 7 kHz ± 60 Hz, ± 120 Hz… sur la plage 30, rapportées à la raie de 7 kHz.
8. **Deux tours** : chaque mesure est faite sur chacun des tours. Les deux résultats doivent concorder à quelques
   centièmes de dB.

### Pièges

- **Voies inversées, droite en avance d'un échantillon** : c'est la [trame I2S décalée](Bilan-WM8782#trame-i2s-décalée-émetteur-113)
  du Pi esclave. L'émetteur 1.13 la corrige. Sur une capture plus ancienne, il faut remettre en ordre :
  gauche(n) = droite(n − 1), droite(n) = gauche(n). Sinon, la diaphonie, la phase et la réponse en fréquence sont
  fausses.
- **Fonction de transfert à −70 dB, ou cohérence nulle** : écart d'horloge pris avec le mauvais signe, ou voies
  inversées.
- **Comparer au bon fichier** : le MD5 du WAV doit être celui donné plus haut.
- **Plugin 1.0** : THD gonflée par le bruit et THD+N fausse sur les paliers de fréquence. Utiliser la 1.1.0.

## Après le bilan

- Remettre le gain d'entrée, les égaliseurs et `VBAN_FORMAT` comme avant.
- Sur la page du plugin, revenir à **Bruit : estimation auto**. Arrêter le plugin s'il ne sert pas.
- Effacer les captures de `/tmp` sur le Pi.

## Bilans publiés

| Carte   | Pi   | Source          | Dynamique de la chaîne | THD à −1 dBFS | Page                  |
|---------|------|-----------------|-------------------|---------------|----------------------------|
| WM8782  | Pi 3 | Yamaha CD-S300 + préampli Rotel | 81,8 dB (85,0 dB A), limitée par le préampli | −89 à −90 dB | [Bilan WM8782](Bilan-WM8782) |
| PCM1802 | Pi 2 | —               | à mesurer         |               | [Feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md) |

Un bilan d'une autre carte ou d'un autre lecteur est bienvenu : voir [Participer](Participer). Joindre le relevé, le
modèle de la carte et de la source, et si possible le fichier `cap.flac`.

Voir aussi : [Mesures](Mesures), [Plugin Analyse audio](Plugin-Analyse-audio), [Matériel](Matériel).
