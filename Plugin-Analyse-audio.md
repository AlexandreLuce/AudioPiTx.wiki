**En bref** : une page de mesure (lien **Ouvrir sa page**, port 8941) pour régler et vérifier la chaîne d'entrée :
niveaux, sonie EBU R128 et crête vraie, rapport signal/bruit et plage dynamique (AES17), saturation, équilibre et
image stéréo (goniomètre, corrélation, écart de temps entre voies), composante continue, spectre, ronflement
secteur, diaphonie, et analyse d'un sinus de test (THD).

![Page du plugin Analyse audio sur un Pi 3 pendant de la musique : RMS −24 dBFS, facteur de crête 13 dB, canaux équilibrés, spectre de la musique, aucun ronflement ni sinus de test détecté](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/plugin-analyse.png)

## Avant de mesurer

Le plugin mesure le flux de l'émetteur, donc **après** le gain d'entrée et l'égaliseur. Pour mesurer la carte ADC
seule : égaliseur (et égaliseur 10 bandes) en **bypass**, gain d'entrée à **0 dB**.

## Mesures

| Mesure                   | Ce qui est affiché                                                                   |
|--------------------------|--------------------------------------------------------------------------------------|
| **Niveaux**              | RMS et crête en dBFS par canal (instantané, sur 1 s, crête maximale), facteur de crête, historique de 60 s |
| **Sonie** (1.2.0)        | Sonie pondérée K (ITU-R BS.1770-4, EBU R128) en LUFS : momentanée (0,4 s), court terme (3 s), intégrée et plage de sonie (LRA) depuis la dernière remise à zéro, historique de 60 s. Cible au choix (−23, −16 ou −14 LUFS) et écart en LU. Calculée en continu, même page fermée |
| **Crête vraie** (1.2.0)  | Crête entre les échantillons (BS.1770-4, annexe 2), en dBTP : maximale et actuelle par voie. Alerte au-dessus de −1 dBTP (réglable) : un encodeur MP3 ou un convertisseur saturerait |
| **Rapport signal/bruit** | Niveau moyen du son face au bruit de fond. Bruit estimé seul dans les silences de la dernière minute, ou **mesuré** (bouton *Mesurer le bruit de fond*, 5 s, source coupée) et retenu. Bruit et plage dynamique (sinus pleine échelle / bruit) de 20 Hz à 20 kHz et pondérés A, comme la norme AES17 (1.2.0) |
| **Sinus de test**        | Quand un sinus domine nettement (générateur, appli de téléphone, CD de test ; la musique ne compte pas) : fréquence, niveau, THD (harmoniques 2 à 10, au-dessus de 165 Hz avec la FFT de 8192 points), THD + bruit et rapport signal/bruit sur 20 Hz – 20 kHz |
| **Saturation**           | Nombre d'écrêtages (3 échantillons de suite ou plus à pleine échelle) et d'échantillons, et saturation signalée par l'émetteur à l'entrée |
| **Déséquilibre G/D**     | Écart de niveau en dB et corrélation entre canaux, sur les 30 dernières secondes de son |
| **Image stéréo** (1.2.0) | Goniomètre (G et D à 45°, mono vertical, opposition de phase horizontale), corrélation de phase sur 300 ms, écart de temps entre voies en µs et en fraction d'échantillon, voies en opposition signalées |
| **Composante continue**  | Moyenne de chaque canal sur 10 s, en dBFS et en % de la pleine échelle ; alerte au-delà de −60 dBFS |
| **Spectre FFT**          | 4 096 à 32 768 points, échelle logarithmique, maxima, repères du secteur, lecture au survol |
| **Ronflement secteur**   | Raies à 50 Hz (ou 60 Hz) et à leurs multiples jusqu'à 1 kHz ; alerte au-delà de −90 dBFS par raie. Les notes de musique voisines (le sol grave à 49 Hz…) sont écartées |
| **Diaphonie**            | Part d'un canal retrouvée dans l'autre (globale, sur le sinus et par octave), mesurée automatiquement quand **un seul canal reçoit du son** (l'autre au moins 30 dB plus bas, par exemple relié à la masse) |

<details>
<summary>Critères de détection détaillés</summary>

- **Sinus de test** : plus de 99 % de la puissance dans une raie, fréquence et niveau stables depuis 3 s. La
  moyenne du spectre repart de zéro quand le signal change, et le bruit tombé dans les cases des harmoniques est
  retranché de la THD. Si les harmoniques restent sous ce bruit, la THD est affichée comme une limite (« < »). Une
  raie parasite qui tombe sur une harmonique compte dans la THD.
- **Déséquilibre** : seuls les blocs où les deux canaux ont du son comptent ; un seul canal → « un seul canal ».
- **Ronflement** : mesuré sur 1 s (résolution 1 Hz). Une raie compte si elle dépasse de 10 dB le bruit voisin et
  tombe sur un multiple exact du secteur (à 0,2 Hz près). Les mêmes raies doivent être là depuis 10 s ; pendant le
  son, il en faut au moins deux, dont une des trois premières (50, 100 ou 150 Hz) ; une raie qui rejoint la série
  doit elle aussi durer 5 s. Au-delà de la 6ᵉ, une raie plus
  forte de 12 dB que les trois premières est écartée : c'est un sinus (1 kHz = 20 × 50 Hz), pas du ronflement.
- **Diaphonie** : seule la part cohérente compte ; le bruit de fond de l'autre canal ne fausse pas le résultat
  (limite de mesure affichée).
- **Spectre** : fenêtre de Kaiser.
- **Sonie** : filtre K appliqué dans le domaine fréquentiel, par blocs de 100 ms. Le grave (sous 150 à 400 Hz) est
  décimé vers 3 kHz puis filtré exactement, avec 100 ms de contexte ; l'aigu est pris sur le spectre de la
  différence première du bloc. Portes de la norme : −70 LUFS, puis −10 LU (intégrée) ou −20 LU (LRA, 10ᵉ à 95ᵉ
  centile des valeurs court terme). Un bloc sous −75 LUFS, après un autre, n'est pas calculé.
- **Crête vraie** : suréchantillonnage ×4 à 44,1 et 48 kHz, ×2 à 88,2 et 96 kHz (sinus cardinal à fenêtre de
  Kaiser, 24 points), calculé autour des sommets, et seulement quand la crête échantillon approche du seuil d'alerte
  (6 dB en dessous) : au-dessous, la crête échantillon est donnée. Un bloc de retard.
- **Bruit AES17** : spectre moyen des moments calmes (au plus 2 dB au-dessus du bruit estimé), ou de la mesure du
  bruit de fond, intégré de 20 Hz à 20 kHz, et avec la pondération A.
- **Écart de temps** : pic de corrélation (GCC-PHAT, ±2 ms), puis pente de la phase entre 200 Hz et 16 kHz sur les
  fréquences cohérentes (cohérence ≥ 0,6). Il faut un même son sur les deux voies.
</details>

<details>
<summary>Vérifications (1.2.0)</summary>

- **Sonie**, face à un filtre K temporel de référence : sinus de 12 Hz à 10 kHz, infrasons, bruits, musique, clics
  et salves : intégrée à 0,01 LU près, momentanée à 0,04 LU près. Cas de la norme EBU Tech 3341 (−23,0 LUFS) et
  Tech 3342 (LRA de 10, 5, 20 et 15 LU) exacts.
- **Crête vraie** : sinus à fs/4 déphasé de 45° (0 dBTP pour une crête échantillon de −3 dBFS) lu à +0,1 dBTP ;
  bruit blanc à 0,4 dB sous une référence suréchantillonnée 16 fois (limite du ×4 de la norme).
- **Écart de temps** : voie droite retardée de 1, 0,37 et −2 échantillons à 96 kHz, lue à +10,42, +3,85 et
  −20,83 µs ; opposition de phase reconnue.
- **Bruit AES17** : bruit blanc de −85 dBFS RMS à 96 kHz lu à −88,8 dBFS (20 Hz – 20 kHz) et −90,9 dBFS (A),
  valeurs théoriques.
- THD et diaphonie inchangées par rapport à la 1.1.0 (plages 41 à 66 du disque de test, simulées).
- **Sur un Pi 3**, carte WM8782 seule (entrée court-circuitée) : bruit de −94,1 / −94,0 dBFS (20 Hz – 20 kHz),
  −97,9 / −97,8 dBFS (A), plage dynamique de 91,1 / 91,0 dB, raie de 50 Hz à −97,8 dBFS. C'est à 0,3 dB près ce
  que donne le [bilan de la carte](Bilan-WM8782#carte-seule-entrée-court-circuitée), mesuré à part sur une
  capture.
</details>

## Sans la page ouverte

La carte du plugin (onglet *Plugins*) résume les mesures et les alertes même page fermée. L'analyse fine (spectre,
sinus, diaphonie) ne tourne à pleine cadence que page ouverte.

Processeur à 96 kHz / 24 bits, page fermée / ouverte, en % d'un cœur :

| Version                    | Pi 3          | Pi 2          |
|----------------------------|---------------|---------------|
| 1.2.0, entrée au silence   | 10 % / 24 %   | non mesuré    |
| 1.1.0, disque de test      | 9 % / 18 %    | 18 % / 39 %   |

La sonie et la crête vraie de la 1.2.0 tournent même page fermée. Sur un Pi 3, elles ajoutent 6 à 8 % d'un cœur
pendant le son, et presque rien au silence. Paquet système : `python3-numpy` (installé avec le plugin).

## Faire un bilan de votre carte

Un CD ou un fichier de signaux de test (sinus à différentes fréquences et niveaux, silence, un seul canal) permet de
mesurer votre carte ADC en quelques minutes : fichiers, déroulé et feuille de relevé dans
[Essais de qualité](Essais-de-qualité). Exemple complet avec la WM8782 : [Bilan WM8782](Bilan-WM8782) ; celui
de la PCM1802 est le chantier 2 de la [feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md).
Vos résultats sont les bienvenus ([Participer](Participer)).

À savoir pour lire les valeurs :
- sous 70 Hz, le sinus n'est pas reconnu (résolution de la FFT) : lisez le niveau RMS ;
- au-dessus de 10 kHz, ses harmoniques sortent de la bande : THD + bruit seulement ;
- la THD + bruit d'une carte est souvent limitée par son bruit de fond : comparez-la au rapport signal/bruit.

Voir aussi : [Plugins](Plugins), [Mesures](Mesures).
