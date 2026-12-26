**En bref** : pour les curieux et les contributeurs. Un moteur audio en C capture la carte, applique le gain, les
égaliseurs et les effets (filtre, écho, réverbération), et écrit le son une seule fois dans un **flux audio commun** en mémoire partagée ; chaque protocole
(VBAN, Sendspin, DLNA, Snapcast), l'écoute de la page web et les plugins le lisent de leur côté, à leur rythme. Une
page web en Python règle tout. Le reste communique par de petits fichiers en mémoire vive.

## Vue d'ensemble

![Vue d'ensemble : la carte ADC envoie le son en I2S à ALSA ; audiopitx-engine (C, root) applique gain, égaliseurs et effets et écrit une fois le flux audio commun /run/audiopitx/audio (24 bits stéréo, ≈ 2,7 s à 96 kHz), que lisent à leur rythme audiopitx-vban et audiopitx-sendspin (vers Music Assistant), audiopitx-dlna (lecteurs DLNA), audiopitx-snapcast avec snapserver (lecteurs Snapcast), audiopitx-web (navigateur, appli) et les plugins. Niveaux dans /dev/shm/audiopitx-level, lus par la page, les passerelles et les plugins ; commandes de la page dans /run/audiopitx/*](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/fonctionnement-interne.svg)

## Services

| Service               | Rôle                                                          | Utilisateur  | Ports            |
|-----------------------|---------------------------------------------------------------|--------------|------------------|
| `audiopitx-engine`    | Moteur audio : capture, gain, égaliseurs, effets, niveaux, flux commun, horloge SCKI | root (accès matériel, temps réel) | – |
| `audiopitx-vban`      | Flux VBAN (lit le flux commun)                                | sans droits (utilisateur créé par systemd) | UDP sortant 6980 |
| `audiopitx-web`       | Page web et API, gestion des plugins, Wi-Fi, sauvegarde       | root         | TCP 80           |
| `audiopitx-sendspin`  | Passerelle Sendspin (rôle source)                             | sans droits  | TCP 8928         |
| `audiopitx-dlna`      | Serveur de médias, point de contrôle, flux HTTP               | sans droits  | TCP 8930, UDP 1900 |
| `audiopitx-snapcast`  | Passerelle Snapcast ; lance le serveur `snapserver` intégré   | sans droits (`audiopitx-snapcast`) | TCP 1704, 1705, 1780 (serveur intégré) |
| `audiopitx-wifi`      | Point d'accès de secours (surveillance du réseau)             | root         | –                |
| `audiopitx-plugin-ID` | Un service par plugin activé                                  | sans droits  | selon le plugin (8940 à 8943 pour ceux fournis) |

## Moteur audio

`audiopitx-engine` (version 2.4 ; écho et réverbération depuis la 2.3 ; ex-émetteur `audiopitx-emitter`) n'envoie rien sur le réseau : il produit le flux
commun que tous les protocoles consomment. À l'origine, l'émetteur remplaçait `vban_emitter`
([quiniouben/vban](https://github.com/quiniouben/vban)) ; l'envoi VBAN est maintenant le service `audiopitx-vban`.
- il lit la carte directement en `S32_LE`, sans dsnoop ni conversion, par périodes entières de 256 trames (2,7 ms à
  96 kHz, réglable) : le processus dort entre deux périodes. Le tampon ALSA (2048 ou 4096 trames) n'est qu'une marge
  contre les débordements ;
- **réglages** : le fichier `/run/audiopitx/eq` (en mémoire) est regardé toutes les 5 ms et relu seulement quand il
  change ; entre un geste sur la page, l'appli ou une surface MIDI et le son, il passe environ 20 ms sur un Pi 2,
  dont une dizaine pour la requête HTTP (moteur 2.7.2 ; avant : relu toutes les 100 ms, 54 ms en moyenne) ;
- **mémoire verrouillée** (`mlockall`, page par page à la première utilisation) : un gros fichier écrit sur la carte
  SD ne peut pas chasser le code du moteur de la mémoire ;
- **égaliseurs** en double précision (filtres biquadratiques du *Audio EQ Cookbook*), réglages lissés sur ~10 ms,
  fondu de 20 ms pour chaque bypass ; en bypass établi (ou 10 bandes absent ou à plat), les échantillons sont
  recopiés tels quels. Les filtres passent par blocs, les deux voies ensemble (le Cortex-A7 du Pi 2 n'exécute pas
  dans le désordre : deux calculs indépendants à la fois l'occupent mieux). Le paramétrique en bypass reste calculé
  10 s (retour sans transitoire), puis plus du tout ; à son retour, ses filtres tournent 0,1 s à blanc avant le fondu ;
- chaîne : gain d'entrée → égaliseur paramétrique → égaliseur 10 bandes → **filtre résonant** → sirène → délai →
  **écho** → **réverbération** → **gain général** (sortie, `EQ_GAIN`, toujours appliqué depuis le moteur 2.8) →
  flux commun. Ces traitements sont mis en service par leur plugin (`EQ_ON`, `GEQ_ON`,
  `FLT_ON`, `FX_ON` du fichier de réglage, écrits par la page web seule d'après le champ `dsp` des plugins activés :
  `peq`, `geq10`, `filter`, `echo`) ; hors service, ils ne sont pas calculés ;
- **filtre résonant** : filtre à variables d'état à intégrateurs trapézoïdaux (même réponse que les filtres du
  *Audio EQ Cookbook*), un étage en 12 dB, deux en 24 dB (Q de Butterworth à 0 % de résonance) ; fréquence,
  résonance et gain lissés sur ~10 ms, coefficients recalculés toutes les 32 trames quand un réglage bouge ; type ou
  pente changés : fondu de 20 ms vers le son d'avant le filtre, changement, puis retour. Stable même balayé très vite ;
- **écho et réverbération** (moteur 2.3, plugin [Écho et réverbération](Plugin-Écho-et-réverbération)), avec un
  bypass commun (`FX_BYPASS`). Les niveaux sont des **envois** : au bypass, ou niveau à zéro, plus rien n'entre dans
  l'effet et sa traîne s'éteint d'elle-même. Quand elle reste sous le demi-bit de poids faible (2⁻²⁵) pendant un tour
  complet de l'effet, plus rien n'est calculé et la sortie redevient identique au son d'entrée, au bit près ; une
  traîne encore audible 30 s après l'arrêt de l'envoi est coupée par un fondu de 20 ms. Plugin désactivé : retours
  coupés en 20 ms. Champ `fx` du fichier des niveaux : écho, réverbération en calcul ;
  - **écho « à bande »** (`ECHO_LEVEL`, `ECHO_TIME` 10 ms à 2 s, `ECHO_FB` jusqu'à 95 %, `ECHO_TONE`, `ECHO_PING`) :
    changer le temps fait glisser la tête de lecture (approche en ~50 ms, lecture entre 0,5 et 1,5 fois la vitesse
    normale), d'où l'effet de hauteur d'un écho à bande ; temps arrêté, retard entier lu sans interpolation.
    Tonalité : passe-bas à un pôle sur chaque répétition, de plus en plus sombre. Ping-pong : son mono envoyé à
    gauche, répétitions croisées gauche, droite, gauche… ;
  - **réverbération** (`REV_LEVEL`, `REV_SIZE`, `REV_TIME`, `REV_DAMP`, `REV_PRE` jusqu'à 250 ms) : pré-délai,
    4 diffuseurs passe-tout par voie, puis 8 lignes bouclées par une matrice de Hadamard (sans perte), de 37 à 85 ms
    à taille 100 % (20 % de cela à taille 0), en trames entières, interpolées seulement pendant un changement de
    taille. Le gain de chaque ligne vient de sa longueur : la durée réglée est la vraie RT60 (décroissance de 60 dB)
    aux basses fréquences ; un passe-bas par ligne la réduit à 4 kHz selon l'amortissement (100 % : 8 % de la durée).
    La gauche entre dans les lignes paires, la droite dans les impaires : l'image stéréo est gardée au début de la
    traîne. Sortie normalisée : changer la durée ne change pas le niveau de la traîne ;
  - lignes à retard en `float`, réservées une seule fois au démarrage (≈ 3 Mo à 96 kHz, mémoire réellement prise
    seulement une fois l'effet en service) ; nombres dénormalisés mis à zéro (ils ralentiraient le calcul des
    traînes qui s'éteignent, bien en dessous du dernier des 24 bits) ;
- **BitPerfect** : le moteur compte les trames recalculées ; `bitperfect` à 1 dans le fichier des niveaux quand
  aucune ne l'a été pendant la dernière publication (gain nul, égaliseurs, filtre, écho et réverbération en bypass,
  traîne finie) ;
- **indicateurs de bande** calculés seulement tant que la page web rafraîchit `/run/audiopitx/bands` (flux
  `/api/level?bands=1`, ouvert par la console affichée quand un égaliseur y est déplié), en simple
  précision, quatre bandes à la fois avec NEON (instructions vectorielles des Pi 2 et suivants). Le compilateur de
  Raspberry Pi OS 32 bits vise l'ARMv6 du premier Pi et ne s'en sert pas de lui-même : `install.sh` ajoute
  `-march=armv7-a -mfpu=neon-vfpv4` quand le processeur le permet ;
- **réglage en cours** lu dans `/run/audiopitx/eq` (écrit par la page web, mémoire vive), sinon dans
  `/etc/default/audiopitx-eq` (écrit 2 s après le dernier changement) ;
- **trame I2S décalée** : le contrôleur I2S du Pi, esclave, peut ranger les échantillons en commençant par celui de
  droite (voies inversées, droite en avance d'un échantillon). Le moteur le reconnaît sur le signal : corrélation
  des dérivées des deux voies aux décalages −1 à 2, par fenêtres de 0,5 s ; 10 fenêtres concordantes sur 30 s
  changent l'état. Une fenêtre ne compte que si les deux voies ont des énergies (des dérivées) à moins de 20 dB
  l'une de l'autre : une voie seule et la diaphonie de l'autre ne décident rien (moteur 2.4.1). Il remet alors les voies en ordre avant tout traitement (fondu de 20 ms). Une réouverture de la
  capture repart sans correction. Champs `lr_fix` et `lr_switches` du fichier des niveaux ; essai :
  `AUDIOPITX_TEST_SLIP=1` dans l'environnement du service simule le décalage ;
- **filet** : une valeur non finie (NaN, infini) en sortie d'un filtre ou d'un effet ne passe jamais dans le flux
  commun (silence à sa place, au lieu d'un claquement à pleine échelle) ; les traitements sont alors remis à zéro
  avec les mêmes réglages. Compteur `blown` du fichier des niveaux, signalé dans la pastille Santé (moteur 2.7.4) ;
- **niveaux** et compteurs publiés 20 fois par seconde dans `/dev/shm/audiopitx-level` ;
- priorité temps réel modérée (`SCHED_FIFO` 20).

**Flux audio commun** (`/run/audiopitx/audio`, fichier en mémoire vive, décrit dans `engine/audiobus.h` et
`engine/audiopitx_bus.py`) : un anneau de 2¹⁸ trames (2,7 s à 96 kHz, 5,9 s à 44,1 kHz ; 2 Mio), précédé d'un en-tête
de 4096 octets. Échantillons entrelacés en entiers 32 bits signés, 24 bits utiles (octet de poids faible nul) ;
chaque protocole en tire 16 ou 24 bits en gardant les bits de poids fort : en bypass, le son reste au bit près.
- **un écrivain, des lecteurs sans verrou** : le moteur écrit le traitement directement dans l'anneau, puis publie
  la position, l'heure de capture (`CLOCK_MONOTONIC`) et l'état sous un verrou de séquence ; les lecteurs gardent
  chacun leur position. Un lecteur trop lent (plus de 2,6 s de retard) est rattrapé : il perd du son pour lui seul,
  le moteur et les autres ne l'attendent jamais ;
- **réveil** : le moteur réveille les lecteurs en C (futex sur la position, `futex_time64` sur les systèmes 32 bits)
  à chaque période ; les lecteurs Python dorment le temps qu'il manque ;
- **état** : son reçu, pas d'horloge de la carte (battement chaque seconde), arrêté ; un compteur de discontinuités
  signale les trous dans le temps (débordement, capture relancée) ;
- **redémarrage** : un nouveau fichier (autre inode) à chaque démarrage du moteur, repris seul par les lecteurs ;
- **droits** : fichier `0644` dans un dossier où seul root écrit : tout service peut le lire, aucun ne peut l'écrire.

**Horloge SCKI de la PCM1802** : produite par l'émetteur lui-même, qui programme GPCLK0 (source PLLD, diviseur
fractionnaire MASH 1) et met GPIO4 en fonction GPCLK0 (`/dev/mem`), avant d'ouvrir la capture ; à l'arrêt, horloge
coupée et GPIO4 rendu en entrée. Un moteur tué (`kill -9`) ne peut pas la couper : au démarrage suivant, le
moteur reconnaît son propre réglage sur GPIO4 et l'arrête avant la détection, sinon la PCM1802 passerait pour une
carte à quartz (moteur 2.7.3). Pas par l'arbre matériel : le pilote d'horloges du noyau choisit lui-même la source
la plus juste, souvent PLLH, l'horloge HDMI, qui change avec l'écran branché. Réglage `ADC_MCLK` (`auto`, `0`, `1`)
dans `/etc/default/audiopitx-emitter`.

## Overlay I2S

Le noyau Raspberry Pi n'inclut pas de pilote `wm8782` : l'overlay `i2s-adc-slave` utilise le codec générique
`adau7002` (capture I2S sans registres), suffisant puisque la WM8782 et la PCM1802 se règlent par broches. Il vise
le contrôleur I2S esclave d'horloge : celui du BCM2835 sur Pi 2 à 4, le second contrôleur I2S du RP1 (`rp1_i2s1`) sur
Pi 5 ; dans les deux cas sur les GPIO 18 à 21 et sous le nom de carte `I2S-ADC`. Vérifié en l'appliquant
(`fdtoverlay`) aux arbres matériels de trixie : Pi 2, 3, 3 B+, Zero 2 W, 4, 400, CM4, 5, 500 et CM5.

## Matériel des plugins (GPIO)

Un plugin activé qui déclare du matériel (champ `hardware` de `plugin.json`) le fait mettre en service par la page
web (`web/audiopitx_hardware.py`, en root), jamais lui-même :
- `ir-tx` : `pwm-ir-tx` sur GPIO12, fonction PWM0 (Pi 2 à 4) ; `gpio-ir-tx` sur la même broche sur Pi 5 ;
- `ir-rx` : `gpio-ir` (décodeurs du noyau coupés, `rc-empty`) sur la broche prise dans un réglage du plugin, parmi
  des broches libres (jamais celles de l'I2S ni de SCKI).

La page écrit ces lignes dans un bloc à elle à la fin de `config.txt` (section `[all]`, fichier remplacé d'un coup),
et charge les overlays tout de suite (`dtoverlay`). Plugin désactivé : bloc vidé, overlays chargés à chaud retirés ;
ceux chargés au démarrage restent jusqu'au suivant. Le plugin ouvre `/dev/lirc*` par le groupe `video`.

## Passerelles

- **VBAN** (`audiopitx-vban`, C) : paquets VBAN standard (239 trames par paquet en 24 bits stéréo, 256 en 16 bits),
  envoyés dès qu'une période arrive, sans attente : réseau saturé, le paquet est abandonné et compté. Format propre
  (16 ou 24 bits, stéréo ou mono : moyenne des voies). Marche / arrêt et réglages ne redémarrent que ce service.
  Destination cherchée de nouveau toutes les 5 s si elle est introuvable. État : `/run/audiopitx-vban/status.json`.
- **Sendspin** : `aiosendspin` (la bibliothèque de Music Assistant) gère le chiffrement Noise, l'appairage et la
  synchronisation d'horloge. La passerelle lit le flux commun par blocs de 20 ms, en PCM 24 bits, horodatés à
  l'heure de capture donnée par le moteur (horloge d'échantillons continue, recalée en douceur). Identité et appairages : `/var/lib/audiopitx-sendspin`.
- **DLNA** (Python standard) : annonces et recherches SSDP, serveur de médias UPnP (ContentDirectory,
  ConnectionManager), point de contrôle (AVTransport, RenderingControl) et flux HTTP. Le flux commun, lu en 24 bits,
  devient un flux WAV ou LPCM par simple ajout d'un en-tête (ou inversion d'octets pour le LPCM) ; FLAC, MP3 et rééchantillonnage
  passent par un processus `ffmpeg` par lecteur. Chaque lecteur a sa file d'attente (≈ 3,7 s) : s'il lit plus
  lentement que la source, les blocs les plus anciens sont perdus. Identifiant UPnP et préférences des lecteurs :
  `/var/lib/audiopitx-dlna`.
- **Snapcast** (Python standard) : lit le flux commun par blocs de 20 ms, en 24 bits sur 4 octets (format Snapcast,
  signe étendu), et compense l'écart entre l'horloge de la carte et celle du Pi. L'écart est mesuré sur l'enveloppe
  de l'avance des trames sur leur heure de capture (donnée par le moteur) (maximum par seconde, sur 6 s), après 10 s de mise en
  route ; au-delà de 0,5 ms, une trame par bloc est retirée ou doublée là où le signal varie le moins ; un saut de
  plus de 5 ms (débordement du moteur) est accepté tel quel. Serveur intégré : `snapserver`, lancé par la
  passerelle avec une configuration écrite d'après la fréquence de la source (24 bits stéréo) (`/run/audiopitx-snapcast/snapserver.conf`),
  lit un tube privé (`pipe://`, mode `read`) ; il tourne en temps réel (`SCHED_RR` 10, sous le moteur), sans quoi
  il recale son flux dès qu'un tour de lecture et de codage FLAC prend du retard. Flux commun lu seulement
  tant qu'un lecteur est connecté (API JSON-RPC interrogée chaque seconde). Serveur existant : connexion à sa source
  `tcp://…?mode=server`, réserve de 0,2 s, format attendu lu dans son API. Lecteurs, volumes et retards :
  `/var/lib/audiopitx-snapcast` (fichier `server.json` de snapserver).

## API HTTP de la page web

Utilisée par la page elle-même et par l'[appli Android](Appli-Android). Réponses JSON.

- **Authentification** : HTTP Basic si un mot de passe est choisi (identifiant libre) ; 429 après 5 essais faux en
  une minute depuis une même adresse. `auth` de `/api/status` : `unset` (choix à faire), `none` (ouverte par choix)
  ou `password`. Les plugins utilisent leur
  jeton (`X-AudioPiTx-Token`), limité à ce que déclare leur champ `api`.
- **Nom** : l'en-tête `Host` doit être l'adresse IP ou le nom du Pi (sinon 421).
- **Commandes** (POST) : corps JSON et en-tête `X-AudioPiTx: 1` obligatoire (sinon 403).

| Lecture (GET)        | Contenu                                                             |
|----------------------|---------------------------------------------------------------------|
| `/api/status`        | État complet : version (`release` : AudioPiTx, `version` : page), moteur et VBAN (`emitter`, dont `bitperfect`), flux, Pi ; `health` (incidents de chaque flux sur 60 s, état `ok`, `warn` ou `bad`) et `network` (lien, signal Wi-Fi, ping de la box) |
| `/api/config`        | Réglages de la source et du flux VBAN                               |
| `/api/eq`            | Égaliseurs, filtre et gains (`eq_on`, `geq_on`, `flt_on` : plugin activé, en lecture seule) |
| `/api/level`         | Niveaux en continu (Server-Sent Events, 20 par seconde)             |
| `/api/listen`        | Paquets VBAN bruts pour l'écoute, 24 bits stéréo (`?bits=16` : 16 bits) |
| `/api/console`       | Cartes de plugins affichées dans la console (Enregistreur)         |
| `/api/plugins`, `/api/plugins/log` | Plugins installés, catalogue, journaux                |
| `/api/wifi`, `/api/wifi/scan` | Wi-Fi                                                      |
| `/api/storage`       | Clé ou disque USB des plugins : état, format, place libre           |
| `/api/backup`, `/api/backup/export` | Sauvegarde                                           |

| Commande (POST)      | Effet                                                               |
|----------------------|---------------------------------------------------------------------|
| `/api/config`        | Changer la source (redémarre le moteur) et le flux VBAN (redémarre `audiopitx-vban` seul) |
| `/api/eq`            | Changer les égaliseurs (seules les clés envoyées changent)          |
| `/api/vban`          | Flux VBAN marche / arrêt (service `audiopitx-vban`)                 |
| `/api/service`       | Démarrer, arrêter, redémarrer le moteur audio                       |
| `/api/sendspin`, `/api/sendspin/pair` | Réglages et appairage Sendspin                      |
| `/api/dlna`, `/api/dlna/cmd` | Réglages DLNA, lecture et volume des lecteurs               |
| `/api/snapcast`, `/api/snapcast/client` | Réglages Snapcast ; volume et coupure (`{"id", "volume", "muted"}`) ou retard propre (`{"id", "latency"}`) d'un lecteur |
| `/api/plugins`, `/api/plugins/upload` | Gérer les plugins (`action` : `install`, `enable`, `disable`, `restart`, `settings`, `command`, `uninstall`), envoyer une archive. `install` avec `id` prend le plugin du catalogue (refusé si le catalogue est plus ancien que le plugin installé, sauf avec `"downgrade": true`), avec `url` une archive ou un dépôt GitHub |
| `/api/wifi`          | Réseaux, point d'accès de secours, pays                             |
| `/api/storage`       | Clé USB : `{"action": "eject"}` (après fermeture des fichiers par les plugins, 15 s au plus) ou `"mount"` |
| `/api/backup/import` | Restaurer une sauvegarde                                            |
| `/api/power`         | Redémarrer ou éteindre le Pi                                        |
| `/api/password`      | Mot de passe de la page : `{"action": "set", "password": "…"}` (8 à 128 caractères) ou `{"action": "open"}` (page ouverte) |
| `/api/update`        | Mises à jour : `check`, `install` (archive signée seulement), `rollback`, `settings` |

Pour le détail des champs, le code fait référence :
[`web/audiopitx_web.py`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/web/audiopitx_web.py).

## Fichiers sur le Pi

| Emplacement                         | Contenu                                                  |
|-------------------------------------|----------------------------------------------------------|
| `/usr/local/bin/audiopitx-engine`, `audiopitx-vban` | Moteur audio et flux VBAN compilés    |
| `/opt/audiopitx-web`                | Page web et catalogue des plugins                        |
| `/opt/audiopitx-sendspin`, `/opt/audiopitx-dlna`, `/opt/audiopitx-snapcast` | Passerelles (et Snapweb, s'il est installé) |
| `/opt/audiopitx-plugins/lib`        | Bibliothèque des plugins                                 |
| `/etc/default/audiopitx-*`          | Réglages (source et VBAN : `audiopitx-emitter`, égaliseur, Sendspin, DLNA, Snapcast, Wi-Fi) |
| `/etc/default/audiopitx-web-auth`   | Mot de passe de la page : empreinte PBKDF2 ou `none` (root seul) |
| `/opt/audiopitx-web/release-signers` | Clé publique qui signe les releases (vérifiée avant chaque mise à jour) |
| `/var/lib/audiopitx-*`, `/var/lib/private/audiopitx-plugin-*` | Identités, préférences, données des plugins |
| `/run/audiopitx`                    | Flux audio commun (`audio`), commandes vers les services root, état de la clé USB (`usb.json`) (mémoire vive) |
| `/run/audiopitx-vban`               | État du flux VBAN (`status.json`)                        |
| `/media/audiopitx/usb`              | Clé ou disque USB des plugins, monté à la demande de la page web, par systemd (groupe `audiopitx-usb`) |
| `/dev/shm/audiopitx-*`              | Niveaux et états publiés (mémoire vive)                  |
| `/run/audiopitx-snapcast`           | Snapcast : état (`status.json`), tube vers snapserver, configuration écrite (dossier du service) |

## Fichiers du dépôt

| Fichier                          | Rôle                                                                   |
|----------------------------------|------------------------------------------------------------------------|
| `install.sh`                     | Installation complète, mise à jour et migration depuis vban-pi         |
| `engine/audiopitx_engine.c`      | Moteur audio                                                           |
| `engine/audiobus.h`              | Flux audio commun : format, écriture, lecture (C)                      |
| `engine/audiopitx_bus.py`        | Lecture du flux commun en Python (passerelles, page web, plugins)      |
| `engine/audiopitx_watchdog.py`, `engine/watchdog.h` | Signe de vie au chien de garde de systemd : un service figé (30 s à 3 min sans signe, `WatchdogSec` de chaque service) est relancé |
| `engine/test_dsp.c`              | Tests des égaliseurs (bandes, kill, bypass, 10 bandes, transitions, indicateurs), de la remise en ordre de la trame I2S et des conversions |
| `engine/test_bus.c`, `engine/test_bus.py` | Tests du flux commun : contenu, réveil, lecteur lent, moteur redémarré |
| `vban/audiopitx_vban.c`          | Flux VBAN                                                              |
| `i2s-adc-slave.dts`              | Overlay I2S                                                            |
| `audiopitx-*.conf`               | Réglages par défaut, copiés dans `/etc/default/`                       |
| `audiopitx-*.service`            | Services systemd                                                       |
| `web/audiopitx_web.py`           | Serveur web et API (Python standard, aucune dépendance)                |
| `web/audiopitx_plugins.py`       | Gestion des plugins : installation, services isolés, réglages, état     |
| `web/audiopitx_wifi.py`          | Wi-Fi (NetworkManager), point d'accès de secours                       |
| `web/audiopitx_storage.py`       | Clé ou disque USB : montage automatique, place libre, éjection         |
| `web/audiopitx_hardware.py`      | Matériel des plugins sur le GPIO : overlays et bloc de `config.txt`    |
| `web/audiopitx_backup.py`        | Sauvegarde et restauration de la configuration                         |
| `web/index.html`                 | Page web (un seul fichier, sans bibliothèque)                          |
| `sendspin/`                      | Passerelle Sendspin et versions figées de ses dépendances              |
| `dlna/audiopitx_dlna.py`         | Flux DLNA (Python standard)                                            |
| `snapcast/audiopitx_snapcast.py` | Flux Snapcast (Python standard)                                        |
| `plugins/sdk/audiopitx_plugin.py`| Bibliothèque des plugins                                               |
| `plugins/*/`                     | Plugins fournis                                                        |
| `tools/ir/`                      | Bibliothèque de codes infrarouges (`make_codes.py`), tests des protocoles |
| `docs/img/`                      | Images de la documentation                                             |
| `TODO.md`                        | Feuille de route                                                       |

## Bibliothèques

Installées sur le Pi par `install.sh`, non incluses dans le dépôt :
- [alsa-lib](https://github.com/alsa-project/alsa-lib) (LGPL-2.1), pour la capture audio du moteur ;
- [aiosendspin](https://github.com/Sendspin/aiosendspin) (Apache-2.0) et ses dépendances, dont `cpace` (Apache-2.0),
  `noiseprotocol` (MIT), `aiohttp` et `zeroconf`, pour la passerelle Sendspin ;
- [FFmpeg](https://ffmpeg.org/) (paquet Debian, LGPL/GPL), pour les formats DLNA FLAC, MP3 et 16 bits ;
- [Snapcast](https://github.com/badaix/snapcast) (`snapserver`, paquet Debian, GPL-3.0), serveur Snapcast intégré ;
  [Snapweb](https://github.com/snapcast/snapweb) (GPL-3.0), facultatif, installé à la main.
