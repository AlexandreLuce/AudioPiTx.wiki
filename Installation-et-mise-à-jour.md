**En bref** : Raspberry Pi OS Lite *trixie* écrit avec Raspberry Pi Imager, puis `sudo ./install.sh` sur le Pi. Le même
script sert aux mises à jour : il garde tous les réglages.

## 1. Système d'exploitation

**Raspberry Pi OS Lite** (sans bureau), version **trixie** (Debian 13, celle que propose Raspberry Pi Imager),
installé avec [Raspberry Pi Imager](https://www.raspberrypi.com/software/) :

1. *Appareil* : votre modèle → *OS* : Raspberry Pi OS (other) → **Raspberry Pi OS Lite (64-bit)** sur Pi 3, 4 et 5,
   **Raspberry Pi OS Lite (32-bit)** sur Pi 2. Le 32 bits fonctionne aussi sur Pi 3, 4 et 5.
2. *Modifier les réglages* : nom d'hôte `audiopitx`, utilisateur et mot de passe, **activer SSH**, fuseau horaire.
3. Écrire la carte, la mettre dans le Pi, brancher l'**Ethernet**, puis l'alimentation.
4. Dans votre box, **réserver une IP fixe** pour le Pi (bail DHCP statique).

## 2. Installation

Depuis votre ordinateur, cloner le dépôt (ou télécharger l'archive de la
[dernière version](https://github.com/AlexandreLuce/AudioPiTx/releases/latest)) et le copier sur le Pi :
```bash
git clone https://github.com/AlexandreLuce/AudioPiTx.git
scp -r AudioPiTx <utilisateur>@audiopitx.local:
ssh <utilisateur>@audiopitx.local
```
Sur le Pi :
```bash
sudo apt update && sudo apt full-upgrade -y
cd AudioPiTx && sudo ./install.sh
sudo reboot
```

> Sous Windows, gardez les fins de ligne LF : le fichier `.gitattributes` du dépôt l'impose à `git clone`. Si vous
> copiez les fichiers autrement, vérifiez qu'un éditeur ne les a pas convertis.

### Ce que fait `install.sh`

- affiche le modèle et le système détectés (avertit si ce n'est pas un Pi 2 à 5 sous trixie) ;
- installe les dépendances et compile le moteur audio `audiopitx-engine` et le flux VBAN `audiopitx-vban` (depuis
  le moteur audio 2.0 ; l'ancien émetteur `audiopitx-emitter` est retiré, ses réglages sont gardés) ;
- compile et active l'overlay `i2s-adc-slave` (Pi esclave I2S) dans `/boot/firmware/config.txt`, valable quel que
  soit le modèle, et désactive l'audio intégré (jack) ;
- installe les services `audiopitx-engine`, `audiopitx-vban` (sauf si VBAN est arrêté) et `audiopitx-web`
  (démarrage automatique) ;
- installe la passerelle **Sendspin** (environnement Python séparé, téléchargé une fois : il faut un accès internet) ;
  son service ne tourne que si Sendspin est activé dans la page ;
- installe le flux **DLNA** et `ffmpeg` (formats FLAC, MP3 et 16 bits / 48 kHz) ; son service ne tourne que si DLNA
  est activé dans la page ;
- installe le flux **Snapcast** et le serveur `snapserver` (paquet Debian, dont le service propre est désactivé : la
  page le lance elle-même) ; un snapserver déjà installé n'est pas touché. Le service ne tourne que si Snapcast est
  activé dans la page ;
- copie les **plugins** fournis dans le catalogue (aucun n'est installé d'office) ;
- sur un Pi avec Wi-Fi : installe le service du **point d'accès de secours**, crée son nom et son mot de passe,
  propres à ce Pi, et les **affiche à la fin** : notez-les ([Wi-Fi](WiFi)).

## 3. Premier réglage

Ouvrir **http://audiopitx.local** (ou `http://IP-du-pi`), onglet **Flux & réglages**, zone **Source audio** :
- **Carte ADC** : *Automatique* ;
- **Fréquence** : `96 kHz` (celle du cavalier d'une carte à quartz) ;
- **Résolution** : `16 bits` pour commencer, puis `24 bits` si votre lecteur ou Music Assistant l'accepte.

Puis choisir un ou plusieurs flux : [Flux VBAN](Flux-VBAN), [Flux Sendspin](Flux-Sendspin), [Flux DLNA](Flux-DLNA),
[Flux Snapcast](Flux-Snapcast).

## Mise à jour

Copier la nouvelle version du dépôt sur le Pi (comme ci-dessus, ou `git pull` dans le dossier si vous l'avez
cloné sur le Pi), puis :
```bash
cd AudioPiTx && sudo ./install.sh
```
- Les réglages (`/etc/default/audiopitx-*`), l'identité Sendspin, les plugins installés et leurs données sont
  conservés. Pas besoin de redémarrer le Pi : les services sont relancés (quelques secondes de coupure).
- Les plugins installés ne sont pas mis à jour d'office : l'onglet **Plugins** propose **Mettre à jour** quand le
  catalogue contient une version plus récente.
- Notes de chaque version : [releases](https://github.com/AlexandreLuce/AudioPiTx/releases).

### Depuis vban-pi

**vban-pi** est l'ancien nom du projet (services `vban-*`). `install.sh` migre l'installation : anciens services
arrêtés et retirés, réglages `/etc/default/vban-*` repris en `/etc/default/audiopitx-*`, égaliseur en cours,
identité Sendspin (Music Assistant reconnaît le même appareil) et environnement Python conservés. L'adresse de la
page ne change pas. Seul le nom d'hôte du Pi, s'il valait `vban`, reste à changer à la main si on le souhaite
(`sudo hostnamectl set-hostname audiopitx` et la ligne `127.0.1.1` de `/etc/hosts`). Depuis une version avec
`vban_emitter`, le script retire aussi l'ancien `/etc/asound.conf` (dsnoop), devenu inutile.

## Remplacer un Pi

Exporter la configuration sur l'ancien, installer AudioPiTx sur le nouveau, restaurer : voir
[Sauvegarde et entretien](Sauvegarde-et-entretien#sauvegarde-de-la-configuration).

---
Suite : [Page web](Page-web). En cas de problème : [Dépannage](Dépannage).
