**En bref** : cherchez votre symptôme dans les tableaux ci-dessous, classés par thème. Le **journal de l'émetteur**
(onglet *Système*) et celui de chaque plugin (onglet *Plugins*) disent souvent la cause. Rien ne correspond ?
[Ouvrez une issue](https://github.com/AlexandreLuce/AudioPiTx/issues/new/choose) avec le modèle de Pi, la carte ADC
et le journal.

## La carte ADC

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| Pas de carte `I2S-ADC` dans `arecord -l`         | Overlay non chargé : vérifier `/boot/firmware/config.txt` (`dtparam=i2s=on`, `dtoverlay=i2s-adc-slave`), redémarrer le Pi après l'installation |
| « Pas de signal I2S » sur la page                | Aucun échantillon depuis 1 s : carte pas en **Master**, non alimentée, BCK / LRCK mal branchés |
| `arecord` bloque, « Input/output error »         | Pas d'horloges : carte pas en **Master**, BCK / LRCK inversés, ou carte non alimentée |
| PCM1802 : « Pas de signal I2S »                  | PDW pas à 3,3 V (veille), MD0 / MD1 pas à 3,3 V (carte esclave ; plots « + » non reliés à la broche 3.3V de la carte), SCK pas sur la broche 7, ou Pi 5 ([Branchement PCM1802](Branchement-PCM1802)) |
| PCM1802 : silence ou bruit à 88,2 / 96 kHz seulement | OSR à 1 : le relier à GND                           |
| Vumètre au plancher, pas d'erreur                | DOUT mal branché (GPIO20, broche 38), ou pas de signal de la source |
| Son trop rapide, trop lent ou haché              | Carte à quartz : fréquence de la page différente de celle du cavalier |
| Bruit fort, son « numérique »                    | Format I2S / *left-justified* mal réglé sur la carte    |
| Gauche et droite inversées                       | Câble RCA croisé. Ou, avec un émetteur antérieur à 1.13 : trame I2S prise avec un échantillon de décalage par le Pi (une fois sur 27 démarrages environ) ; redémarrer l'émetteur, ou mettre AudioPiTx à jour : l'émetteur 1.13 le corrige seul (« Trame I2S décalée… corrigée » dans le journal) |

## Son et niveaux

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| Voyant de saturation en **entrée**               | Source trop forte : baisser son volume, ou le gain d'entrée s'il est au-dessus de 0 dB |
| Voyant de saturation en **sortie** seulement     | Égaliseur ou gain trop poussés : baisser le gain général |
| Son faible, bruit de fond audible                | Source trop faible : monter son volume avant d'utiliser le gain d'entrée |
| Craquements, « débordements ALSA » qui augmentent | Tampon ALSA → 4096, période → 512 (zone *Source audio*) ; utiliser l'Ethernet ; vérifier l'alimentation |
| Alimentation « sous-tension »                    | Alimentation 5 V trop faible ou câble trop fin ([Matériel](Matériel#raspberry-pi)) |
| Ronflement (50 Hz)                               | Boucle de masse entre la source et le Pi : même prise secteur pour les deux, câbles courts ; le plugin [Analyse audio](Plugin-Analyse-audio) le mesure |

## Réseau et Wi-Fi

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| Page introuvable à `http://audiopitx.local`      | Ouvrir `http://` suivi de l'adresse IP du Pi (affichée par la box) ; certains réseaux ne relaient pas les noms `.local` |
| Erreur 421 en ouvrant la page                    | Nom non reconnu : ouvrir la page par l'adresse IP ou `audiopitx.local`, ou déclarer le nom ([Sécurité](Sécurité#nom-de-la-page)) |
| « Paquets perdus, réseau lent » qui augmentent   | Réseau trop lent pour le flux VBAN (Wi-Fi chargé, Pi loin de la box) : Ethernet, ou 16 bits / 48 kHz. Les autres flux ne sont pas touchés |
| Pi 3 en Wi-Fi qui envoie et reçoit du VBAN : pertes massives, Pi très lent à joindre | Deux flux 96 kHz / 24 bits (2 × 4,6 Mbit/s) saturent sa puce Wi-Fi ([Essais de robustesse](Essais-de-robustesse#ce-quil-faut-savoir)) : Ethernet, ou 16 bits / 48 kHz |
| Pi 3, 4 ou 5 en Wi-Fi : trous dans le son        | Vérifier `iw wlan0 get power_save` : doit répondre `off` (réglé par AudioPiTx à chaque démarrage). Sinon Ethernet, ou rapprocher le Pi de la box |
| Pi injoignable après un changement de box        | Attendre le point d'accès de secours `AudioPiTx-XXXX` (2 min par défaut), s'y connecter : la page s'ouvre (`http://10.42.0.1`) ([Wi-Fi](WiFi)) |
| Téléphone : connexion au point d'accès impossible | Le point d'accès est en WPA2 seul : oublier le réseau sur le téléphone et s'y reconnecter |
| « Rechercher les réseaux » grisé sur le point d'accès | Page antérieure à la 2.34.1 : saisir le nom du réseau à la main dans **Ajouter un réseau**, puis mettre à jour ([Wi-Fi](WiFi)) |
| Point d'accès : mot de passe oublié              | Brancher le Pi en Ethernet : carte Wi-Fi de l'onglet Système (œil), ou `sudo cat /etc/default/audiopitx-wifi` |
| Carte Wi-Fi absente de l'onglet Système          | Pi sans Wi-Fi (Pi 2), ou système sans NetworkManager    |

## Flux

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| VBAN : paquets par seconde à 0                   | Émetteur arrêté, ou flux VBAN à l'arrêt : voir le journal de l'émetteur |
| VBAN : rien dans Music Assistant                 | Adresse, port ou nom du flux différents entre la page et Music Assistant ; essayer 16 bits, puis 48 kHz |
| Sendspin « En attente de MA »                    | Music Assistant antérieur à 2.11, autre sous-réseau (mDNS non relayé), port 8928 filtré |
| Sendspin « Non installé »                        | Relancer `sudo ./install.sh` avec un accès internet     |
| Entrée Sendspin absente des sources de MA        | Entrée pas encore approuvée dans Music Assistant, ou *Appairage obligatoire* sans appairage |
| DLNA : aucun lecteur trouvé                      | Lecteur éteint ou en veille profonde, autre sous-réseau, pare-feu (UDP 1900) |
| DLNA : le lecteur refuse ou s'arrête aussitôt    | Format ou taille annoncée non acceptés : essayer LPCM 16 bits, MP3, puis une autre taille ([Flux DLNA](Flux-DLNA#formats)) |
| DLNA : Lecteur Windows Media absent de la liste  | Lecteur fermé, ou *Autoriser le contrôle à distance* non coché ; réseau Windows en profil *Public* |
| DLNA : « annonces impossibles (pas de réseau, ou port 1900 occupé) » | Le Pi n'a pas encore de réseau (nouvel essai toutes les 10 s), ou un autre serveur DLNA y tourne (minidlna…) : l'arrêter |
| DLNA : FLAC, MP3, 16 bits grisés                 | ffmpeg absent : relancer `sudo ./install.sh` avec un accès internet |
| Snapcast : le lecteur ne trouve pas le Pi        | Autre sous-réseau (mDNS non relayé) : donner l'adresse du Pi au lecteur (`snapclient -h IP-du-pi`) ; pare-feu (TCP 1704) |
| Snapcast : « Serveur arrêté » (ports déjà pris ?) | Un autre snapserver tourne sur le Pi : l'arrêter (`sudo systemctl disable --now snapserver`), ou choisir *Serveur existant*, adresse `127.0.0.1` |
| Snapcast : « Serveur injoignable »               | Adresse ou port faux, source TCP pas ajoutée au serveur, ou serveur pas redémarré après l'ajout |
| Snapcast : « Format refusé »                     | La ligne ajoutée au serveur n'a pas le format envoyé (24 bits stéréo, fréquence de la source ; après un changement de fréquence, ou une ancienne ligne en 16 bits) : la recopier depuis la zone |
| Snapcast : « Flux absent du serveur »            | Nom du flux différent entre la page et la ligne du serveur |
| Snapcast : un lecteur décale par rapport aux autres | Lui donner un *retard propre* (ampli, barre de son, Bluetooth) ; en Wi-Fi, augmenter le *retard de lecture* |
| Snapcast : coupures en Wi-Fi                     | Augmenter le *retard de lecture* (2 s), ou passer au codec Opus (débit plus faible) |

## Plugins

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| « Installation impossible »                      | Message affiché : `plugin.json` invalide, archive sans `plugin.json` à la racine (ou dans un seul dossier), pas d'accès internet pour les dépendances (réessayer) |
| « Arrêté sur erreur »                            | Voir son journal (onglet Plugins) ; un plugin qui plante 5 fois en 2 min n'est plus relancé : **Redémarrer** |
| Plugin revenu à une ancienne version             | **Revenir à x** confirmé dans le catalogue (plus ancien que le plugin installé par ZIP ou par adresse), ou, avant la page 2.27.1, **Mettre à jour** qui affichait par exemple « 1.5.1 → 1.4.0 ». Réinstaller la nouvelle version de la même façon, ou mettre AudioPiTx à jour pour rafraîchir le catalogue ; les réglages sont gardés |
| Pas de son (`ap.Audio` ne reçoit rien)           | Émetteur arrêté, ou 8 plugins lisent déjà le son (maximum) |
| Mise à jour : « version 0.9.2 plus ancienne que celle installée : refusée » | Numérotation reprise à 0.9.0 après la 0.9.8 : l'installer une fois à la main ([marche à suivre](Installation-et-mise-à-jour#depuis-la-096-la-097-ou-la-098)) |
| Enregistreur : démarre seul après une mise à jour | Le réglage *Démarrage* vaut *Automatique* : l'automatique reprend au lancement du plugin ; le suspendre, ou choisir *À la demande* |
| Discord : « Jeton du bot refusé »                | Jeton recopié incomplet, ou régénéré depuis (*Reset Token*) : coller le nouveau |
| Discord : « salon introuvable »                  | Bot pas invité sur ce serveur, ou identifiant d'un autre salon (copier celui du salon **vocal**) |
| Discord : « permissions … manquantes »           | Rôle du bot sans *Se connecter* / *Parler* dans ce salon (réglages du salon → Permissions) |
| Discord : le bot est dans le salon, muet         | Son sous le seuil (*Se taire pendant les silences*), ou salon de conférence : lui donner la parole |
| MIDI : le contrôleur ne réagit pas               | Câble USB de charge seule, ou contrôleur sur un autre programme / template / canal que sa configuration d'usine : voir *Activité MIDI* sur la page du plugin, puis choisir le profil *Autre contrôleur (générique)* ou utiliser *Apprendre* |
| MIDI : un bouton rotatif saute ou part à l'envers | Encodeur relatif lu en absolu, ou codage relatif mal deviné : choisir son mode dans le tableau des correspondances (*Relatif 1 / 127*, *65 / 63* ou *1 / 65*) |

### Télécommande infrarouge

| Symptôme                                         | Cause probable et solution                              |
|--------------------------------------------------|---------------------------------------------------------|
| « Émetteur absent »                              | Plugin pas activé (onglet Plugins), ou chargement à chaud refusé : redémarrer le Pi. Une ligne `dtoverlay=pwm…` ajoutée à la main dans `config.txt` prend le même PWM : la retirer |
| La LED ne clignote pas (vue par la caméra d'un téléphone) | LED à l'envers (patte longue vers le 5 V), transistor mal orienté (BC337 : C, B, E côté plat ; PN2222A : E, B, C), LED 850 nm, fil sur une autre broche que la 32 |
| La LED clignote, l'appareil ne réagit pas        | Badge *codes à vérifier*, ou autre série de codes : apprendre la touche depuis la télécommande d'origine. Sinon LED mal pointée, trop loin (résistance de 33 Ω), ou derrière une vitre teintée |
| L'ampli s'éteint quand le son arrive             | La séquence utilise *Marche / veille* (bascule) : la remplacer par *Marche* |
| L'ampli s'éteint pendant l'écoute                | Seuil trop haut pour une source calme : le baisser (vumètre d'entrée), ou allonger *Séquence « silence » après* |
| Apprentissage : rien n'est reçu                  | Récepteur pas alimenté en 3,3 V, ou broche différente du réglage *Récepteur infrarouge* ; télécommande à 5–30 cm, appuis brefs |
| Apprentissage : « relevé brut »                  | Protocole non reconnu : le code est gardé tel quel et fonctionne. Recommencer si la touche a été maintenue longtemps |
| Home Assistant : « accès refusé »                | Utilisateur ou mot de passe MQTT : ceux d'un utilisateur Home Assistant (ou des logins de Mosquitto) |
| Home Assistant : aucune entité                   | Intégration MQTT sans découverte, ou préfixe de découverte changé : même valeur que dans le plugin |

## Diagnostic en ligne de commande

Sur le Pi, par `ssh` :
```bash
arecord -l                                   # la carte "I2S-ADC" doit apparaître
systemctl status audiopitx-engine audiopitx-vban audiopitx-web audiopitx-sendspin audiopitx-dlna audiopitx-snapcast
journalctl -u audiopitx-engine -f            # journal du moteur audio (capture, carte ADC), en direct
journalctl -u audiopitx-vban -f              # flux VBAN : destination, réseau saturé
journalctl -u audiopitx-sendspin -f          # Sendspin : connexion de MA, début et fin de flux
journalctl -g "Watchdog timeout" -b          # services figés, relancés par systemd depuis le démarrage
journalctl -u audiopitx-dlna -f              # DLNA : lecteurs trouvés, lectures, relances
journalctl -u audiopitx-snapcast -f          # Snapcast : serveur intégré, lecteurs, lecture du flux
journalctl -u audiopitx-wifi                 # point d'accès de secours
cat /dev/shm/audiopitx-level                 # niveaux et compteurs publiés par le moteur (20 fois par seconde)
cat /run/audiopitx-vban/status.json          # état du flux VBAN (paquets envoyés, refusés, perdus)
ls -l /run/audiopitx/audio                   # flux audio commun : présent tant que le moteur tourne
cat /dev/shm/audiopitx-sendspin.json         # état de la passerelle Sendspin
cat /dev/shm/audiopitx-dlna.json             # état du flux DLNA (lecteurs, auditeurs)
sudo cat /run/audiopitx-snapcast/status.json # état du flux Snapcast (serveur, lecteurs, horloge)
cat /etc/default/audiopitx-emitter           # réglages de la source et du flux VBAN
cat /etc/default/audiopitx-eq                # réglage enregistré de l'égaliseur
systemctl list-units 'audiopitx-plugin-*'    # plugins installés et leur état
journalctl -u audiopitx-plugin-recorder -f   # journal d'un plugin
vcgencmd get_throttled                       # 0x0 : aucune sous-tension
```

Enregistrer 5 s directement depuis la carte, sans AudioPiTx :
```bash
sudo systemctl stop audiopitx-engine         # le moteur audio occupe la carte
arecord -D hw:CARD=I2SADC,DEV=0 -f S32_LE -r 96000 -c 2 -d 5 test.wav
sudo systemctl start audiopitx-engine
```

Récupérer 5 s du flux DLNA :
```bash
curl -s http://localhost:8930/s/wav/none/0/test/x.wav | head -c 3000000 > dlna.wav
```

Tests de l'égaliseur (sans carte son), dans le dossier du dépôt :
```bash
gcc -O2 -o /tmp/test_dsp emitter/test_dsp.c -lasound -lm && /tmp/test_dsp
```

## Demander de l'aide

Ouvrez une [issue](https://github.com/AlexandreLuce/AudioPiTx/issues/new/choose) avec :
- le modèle de Pi, la carte ADC et la version d'AudioPiTx (pied de page de la page web) ;
- ce que vous avez fait et ce qui se passe ;
- le journal de l'émetteur (onglet *Système*) ou du service concerné.
