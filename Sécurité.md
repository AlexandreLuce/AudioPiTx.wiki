**En bref** : sans mot de passe, toute personne du réseau local peut tout régler sur la page, éteindre le Pi et
lire la sauvegarde complète. Sur un réseau partagé, **mettez un mot de passe**. Le reste est protégé d'office.

## Mot de passe de la page

Recommandé si le réseau n'est pas de confiance. Sur le Pi :
```bash
sudo systemctl edit audiopitx-web
#   ajouter :
#   [Service]
#   Environment=AUDIOPITX_WEB_PASSWORD=monmotdepasse
sudo systemctl restart audiopitx-web
```
Le navigateur demande alors un identifiant (n'importe lequel) et ce mot de passe. Le même mot de passe protège les
pages des plugins (Enregistreur, Analyse audio, MIDI…). Dans l'[appli Android](Appli-Android), saisissez-le dans la
fiche du serveur.

## Nom de la page

La page (et celles des plugins) ne s'ouvre que par l'**adresse IP** du Pi, son **nom** (`audiopitx`,
`audiopitx.local`, `.lan`, `.home`…) ou `localhost` ; tout autre nom reçoit une **erreur 421**. Cela empêche un site
extérieur ouvert dans le navigateur de faire pointer son propre nom vers le Pi pour le piloter (*DNS rebinding*).

Pour un autre nom (alias DNS, proxy), dans le même `systemctl edit` :
```
Environment=AUDIOPITX_WEB_HOSTS=mon-nom,autre.exemple.fr
```

## Protections en place

- **Commandes** : chaque commande de la page (requête POST) exige l'en-tête `X-AudioPiTx` ; un autre site ouvert
  dans le navigateur ne peut pas éteindre le Pi à votre insu. La page refuse aussi d'être affichée dans le cadre
  d'un autre site.
- **Services sans droits** : les passerelles Sendspin et DLNA et chaque plugin tournent sous un utilisateur créé
  par systemd (`DynamicUser`), sans droits ; la passerelle Snapcast et son serveur sous l'utilisateur système
  `audiopitx-snapcast`, sans droits lui aussi (un utilisateur fixe, pour qu'Avahi annonce le serveur). Seuls
  l'émetteur (accès matériel), la page web et le service Wi-Fi tournent en root. Le serveur Snapcast reçoit une
  priorité temps réel bornée (`LimitRTPRIO=10`, sous l'émetteur), sans autre droit.
- **Fichiers de commande** des services root (égaliseur en cours, VBAN, écoute, Wi-Fi, appairage Sendspin) : dans
  `/run/audiopitx`, où seul root écrit. Les fichiers écrits par les services sans droits ne sont lus que s'ils sont
  ordinaires (ni lien, ni tube nommé).
- **Plugins** : système en lecture seule, pas d'accès aux réglages ni aux autres plugins sauf ce que le plugin
  déclare, mémoire limitée ; détails dans [Plugins](Plugins#sécurité).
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
  L'installation d'un clic ne télécharge que l'archive de la dernière version publiée du dépôt officiel, jamais une
  adresse reçue de la page.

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

Ouvrez une [issue](https://github.com/AlexandreLuce/AudioPiTx/issues) **sans détail exploitable**, en demandant
un contact privé : les détails seront échangés hors du ticket public.
