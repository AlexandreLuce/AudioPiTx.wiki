**En bref** : une page de mesure (lien **Ouvrir sa page**, port 8941) pour régler et vérifier la chaîne d'entrée :
niveaux, rapport signal/bruit, saturation, équilibre gauche/droite, composante continue, spectre, ronflement secteur,
diaphonie, et analyse d'un sinus de test (THD).

![Page du plugin Analyse audio sur un Pi 3 pendant de la musique : RMS −24 dBFS, facteur de crête 13 dB, canaux équilibrés, spectre de la musique, aucun ronflement ni sinus de test détecté](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/plugin-analyse.png)

## Avant de mesurer

Le plugin mesure le flux de l'émetteur, donc **après** le gain d'entrée et l'égaliseur. Pour mesurer la carte ADC
seule : égaliseur (et égaliseur 10 bandes) en **bypass**, gain d'entrée à **0 dB**.

## Mesures

| Mesure                   | Ce qui est affiché                                                                   |
|--------------------------|--------------------------------------------------------------------------------------|
| **Niveaux**              | RMS et crête en dBFS par canal (instantané, sur 1 s, crête maximale), facteur de crête, historique de 60 s |
| **Rapport signal/bruit** | Niveau moyen du son face au bruit de fond. Bruit estimé seul dans les silences de la dernière minute, ou **mesuré** (bouton *Mesurer le bruit de fond*, 5 s, source coupée) et retenu. Plage dynamique (sinus pleine échelle / bruit) |
| **Sinus de test**        | Quand un sinus domine nettement (générateur, appli de téléphone, CD de test ; la musique ne compte pas) : fréquence, niveau, THD (harmoniques 2 à 10, au-dessus de 165 Hz avec la FFT de 8192 points), THD + bruit et rapport signal/bruit sur 20 Hz – 20 kHz |
| **Saturation**           | Nombre d'écrêtages (3 échantillons de suite ou plus à pleine échelle) et d'échantillons, et saturation signalée par l'émetteur à l'entrée |
| **Déséquilibre G/D**     | Écart de niveau en dB et corrélation entre canaux, sur les 30 dernières secondes de son |
| **Composante continue**  | Moyenne de chaque canal sur 1 s, en dBFS et en % de la pleine échelle ; alerte au-delà de −60 dBFS |
| **Spectre FFT**          | 4 096 à 32 768 points, échelle logarithmique, maxima, repères du secteur, lecture au survol |
| **Ronflement secteur**   | Raies à 50 Hz (ou 60 Hz) et à leurs multiples jusqu'à 1 kHz ; alerte au-delà de −90 dBFS par raie. Les notes de musique voisines (le sol grave à 49 Hz…) sont écartées |
| **Diaphonie**            | Part d'un canal retrouvée dans l'autre (globale, sur le sinus et par octave), mesurée automatiquement quand **un seul canal reçoit du son** (l'autre au moins 30 dB plus bas, par exemple relié à la masse) |

<details>
<summary>Critères de détection détaillés</summary>

- **Sinus de test** : plus de 99 % de la puissance dans une raie, fréquence et niveau stables depuis 3 s.
- **Ronflement** : mesuré sur 1 s (résolution 1 Hz). Une raie compte si elle dépasse de 10 dB le bruit voisin et
  tombe sur un multiple exact du secteur (à 0,2 Hz près). Les mêmes raies doivent être là depuis 10 s ; pendant le
  son, il en faut au moins deux, dont une des trois premières (50, 100 ou 150 Hz).
- **Diaphonie** : seule la part cohérente compte ; le bruit de fond de l'autre canal ne fausse pas le résultat
  (limite de mesure affichée).
- **Spectre** : fenêtre de Kaiser.
</details>

## Sans la page ouverte

La carte du plugin (onglet *Plugins*) résume les mesures et les alertes même page fermée. L'analyse fine (spectre,
sinus, diaphonie) ne tourne à pleine cadence que page ouverte.

Processeur à 96 kHz / 24 bits, page fermée / ouverte : Pi 3 9 % / 18 % d'un cœur, Pi 2 18 % / 39 %. Paquet
système : `python3-numpy` (installé avec le plugin).

## Faire un bilan de votre carte

Un CD ou un fichier de signaux de test (sinus à différentes fréquences et niveaux, silence, un seul canal) permet de
mesurer votre carte ADC en quelques minutes. Les mesures de référence des cartes PCM1802 et WM8782 sont en cours
(chantiers 2 et 3 de la [feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md)) ; vos
résultats sont les bienvenus ([Participer](Participer)).

Voir aussi : [Plugins](Plugins), [Mesures](Mesures).
