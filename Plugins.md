**En bref** : un plugin ajoute une fonction à AudioPiTx sans toucher au reste. Il reçoit une copie du son (après
l'égaliseur) ou les niveaux de l'émetteur, et en fait ce qu'il veut : enregistrer, mesurer, diffuser, réagir.
**Aucun plugin n'est installé d'office** : chacun s'ajoute d'un clic, onglet **Plugins** de la page web.

![Onglet Plugins : Analyse audio, Égaliseur 10 bandes, Surface de contrôle MIDI et Enregistreur installés](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-plugins.png)

## Plugins fournis

| Plugin | À quoi il sert | Page propre |
|--------|----------------|-------------|
| [Alerte de signal](Plugin-Alerte-de-signal) | Appeler une adresse web quand le son arrive et quand il s'arrête : allumer un ampli, lancer une scène Home Assistant, notification | – |
| [Enregistreur](Plugin-Enregistreur) | Enregistrer l'entrée en FLAC ou WAV, sur la carte SD ou une clé USB, à la demande ou dès que le son arrive | port 8940 |
| [Analyse audio](Plugin-Analyse-audio) | Mesurer la chaîne d'entrée : niveaux, rapport signal/bruit, spectre, ronflement, diaphonie | port 8941 |
| [Égaliseur paramétrique](Égaliseur) | L'égaliseur 4 bandes de la console (kill, bypass, trois préréglages) ; installé tout seul lors d'une mise à jour depuis une version où l'égaliseur faisait partie de la console | – |
| [Égaliseur 10 bandes](Plugin-Égaliseur-10-bandes) | Ajouter un égaliseur graphique à la console, avec trois préréglages | – |
| [Filtre résonant](Plugin-Filtre-résonant) | Ajouter à la console deux filtres résonants en série (passe-bas, passe-haut ou passe-bande, 12 ou 24 dB), chacun avec son kill, avec trois préréglages | – |
| [Sirène dub](Plugin-Sirène-dub) | Jouer une sirène dub en direct (pad tenu ou maintenu, oscillateur, modulation, glissé), mélangée avant le délai et l'écho, avec trois préréglages | – |
| [Délai analogique](Plugin-Délai-analogique) | Ajouter à la console un délai à bande ou à BBD (mélange, tap tempo, répétitions jusqu'à l'auto-oscillation), avec trois préréglages | – |
| [Écho et réverbération](Plugin-Écho-et-réverbération) | Ajouter à la console un écho (tap tempo, ping-pong) et une réverbération, avec cinq préréglages | – |
| [Surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI) | Régler les égaliseurs, les filtres (kills, balayage « DJ »), le délai, l'écho et la réverbération, jouer la sirène dub, piloter l'enregistreur avec un contrôleur MIDI USB : profils prêts pour les principales surfaces (Akai, Novation, Korg, Behringer, Arturia, Mackie Control), apprentissage pour les autres | port 8942 |
| [Télécommande infrarouge](Plugin-Télécommande-infrarouge) | Piloter l'ampli et le lecteur CD par une LED infrarouge : allumage quand le son arrive, extinction après un silence, codes de 14 marques, Home Assistant | port 8943 |
| [Discord](Plugin-Discord) | Diffuser l'entrée dans un salon vocal Discord | – |
| [WLED Audio Sync](Plugin-WLED-Audio-Sync) | Faire réagir à la musique les rubans LED pilotés par WLED, sans micro sur les modules | – |
| [Émetteur Bluetooth](Plugin-Émetteur-Bluetooth) | Envoyer l'entrée vers une enceinte, un casque ou un PC Bluetooth (aptX HD, aptX, SBC) ; expérimental | – |
| [Accès à distance ZeroTier](Plugin-Accès-à-distance-ZeroTier) | Joindre la page web, l'appli Android et SSH hors de la maison par un réseau privé ZeroTier, sans ouvrir de port sur la box | – |

## Ajouter et gérer

- **Ajouter** : un plugin du catalogue (un clic), une **archive ZIP** envoyée depuis le navigateur, ou une
  **adresse** (archive `.zip`, ou dépôt GitHub `https://github.com/compte/plugin`). Les paquets système qu'il
  demande (par exemple `flac` ou `python3-numpy`) sont installés avec lui.
- **Mettre à jour** : une nouvelle version d'un plugin déjà installé le met à jour en gardant ses réglages ; le
  catalogue propose **Mettre à jour (installée → catalogue)** quand il a une version plus récente. Un plugin
  installé par archive ZIP ou par adresse peut être plus récent que le catalogue : la page l'indique (« Installé :
  1.5.1 (catalogue 1.4.0 plus ancien) ») et ne propose qu'un bouton discret **Revenir à 1.4.0**, qui demande
  confirmation (les réglages que l'ancienne version ne connaît pas sont perdus). Sans cette confirmation, le Pi
  refuse le retour en arrière, y compris par l'API (une page restée ouverte sur une ancienne version, un script :
  voir [Fonctionnement interne](Fonctionnement-interne)). Mettre AudioPiTx à jour
  ([Installation et mise à jour](Installation-et-mise-à-jour)) rafraîchit le catalogue.
- **Activer / désactiver** : un plugin activé démarre aussi avec le Pi.
- **Régler** : formulaire généré d'après le plugin ; **Appliquer** redémarre le plugin.
- **Boutons d'action**, **état** en direct, **journal**, lien vers **sa page** s'il en a une, **Redémarrer**.
- **Désinstaller** : réglages et données effacés (enregistrements compris).

Les plugins installés et leurs réglages sont compris dans la
[sauvegarde de la configuration](Sauvegarde-et-entretien#sauvegarde-de-la-configuration).

## Sécurité

Chaque plugin tourne dans son propre service (`audiopitx-plugin-ID`), sous un **utilisateur sans droits créé par
systemd** :
- système en lecture seule, son propre code compris ; données dans son seul dossier ;
- pas d'accès aux réglages d'AudioPiTx ni aux autres plugins, sauf ce que son champ `api` déclare (affiché dans le
  catalogue) ;
- pas d'accès aux périphériques, sauf groupes demandés (`audio`, `gpio`, `i2c`…) ;
- matériel du connecteur GPIO (émetteur infrarouge…) mis en service par la page web, sur des broches qu'elle
  choisit, jamais par le plugin (affiché « Utilise le GPIO ») ;
- pas d'accès à la clé USB, sauf champ `storage` (son dossier `AudioPiTx` seulement, affiché « Écrit sur la clé
  USB ») ;
- réseau privé ZeroTier (`hardware` zerotier, affiché « Installe ZeroTier ») : dépôt officiel et démon gérés par la
  page ; le plugin ne reçoit que le jeton de l'API locale du démon. Un tel plugin peut rendre le Pi joignable
  depuis le réseau ZeroTier de son choix : comme pour tout plugin, n'installez que ceux de confiance ;
- mémoire limitée à 300 Mo, processeur à 80 % d'un cœur, priorité plus basse que le moteur et les flux, processus
  des autres services invisibles, `/home` caché ;
- appels système d'un service ordinaire seulement (`SystemCallFilter=@system-service` : un appel hors liste échoue
  sans tuer le plugin), sockets IP, locales et netlink, Bluetooth seulement pour un plugin qui le déclare ;
- environnement Python créé et dépendances installées sous l'utilisateur `nobody`, jamais en root ;
- paquets Debian ajoutés seulement, sans jamais en retirer du système.

Un plugin peut tout de même utiliser le réseau et lire le son : **n'installez que des plugins de confiance** (une
adresse `http://` n'est admise que pour une machine du réseau local), et protégez la page par un [mot de passe](Sécurité) si le réseau est
partagé : il protège aussi les pages des plugins.

## Limites

- 8 plugins au plus peuvent recevoir le son en même temps.
- Un plugin qui plante 5 fois en 2 minutes n'est plus relancé : bouton **Redémarrer** après correction.

Écrire le vôtre : [Écrire un plugin](Écrire-un-plugin). Problèmes : [Dépannage](Dépannage#plugins).
