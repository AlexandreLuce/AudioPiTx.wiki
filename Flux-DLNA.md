**En bref** : sans Music Assistant, le flux DLNA envoie l'entrée ligne aux **lecteurs DLNA/UPnP** du réseau :
Lecteur Windows Media, Volumio, amplis et enceintes réseau, TV. On lance la lecture depuis la page web, ou depuis le
lecteur lui-même. Désactivé par défaut.

## Mise en service

Page web, onglet **Flux & réglages**, zone **Flux DLNA** (rose) : interrupteur **Activé**.

Deux façons d'écouter, utilisables ensemble :

1. **Envoi depuis la page web** : la zone liste les lecteurs trouvés sur le réseau (bouton **Rechercher** pour
   relancer la recherche). **Lire** fait jouer le flux au lecteur ; **Arrêter** l'arrête. Pendant la lecture, un
   curseur règle le volume du lecteur.
2. **Serveur de médias** : le Pi apparaît dans les applis et lecteurs DLNA sous le nom choisi (par défaut
   `AudioPiTx`). Il contient l'élément **Entrée ligne**, à choisir comme n'importe quel morceau (BubbleUPnP,
   mconnect, Kodi, appli HEOS, menu *Serveur* d'un ampli réseau…). Le dossier **Entrée ligne · formats** propose le
   même flux dans chaque format, pour en imposer un.

## Formats

Au choix pour chaque lecteur. **Auto** prend le meilleur de ceux que le lecteur annonce et, à qualité égale, celui
qu'il joue avec le moins de retard (FLAC pour le Lecteur Windows Media).

| Format       | Contenu                                                   | Conversion                                        |
|--------------|-----------------------------------------------------------|---------------------------------------------------|
| WAV natif    | fréquence de la source, 24 bits (par exemple 96 kHz)      | aucune                                            |
| WAV 16 bits  | 48 kHz (ou 44,1 kHz) au plus, 16 bits                     | ffmpeg (sans lui : 48 kHz au plus, bits tronqués) |
| LPCM natif   | `audio/L24`, fréquence de la source                       | aucune                                            |
| LPCM 16 bits | `audio/L16` 48 ou 44,1 kHz : format LPCM obligatoire DLNA | ffmpeg (sans lui : 48 kHz au plus, bits tronqués) |
| FLAC         | fréquence de la source, 24 bits, compressé sans perte     | ffmpeg                                            |
| MP3          | 320 kbit/s, 48 ou 44,1 kHz : le plus compatible           | ffmpeg                                            |

**Qualité des conversions.** ffmpeg passe des 24 bits de la source aux 16 bits avec un dither triangulaire (TPDF) :
la distorsion de la troncature devient un bruit faible et régulier (sinus à −90 dBFS : harmoniques à −100 dBFS en
tronquant, plus rien au-dessus de −130 dBFS avec le dither). De 96 à 48 kHz, il rééchantillonne avec soxr, présent
dans le ffmpeg de Raspberry Pi OS : un son au-dessus de 24 kHz ne se replie plus dans l'audible (−131 dB au lieu de
−52 dB). Charge sur un Pi 2 : environ 6 % d'un cœur par lecteur pour le seul dither, 9 % avec le changement de
fréquence.

**Taille annoncée**, réglable aussi pour chaque lecteur. Le flux est en direct et sans fin, et les lecteurs
n'acceptent pas tous la même façon de l'annoncer : *sans taille* (comme une radio, par défaut), *par morceaux*
(HTTP « chunked »), *4 Go* (taille WAV classique : environ 2 h en 96 kHz / 24 bits, 6 h en 48 kHz / 16 bits ; le
lecteur est alors relancé de lui-même), *très grande*.

**Un lecteur refuse le flux ou s'arrête au bout de quelques secondes ?** Essayez un autre format (LPCM 16 bits,
puis MP3), puis une autre taille : le choix est retenu pour ce lecteur.

## Retard

Chaque lecteur met le flux en mémoire tampon, plus ou moins selon le modèle et le format. Les lecteurs ne sont
**pas synchronisés** entre eux : pour une écoute multipièce synchronisée, passez par Music Assistant. Retards
mesurés entre l'entrée du Pi et la sortie du lecteur :

| Lecteur                            | Format (Auto en gras)                | Retard                         |
|------------------------------------|--------------------------------------|--------------------------------|
| Volumio (MPD)                      | **WAV 96 kHz / 24 bits**             | 0,1 s (+ sortie ALSA de Volumio) |
|                                    | FLAC · LPCM 16 bits · MP3            | 0,22 · 0,24 · 0,40 s           |
| Lecteur Windows Media (Windows 11) | **FLAC 96 kHz / 24 bits**            | 1,3 s                          |
|                                    | WAV (4 Go ou très grande) · L16 · MP3 | 3,2 · 3,7 à 5,7 · 6,2 s       |
| TV Philips 58PUS7805               | **LPCM 16 bits 48 kHz**              | non mesurable (la TV ne donne pas sa position) |

## Lecteurs testés ou connus

- **PC Windows** (testé sur deux PC Windows 11) : le *Lecteur Windows Media* hérité (`wmplayer.exe`, pas le nouveau
  « Lecteur multimédia ») est un lecteur DLNA s'il est autorisé : menu *Diffuser en continu* → *Autoriser le
  contrôle à distance de mon lecteur* et *Autoriser automatiquement les périphériques à lire mon contenu*. Le réseau
  Windows doit être en profil *Privé* (un réseau *Public* masque le lecteur). Laisser le lecteur ouvert. Le Pi
  apparaît aussi dans l'Explorateur, rubrique *Réseau* → *Périphériques multimédias*. Il refuse un WAV *sans
  taille* (il reçoit automatiquement la taille *4 Go*) et ne lit pas le LPCM 24 bits.
- **Volumio** : lecteur DLNA activé par défaut, sous le nom de l'appareil Volumio ; il accepte tous les formats sauf
  le LPCM 24 bits. Son volume n'est réglable depuis la page que si le contrôle du volume est activé dans Volumio
  (*Lecture* → *Mode de contrôle du volume*). Un arrêt depuis Volumio peut y laisser affiché « lecture » alors que
  le flux est bien arrêté.
- **TV Philips** (58PUS7805, Android TV) : LPCM 16 bits 44,1 / 48 kHz, MP3, AAC, WMA ; *Auto* choisit le LPCM 16 bits
  48 kHz. La TV ouvre plusieurs connexions d'essai avant de lire : le son arrive après 8 à 10 s.
- **Amplis Marantz / Denon** : la fonction DLNA (*Network*, *Media Server*, *HEOS*) se commande depuis la page web ou
  depuis l'ampli, rubrique *Serveur multimédia* → `AudioPiTx` → *Entrée ligne*. En cas de refus, essayez **LPCM
  16 bits** (format obligatoire DLNA), puis **MP3**.

Votre lecteur n'est pas dans la liste ? Dites-nous ce qui marche : [Participer](Participer).

## Comportement

- **Continuité** : si le moteur audio s'arrête (réglage appliqué, redémarrage), les lecteurs reçoivent du silence et
  continuent ; si la fréquence de la source change, ils sont relancés dans le nouveau format. Un lecteur arrêté sur
  l'appareil (télécommande, autre source) n'est pas relancé.
- **Redémarrage** : *Appliquer* redémarre le service DLNA ; les lecteurs qui jouaient reprennent seuls (dans les
  15 minutes). Désactiver le flux DLNA arrête les lecteurs.
- **Débit** : 4,6 Mbit/s par lecteur en WAV 96 kHz / 24 bits, 1,5 Mbit/s en 48 kHz / 16 bits, 0,3 Mbit/s en MP3.
- **Paquets perdus** (onglet *Statut*) : le lecteur lit plus lentement que la source (horloges légèrement
  différentes, réseau saturé) ; quelques-uns par heure sont normaux.
- **Sécurité** : le flux (port 8930) et le serveur de médias sont accessibles sans mot de passe depuis le réseau
  local, comme tout serveur DLNA. Le service tourne sous un utilisateur sans droits ; il ne contacte un lecteur qu'à
  l'adresse d'où vient son annonce.

Problèmes : [Dépannage](Dépannage#flux).
