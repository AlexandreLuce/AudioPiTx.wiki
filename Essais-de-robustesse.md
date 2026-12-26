**En bref** : ce que les deux Pi de test encaissent sans que le son s'arrête, et comment ils s'en remettent. Ils ont
été soumis à des services tués, à une page web bombardée de requêtes normales, mal formées ou muettes, à un
processeur, une mémoire et une carte SD saturés, à des coupures du réseau, à un redémarrage et à **8 h d'endurance**.
En 8 h, aucun des deux Pi n'a eu de débordement de la capture ni de trou dans le son, et aucun service n'a redémarré.
La mémoire des services n'a pas bougé (moins de 0,05 Mo/h). Un service tué revient seul en 3 à 5 s. Le son revient
3,4 s après la mort du moteur audio, sans autre effet.

Les essais ont trouvé un défaut, corrigé par la **page 2.28.1** : 250 connexions qui n'envoient rien bloquaient la
page web jusqu'à son redémarrage. Ils ont aussi relevé trois limites à connaître (voir [Ce qu'il faut
savoir](#ce-quil-faut-savoir)).

## Conditions

| Élément        | Pi 2                                                         | Pi 3                                                    |
|----------------|--------------------------------------------------------------|---------------------------------------------------------|
| Carte          | Raspberry Pi 2 modèle B 1.1 (armv7l), PCM1802                | Raspberry Pi 3 modèle B 1.2 (aarch64), WM8782           |
| Réseau         | Ethernet                                                     | Wi-Fi seul                                              |
| Logiciels      | moteur audio 2.4.1, page 2.27.1 puis 2.28.1                  | moteur audio 2.4.1, page 2.28.1                         |
| En marche      | moteur audio, page web, Wi-Fi                                | moteur audio, page web, Wi-Fi, VBAN, DLNA, plugins Émetteur Bluetooth, Écho, Filtre résonant, MIDI, WLED Audio Sync |
| Format         | 96 kHz / 24 bits, stéréo                                     | 96 kHz / 24 bits, stéréo                                |

Pendant chaque essai, une **veille** lit le flux audio commun comme le ferait un plugin. Elle note chaque trou dans le
son (plus de 0,25 s sans bloc, ou une discontinuité de la capture) et compte les débordements de la capture (*xrun*)
du moteur audio. Aucun essai ne coupe le courant brutalement. Les réglages sont comparés avant et après chaque essai :
ils n'ont jamais changé.

Outil : [`tools/robustesse/robustesse.py`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/tools/robustesse/robustesse.py)
(Python 3 seul, à lancer en root sur le Pi ; le redémarrage se lance depuis un autre ordinateur) :

```
sudo python3 robustesse.py -o resultats.json services rafale charge malforme inactives
sudo systemd-run --unit=endurance --working-directory=$PWD python3 robustesse.py -o endurance.json endurance
python3 robustesse.py --pi 192.168.1.40 redemarrage
```

## Services tués

Chaque service en marche est tué brutalement (`kill -9`), un par un. La *reprise* va du kill au service de nouveau
actif.

| Service tué                       | Pi 2                                   | Pi 3                                   |
|-----------------------------------|----------------------------------------|----------------------------------------|
| Moteur audio                      | reprise 3,15 s, son de retour en 3,34 s | reprise 3,10 s, son de retour en 3,43 s |
| Page web                          | reprise 3,19 s, page de retour en 4,62 s | reprise 3,15 s, page de retour en 4,49 s |
| Wi-Fi                             | reprise 5,24 s                         | reprise 5,09 s                         |
| DLNA                              | —                                      | reprise 5,13 s                         |
| Chacun des 5 plugins              | —                                      | reprise 5,07 à 5,12 s                  |

Seule la mort du moteur coupe le son. Aucun autre service n'a redémarré par contrecoup, ni ne s'est arrêté.

**En rafale** : le service est tué de nouveau dès qu'il revient.

| Service                     | Pi 2                                        | Pi 3                                          |
|-----------------------------|---------------------------------------------|-----------------------------------------------|
| Moteur audio, 8 fois        | chaque reprise en 3,13 à 3,26 s, reste en marche | chaque reprise en 3,05 à 3,11 s, reste en marche |
| Page web, 8 fois            | chaque reprise en 3,13 à 3,24 s, reste en marche | chaque reprise en 3,08 à 3,13 s, reste en marche |
| Plugin MIDI, 6 fois         | —                                           | 5 reprises en 5,1 s, puis **arrêté sur erreur** |

Le moteur et la page sont relancés sans limite. Un plugin qui plante 5 fois en 2 minutes n'est plus relancé : c'est
voulu, pour qu'un plugin défectueux ne tourne pas en boucle. Il reste arrêté jusqu'à **Redémarrer** dans l'onglet
Plugins ([Dépannage](Dépannage#plugins)).

## Page web

| Essai                                                    | Pi 2 (page 2.28.1)                  | Pi 3 (page 2.28.1)                  |
|----------------------------------------------------------|-------------------------------------|-------------------------------------|
| **Charge** 60 s : 16 clients, 4 indicateurs en direct, 2 écoutes du flux | 3 275 requêtes (55 par seconde), 0 erreur | 3 913 requêtes (65 par seconde), 0 erreur |
| Temps de réponse : médian / 95 % / pire                  | 182 / 741 ms / 2,5 s                | 310 / 526 ms / 1,5 s                |
| Processeur pendant la charge (page / moteur, en % d'un cœur) | 140 % / 12,5 %                  | 138 % / 8,1 %                       |
| Son pendant la charge                                    | aucun trou                          | aucun trou                          |
| **250 connexions muettes**                               | 200 servies, les autres refusées ; page de nouveau disponible au bout de 40 s ; plus aucune ouverte après 60 s | idem |
| **10 écoutes qui ne lisent pas**                         | page disponible (45 ms)              | page disponible (23 ms)             |

Avec la page 2.27.1, les 250 connexions muettes bloquaient la page sur le Pi 2 : 247 fils d'exécution, plus de
réponse, et 242 connexions encore ouvertes une minute plus tard. Depuis la **page 2.28.1**, la page ferme une
connexion qui n'a rien envoyé en 30 s. Elle sert au plus 200 connexions à la fois et refuse les suivantes. Le son
n'a jamais été touché, même avec la page bloquée.

**Requêtes mal formées ou hostiles** (31 cas, identiques sur les deux Pi). Aucune n'a fait planter la page ni changé
un réglage, et aucune n'a reçu d'erreur interne (500) :

| Requête                                                         | Réponse                                     |
|-----------------------------------------------------------------|---------------------------------------------|
| octets au hasard, ligne de requête absurde, HTTP/0.9            | page d'erreur, sans ligne d'état            |
| méthodes PUT, DELETE, OPTIONS                                   | 501                                         |
| adresse de 70 Ko ; 150 en-têtes ou en-tête de 70 Ko             | 414 ; 431                                   |
| remontée de dossier (`../`), encodée ou dans un plugin ; UTF-8 invalide | 404                                  |
| nom d'hôte étranger                                             | 421                                         |
| commande sans l'en-tête `X-AudioPiTx`                           | 403                                         |
| JSON invalide, pas un objet, imbriqué 30 000 fois ; valeur refusée (port 99 999, retour à la ligne) ; action inconnue | 400 |
| `Content-Length` négatif ; non numérique                        | 404 ; 400                                   |
| plugin en ZIP abîmé                                             | 202, puis installation refusée (« archive ZIP illisible ») |
| plugin en ZIP annoncé de 2 Go                                   | 413                                         |
| corps plus court qu'annoncé                                     | connexion fermée par la page après 30 s     |
| 300 adresses GET au hasard (7 vers l'écoute `/api/level` sautées) | 213 × 404, 80 × 200                       |

Pour le JSON imbriqué 30 000 fois, les fils d'exécution de la page 2.28.1 ont une pile de 4 Mo. Pendant la mise au
point, une pile de 512 Ko (Pi 2) ou de 1 Mo (Pi 3) faisait planter la page sur ce JSON.

## Système saturé

| Essai                                                    | Pi 2                                   | Pi 3                                   |
|----------------------------------------------------------|----------------------------------------|----------------------------------------|
| **Processeur** : 4 cœurs à 100 % pendant 90 s            | 0 xrun, aucun trou ; page en 51 ms (médiane), 221 ms (95 %) | 0 xrun, aucun trou ; page en 28 ms, 75 ms |
| **Mémoire** : toute la mémoire libre prise sauf 100 Mo, 60 s | 588 Mo pris, 81 Mo disponibles au plus bas, aucun service tué par le noyau, 0 xrun | 359 Mo pris, 84 Mo disponibles au plus bas, aucun service tué, 0 xrun |
| **Carte SD** : 256 Mo écrits (avec `fsync`) puis relus   | 49,7 s, page en 794 ms au pire, aucun trou | 61 s, page en 459 ms au pire, aucun trou |

Le moteur audio tourne en priorité temps réel : le processeur et la carte SD saturés ne le gênent pas.

**Repris le 2026-12-24 sur le Pi 2** (moteur 2.7.2 : réglages relus toutes les 5 ms, mémoire verrouillée ; page
2.32.1 ; carte PCM1802 en direct sur un lecteur CD) : services tués, rafales, charge de la page, requêtes mal
formées, connexions muettes, processeur, mémoire et carte SD. **Aucun débordement de la capture, aucune trame
perdue** ; seul trou : la mort du moteur lui-même (son de retour en 3,4 s, reprise en 3,15 s à chacune des 8 morts
de la rafale). Processeur à 100 % : page en 32 ms (médiane), 89 ms (95 %) ; mémoire : 650 Mo pris, 97 Mo
disponibles au plus bas, aucun service tué ; carte SD : 256 Mo écrits et relus en 35 s, page en 572 ms au pire.
Un débordement isolé avait été vu une fois en décodant un FLAC de 1 Go sur la carte SD (moteur 2.7.1) ; il ne s'est
pas reproduit, ni sur le Pi 2 ni sur le Pi 3 (1,5 Go écrits et relus) : le verrouillage de la mémoire du moteur est
une précaution.

## Réseau

| Essai                                       | Pi 2 (Ethernet)                          | Pi 3 (Wi-Fi)                             |
|---------------------------------------------|------------------------------------------|------------------------------------------|
| Câble « débranché » ou Wi-Fi coupé 30 s     | réseau de retour 2,1 s après, aucun service redémarré | réseau de retour 1,8 s après, aucun service redémarré |
| Wi-Fi coupé sans le rétablir                | —                                        | le Pi a rejoint seul son réseau connu en **102 s**, avant le délai de 2 min du point d'accès de secours |
| Box disparue                                | —                                        | point d'accès de secours ouvert en **126 à 135 s**, retour seul au réseau à l'essai suivant (voir ci-dessous) |

Le son n'est jamais coupé : la capture ne dépend pas du réseau. Seuls les flux réseau attendent son retour. Sur le
Pi 3, la carte Wi-Fi de la page a affiché « hors ligne » quelques secondes de plus que la coupure réelle.

### Point d'accès de secours

Le 23 décembre 2026 sur le Pi 3, en trois passes. Pour simuler une box disparue sans effacer le réseau connu, le
profil Wi-Fi du Pi a été lié à l'adresse d'une borne qui n'existe pas (BSSID factice). Ce changement est resté en
mémoire, rien n'a été écrit sur la carte (essai `point-acces` de l'outil). Délai du secours : 2 min, le réglage par
défaut. Le tableau donne la dernière passe, faite avec l'outil corrigé. La première a donné les mêmes temps à 7 s
près. La deuxième n'a servi que pour l'ouverture, en 2 min 7 s : l'outil y remettait la box trop tôt.

| Étape                                                          | Après la disparition de la box | Résultat                                  |
|----------------------------------------------------------------|--------------------------------|-------------------------------------------|
| Réseau perdu, noté par le service Wi-Fi                        | 3 s (1ʳᵉ passe : 9 s)          | « Plus de réseau »                        |
| **Point d'accès ouvert**                                       | **2 min 8 s** (1ʳᵉ passe : 2 min 15 s) | `AudioPiTx-0BEB`, canal 1, adresse `10.42.0.1`, vu depuis un PC à 85 % de signal |
| Ce qu'il offre                                                 |                                | page à `http://10.42.0.1` (200) ; tout nom renvoyé vers `10.42.0.1` par son DNS ; test de connexion des téléphones (`/generate_204`) redirigé vers la page : **portail captif** |
| 1ᵉʳ essai des réseaux connus, box toujours absente             | 7 min 19 s (5 min 11 s après l'ouverture) | point d'accès fermé **34 s**, « Aucun réseau connu ne répond », rouvert |
| Box « revenue » (BSSID remis)                                  | 7 min 55 s                     | —                                         |
| **2ᵉ essai : retour seul au réseau**                           | **13 min 15 s** (5 min 11 s après la réouverture, 5 min 19 s après le retour de la box) | point d'accès fermé, connecté à `Home_Wifi` **11 s** après |

Le son n'a pas eu un seul trou pendant les trois passes, sans aucun débordement de la capture. Aucun service n'a
redémarré, les réglages et le profil du réseau connu enregistré sur la carte sont inchangés. Seuls la page et les flux
réseau n'étaient plus joignables depuis le réseau de la maison, comme prévu : le Pi 3 n'a que le Wi-Fi.

À retenir : le point d'accès s'ouvre à peu près 2 min après la perte du réseau, comme réglé. Il se ferme 10 à 35 s
toutes les 5 min environ pour retenter les réseaux connus. Après le retour de la box, le Pi peut donc mettre jusqu'à
5 min et demie à la rejoindre ; **Retenter les réseaux connus**, depuis la page du point d'accès, le fait tout de
suite ([Wi-Fi](WiFi#retour-automatique)).

## Redémarrage

Redémarrage propre, demandé par la page (onglet Système), mesuré depuis un autre ordinateur.

| Mesure                       | Pi 2     | Pi 3     |
|------------------------------|----------|----------|
| Page coupée après            | 1,7 s    | 1,5 s    |
| Page de retour après         | 53,7 s   | 45,1 s   |
| Son de retour après          | 54,8 s   | 46,2 s   |
| Réglages                     | inchangés | inchangés, plugins tous revenus |

## Endurance (8 h)

Le 23 décembre 2026, de 6 h 30 à 14 h 30, page ouverte et relevée chaque minute. Le Pi 3 envoyait en plus son flux
VBAN (96 kHz / 24 bits, environ 400 paquets par seconde) au Pi 2, qui le comptait.

| Mesure                                  | Pi 2                            | Pi 3                            |
|-----------------------------------------|---------------------------------|---------------------------------|
| Relevés                                 | 475                             | 472                             |
| Débordements de la capture (xrun)       | **0**                           | **0**                           |
| Trous dans le son                       | **0**                           | **0**                           |
| Services redémarrés ou arrêtés          | aucun                           | aucun                           |
| Température maximale                    | 35,8 °C                         | 51,5 °C                         |
| Sous-tension ou bridage (`throttled`)   | jamais                          | jamais                          |
| Mémoire des services, début → fin       | moteur 4,5 → 4,5 Mo ; page 21,4 → 21,6 Mo ; Wi-Fi 14,6 → 14,6 Mo | moteur 4,8 → 4,8 Mo ; page 28,4 → 29,0 Mo ; DLNA 32,3 → 32,5 Mo ; plugins inchangés (20,5 à 39,8 Mo) |
| Pente de la mémoire (seconde moitié)    | 0,04 Mo/h au plus               | 0,02 Mo/h au plus               |
| Mémoire disponible, début → fin         | 777 → 770 Mo                    | 618 → 595 Mo                    |
| Processeur moyen (% d'un cœur)          | moteur 10,8 %, page 7,1 %       | moteur 6,4 %, page 5,9 %, WLED 9,1 %, VBAN 3,0 %, Wi-Fi 2,9 %, Bluetooth 1,9 %, DLNA 1,3 % |
| Page : médiane, pire ; erreurs          | 35 ms, 272 ms ; 0               | 25 ms, 148 ms ; 0               |

Sur le Pi 3, la mémoire disponible a perdu 20 Mo dans la dernière heure et demie. Celle des services AudioPiTx est
restée stable : la baisse vient d'autres programmes du Pi.

**Flux VBAN reçu par le Pi 2** (Pi 3 en Wi-Fi → box → Pi 2 en Ethernet) :

| Période              | Paquets reçus | Perdus  | Taux    |
|----------------------|---------------|---------|---------|
| 6 h 30 – 7 h 30      | 1 414 813     | 25 402  | 1,76 %  |
| chaque heure suivante | 1,44 à 1,46 million | 303 à 479 | 0,02 à 0,03 % |
| **8 h**              | **11 557 845** | **28 006** | **0,24 %** |

Aucune coupure du flux (silence) en 8 h. Les pertes de la première heure, presque toutes dans le premier quart
d'heure, sont la fin d'un réseau Wi-Fi saturé par un premier essai (voir ci-dessous). Ensuite, le trajet perd 5 à 8
paquets par minute sur 24 000, soit 2,5 ms de son chacun ; 1 630 paquets sont arrivés dans le désordre en 8 h.

## Services figés, mises à jour ratées, clé USB

Essais de la 0.9.1 du 26 décembre 2026, sur le Pi 3 (carte WM8782, tous les flux en marche).

**Services gelés** (`SIGSTOP`, le service existe encore mais ne fait plus rien) : le chien de garde de systemd les relance
tous, et la carte *Santé* signale un flux figé au bout de 15 s.

| Service gelé               | Relancé après |
|----------------------------|---------------|
| Moteur audio               | 26 s          |
| Snapcast, DLNA, Sendspin   | 58, 60, 65 s   |
| VBAN                       | 95 s          |
| Page web                   | 117 s         |
| Wi-Fi                      | 186 s         |

**Mises à jour cassées exprès** (archives d'essai servies par le Pi lui-même, signées par une clé d'essai) : à chaque fois,
la version d'avant est revenue seule, avec des réglages, un moteur et des services identiques, et la page dit la cause.

| Défaut de la version        | Ce que dit la page                      | Retour terminé en |
|-----------------------------|-----------------------------------------|-------------------|
| Compilation impossible      | « install.sh a échoué »                 | 83 s              |
| Page web qui plante         | « la page web ne répond pas »           | 287 s             |
| Moteur lancé, mais muet     | « le moteur audio ne livre plus de son »| 283 s             |

**Clé USB** simulée par le noyau (USB/IP), en FAT32, exFAT et ext4 : montée en 4 à 5 s, enregistrements FLAC intègres,
éjection et nouveau montage, page web redémarrée clé en place. Clé arrachée pendant un enregistrement (FAT32, ext4) : vue en
1 s, le plugin le dit et reprend au retour de la clé ; **le fichier en cours est perdu ou vide** s'il venait de commencer.
Toujours éjecter la clé avant de la retirer.

## Ce qu'il faut savoir

- **Un Pi 3 en Wi-Fi ne peut pas envoyer et recevoir du VBAN 96 kHz / 24 bits en même temps.** Le premier essai
  d'endurance envoyait un flux du Pi 2 vers le Pi 3 et un autre du Pi 3 vers le Pi 2, soit 2 × 4,6 Mbit/s par la puce
  Wi-Fi du Pi 3. Environ 80 % des paquets ont été perdus, le ping est monté à 257 ms et les sessions SSH ont été
  coupées. Avec un seul flux sortant, le ping redescend à 10 ms. Pour plusieurs flux, mettre le Pi en Ethernet ou
  baisser le format (48 kHz / 16 bits : 1,5 Mbit/s).
- **Un plugin qui plante 5 fois en 2 minutes reste arrêté** : **Redémarrer** dans l'onglet Plugins. Le moteur audio
  et la page web, eux, sont toujours relancés.
- **Wi-Fi perdu** : le Pi retente son réseau connu de lui-même. Ici, il l'a retrouvé en 102 s, avant l'ouverture du
  point d'accès de secours. Si la box a vraiment disparu, le point d'accès s'ouvre au bout de 2 min (portail captif
  vérifié). Au retour de la box, le Pi la rejoint seul en 5 min et demie au plus
  ([Wi-Fi](WiFi#point-daccès-de-secours)).
- **Page web** : 200 connexions au plus en même temps, et une connexion muette est fermée après 30 s (page 2.28.1).
  Un navigateur normal en ouvre moins de 10.
