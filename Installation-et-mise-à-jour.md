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

### Depuis la page web

Avec la page web 2.29.0 ou plus récente, onglet **Système**, zone **Mises à jour** :
- le Pi vérifie **une fois par jour** (et quand on clique sur **Vérifier maintenant**) la dernière version publiée
  sur GitHub. Il compare chaque composant (page web, moteur audio, flux, plugins fournis) à ce qui est installé :
  une version republiée sous le même numéro est vue aussi. Une pastille **Mise à jour** s'allume alors dans
  l'en-tête de la page ;
- **Installer la mise à jour** télécharge l'archive de la version et sa **signature**, vérifie la signature avec la
  clé d'AudioPiTx déjà installée sur le Pi (page 2.33.0 et plus ; voir [Sécurité](Sécurité#protections-en-place)),
  puis lance `install.sh` comme ci-dessous. Une archive modifiée, non signée, d'une autre version ou plus ancienne
  est refusée : rien n'est installé. Les réglages sont
  gardés, les flux sont coupés une à deux minutes, et la page se recharge seule à la fin. Le journal de
  l'installation reste affiché dans la zone ;
- **contrôle après l'installation** (page 2.36.0 et plus) : le Pi vérifie que la page répond, que le son avance et que
  les services qui marchaient avant marchent encore. Sinon, ou si l'installation échoue en route, il réinstalle de
  lui-même la version d'avant, vérifie que tout est revenu, et la zone dit ce qui n'allait pas. Ce qui ne marchait déjà
  pas avant (carte ADC débranchée, par exemple) ne compte pas. Le contrôle est fait par la version **déjà installée** : il
  sert donc à partir de la mise à jour qui suit la 2.36.0 ;
- **Réinstaller la version précédente** revient à la version d'avant : `install.sh` en garde une copie dans
  `/var/lib/audiopitx/src`. Elle n'existe qu'à partir de la deuxième installation faite avec la page 2.29.0 ;
- la vérification se coupe dans la même zone (*Vérifier chaque jour…*). Elle n'envoie rien d'autre que la demande à
  GitHub.

L'[appli Android](Appli-Android) (build 14 ou plus) fait de même : bandeau en haut des onglets quand une version est
publiée, carte « Mises à jour » dans Système pour installer ou revenir en arrière.

Essayé sur un Pi 2 avec une version servie par un faux GitHub : installation en 83 s, retour à la version précédente
en 82 s, réglages inchangés les deux fois. Pi 3 mis à jour à la main ensuite, puis vérification réelle sur GitHub
depuis les deux Pi : « à jour », sans erreur.

### À la main

Toujours possible, même pour une version sans archive signée. Pour vérifier soi-même l'archive signée d'une
release (fichiers `AudioPiTx-X.Y.Z.tar.gz` et `.sig` de la page de la release), sur le Pi :
```bash
ssh-keygen -Y verify -f /opt/audiopitx-web/release-signers -I audiopitx-release -n audiopitx-release \
    -s AudioPiTx-X.Y.Z.tar.gz.sig < AudioPiTx-X.Y.Z.tar.gz
tar -xzf AudioPiTx-X.Y.Z.tar.gz && cd AudioPiTx-X.Y.Z && sudo ./install.sh
```

Sinon, copier la nouvelle version du dépôt sur le Pi (comme ci-dessus, ou `git pull` dans le dossier si vous l'avez
cloné sur le Pi), puis :
```bash
cd AudioPiTx && sudo ./install.sh
```
- Les réglages (`/etc/default/audiopitx-*`), l'identité Sendspin, les plugins installés et leurs données sont
  conservés. Pas besoin de redémarrer le Pi : les services sont relancés (quelques secondes de coupure).
- Les plugins installés ne sont pas mis à jour d'office : l'onglet **Plugins** propose **Mettre à jour** quand le
  catalogue contient une version plus récente.
- Notes de chaque version : [releases](https://github.com/AlexandreLuce/AudioPiTx/releases).

### Depuis la 0.9.6, la 0.9.7 ou la 0.9.8

La numérotation a été reprise à **0.9.0** le 25 décembre 2026 : malgré leur numéro plus bas, la 0.9.0 et les suivantes
sont plus récentes que la 0.9.8 et en reprennent tout le contenu. Un Pi refuse d'installer depuis la page une version au numéro plus bas que
la sienne (protection contre un retour en arrière). La page peut donc annoncer « Nouvelle version », puis répondre
« version 0.9.2 plus ancienne que celle installée : refusée ». Rien n'est abîmé : il faut l'installer **à la main, une
seule fois**. En SSH sur le Pi :
```bash
cd ~
wget https://github.com/AlexandreLuce/AudioPiTx/releases/download/v0.9.2/AudioPiTx-0.9.2.tar.gz
wget https://github.com/AlexandreLuce/AudioPiTx/releases/download/v0.9.2/AudioPiTx-0.9.2.tar.gz.sig
ssh-keygen -Y verify -f /opt/audiopitx-web/release-signers -I audiopitx-release -n audiopitx-release \
    -s AudioPiTx-0.9.2.tar.gz.sig < AudioPiTx-0.9.2.tar.gz
```
Continuer seulement si la dernière commande répond `Good "audiopitx-release" signature` :
```bash
tar -xzf AudioPiTx-0.9.2.tar.gz && cd AudioPiTx-0.9.2 && sudo ./install.sh
```
Réglages, plugins et données sont gardés. Mettre ensuite à jour les plugins installés, onglet **Plugins**. Si la
page annonce encore la 0.9.8, cliquer sur **Vérifier maintenant**, carte *Mises à jour*. Les versions suivantes
s'installeront de nouveau d'un clic.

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
