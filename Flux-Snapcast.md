**En bref** : le flux Snapcast fait jouer l'entrée ligne **au même instant dans plusieurs pièces**, sur les lecteurs
[Snapcast](https://github.com/badaix/snapcast) de la maison : Raspberry Pi ou PC avec `snapclient`, téléphone
Android avec l'appli Snapcast, navigateur avec Snapweb. Le Pi peut être lui-même le serveur Snapcast, ou envoyer le
son à un serveur déjà en place (Home Assistant, NAS…). Le son reste sans perte : FLAC 24 bits à la fréquence de la
source, par exemple 96 kHz / 24 bits. Désactivé par défaut.

## Mise en service

Page web, onglet **Flux & réglages**, zone **Flux Snapcast** (orange) : choisir le **serveur**, puis l'interrupteur
**Marche**.

### Serveur intégré au Pi (par défaut)

Le Pi fait tourner le serveur Snapcast (`snapserver`, installé par `install.sh`). Il reste à installer un lecteur
sur chaque appareil qui doit jouer le son :

- **Raspberry Pi ou PC Linux** : `sudo apt install snapclient`. Le lecteur trouve le Pi tout seul sur le réseau.
  S'il ne le trouve pas, donnez son adresse dans `/etc/default/snapclient` : `SNAPCLIENT_OPTS="-h 192.168.1.40"`.
- **Android** : appli *Snapcast* (Play Store ou F-Droid), qui sait aussi jouer le son sur le téléphone.
- **Navigateur** : Snapweb (voir [plus bas](#snapweb)).
- **Home Assistant** : intégration *Snapcast*, à l'adresse du Pi.

Les lecteurs connectés apparaissent dans la zone, avec pour chacun le **volume**, **Couper / Rétablir** et le
**retard propre** (voir [Retard](#retard)). Le Pi ne lit le flux audio commun que tant qu'un lecteur est
connecté, puis encore 15 s après le départ du dernier.

| Réglage            | Choix                                                                                    |
|--------------------|------------------------------------------------------------------------------------------|
| Nom du flux        | identifiant de la source dans Snapcast : lettres sans accent, chiffres, `_`, `-`, `.`    |
| Codec              | **FLAC** (sans perte, conseillé) · PCM (sans compression, débit élevé) · Opus (avec perte, 48 kHz / 16 bits, faible débit) |
| Retard de lecture  | 1000 ms par défaut, de 100 à 5000 ms : plus grand, il résiste mieux au Wi-Fi             |
| Contrôle           | **ouvert au réseau** (Snapweb, applis, Home Assistant) ou **réservé à cette page**       |

### Serveur existant

Le Pi envoie le son à un serveur Snapcast déjà en place, par une source TCP. Dans la zone : **Serveur existant**,
l'**adresse du serveur** et le **port de la source TCP** (4953 par défaut). La zone affiche alors la ligne à
ajouter dans la section `[stream]` de `/etc/snapserver.conf` sur le serveur (bouton **Copier**), par exemple :

```ini
source = tcp://0.0.0.0:4953?name=AudioPiTx&mode=server&sampleformat=96000:24:2
```

Redémarrez ensuite le serveur (`sudo systemctl restart snapserver`) : le flux **AudioPiTx** apparaît dans les
applis Snapcast. Le format (`sampleformat`) est toujours 24 bits stéréo, à la fréquence de la source : si le serveur en attend un
autre, l'envoi est suspendu et la zone indique la ligne à corriger. Après un changement de fréquence, recopiez la
ligne (de même pour une ligne en 16 bits écrite avant le moteur audio 2.0).

Si le serveur a son API de contrôle sur le port habituel (1705), la zone liste aussi ses lecteurs qui jouent le flux,
avec leur volume et leur retard propre.

Un snapserver qui tourne déjà sur le Pi lui-même ? Choisissez **Serveur existant**, adresse `127.0.0.1`.

## Retard

Tous les lecteurs jouent le son **au même instant**, avec le **retard de lecture** choisi (1 s par défaut) : c'est
la mémoire tampon qui absorbe les à-coups du réseau. En Ethernet, 300 ms suffisent souvent ; en Wi-Fi difficile,
montez à 2 s.

Le **retard propre** d'un lecteur compense ce qui vient après lui : ampli à traitement numérique, barre de son,
enceintes Bluetooth. Un lecteur en retard sur les autres de 40 ms ? Donnez-lui 40 ms de retard propre : il jouera
40 ms plus tôt. Le volume, la coupure et le retard propre sont gardés par le serveur Snapcast, d'une connexion à
l'autre.

## Snapweb

Snapweb est l'interface web de Snapcast : lecteurs, groupes, volumes, et lecture dans le navigateur. Le paquet
Debian n'en livre qu'une page d'attente. Pour l'installer sur le Pi (serveur intégré) :

```bash
cd /tmp && wget https://github.com/snapcast/snapweb/releases/latest/download/snapweb.zip
sudo rm -rf /opt/audiopitx-snapcast/snapweb
sudo python3 -m zipfile -e snapweb.zip /opt/audiopitx-snapcast/snapweb
sudo chmod -R u=rwX,go=rX /opt/audiopitx-snapcast/snapweb
sudo systemctl restart audiopitx-snapcast
```

La zone affiche alors un lien **Snapweb** (port 1780), si le contrôle est ouvert au réseau. `install.sh` ne touche
pas à ce dossier.

## Comportement

- **Son sans perte** : le son est celui du flux audio commun du moteur, égalisé, en 24 bits (quels que soient la
  résolution et les canaux choisis pour VBAN). Vérifié au bit près entre l'entrée du Pi et la sortie d'un lecteur,
  en serveur intégré comme en envoi vers un serveur existant ; de nouveau avec le moteur audio 2.0 (Pi 3
  serveur, lecteur sur le Pi 2 : 30 s identiques, sans trame perdue ni doublée).
- **Multipièce** (passerelle Snapcast 1.0.0) : Pi 3 en serveur intégré (FLAC, 96 kHz / 24 bits, tampon 1 s), musique du
  disque de test, deux lecteurs **Volumio** (snapclient 0.26, l'un sur une carte son USB, l'autre sur une JustBoom
  Digi) pendant 9 min : aucun recalage chez les lecteurs, aucun message d'erreur, un seul débordement côté serveur.
  96 % des blocs de 10 ms joués sont identiques au bit près à l'entrée du Pi ; le reste tombe aux endroits où le
  lecteur retire ou double une trame pour suivre l'horloge de la carte (environ une trame par seconde, 17 ppm).
  Après un redémarrage du service, les deux lecteurs sont revenus seuls. Charge du Pi 3 : moteur 8 %, service
  Snapcast 15,6 % d'un cœur.
- **Horloges** : la carte ADC et le Pi n'ont pas exactement la même horloge. Le Pi mesure l'écart, d'après l'heure
  de capture de chaque bloc donnée par le moteur (quelques ppm,
  affiché dans l'onglet *Statut*) et le compense en retirant ou en doublant de loin en loin une trame, là où le
  signal varie le moins : inaudible.
- **Fréquence de la source changée** : le serveur intégré redémarre dans le nouveau format et les lecteurs se
  reconnectent seuls, après une coupure de quelques secondes.
- **Appliquer** redémarre le service : coupure de quelques secondes chez les lecteurs. Désactiver le flux arrête le
  serveur intégré.
- **Priorité** : le serveur intégré tourne en temps réel, juste au-dessous du moteur audio. Sans cela, un Pi 2 chargé
  le faisait recaler son flux toutes les 5 à 20 s, avec un petit saut chez les lecteurs.
- **Débit** vers chaque lecteur, en 96 kHz / 24 bits : 6,1 Mbit/s en PCM (Snapcast range chaque échantillon de
  24 bits sur 4 octets) ; nettement moins en FLAC, selon la musique ; bien moins encore en Opus.
- **Charge** sur un Pi 2, en 96 kHz / 24 bits avec un lecteur, en pourcentage d'un cœur : serveur 18 % (FLAC) ou
  9 % (PCM), passerelle 11 % (mesures avec l'émetteur 1.14, avant le moteur audio). Sans lecteur : moins de 2 %. Détail : [Mesures](Mesures).
- **Ports** du serveur intégré : 1704 (son vers les lecteurs), 1705 (contrôle JSON-RPC), 1780 (Snapweb et contrôle
  HTTP). Ils se changent dans `/etc/default/audiopitx-snapcast`.

## Sécurité

L'API de contrôle de Snapcast (ports 1705 et 1780) n'a **pas de mot de passe** : tout appareil du réseau local peut
changer les volumes, renommer les lecteurs ou ajouter une source au serveur. C'est le fonctionnement normal de
Snapcast, utile pour Snapweb, les applis et Home Assistant. Sur un réseau partagé, choisissez **Contrôle : réservé à
cette page** : l'API n'écoute plus que sur le Pi, la page web (protégée par son mot de passe, s'il y en a un) garde
la main sur les volumes, et les lecteurs se connectent toujours (port 1704).

Le service tourne sous un utilisateur sans droits (`audiopitx-snapcast`) ; le son passe par un tube privé, que les
autres utilisateurs du Pi ne peuvent pas ouvrir. Voir aussi [Sécurité](Sécurité).

Problèmes : [Dépannage](Dépannage#flux).
