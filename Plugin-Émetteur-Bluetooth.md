**En bref** : envoie le son de l'entrée ligne (après le gain et les égaliseurs) vers une enceinte, un casque, un PC
ou un autre Raspberry Pi en Bluetooth (A2DP), avec le Bluetooth intégré du Pi. Le plugin est **expérimental** :
il marche, mais la liaison radio perd un peu de son de temps en temps, surtout quand le Pi est aussi en Wi-Fi.

## Ce qu'il faut

- Un Raspberry Pi avec Bluetooth intégré (Pi 3, Pi 4, Pi 5, Zero 2 W), ou une clé Bluetooth USB reconnue par Linux.
  La clé KY-BT100 (ISSC, Bluetooth 1.2) essayée sur un Pi 2 ne démarre pas avec le noyau 6.18.
- Page web 2.28.0 ou plus récente : elle met le Bluetooth en service tant que le plugin est activé.

L'installation ajoute `bluez`, `bluez-alsa-utils` et `ffmpeg`. Tant que le plugin est activé, la page :
- débloque la radio (`rfkill`) ;
- règle bluez-alsa en **émetteur seul**, avec les codecs SBC, aptX, aptX HD et LDAC qu'il sait coder ;
- arrête `bluealsa-aplay`, qui jouerait sur le Pi le son reçu d'un téléphone.

Si le Pi pouvait aussi recevoir du son, un PC Windows le verrait comme un casque et refuserait de l'écouter.
Désactiver le plugin rend à bluez-alsa ses réglages d'origine.

## Premier appairage

1. Mettez l'appareil en mode appairage.
2. **Rechercher** (20 s) : les appareils audio vus s'ajoutent pour 10 minutes à la liste du réglage **Appareil**.
3. Choisissez-le dans cette liste, puis **Appliquer** : le plugin l'appaire et le connecte. Il accepte les
   confirmations tout seul (code 0000 pour les anciens appareils) ; un PC Windows demande de confirmer à l'écran.
4. En cas d'échec, remettez l'appareil en mode appairage, puis **Appairer et connecter**.

Si la carte indique **Appairage : provisoire**, le son passe mais l'appareil n'a pas enregistré l'appairage : il serait
oublié à la première coupure. Remettez-le en mode appairage, puis **Appairer et connecter** (plugin 0.3.2).

Le nom affiché est celui que l'appareil annonce, parfois sans rapport avec sa marque : une enceinte Bowers & Wilkins
Zeppelin porte le nom de la pièce choisie dans son application (« Bureau »).

## Plusieurs appareils

Depuis le plugin 0.3.0, les appareils appairés restent **mémorisés**. Pour changer de destination, choisissez un autre
appareil dans le réglage **Appareil**, puis **Appliquer** : l'ancien est déconnecté, le nouveau connecté, sans nouvel
appairage. Un seul appareil reçoit le son à la fois. **Oublier l'appareil choisi** le retire de la liste ; *Aucun*
arrête l'envoi sans rien oublier.

Un PC Windows 10 (version 2004 ou plus récente) ou 11 ne joue le son reçu en Bluetooth que si une application ouvre
la réception (API `AudioPlaybackConnection`), par exemple une application « Bluetooth Audio Receiver » du Microsoft
Store. Sans elle, le Pi se connecte mais le PC refuse la liaison audio.

Si deux appareils portent le même nom, la liste montre aussi leur adresse.

## Réglages

| Réglage | Par défaut | Rôle |
|---|---|---|
| Appareil | Aucun | Appareil qui reçoit le son : mémorisé, ou trouvé par **Rechercher** |
| Reconnexion automatique | Oui | Reconnecte l'appareil appairé dès qu'il est allumé à portée (essai toutes les 30 s). À couper pour un PC qu'on connecte soi-même |
| Codec | Automatique | **Automatique** : aptX HD si l'appareil l'accepte, sinon aptX, sinon SBC. Ou un codec imposé : aptX HD, aptX, SBC, LDAC (non essayé, faute d'appareil). La fréquence est choisie selon l'appareil (voir [Codecs](#codecs)) |
| Qualité SBC | Moyenne | Débit du SBC : moyenne (237 kbit/s), haute (345 kbit/s), basse (213 kbit/s) |
| Tampon (ms) | 200 | Tampon d'envoi : l'essentiel du retard côté Pi |
| Rattrapage au-delà de (ms) | 400 | Si l'envoi prend plus de retard (démarrage de la liaison, Pi chargé), il saute au son en cours |
| Rééchantillonnage | soxr | Passage à la fréquence du codec (44,1 ou 48 kHz) : soxr (meilleur) ou swr |

Boutons : **Rechercher**, **Appairer et connecter**, **Connecter**, **Déconnecter**, **Oublier l'appareil choisi**.

## Ce que montre la carte du plugin

- **Envoi vers…** en vert quand le son part.
- Codec en cours, avec sa fréquence et ses bits (« aptX HD · 48,0 kHz / 24 bits »), et les codecs que l'appareil
  accepte, avec leurs fréquences (« SBC (44,1 / 48,0 kHz) »).
- Retard estimé côté Pi (lecture, tampon, appareil), rattrapages, tampon vide.
- Force de la réception d'un appareil trouvé (sous −80 dBm : trop loin), et **Attention** si le Pi est relié en Wi-Fi (voir plus bas).

## Codecs

BlueZ choisit l'aptX quand l'appareil accepte aussi l'aptX HD : en automatique, le plugin passe ensuite en aptX HD.
L'aptX HD est envoyé en 24 bits ; SBC et aptX en 16 bits, avec un dither.

Mesures du Pi 3 vers un Volumio (Pi 3, bluez-alsa 4.3.1), signal d'essai envoyé à 48 kHz, son reçu enregistré sur le
Volumio :

| Codec (débit) | Bruit + distorsion, sinus à −12 dBFS | Silence reçu | Sinus à −100 dBFS |
|---|---|---|---|
| **aptX HD** (576 kbit/s) | −97 dB à 100 Hz, −80 dB de 1 à 4 kHz, −55 dB à 10 kHz, −49 dB à 14 kHz, −42 dB à 20 kHz | −127 dBFS | reproduit (−0,3 dB) |
| aptX (384 kbit/s) | −79 dB à 100 Hz, −68 dB à 1 kHz, −41 dB à 10 kHz, −22 dB à 14 kHz | −92 dBFS | perdu dans le bruit |
| SBC haute (bitpool 53) | −66 dB de 100 Hz à 20 kHz | −93 dBFS | perdu dans le bruit |
| SBC moyenne | −66 dB à 1 kHz ; le bruit rose montre une perte nette au-dessus de 12 kHz | −100 dBFS | perdu dans le bruit |

Le niveau reçu est le même que le niveau envoyé (écart de 0,00 dB) pour tous les codecs. Le SBC « XQ » (452 kbit/s)
dépasse ce que le Volumio accepte : la liaison se coupe.

Le choix automatique prend donc l'aptX HD. Les appareils du commerce acceptent surtout le SBC ; un PC Windows 11
accepte le SBC en 44,1 ou 48 kHz. Un téléphone Android peut accepter l'aptX ou le LDAC.

**Fréquence choisie selon l'appareil** (plugin 0.2.0) : une fois connecté, le plugin lit les codecs de l'appareil et
les fréquences de chacun. Il demande la fréquence du moteur audio si l'appareil la prend, sinon la plus haute qui la
divise exactement : moteur à 96 kHz → 48 kHz, à 88,2 kHz → 44,1 kHz. Le passage à la fréquence du codec reste ainsi
un rapport entier, sans rééchantillonnage fractionnaire. Si aucune ne tombe juste, ou si l'appareil refuse, il garde
la fréquence choisie par l'appareil, avec le même codec.

## Pertes de son et Wi-Fi

Sur un Pi 3, le Bluetooth et le Wi-Fi partagent la même puce et la même bande des 2,4 GHz. Mesuré avec le Pi 3 en
Wi-Fi :

| Vers | Codec | Son perdu |
|---|---|---|
| Volumio (Pi 3) | aptX HD | 105 ms, 0, 0 sur trois essais de 2 min (sauts de 20 à 50 ms) |
| Volumio | aptX | 280 ms en 2 min |
| Volumio | SBC haute / moyenne | 20 à 30 ms en 2 min |
| PC Windows | SBC haute / moyenne | 10 / 3 coupures en 150 s (0,8 s / 0,25 s de silence) |

Le récepteur signale ces pertes comme des paquets manquants : c'est la radio, pas le Pi qui envoie trop tard. Un
Volumio saute simplement ce morceau de son ; Windows le remplace par du silence.

Le Wi-Fi du Pi en souffre aussi : pendant l'envoi, le ping vers la box passe de 6 à 18–38 ms en moyenne, avec des
pointes à 300 ms. Un flux 96 kHz / 24 bits vers le PC a perdu bien plus de paquets.

### Essai de 2 heures

Le 23 décembre 2026, le Pi 3 en Wi-Fi a envoyé le son du lecteur CD en **aptX HD 48 kHz / 24 bits** vers le Volumio,
à quelques mètres, pendant 2 h. Le Pi gardait tout ce qu'il fait d'habitude : DLNA, WLED, écho, filtre, MIDI, et un
PC qui écoutait le flux VBAN en 96 kHz / 24 bits par le Wi-Fi. Le Volumio comptait le son reçu, minute par minute,
sans le jouer.

| | Résultat |
|---|---|
| Liaison | **une coupure**, à la 2ᵉ minute : le plugin a reconnecté le Volumio seul en 3 s |
| Son perdu par la radio | **9,7 s en 2 h (0,13 %)** : 969 paquets de 10 ms manquants, en 228 sauts |
| Taille des sauts | 10 à 50 ms le plus souvent, 280 ms au plus ; un saut toutes les 30 s en moyenne |
| Régularité | 0,8 à 1,5 s perdue par quart d'heure, du début à la fin |
| Côté Pi | aucun débordement de la capture, aucun trou dans le flux commun, aucun redémarrage ; un rattrapage au départ et un à la reconnexion, plus aucun ensuite |
| Charge, mémoire | plugin à 10 % d'un cœur, mémoire stable (77 Mo) ; Pi à 57 °C au plus, sans bridage |

Tout le son manquant est expliqué par la radio : les paquets perdus, la coupure et le temps de reconnexion font les
21,5 s comptées par le Volumio. Les pertes n'ont pas suivi la charge du Wi-Fi : le premier quart d'heure, le ping
vers la box était à 438 ms en moyenne (pointes à 2,5 s) et le PC perdait des paquets VBAN ; ensuite, il est revenu à
32–39 ms, mais la radio Bluetooth a perdu autant de paquets.

Avec un Volumio, chaque saut est un petit raccord dans la musique, sans silence ajouté. Sur un morceau calme, on
peut l'entendre de temps en temps.

**Pour une liaison plus sûre** : reliez le Pi en Ethernet, rapprochez l'appareil, ou préférez le SBC.

### Connexion et choix du codec (plugin 0.2.0)

Le 23 décembre 2026, Pi 3 en Wi-Fi vers un PC Windows 11 (puce Intel, SBC seul, 44,1 ou 48 kHz), moteur à 96 kHz,
entrée sans musique (vers −62 dBFS) :

| Essai | Résultat |
|---|---|
| **Connecter** depuis la carte | liaison en 2 s, son envoyé en 6 s |
| **Connecter** pendant une reconnexion automatique (plugin juste redémarré) | « Connexion : fait » en 3 s, sans « In Progress » |
| Liaison coupée hors du plugin (`bluetoothctl disconnect`) | reconnectée seule en 3 s |
| Liaison passée de force en 44,1 kHz | remise en 48 kHz par le plugin en 6 s, envoi repris 2 s après |

## Retard et charge

- Retard bout à bout mesuré vers un PC Windows : **0,51 à 0,53 s**. Côté Pi, environ 0,31 s (tampon de 200 ms, plus
  la lecture du flux) ; Windows ajoute le reste. Pour un son en même temps que d'autres pièces, réglez un retard dans
  les autres lecteurs, ou prenez [Snapcast](Flux-Snapcast).
- Charge sur un Pi 3 : **12 %** d'un cœur pour le plugin, 2 % pour bluez-alsa.

## Si ça ne marche pas

| Ce qu'affiche la carte | Que faire |
|---|---|
| « le bus D-Bus refuse le plugin » | Mettre la page web à jour (2.28.0 ou plus récente), puis désinstaller et réinstaller le plugin |
| Aucun adaptateur Bluetooth | Bluetooth intégré coupé par `dtoverlay=disable-bt` dans `config.txt`, ou clé USB absente |
| « … introuvable » | Appareil éteint, pas en mode appairage, ou hors de portée ; **Rechercher** puis réessayer |
| Connecté, sans liaison audio A2DP | L'appareil ne reçoit pas le son en A2DP, ou bluez-alsa ne tourne pas : désactiver puis réactiver le plugin |
| PC Windows : réception muette | **Déconnecter** côté Pi, puis rouvrir la réception sur le PC |
| « In Progress » à chaque connexion | Corrigé dans le plugin 0.1.1 : il attend la connexion déjà en cours, jusqu'à 60 s. Avec une version plus ancienne, lancer la connexion depuis l'appareil (sur un Volumio, `bluetoothctl connect` suivi de l'adresse du Pi) |

## Fonctionnement

Le plugin lit le flux commun du moteur audio (32 bits) et le passe à `ffmpeg`. ffmpeg le rééchantillonne à la
fréquence du codec ; il le ramène à 16 bits avec un dither, ou le garde en 24 bits pour l'aptX HD. `aplay` l'envoie
ensuite à bluez-alsa, qui le code et l'envoie par radio. BlueZ et bluez-alsa se pilotent par D-Bus.

Le plugin tourne dans le même bac à sable que les autres, sans droits. Le bus D-Bus refuse les utilisateurs que
systemd crée à la volée : la page crée donc un utilisateur système du nom du service (`audiopitx-plugin-bluetooth`).
Elle l'efface à la désinstallation.

Voir aussi : [Plugins](Plugins), [Écrire un plugin](Écrire-un-plugin) (clé `hardware`).
