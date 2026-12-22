**En bref** : pour les curieux et les contributeurs. Un émetteur en C capture la carte et envoie le son ; une page
web en Python règle tout ; des services séparés (Sendspin, DLNA, Snapcast, plugins) reçoivent une copie locale du flux. Tout
communique par de petits fichiers en mémoire vive et par UDP local.

## Vue d'ensemble

```
                       ┌──────────────────────── Raspberry Pi ─────────────────────────────────────┐
 carte ADC ──I2S──► ALSA ──► audiopitx-emitter (C, root) ──VBAN/UDP──────────────────────────────────► Music Assistant
                       │       gain, égaliseurs, niveaux │
                       │                                 ├─ copie UDP locale ─► audiopitx-web (écoute dans le navigateur)
                       │                                 ├─ copie UDP locale ─► audiopitx-sendspin ──────────► Music Assistant
                       │                                 ├─ copie UDP locale ─► audiopitx-dlna ──HTTP────────► lecteurs DLNA
                       │                                 ├─ copie UDP locale ─► audiopitx-snapcast ─► snapserver ─► lecteurs Snapcast
                       │                                 └─ copie UDP locale ─► audiopitx-plugin-ID (8 au plus)
                       │  /dev/shm/audiopitx-level (niveaux, 20/s) ◄── lu par la page, les passerelles, les plugins
                       │  /run/audiopitx/* (commandes : égaliseur en cours, VBAN, écoute) ◄── écrit par la page
                       └───────────────────────────────────────────────────────────────────────────┘
```

## Services

| Service               | Rôle                                                          | Utilisateur  | Ports            |
|-----------------------|---------------------------------------------------------------|--------------|------------------|
| `audiopitx-emitter`   | Capture, gain, égaliseurs, VBAN, niveaux, copies locales, horloge SCKI | root (accès matériel, temps réel) | UDP sortant 6980 |
| `audiopitx-web`       | Page web et API, gestion des plugins, Wi-Fi, sauvegarde       | root         | TCP 80           |
| `audiopitx-sendspin`  | Passerelle Sendspin (rôle source)                             | sans droits  | TCP 8928         |
| `audiopitx-dlna`      | Serveur de médias, point de contrôle, flux HTTP               | sans droits  | TCP 8930, UDP 1900 |
| `audiopitx-snapcast`  | Passerelle Snapcast ; lance le serveur `snapserver` intégré   | sans droits (`audiopitx-snapcast`) | TCP 1704, 1705, 1780 (serveur intégré) |
| `audiopitx-wifi`      | Point d'accès de secours (surveillance du réseau)             | root         | –                |
| `audiopitx-plugin-ID` | Un service par plugin activé                                  | sans droits  | selon le plugin (8940 à 8943 pour ceux fournis) |

## Émetteur

`audiopitx-emitter` remplace `vban_emitter` ([quiniouben/vban](https://github.com/quiniouben/vban)), avec des
paquets identiques (en-tête VBAN, 239 trames par paquet en 24 bits stéréo, 256 en 16 bits) :
- il lit la carte directement en `S32_LE`, sans dsnoop ni conversion, par périodes entières de 256 trames (2,7 ms à
  96 kHz, réglable) : le processus dort entre deux périodes. Le tampon ALSA (2048 ou 4096 trames) n'est qu'une marge
  contre les débordements ;
- **égaliseurs** en double précision (filtres biquadratiques du *Audio EQ Cookbook*), réglages lissés sur ~10 ms,
  fondu de 20 ms pour chaque bypass ; en bypass établi (ou 10 bandes absent ou à plat), les échantillons sont
  recopiés tels quels. Les filtres passent par blocs, les deux voies ensemble (le Cortex-A7 du Pi 2 n'exécute pas
  dans le désordre : deux calculs indépendants à la fois l'occupent mieux) ;
- **indicateurs de bande** calculés seulement tant que la page web rafraîchit `/run/audiopitx/bands` ;
- **réglage en cours** lu dans `/run/audiopitx/eq` (écrit par la page web, mémoire vive), sinon dans
  `/etc/default/audiopitx-eq` (écrit 2 s après le dernier changement) ;
- **envoi VBAN sans attente** : si le réseau est saturé, le paquet est abandonné et compté au lieu de bloquer
  l'émetteur ; flux VBAN arrêté (`VBAN_ENABLED=0`, ou en direct par `/run/audiopitx/vban`) : les copies locales
  continuent ;
- **trame I2S décalée** : le contrôleur I2S du Pi, esclave, peut ranger les échantillons en commençant par celui de
  droite (voies inversées, droite en avance d'un échantillon). L'émetteur le reconnaît sur le signal : corrélation
  des dérivées des deux voies aux décalages −1 à 2, par fenêtres de 0,5 s ; 10 fenêtres concordantes sur 30 s
  changent l'état. Il remet alors les voies en ordre avant tout traitement (fondu de 20 ms). Une réouverture de la
  capture repart sans correction. Champs `lr_fix` et `lr_switches` du fichier des niveaux ; essai :
  `AUDIOPITX_TEST_SLIP=1` dans l'environnement du service simule le décalage ;
- **niveaux** et compteurs publiés 20 fois par seconde dans `/dev/shm/audiopitx-level` ;
- priorité temps réel modérée (`SCHED_FIFO` 20).

**Copies locales du flux** : chaque destinataire écrit, chaque seconde, le port UDP local où il attend les paquets,
dans un fichier : la page web (`/run/audiopitx/monitor`), Sendspin (`/dev/shm/audiopitx-monitor-sendspin`), DLNA
(`/dev/shm/audiopitx-monitor-dlna`), Snapcast (`/run/audiopitx-snapcast/monitor`), les plugins (`/run/audiopitx-plugin-ID/monitor`, découverts toutes les 0,5 s).
L'émetteur relit ces fichiers toutes les 100 ms et n'envoie de copie que s'ils ont moins de 3 s. Ceux écrits par des
services sans droits ne sont lus que s'ils sont ordinaires (ni lien, ni tube nommé).

**Horloge SCKI de la PCM1802** : produite par l'émetteur lui-même, qui programme GPCLK0 (source PLLD, diviseur
fractionnaire MASH 1) et met GPIO4 en fonction GPCLK0 (`/dev/mem`), avant d'ouvrir la capture ; à l'arrêt, horloge
coupée et GPIO4 rendu en entrée. Pas par l'arbre matériel : le pilote d'horloges du noyau choisit lui-même la source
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

- **Sendspin** : `aiosendspin` (la bibliothèque de Music Assistant) gère le chiffrement Noise, l'appairage et la
  synchronisation d'horloge. La passerelle regroupe les paquets VBAN en blocs d'environ 20 ms horodatés à l'heure de
  capture (horloge d'échantillons continue, recalée en douceur) : le PCM VBAN est déjà au format Sendspin, rien
  n'est converti. Identité et appairages : `/var/lib/audiopitx-sendspin`.
- **DLNA** (Python standard) : annonces et recherches SSDP, serveur de médias UPnP (ContentDirectory,
  ConnectionManager), point de contrôle (AVTransport, RenderingControl) et flux HTTP. Le PCM VBAN devient un flux
  WAV ou LPCM par simple ajout d'un en-tête (ou inversion d'octets pour le LPCM) ; FLAC, MP3 et rééchantillonnage
  passent par un processus `ffmpeg` par lecteur. Chaque lecteur a sa file d'attente (≈ 3,7 s) : s'il lit plus
  lentement que la source, les paquets les plus anciens sont perdus. Identifiant UPnP et préférences des lecteurs :
  `/var/lib/audiopitx-dlna`.
- **Snapcast** (Python standard) : regroupe les paquets en blocs de 20 ms, passe le 24 bits sur 4 octets (format
  Snapcast, signe étendu) et compense l'écart entre l'horloge de la carte et celle du Pi. L'écart est mesuré sur
  l'enveloppe de l'avance des trames reçues sur le temps écoulé (maximum par seconde, sur 6 s), après 10 s de mise en
  route ; au-delà de 0,5 ms, une trame par bloc est retirée ou doublée là où le signal varie le moins ; un saut de
  plus de 5 ms (débordement de l'émetteur) est accepté tel quel. Serveur intégré : `snapserver`, lancé par la
  passerelle avec une configuration écrite d'après le format de la source (`/run/audiopitx-snapcast/snapserver.conf`),
  lit un tube privé (`pipe://`, mode `read`) ; il tourne en temps réel (`SCHED_RR` 10, sous l'émetteur), sans quoi
  il recale son flux dès qu'un tour de lecture et de codage FLAC prend du retard. Copie du flux demandée seulement
  tant qu'un lecteur est connecté (API JSON-RPC interrogée chaque seconde). Serveur existant : connexion à sa source
  `tcp://…?mode=server`, réserve de 0,2 s, format attendu lu dans son API. Lecteurs, volumes et retards :
  `/var/lib/audiopitx-snapcast` (fichier `server.json` de snapserver).

## API HTTP de la page web

Utilisée par la page elle-même et par l'[appli Android](Appli-Android). Réponses JSON.

- **Authentification** : HTTP Basic si un mot de passe est réglé (identifiant libre). Les plugins utilisent leur
  jeton (`X-AudioPiTx-Token`), limité à ce que déclare leur champ `api`.
- **Nom** : l'en-tête `Host` doit être l'adresse IP ou le nom du Pi (sinon 421).
- **Commandes** (POST) : corps JSON et en-tête `X-AudioPiTx: 1` obligatoire (sinon 403).

| Lecture (GET)        | Contenu                                                             |
|----------------------|---------------------------------------------------------------------|
| `/api/status`        | État complet : version (`release` : AudioPiTx, `version` : page), émetteur, flux, Pi |
| `/api/config`        | Réglages de la source et du flux VBAN                               |
| `/api/eq`            | Égaliseurs et gains                                                 |
| `/api/level`         | Niveaux en continu (Server-Sent Events, 20 par seconde)             |
| `/api/listen`        | Paquets VBAN bruts pour l'écoute                                    |
| `/api/console`       | Cartes de plugins affichées dans la console (Enregistreur)         |
| `/api/plugins`, `/api/plugins/log` | Plugins installés, catalogue, journaux                |
| `/api/wifi`, `/api/wifi/scan` | Wi-Fi                                                      |
| `/api/storage`       | Clé ou disque USB des plugins : état, format, place libre           |
| `/api/backup`, `/api/backup/export` | Sauvegarde                                           |

| Commande (POST)      | Effet                                                               |
|----------------------|---------------------------------------------------------------------|
| `/api/config`        | Changer la source et le flux VBAN (redémarre l'émetteur)            |
| `/api/eq`            | Changer les égaliseurs (seules les clés envoyées changent)          |
| `/api/vban`          | Flux VBAN marche / arrêt, en direct                                 |
| `/api/service`       | Démarrer, arrêter, redémarrer l'émetteur                            |
| `/api/sendspin`, `/api/sendspin/pair` | Réglages et appairage Sendspin                      |
| `/api/dlna`, `/api/dlna/cmd` | Réglages DLNA, lecture et volume des lecteurs               |
| `/api/snapcast`, `/api/snapcast/client` | Réglages Snapcast ; volume et coupure (`{"id", "volume", "muted"}`) ou retard propre (`{"id", "latency"}`) d'un lecteur |
| `/api/plugins`, `/api/plugins/upload` | Gérer les plugins, envoyer une archive              |
| `/api/wifi`          | Réseaux, point d'accès de secours, pays                             |
| `/api/storage`       | Clé USB : `{"action": "eject"}` (après fermeture des fichiers par les plugins, 15 s au plus) ou `"mount"` |
| `/api/backup/import` | Restaurer une sauvegarde                                            |
| `/api/power`         | Redémarrer ou éteindre le Pi                                        |

Pour le détail des champs, le code fait référence :
[`web/audiopitx_web.py`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/web/audiopitx_web.py).

## Fichiers sur le Pi

| Emplacement                         | Contenu                                                  |
|-------------------------------------|----------------------------------------------------------|
| `/usr/local/bin/audiopitx-emitter`  | Émetteur compilé                                         |
| `/opt/audiopitx-web`                | Page web et catalogue des plugins                        |
| `/opt/audiopitx-sendspin`, `/opt/audiopitx-dlna`, `/opt/audiopitx-snapcast` | Passerelles (et Snapweb, s'il est installé) |
| `/opt/audiopitx-plugins/lib`        | Bibliothèque des plugins                                 |
| `/etc/default/audiopitx-*`          | Réglages (émetteur, égaliseur, Sendspin, DLNA, Snapcast, Wi-Fi) |
| `/var/lib/audiopitx-*`, `/var/lib/private/audiopitx-plugin-*` | Identités, préférences, données des plugins |
| `/run/audiopitx`                    | Commandes vers les services root, état de la clé USB (`usb.json`) (mémoire vive) |
| `/media/audiopitx/usb`              | Clé ou disque USB des plugins, monté par la page web (groupe `audiopitx-usb`) |
| `/dev/shm/audiopitx-*`              | Niveaux et états publiés (mémoire vive)                  |
| `/run/audiopitx-snapcast`           | Snapcast : état (`status.json`), tube vers snapserver, configuration écrite (dossier du service) |

## Fichiers du dépôt

| Fichier                          | Rôle                                                                   |
|----------------------------------|------------------------------------------------------------------------|
| `install.sh`                     | Installation complète, mise à jour et migration depuis vban-pi         |
| `emitter/audiopitx_emitter.c`    | Émetteur                                                               |
| `emitter/test_dsp.c`             | Tests des égaliseurs (bandes, kill, bypass, 10 bandes, transitions, indicateurs) et de la remise en ordre de la trame I2S |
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
- [alsa-lib](https://github.com/alsa-project/alsa-lib) (LGPL-2.1), pour la capture audio de l'émetteur ;
- [aiosendspin](https://github.com/Sendspin/aiosendspin) (Apache-2.0) et ses dépendances, dont `cpace` (Apache-2.0),
  `noiseprotocol` (MIT), `aiohttp` et `zeroconf`, pour la passerelle Sendspin ;
- [FFmpeg](https://ffmpeg.org/) (paquet Debian, LGPL/GPL), pour les formats DLNA FLAC, MP3 et 16 bits ;
- [Snapcast](https://github.com/badaix/snapcast) (`snapserver`, paquet Debian, GPL-3.0), serveur Snapcast intégré ;
  [Snapweb](https://github.com/snapcast/snapweb) (GPL-3.0), facultatif, installé à la main.
