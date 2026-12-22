**En bref** : AudioPiTx pilote l'ampli, le préampli ou le lecteur CD par une **LED infrarouge**, comme leur
télécommande. Il allume l'ampli et choisit son entrée quand le son arrive, et l'éteint après un silence. Les codes de
14 marques sont fournis ; les autres s'apprennent avec un récepteur. La page **Télécommande** (port 8943) rassemble
les touches, et **Home Assistant** voit chaque appareil tout seul (MQTT).

![Page du plugin Télécommande infrarouge : préampli Rotel et lecteur CD Yamaha avec leurs touches, séquences quand le son arrive et après un silence, derniers envois et débordements audio pendant les envois (0)](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/plugin-ir.png)

## Mise en service

1. Brancher la LED (et le récepteur si besoin) : [Branchement infrarouge](Branchement-infrarouge).
2. Onglet **Plugins** : installer **Télécommande infrarouge**. Pour apprendre des codes, choisir la broche du
   récepteur dans le réglage *Récepteur infrarouge*.
3. **Activer** le plugin : la page web met l'émetteur (et le récepteur) en service tout de suite, et à chaque
   démarrage du Pi. Si la page du plugin indique « redémarrer le Pi », redémarrez-le une fois.
4. Ouvrir sa page (**Ouvrir sa page**), puis **Ajouter un appareil**.

Désactiver le plugin retire l'émetteur et le récepteur du démarrage, et libère les broches.

## Ajouter un appareil

**Depuis la bibliothèque** : choisir la marque, puis l'appareil. Toutes ses touches connues sont ajoutées
(alimentation, volume, entrées, lecture). **Testez-les une à une** : les codes d'une marque restent les mêmes
pendant des années, mais pas pour tous les modèles. Une touche qui ne marche pas s'apprend depuis la vraie
télécommande, ou se retire.

| Marque          | Amplis, préamplis                                     | Lecteurs CD                |
|-----------------|-------------------------------------------------------|----------------------------|
| Arcam           | A…, FMJ, AV…                                          | CD…                        |
| Cambridge Audio | Azur 340A à 851A                                      | Azur 340C à 851C           |
| Denon           | PMA-…, DRA-…, AVR-… (jusqu'aux années 2010) ; PMA-…AE récents\* | DCD-…            |
| Harman Kardon   | HK…, AVR…                                             | HD…                        |
| Kenwood         | KA-…, KRF-…                                           | DP-…                       |
| Marantz         | PM…, SR…                                              | CD…, SA…                   |
| NAD             | C 3…, C 5…, D 3020                                    | C 5…, C 5x6                |
| Onkyo           | A-…, TX-…                                             | C-…                        |
| Pioneer         | A-…, VSX-…, SX-…                                      | PD-…                       |
| Rotel           | RA-…\* ; préamplis RC-…\*                              | RCD-…\*                    |
| Sony            | TA-F…, STR-D… ; STR-DH…, STR-DN… récents              | CDP-…                      |
| TEAC            | –                                                     | CD-P…, PD-…                |
| Technics        | SU-…\*                                                | SL-P…                      |
| Yamaha          | A-S…, R-S…, RX-V…, AX-…                               | CD-S…, CDX-…               |

\* *codes à vérifier* (badge sur la page) : une seule source, pas recoupée. Codes tirés des bases ouvertes
[IRDB](https://github.com/probonopd/irdb) et [Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB).

**Appareil vide** : pour un appareil absent de la bibliothèque, ou une platine, un tuner, un DAC… dont on apprend
les touches.

**Marantz** : les entrées de l'ampli sont des codes du système de chaque source (CD, Tuner, Phono…), comme sur sa
télécommande d'origine.

## Les touches

Un clic envoie la touche ; les touches de volume se répètent tant qu'on appuie. **Modifier** permet d'ajouter,
modifier, retirer, ou déplacer les touches et les appareils. Le code d'une touche vient :
- de l'**apprentissage** : **Apprendre**, puis appuyer brièvement sur la touche de la télécommande, à 5–30 cm du
  récepteur. Le plugin reconnaît le protocole (NEC, Sony, Philips RC5 / RC6, Denon, Panasonic / Technics, JVC…) et
  dit s'il connaît déjà ce code. Un code inconnu est gardé tel quel (relevé brut) ;
- de la **bibliothèque** : une touche d'un autre appareil ;
- d'un **protocole** et de ses numéros (appareil D, sous-appareil S, fonction F), notation des bases IRDB et
  IrScrutinizer ;
- d'un **code Pronto** (hexadécimal des notices et de Remote Central).

**Tester** envoie le code avant de l'enregistrer.

## Automatique

Deux séquences de touches et d'attentes :
- **Quand le son arrive** (après *Séquence « son présent » après*, 2 s par défaut) : par exemple *Ampli · Marche*,
  attendre 3 s, *Ampli · CD* ;
- **Après un silence** (*Séquence « silence » après*, 10 min par défaut) : *Ampli · Veille*.

Le son est « présent » au-dessus du **seuil** (−50 dBFS par défaut), réglé au-dessus du bruit de fond de la
source à l'arrêt (vumètre d'entrée de la console). Au démarrage du plugin, rien n'est envoyé : le son déjà présent
ne rallume pas un ampli déjà allumé.

Préférez les touches **Marche** et **Veille** à **Marche / veille** : celle-ci bascule, et éteindrait un ampli
déjà allumé à la main. La page le signale. **Suspendre** arrête l'automatique (bouton de la page, du plugin, ou
Home Assistant) jusqu'à **Reprendre**, même après un redémarrage.

## Home Assistant

### Par MQTT (conseillé)

1. Dans Home Assistant : module complémentaire **Mosquitto broker**, et intégration **MQTT** (découverte activée,
   comme par défaut). Créez un utilisateur pour AudioPiTx (Paramètres → Personnes → Utilisateurs, ou dans les
   options de Mosquitto).
2. Réglages du plugin : **Broker MQTT** (`homeassistant.local` ou son adresse IP), **utilisateur**, **mot de
   passe**. La page du plugin indique « connecté ».

Chaque appareil de la télécommande apparaît alors comme un appareil Home Assistant :

| Entité                     | Rôle                                                                   |
|----------------------------|------------------------------------------------------------------------|
| un **bouton** par touche   | Envoie la touche                                                       |
| **Entrée** (liste)         | Choisit l'entrée (appareils qui ont au moins deux touches d'entrée)    |
| **Marche** (interrupteur)  | Envoie Marche ou Veille (appareils qui ont les deux touches)           |
| **Son présent** (capteur)  | Son sur l'entrée d'AudioPiTx, avec les délais du plugin                |
| **Allumage automatique**   | Suspend ou reprend l'automatique                                       |

L'état de *Marche* et d'*Entrée* est **supposé** : c'est la dernière commande envoyée par AudioPiTx, pas ce que
dit l'appareil (l'infrarouge ne répond pas). Les entités suivent les changements de la page (touche ajoutée,
retirée, appareil renommé). Si AudioPiTx s'arrête, elles passent *indisponibles*.

Les **touches reçues** par le récepteur sont publiées sur `audiopitx/<id>/ir/received` (protocole, numéros,
touche reconnue) : la télécommande d'origine peut ainsi déclencher une automatisation.

Envoyer n'importe quel code, depuis une automatisation (action **MQTT : publier**) :

```yaml
action: mqtt.publish
data:
  topic: audiopitx/<id>/ir/send          # <id> : affiché sur la page du plugin
  payload: '{"device": "yamaha-ampli", "key": "power_on"}'
```

`payload` accepte aussi un libellé (`"key": "CD"`), un code (`{"code": {"p": "nec1", "d": 122, "f": 29}}`), un
code Pronto (`{"pronto": "0000 006D …"}`) et un nombre de répétitions (`"repeat": 3`).

### Sans MQTT : commande REST

```yaml
# configuration.yaml
rest_command:
  ampli_marche:
    url: "http://audiopitx.local:8943/api/send"
    method: POST
    headers:
      X-IR: "1"
    content_type: "application/json"
    payload: '{"device": "yamaha-ampli", "key": "power_on"}'
```

La page du plugin affiche cet exemple avec le nom de vos appareils et de leurs touches. Si la page web a un
[mot de passe](Sécurité), ajoutez `username` et `password` (n'importe quel nom d'utilisateur).

## API HTTP

Port 8943, même mot de passe que la page web. Les requêtes POST demandent l'en-tête `X-IR: 1` (un autre site ne
peut donc pas les envoyer depuis votre navigateur).

| Requête                 | Rôle                                                                        |
|-------------------------|-----------------------------------------------------------------------------|
| `GET /api/state`        | Appareils, séquences, son, émetteur, récepteur, derniers envois, Home Assistant |
| `GET /api/library`      | Bibliothèque de codes                                                       |
| `GET /api/export`       | Configuration (appareils, touches apprises, séquences), en fichier JSON     |
| `POST /api/send`        | `{"device": …, "key": …}`, `{"code": …}` ou `{"pronto": …}`, `"repeat"` facultatif |
| `POST /api/sequence`    | `{"which": "on"}` ou `"off"` : lance une séquence                            |
| `POST /api/auto`        | `{"active": false}` : suspend l'automatique                                 |

Les envois passent par une file (40 au plus) : une demande de plus est refusée, pas retardée indéfiniment.

## Réglages

| Réglage                              | Par défaut     | Rôle                                                    |
|--------------------------------------|----------------|---------------------------------------------------------|
| Récepteur infrarouge                 | Aucun          | Broche du récepteur (GPIO27, broche 13, conseillée)      |
| Seuil de présence du son (dBFS)      | −50            | Au-dessus du bruit de fond de la source à l'arrêt       |
| Séquence « son présent » après (s)   | 2              | Évite de réagir à un bruit bref                         |
| Séquence « silence » après (s)       | 600            | Les blancs entre deux morceaux ou deux faces ne comptent pas |
| Broker MQTT, port, utilisateur, mot de passe | –, 1883 | Home Assistant par MQTT ; adresse vide : désactivé      |
| Nom dans Home Assistant              | AudioPiTx      | Nom de l'appareil principal                             |
| Préfixe de découverte MQTT           | homeassistant  | Celui de l'intégration MQTT                             |
| Port de la page Télécommande         | 8943           |                                                         |

Boutons du plugin (onglet Plugins) : lancer chaque séquence, suspendre ou reprendre l'automatique.

Les appareils, touches apprises et séquences sont gardés sur le Pi, mais **pas** dans la sauvegarde de la page
web : **Exporter** depuis la page du plugin, **Importer** pour les remettre (autre Pi, carte SD neuve).

## Effet sur le son

La porteuse infrarouge vient du **PWM matériel** du Pi (pilote `pwm-ir-tx` du noyau) : le processeur ne fait que
programmer les fronts, sans bloquer les interruptions. Mesures :

- **Pi 3** (WM8782, 96 kHz, flux VBAN en marche) et **Pi 2** (PCM1802) : **aucun débordement** de la capture audio,
  même avec des rafales d'infrarouge de 300 ms en continu ;
- **essai d'endurance** d'une heure sur Pi 3, flux VBAN en marche : près de 2 000 envois (une touche toutes les 1 à
  2 s, touches de volume maintenues), 430 apprentissages, commandes Home Assistant, page ouverte ; broker MQTT coupé
  40 s, plugin redémarré, rafales de 80 demandes à la fois. **Aucun débordement ni paquet perdu**, plugin à 2 % d'un
  cœur en moyenne (6 % au plus), mémoire stable (30 Mo) ;
- plugin au repos : **0,5 %** d'un cœur du Pi 3 (autant que le plugin MIDI), 30 Mo de mémoire.

La page du plugin compte les **débordements audio pendant les envois** : il doit rester à 0.

L'autre pilote du noyau (`gpio-ir-tx`, qui produit la porteuse par logiciel) coupe les interruptions pendant toute
la trame : au-delà de 100 ms, la capture audio perdait des échantillons. AudioPiTx ne l'utilise que sur Pi 5, dont le
PWM (puce RP1) n'est pas celui que vise `pwm-ir-tx` ; il envoie alors les trames une par une (pas encore mesuré).

## Limites

- 20 appareils, 60 touches par appareil, 20 étapes par séquence.
- Une seule LED (ou plusieurs en série) pour tous les appareils : elle doit les voir.
- L'infrarouge ne répond pas : AudioPiTx ne sait pas si l'appareil a bien reçu la touche.

Voir aussi : [Branchement infrarouge](Branchement-infrarouge), [Alerte de signal](Plugin-Alerte-de-signal) (appeler
une adresse quand le son arrive), [Plugins](Plugins), [Dépannage](Dépannage#télécommande-infrarouge).
