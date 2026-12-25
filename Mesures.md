**En bref** : les chiffres mesurés sur les Pi de test (un Pi 2 avec PCM1802, un Pi 3 avec WM8782) : charge du
processeur, retards, écritures sur la carte SD, performances audio des cartes ADC. Les bilans complets des deux cartes
sont faits : [Bilan WM8782](Bilan-WM8782) et [Bilan PCM1802](Bilan-PCM1802). Services tués, saturation et
endurance de 8 h : [Essais de robustesse](Essais-de-robustesse).

## Processeur

À 96 kHz / 24 bits, en % d'**un** cœur.

| Élément                                          | Pi 2                  | Pi 3            |
|--------------------------------------------------|-----------------------|-----------------|
| Moteur audio 2.4, paramétrique en bypass         | 12,7 % (indicateurs affichés) | 5,9 % (7,7 % console ouverte) |
| Ancienne chaîne (`vban_emitter` + `arecord`)     | 2 cœurs à 100 %       |                 |
| Écoute dans le navigateur (page web, Python)     | ≈ 15 %                |                 |
| Enregistreur WAV / FLAC (niveau 5)               | 17 % / 33 %           |                 |
| Analyse audio, page fermée / ouverte             | 18 % / 39 % (1.1.0)   | 10 % / 24 % (1.2.0) |
| Discord en diffusion / hors du salon             | ≈ 45 % / 2 %          |                 |
| Snapcast, serveur intégré, un lecteur (FLAC / PCM) | voir ci-dessous     |                 |
| Surface de contrôle MIDI                         | négligeable           |                 |
| WLED Audio Sync (50 paquets/s)                   | 15 %                  | 10 %            |
| Émetteur Bluetooth (plugin, + bluez-alsa)        |                       | 12 % + 2 %      |

**Moteur audio 2.4** (indicateurs de bande sur NEON, calculs sautés en bypass), 96 kHz / 24 bits, 60 s par mesure,
réglages de tous les jours de chaque Pi :

| Pi et réglages                                                         | Moteur 2.3 | Moteur 2.4 |
|------------------------------------------------------------------------|------------|------------|
| Pi 2, paramétrique en bypass, une page affiche les indicateurs         | 20,1 %     | 12,7 %     |
| Pi 3, paramétrique en bypass, 10 bandes à plat, filtre en bypass        | 8,7 %      | 5,9 %      |
| Pi 3, mêmes réglages, console ouverte (indicateurs)                    | 13,8 %     | 7,7 %      |

Depuis la page web 2.26.0, les indicateurs ne sont demandés que si un égaliseur est déplié dans l'onglet *Console*
affiché. Pi 3, console ouverte, sur de la musique, 45 s par mesure : 7,0 et 7,3 % égaliseurs dépliés, 6,2 % repliés.

Calcul seul (banc sur un Pi 2, sans la capture) :

| Configuration                                       | Moteur 2.3 | Moteur 2.4 |
|-----------------------------------------------------|------------|------------|
| Tout en bypass (au bit près)                        | 4,6 %      | 2,2 %      |
| Paramétrique en bypass depuis plus de 10 s          | 6,7 %      | 2,2 %      |
| Paramétrique + 10 bandes + filtre 24 dB             | 17,3 %     | 13,7 %     |
| Mêmes réglages + indicateurs                        | 27,8 %     | 17,3 %     |

Le son ne change pas : sur 576 000 échantillons par essai, au plus 2 diffèrent du dernier bit (24 bits), et le bypass
reste au bit près. Les indicateurs s'écartent de 0,002 dB en moyenne (0,07 dB au plus) du calcul en double précision.

Calcul des égaliseurs avant le moteur 2.4, sur un Pi 2 (sans page ouverte / avec une page qui affiche les indicateurs
de bande) :

| Configuration                    | Égaliseurs seuls |
|----------------------------------|------------------|
| Paramétrique seul                | 8,6 % / 11,8 %   |
| + 10 bandes en bypass            | 8,7 % / 19,2 %   |
| + 10 bandes réglées              | 15,9 % / 26,5 %  |

Le reste du moteur audio (capture, flux commun) ajoute environ 6 %.

**Filtre résonant**, moteur audio 2.2 complet sur un Pi 2, 96 kHz / 24 bits, 30 s par mesure, sans page ouverte :

| Configuration                                   | Moteur audio |
|-------------------------------------------------|--------------|
| Tout en bypass (au bit près)                    | 6,9 %        |
| Paramétrique réglé                              | 8,4 %        |
| Paramétrique + filtre 12 dB / 24 dB             | 9,5 % / 10,2 % |
| Filtre seul, 12 dB / 24 dB                      | 9,5 % / 10,2 % |

Coefficients du filtre recalculés toutes les 32 trames, et seulement quand un réglage bouge : un filtre immobile ne
coûte que son calcul. Plugin *Égaliseur paramétrique* désactivé : ses filtres ne sont plus calculés du tout.

**Snapcast multipièce** (passerelle 1.0.0), Pi 3 serveur intégré (FLAC, 96 kHz / 24 bits), deux lecteurs Volumio, DLNA en service,
9 min : moteur audio 8,0 %, service Snapcast (passerelle et serveur) 15,6 %, DLNA 1,4 %, page web 4,3 %.

**Moteur audio 2.0**, Pi 2, 96 kHz / 24 bits, égaliseur en bypass, 60 s par mesure :

| Configuration                          | Émetteur 1.14                    | Moteur audio 2.0                             |
|----------------------------------------|----------------------------------|----------------------------------------------|
| VBAN seul                              | 16,4 %                           | 19,2 % (moteur 15,1 %, VBAN 4,1 %)           |
| VBAN + un lecteur Snapcast (hors snapserver) | 33,6 % (émetteur 22,9 %, passerelle 10,7 %) | 29 % (moteur 16 %, VBAN 5 %, passerelle 8 %) |

Le flux VBAN, maintenant un service à part, coûte surtout ses réveils (375 par seconde) ; en échange, un lecteur de
plus (Snapcast, DLNA, écoute, plugin) ne coûte plus rien au moteur, et chacun lit le flux commun par blocs.

Les ajouts de l'émetteur 1.13 ne coûtent rien de mesurable (Pi 3, 2 min par mesure, même configuration) :
- **émetteur 1.13** (remise en ordre des voies) : 8,8 et 9,2 % d'un cœur, contre 8,8 % pour la 1.12 ;
- **Analyse audio 1.1.0** : 9,7 % page fermée et 20,5 % page ouverte, contre 9,8 et 19,9 % pour la 1.0.1, sur le
  même disque de test.

**Analyse audio 1.2.0** (sonie EBU R128, crête vraie, bruit AES17), Pi 3, 60 s par mesure, entrée court-circuitée :
10,2 % page fermée, environ 24 % page ouverte (quatre lectures par seconde, comme la page). Au silence, la sonie
n'est pas calculée (blocs sous −75 LUFS) ; avec du son, elle ajoute 6 à 8 % page fermée.

**Snapcast** (émetteur 1.14), Pi 2, 96 kHz / 24 bits, serveur intégré, un lecteur sur le Pi 3, 40 s par mesure :

| Processus                         | Un lecteur à l'écoute | Aucun lecteur |
|-----------------------------------|-----------------------|---------------|
| `snapserver`, codec FLAC / PCM    | 18,5 % / 8,8 %        | 0,7 à 1,4 %   |
| Passerelle `audiopitx-snapcast`   | 10,7 %                | 1,1 à 1,5 %   |
| Émetteur (copie locale du flux)   | + 6 % (22,9 % contre 17,1 %) | + 0    |

La passerelle passe surtout son temps à recevoir les paquets (375 par seconde) : conversion 24 → 32 bits 1,4 %,
traitement des paquets 0,9 %, envoi et réception 2 %. Lire les paquets par lots de 10 ms n'a rien changé.

Son vérifié au bit près entre la capture du Pi 2 et la sortie d'un lecteur sur le Pi 3 : 6,2 M trames (65 s) avec
le serveur intégré, 4,3 M trames (45 s) vers un serveur existant ; seules différences, 10 trames doublées une à une
par le lecteur lui-même pour se synchroniser. Écart d'horloge de la PCM1802 du Pi 2 : + 1,9 à 2 ppm. Avec la priorité
temps réel, aucun recalage du serveur ni correction chez le lecteur en 5 min ; sans elle, un recalage toutes les 5 à
20 s (FLAC, Pi 2).

Avec tous les services en marche (émetteur, DLNA, page web, Wi-Fi, égaliseur 10 bandes, MIDI, Enregistreur), le
Pi 3 est occupé à environ 10 % au total ; 0 débordement ALSA.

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
| Snapcast                                    | retard de lecture choisi (1 s par défaut), le même pour tous les lecteurs |
| Bluetooth vers un PC Windows (SBC)          | 0,51 à 0,53 s ([Émetteur Bluetooth](Plugin-Émetteur-Bluetooth)) |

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
- entrée à vide : bruit de fond d'environ −97 dBFS RMS sur les deux voies (−99,6 dBFS RMS au bilan).

Bilan avec le lecteur CD-S300 branché en direct (22 kΩ en série), moteur 2.7.1. Tableau complet et figures :
[Bilan PCM1802](Bilan-PCM1802).

| Mesure                                   | Résultat (chaîne complète, lecteur compris)          |
|------------------------------------------|------------------------------------------------------|
| Bruit de fond, 20 Hz – 20 kHz            | −70,9 dBFS RMS (−86,5 dBFS pondéré A) : boucle de masse par le câble RCA |
| Idem, autre alimentation du Pi           | −72,0 dBFS RMS (−89,0 dBFS pondéré A) : la boucle de masse reste |
| Bruit au-dessus de 2 kHz                 | −101,5 dBFS RMS (−146 dB/Hz)                         |
| Carte seule, entrée ouverte              | −99,6 dBFS RMS                                       |
| THD à 997 Hz, −6 dBFS                    | −92,5 dB                                             |
| THD à 20 kHz / 21 Hz, −6 dBFS            | −83,3 dB / −45,9 dB (condensateurs d'entrée de la carte) |
| THD+N à 1 kHz, −1 dBFS                   | −60 dB (limitée par la boucle de masse)              |
| Réponse 20 Hz – 19 kHz                   | −6,7 à +0,05 dB (±0,07 dB de 500 Hz à 19 kHz)        |
| Diaphonie à 997 Hz / 20 kHz              | −76 / −49 dB (G → D), −78 / −50 dB (D → G)           |
| Intermodulation SMPTE / CCIF             | −88 dB / −94 à −100 dB                               |
| Gigue (J-test)                           | 5 à 9 ps crête                                       |
| Niveau d'entrée                          | 0 dBFS du CD → −0,75 dBFS (22 kΩ) : pas de saturation sur le disque, marge faible |
| Horloge de la carte                      | −16,0 ppm par rapport au lecteur                     |

## Carte WM8782

Raspberry Pi 3, 96 kHz / 24 bits, lecteur CD Yamaha CD-S300, préampli Rotel (il règle le niveau : la carte n'a pas
de potentiomètre) et disque de test de 71 plages. Tableau complet et
figures : [Bilan WM8782](Bilan-WM8782) ; disque de test, mise en œuvre et méthode : [Essais de qualité](Essais-de-qualité).

| Mesure                                   | Résultat (chaîne complète, lecteur et préampli compris) |
|------------------------------------------|------------------------------------------------------|
| Bruit de fond, 20 Hz – 20 kHz            | −84,5 dBFS RMS (−88,0 dBFS pondéré A)                |
| Dynamique (sinus pleine échelle / bruit) | 81,5 dB (85,0 dB A), limitée par le bruit du préampli |
| Carte seule, entrée court-circuitée      | −94,0 dBFS RMS (−97,9 dBFS A) : 91,0 dB de dynamique (94,9 dB A) |
| THD à 997 Hz, −6 dBFS                    | −91,5 dB                                             |
| THD à 20 kHz, −6 dBFS                    | −71,4 dB (2ᵉ harmonique)                             |
| THD+N à 1 kHz, −1 dBFS                   | −77,1 dB (limitée par le bruit)                      |
| Réponse 20 Hz – 19 kHz                   | −0,7 à +0,0 dB (±0,04 dB de 125 Hz à 8 kHz)          |
| Diaphonie à 997 Hz / 20 kHz              | −88 / −69 dB (G → D), −91 / −71 dB (D → G)          |
| Intermodulation SMPTE / CCIF             | −78 dB / −100 à −109 dB                              |
| Gigue (J-test)                           | 50 à 67 ps crête                                     |
| Niveau d'entrée                          | Volume du préampli réglé pour 0 dBFS du CD → −2,5 dBFS : pas de saturation |
| Ronflement                               | 50 Hz −93,6 dBFS, 100 Hz −89,9 dBFS                  |
| Horloge de la carte                      | 95 999,53 Hz (−4,9 ppm, premier bilan)               |

Les bilans ont montré que le Pi peut prendre la trame I2S avec un échantillon de décalage (voies inversées) :
l'émetteur 1.13 le corrige seul. Le moteur 2.4.1 évite une fausse correction sur un sinus d'une seule voie.

## Vos mesures

Le plugin [Analyse audio](Plugin-Analyse-audio) donne les mêmes mesures sur votre matériel. Partagez-les (modèle de
Pi, carte ADC, source) : [Participer](Participer).
