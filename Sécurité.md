**En bref** : au premier affichage, la page propose un **mot de passe** ; acceptez-le, sauf sur un réseau où
vous avez confiance en chaque appareil. Sans lui, toute personne du réseau local peut tout régler, installer un
plugin, éteindre le Pi et lire la sauvegarde. Les mises à jour installées depuis la page sont **signées** : le Pi
refuse une archive modifiée. Le reste est protégé d'office.

## Mot de passe de la page

Depuis la page 2.33.0, il se choisit dans la page :
- **au premier affichage**, une fenêtre le propose ; *Laisser la page ouverte* enregistre ce choix, *Plus tard* le
  repropose à la prochaine ouverture de la page ;
- **ensuite**, onglet **Système**, zone **Mot de passe de la page** : choisir, changer ou retirer.

Le navigateur demande alors un identifiant (n'importe lequel) et ce mot de passe. Le même mot de passe protège les
pages des plugins (Enregistreur, Analyse audio, MIDI…). Dans l'[appli Android](Appli-Android), saisissez-le dans la
fiche du serveur.

Le Pi ne garde que son **empreinte** (PBKDF2-SHA256, sel aléatoire, 100 000 tours), dans
`/etc/default/audiopitx-web-auth`, lisible par root seul. Après **5 essais faux en une minute**, une adresse reçoit
l'erreur 429 pendant une minute (sur les pages des plugins aussi, chaque visiteur compté à part : celui qui se
trompe ne bloque pas les autres ; 30 essais par minute au plus pour toutes ces pages réunies). La page est en HTTP, sans chiffrement : le mot de passe protège des autres appareils
du réseau local, pas de quelqu'un qui écouterait un Wi-Fi ouvert.

**Mot de passe oublié** : sur le Pi (SSH ou clavier),
```bash
sudo rm /etc/default/audiopitx-web-auth
sudo systemctl restart audiopitx-web
```
La page propose alors d'en choisir un autre.

**Ancien réglage** (avant la page 2.33.0 : variable `AUDIOPITX_WEB_PASSWORD` mise par `systemctl edit`) : ce fichier
était lisible par tous sur le Pi, et `systemctl show` montrait le mot de passe à tout utilisateur, plugins compris.
La mise à jour le reprend sous forme d'empreinte et retire la variable du service ; rien à refaire.

## Nom de la page

La page (et celles des plugins) ne s'ouvre que par l'**adresse IP** du Pi, son **nom** (`audiopitx`,
`audiopitx.local`, `.lan`, `.home`…) ou `localhost` ; tout autre nom reçoit une **erreur 421**. Cela empêche un site
extérieur ouvert dans le navigateur de faire pointer son propre nom vers le Pi pour le piloter (*DNS rebinding*).

Pour un autre nom (alias DNS, proxy), sur le Pi (`sudo systemctl edit audiopitx-web`) :
```
[Service]
Environment=AUDIOPITX_WEB_HOSTS=mon-nom,autre.exemple.fr
```

## Protections en place

- **Commandes** : chaque commande de la page (requête POST) exige l'en-tête `X-AudioPiTx` ; un autre site ouvert
  dans le navigateur ne peut pas éteindre le Pi à votre insu. La page refuse aussi d'être affichée dans le cadre
  d'un autre site, et n'accepte ni script ni image venus d'ailleurs que du Pi (page 2.34.3).
- **Services sans droits** : les passerelles Sendspin et DLNA, le flux VBAN et chaque plugin tournent sous un
  utilisateur créé par systemd (`DynamicUser`), sans droits ; la passerelle Snapcast et son serveur sous l'utilisateur
  système `audiopitx-snapcast`, sans droits lui aussi (un utilisateur fixe, pour qu'Avahi annonce le serveur). Seuls
  le moteur audio (accès matériel : `/dev/mem` pour l'horloge de la PCM1802), la page web et le service Wi-Fi tournent
  en root. Le serveur Snapcast reçoit une priorité temps réel bornée (`LimitRTPRIO=10`, sous le moteur), sans autre
  droit.
- **Services en root, protégés par systemd** (page 2.33.0) : aucun ne peut charger de module du noyau, changer
  l'horloge ou le nom du Pi, lire le journal du noyau, créer d'espace de noms ni gagner de droits ; `/home` leur est
  caché. Le moteur audio voit en plus le système en lecture seule (`/usr`, `/boot`, `/etc`), n'a aucun accès au
  réseau et ne peut pas rendre de mémoire exécutable. La page et le service Wi-Fi gardent l'écriture dans `/etc` et
  `/boot` (réglages, `config.txt`, overlays chargés à chaud) et le réseau IP.
- **Fichiers de commande** des services root (égaliseur en cours, VBAN, écoute, Wi-Fi, appairage Sendspin) : dans
  `/run/audiopitx`, où seul root écrit. Les fichiers écrits par les services sans droits ne sont lus que s'ils sont
  ordinaires (ni lien, ni tube nommé).
- **Plugins** : système en lecture seule et `/home` caché, pas d'accès aux réglages ni aux autres plugins sauf ce que
  le plugin déclare ; appels système d'un service ordinaire seulement (`@system-service`), sockets IP et locales
  (Bluetooth seulement s'il le déclare), mémoire limitée à 300 Mo et processeur à 80 % d'un cœur ; détails dans
  [Plugins](Plugins#sécurité).
- **Installation d'un plugin** (page 2.34.3) : son code et ses dépendances Python ne sont jamais exécutés en root ; un
  environnement Python (`.venv`) livré dans l'archive est retiré ; ses paquets Debian s'ajoutent au système, sans
  jamais en retirer ; une adresse `http://` n'est admise que pour une machine du réseau local. Avant la page 2.34.3, une
  archive piégée pouvait exécuter son code en root ou retirer des paquets du système : mettez la page à jour avant
  d'installer un plugin venu d'ailleurs.
- **Clé USB** : montée sans programme exécutable ni droits spéciaux ; un lien posé sur la clé à la place du dossier
  `AudioPiTx` est refusé (page 2.34.3).
- **Connexions à la page** : 200 au plus en même temps ; une connexion qui n'envoie rien est fermée après 30 s
  (page 2.28.1). Requêtes mal formées et JSON piégé reçoivent une erreur sans gêner la page
  ([Essais de robustesse](Essais-de-robustesse#page-web)).
- **Sendspin** : liaison chiffrée (protocole Noise) ; *Appairage obligatoire* réserve l'entrée aux serveurs
  appairés ([Flux Sendspin](Flux-Sendspin)).

- **Rapport anonyme** (onglet Système) : construit à la demande et seulement affiché ; le Pi ne l'envoie nulle part.
  Il ne reprend qu'une liste fixe de champs (matériel, versions, flux et plugins en marche, type de réseau, santé) :
  ni nom du Pi ou des flux, ni adresse, ni réseau Wi-Fi, ni mot de passe, ni réglage d'un plugin. Un essai
  automatique le vérifie (`tools/test_rapport.py`).
- **Mises à jour** : vérifiées sur GitHub en HTTPS, une fois par jour au plus. La demande ne contient rien sur le Pi
  ni sur son réseau (seulement l'en-tête « User-Agent: AudioPiTx ») ; vérification désactivable (onglet Système).
  Depuis la page 2.33.0, chaque release porte une **archive signée** (`AudioPiTx-X.Y.Z.tar.gz` et sa signature
  `.sig`), signée hors de GitHub avec la clé d'AudioPiTx. Le Pi vérifie la signature avec la clé publique déjà
  installée (`/opt/audiopitx-web/release-signers`, empreinte
  `SHA256:hrzybS7eLbvYVMhfgZZEVic7cPh3TF68B+10WxXnXAo`) avant de lancer `install.sh`, puis que l'archive est bien celle
  de la version annoncée et pas plus ancienne que celle installée ; sinon rien n'est installé. Un compte GitHub
  piraté ne suffit donc pas à faire installer une archive modifiée. Une release sans archive signée ne s'installe
  pas depuis la page (mise à jour à la main toujours possible).
- **Requêtes trop grosses** : au-delà de 64 Ko (512 Ko pour une sauvegarde), refusées (413) et connexion fermée.

## Ports ouverts sur le réseau

Relevé sur le Pi 3 de test (`sudo ss -tulpn`, page 2.33.0) ; un flux ou un plugin arrêté n'ouvre rien.

| Port                 | Service                          | Quand                                   | Protection                                   |
|----------------------|----------------------------------|-----------------------------------------|----------------------------------------------|
| 80/TCP               | Page web et API (appli)          | toujours                                | mot de passe, nom d'hôte, `X-AudioPiTx`      |
| 22/TCP               | SSH (Raspberry Pi OS)            | si activé à l'installation du système   | compte et mot de passe (ou clé) du système   |
| 5353/UDP             | mDNS (Avahi : `audiopitx.local`) | toujours (système)                      | annonce seulement                            |
| 8928/TCP             | Flux Sendspin                    | Sendspin en marche                      | chiffré (Noise), appairage                   |
| 8930/TCP, 1900/UDP   | Flux DLNA et annonce SSDP        | DLNA en marche                          | aucune (comme tout serveur DLNA)             |
| 1704, 1705, 1780/TCP | Serveur Snapcast intégré         | Snapcast en mode « Intégré au Pi »      | son en clair ; contrôle fermable (voir plus bas) |
| port de la page      | Pages des plugins (Analyse, Enregistreur, Télécommande, MIDI…) | plugin en marche | même mot de passe que la page, nom d'hôte |
| 11988/UDP            | WLED Audio Sync                  | plugin en marche                        | envoi vers les modules ; rien n'est lu       |
| 9993/UDP             | ZeroTier                         | plugin Accès à distance en marche       | réseau privé chiffré, membres autorisés      |
| 53, 67/UDP           | DNS et DHCP du point d'accès     | point d'accès de secours ouvert         | sur 10.42.0.1 seulement, réseau protégé par mot de passe |

Le flux VBAN n'ouvre aucun port : il envoie seulement (UDP, 6980 par défaut). Les autres ports UDP éphémères vus
par `ss` sont ceux des réponses (SSDP du DLNA, envoi WLED).

## Ce qui reste ouvert

- **DLNA** : comme tout serveur DLNA, le flux (port 8930) et le serveur de médias sont accessibles sans mot de passe
  depuis le réseau local.
- **Snapcast** : le son vers les lecteurs (port 1704) est en clair ; l'API de contrôle de Snapcast (ports 1705 et
  1780) n'a pas de mot de passe : tout appareil du réseau local peut changer les volumes ou ajouter une source au
  serveur intégré. *Contrôle : réservé à cette page* la ferme au réseau ([Flux Snapcast](Flux-Snapcast#sécurité)).
- **VBAN** : le flux part en clair, en UDP, vers l'adresse réglée.
- **Plugins** : un plugin peut utiliser le réseau et lire le son. **N'installez que des plugins de confiance**.
- **Sauvegarde** : un fichier exporté avec les mots de passe les contient en clair.

AudioPiTx est prévu pour un **réseau local**. Ne rendez pas la page accessible depuis internet (redirection de port
de la box) ; pour un accès à distance, passez par un VPN, par exemple le plugin
[Accès à distance ZeroTier](Plugin-Accès-à-distance-ZeroTier) : seuls les membres autorisés de votre réseau privé joignent le Pi.

## Signaler une faille

Utilisez le [formulaire de signalement privé](https://github.com/AlexandreLuce/AudioPiTx/security/advisories/new) de GitHub,
pas une issue publique : vous et le mainteneur êtes seuls à voir le signalement. Versions corrigées, ce qui est concerné, quoi
préparer : [SECURITY.md](https://github.com/AlexandreLuce/AudioPiTx/blob/main/SECURITY.md).
