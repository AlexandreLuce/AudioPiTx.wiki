**En bref** : fait réagir à la musique de l'entrée ligne les rubans LED pilotés par [WLED](https://kno.wled.ge), sans
micro sur les modules. Le plugin envoie les données « Audio Sync » de WLED 50 fois par seconde : niveau, spectre en
16 bandes, battements et fréquence dominante. Les effets sonores de WLED (GEQ, Freqmap, Gravimeter…) suivent la
musique jouée, pas le bruit de la pièce.

## Préparer les modules WLED

Il faut une version de WLED avec le module **AudioReactive** : version ESP32, compilée avec l'usermod
audioreactive (c'est le cas du module essayé, WLED 16.0.1 sur ESP32). Si la section **Info** du module ne
montre pas de ligne « UDP Sound Sync », cette version ne convient pas.

Sur chaque module, dans **Config → Usermods → AudioReactive** :

1. **Enabled** coché.
2. **Sync** : **Receive** (ou Send + Receive). Le port (**Sync port**, 11988 par défaut) doit être celui du plugin.
3. Enregistrer. Le module n'a pas besoin de micro.

Choisissez ensuite un effet repéré par une note de musique (♪ ou ♫) dans la liste des effets.

## Réglages

| Réglage | Par défaut | Rôle |
|---|---|---|
| Destination | Multicast | **Multicast** : tous les modules du réseau en réception, comme un module WLED qui émet. **Modules listés** : envoi direct à chacun, plus sûr si le Wi-Fi transmet mal le multicast |
| Modules WLED | – | Adresses IP ou noms (`192.168.1.11, wled-salon.local`). Leur état est vérifié et affiché dans tous les cas, en multicast aussi |
| Port Audio Sync | 11988 | Celui des modules |
| Gain automatique | Oui | Les LED gardent la même vivacité quel que soit le volume : le niveau fort de la musique est amené aux 4/5 de l'échelle |
| Gain (dB) | 0 | Ajouté au gain automatique : plus haut, les LED s'allument davantage |
| Seuil de bruit (dBFS) | −60 | Sous ce niveau, rien n'est allumé : le souffle de l'entrée et les silences restent noirs |
| Lissage | Normal | Vitesse de retombée du niveau et des bandes (60, 150 ou 400 ms) ; la montée reste instantanée |

Boutons : **Suspendre l'envoi**, **Reprendre l'envoi**, **Vérifier les modules** (sinon vérifiés toutes les minutes).

## Ce que montre la carte du plugin

- **Envoi : 50 paquets/s** en vert quand tout va bien.
- Niveau envoyé (0 à 255) et niveau de l'entrée, spectre envoyé (▁▂▃…█), gain appliqué, battements par seconde.
- Pour chaque module listé, ✓ ou ⚠ :
  - réception active, données reçues ou non ;
  - pas en réception (le réglage à changer est indiqué) ;
  - WLED sans AudioReactive ;
  - module injoignable.
- **Autre émetteur** en orange : un autre appareil envoie lui aussi des données Audio Sync sur le même port (un module
  WLED réglé sur Send, Home Assistant, Music Assistant ou un autre logiciel). Les modules reçoivent alors les deux
  flux mélangés et les LED clignotent de façon désordonnée. Arrêtez l'autre émetteur, ou changez le port des modules
  et du plugin.

Le plugin ne repère que les émetteurs en multicast. Un autre Pi AudioPiTx qui envoie directement aux mêmes modules
ne se voit pas : n'activez le plugin que sur un seul Pi par groupe de modules.

## Comment le son est traduit

Le plugin lit le son après le gain d'entrée et les égaliseurs. Toutes les 20 ms, il calcule :

| Donnée envoyée | Calcul |
|---|---|
| Niveau (brut et lissé) | RMS des voies gauche et droite mélangées, en dB, ramené de 0 (seuil de bruit) à 255 (0 dBFS, gain compris) |
| 16 bandes | Spectre sur 21 ms, bandes de WLED (43 Hz à 9,3 kHz), chaque bande ramenée à l'octave : un bruit rose donne 16 bandes de même hauteur |
| Battement | Graves (43 à 216 Hz) 6 dB au-dessus de leur moyenne, 120 ms au moins entre deux |
| Fréquence dominante et son amplitude | Raie la plus forte de 43 Hz à 9,3 kHz, à quelques hertz près |

Format : paquet « Audio Sync » v2 de WLED (44 octets, UDP), avec compteur de paquets, multicast 239.0.0.1 avec TTL 1,
donc limité au réseau local.

## Décalage entre le son et la lumière

Mesuré sur le module essayé (ESP32, Wi-Fi faible à −77 dBm), en suivant les LED par la vue en direct de WLED :

| Effet | Les LED réagissent après |
|---|---|
| **Gravimeter** (barre qui suit le niveau) | 5 à 120 ms, le plus souvent 40 ms |
| **Waterfall** (cascade qui défile) | 0,6 à 1,2 s : l'effet avance par pas et dose la lumière sur le niveau lissé |

Le plugin y ajoute 20 à 40 ms, le temps d'un bloc de son et de la fenêtre du spectre. Pour une lumière bien
synchronisée avec la musique, préférez un effet qui suit directement le niveau ou les bandes, comme Gravimeter
(mesuré ci-dessus) ; GEQ et Freqmap affichent eux aussi les bandes sans défilement (non mesurés).

## Si un module reste « injoignable »

Un module au signal Wi-Fi faible répond parfois mal à la première demande d'adresse du Pi. **Vérifier les
modules** relance la vérification ; en multicast, l'envoi ne dépend pas de cette résolution d'adresse.

## Charge

Mesurée en service avec un flux à 96 kHz : **15 %** d'un cœur sur un Raspberry Pi 2, **10 %** sur un Pi 3.

Voir aussi : [Plugins](Plugins).
