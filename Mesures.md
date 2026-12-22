**En bref** : les chiffres mesurés sur les Pi de test (un Pi 2 avec PCM1802, un Pi 3 avec WM8782) : charge du
processeur, retards, écritures sur la carte SD, premiers essais des cartes ADC. Les mesures audio complètes des deux
cartes sont les chantiers 2 et 3 de la [feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md).

## Processeur

À 96 kHz / 24 bits, en % d'**un** cœur.

| Élément                                          | Pi 2                  | Pi 3            |
|--------------------------------------------------|-----------------------|-----------------|
| Émetteur, égaliseur paramétrique compris         | ≈ 15 %                |                 |
| Ancienne chaîne (`vban_emitter` + `arecord`)     | 2 cœurs à 100 %       |                 |
| Écoute dans le navigateur (page web, Python)     | ≈ 15 %                |                 |
| Enregistreur WAV / FLAC (niveau 5)               | 17 % / 33 %           |                 |
| Analyse audio, page fermée / ouverte             | 18 % / 39 %           | 9 % / 18 %      |
| Discord en diffusion / hors du salon             | ≈ 45 % / 2 %          |                 |
| Surface de contrôle MIDI                         | négligeable           |                 |

Calcul des égaliseurs dans l'émetteur, sur un Pi 2 (sans page ouverte / avec une page qui affiche les indicateurs
de bande) :

| Configuration                    | Égaliseurs seuls |
|----------------------------------|------------------|
| Paramétrique seul                | 8,6 % / 11,8 %   |
| + 10 bandes en bypass            | 8,7 % / 19,2 %   |
| + 10 bandes réglées              | 15,9 % / 26,5 %  |

Le reste de l'émetteur (capture, paquets) ajoute environ 7 %.

## Retards

| Chemin                                      | Retard                                           |
|---------------------------------------------|--------------------------------------------------|
| Capture (période ALSA de 256 trames)        | 2,7 ms                                           |
| Écoute dans le navigateur (Edge, Windows)   | ≈ 0,25 s                                         |
| DLNA vers Volumio (WAV 96 kHz / 24 bits)    | 0,1 s (+ sortie ALSA de Volumio)                 |
| DLNA vers Volumio (FLAC · LPCM 16 · MP3)    | 0,22 · 0,24 · 0,40 s                             |
| DLNA vers Lecteur Windows Media (FLAC)      | 1,3 s                                            |
| DLNA vers Lecteur Windows Media (WAV · L16 · MP3) | 3,2 · 3,7 à 5,7 · 6,2 s                    |
| Discord (plugin seul)                       | 60 à 150 ms, plus le réseau et le client         |

Les conversions DLNA (FLAC, MP3, 16 bits) passent par ffmpeg sans analyse préalable de l'entrée ; l'audio accumulé
pendant son lancement (environ 1 s sur un Pi 2) est écarté : la conversion n'ajoute que quelques dizaines de
millisecondes.

## Carte SD

Mesure de 30 min en marche normale, flux en cours (compteur d'écritures du disque, écritures par processus,
fichiers modifiés) :
- Pi 3 : environ **5 Mo par jour**, uniquement le journal du système de fichiers et l'horloge de `systemd-timesyncd` ;
- la mémoire d'échange (zram) n'a rien écrit sur la carte ;
- Enregistreur : environ 1,4 Go par heure en FLAC 96 kHz / 24 bits, 2 Go en WAV.

## Carte PCM1802 sans quartz

Premiers essais sur un Raspberry Pi 2, à 96 kHz / 24 bits :
- carte reconnue en 2 s, horloge SCKI de 24,576 MHz sur la broche 7 ;
- échantillons reçus en continu : aucun débordement, aucun paquet perdu, 16 % d'un cœur ;
- fréquence mesurée sur 60 s : 96 055 Hz pour 96 000, dans la marge de la mesure ;
- entrée à vide : bruit de fond d'environ −97 dBFS RMS sur les deux voies.

Restent à mesurer avec une source : ordre gauche / droite, rapport signal/bruit, distorsion, diaphonie, réponse en
fréquence (chantier 2).

## Carte WM8782

Mesures prévues au chantier 3, avec les mêmes signaux de test que la PCM1802, pour comparer les deux cartes.

## Vos mesures

Le plugin [Analyse audio](Plugin-Analyse-audio) donne les mêmes mesures sur votre matériel. Partagez-les (modèle de
Pi, carte ADC, source) : [Participer](Participer).
