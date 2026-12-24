**En bref** : [AudioPiTx Companion](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion) pilote tous vos
émetteurs depuis un téléphone Android : vumètres, écoute, enregistreur, égaliseurs au doigt, flux et plugins. Rien
à installer sur les Pi : elle utilise la même API que la page web.

## Installation

Android 8.0 ou plus récent. Télécharger l'APK de la
[dernière version](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion/releases/latest) sur le téléphone et
l'ouvrir (autoriser l'installation d'applications inconnues pour le navigateur ou le gestionnaire de fichiers).
Installation hors Play Store ; chaque version s'installe par-dessus la précédente en gardant la liste des serveurs.

Les Pi doivent avoir AudioPiTx 0.9.2 ou plus récent ; le filtre double et ses kills, le délai analogique et la sirène dub
demandent AudioPiTx 0.9.4. L'appli porte le même numéro que la release d'AudioPiTx avec laquelle elle sort.

## Ce qu'elle fait

- **Accueil** : tous les émetteurs et leur état en direct ; flux VBAN en marche ou à l'arrêt sans ouvrir le
  serveur. Recherche automatique sur le Wi-Fi du téléphone, ou ajout par adresse.
- **Direct** : vumètres et voyant **BitPerfect**, **écoute** du flux sur le téléphone (continue écran verrouillé),
  marche et arrêt de l'émetteur, **santé des flux** et qualité de la connexion du Pi (signal Wi-Fi, temps de réponse
  de la box), carte de l'**Enregistreur** si son plugin est en marche.
- **Égaliseur** : gains d'entrée et de sortie (gain général) ; égaliseur paramétrique (courbe et bandes réglables au
  doigt, kill, bypass), égaliseur 10 bandes, **filtre résonant double** (courbe commune où l'on glisse le point de chaque filtre ;
  type, pente, fréquence, résonance, gain, bypass et **KILL** de chaque filtre : appui bref = enclenché, appui long =
  tant qu'on appuie), **sirène dub** (pad à tenir, Maintenir, hauteur, niveau ; oscillateur, modulation et enveloppe
  dans « Son, modulation et enveloppe »), **délai analogique** (bande ou BBD, tap tempo, répétitions dans le temps ;
  tonalité, coupe-bas, saturation et modulation dans « Couleur des répétitions ») et écho et réverbération, chacun si
  son plugin est activé, avec ses **préréglages** et « Rec » (une ligne en haut de la carte ; plugins 1.1.0 ou plus).
  L'icône **↺** de l'en-tête remet les réglages par défaut (deux appuis), comme dans la page web.
- **Flux** : VBAN, Sendspin (appairage), DLNA (lecture, arrêt et volume des lecteurs), **Snapcast** (réglages ;
  volume, coupure et retard propre de chaque lecteur).
- **Système** : température, mémoire, carte SD, plugins (marche, actions, lien vers leur page), journal,
  redémarrage et extinction.
- **Mises à jour** (page 2.29.0 ou plus sur le Pi) : un bandeau en haut des onglets annonce une nouvelle version publiée
  ou une installation en cours ; la carte « Mises à jour » de Système montre ce qui change, installe d'un appui, suit
  l'installation et peut réinstaller la version précédente, comme la zone du même nom de la page web
  ([Installation et mise à jour](Installation-et-mise-à-jour#depuis-la-page-web)).
- **Disposition** : dans Direct et Égaliseur, appui long sur le titre d'une carte puis glisser pour la déplacer ;
  toucher le titre d'une carte de traitement la replie, comme dans la [console de la page web](Page-web#disposition-de-la-console).
  Réglage propre au téléphone.

Wi-Fi, sauvegarde et installation de plugins restent dans la page web (bouton « ouvrir dans le navigateur »).

## Bon à savoir

- Ajoutez les Pi par leur **adresse IP** ou leur **nom** (`audiopitx`, `audiopitx.local`) : la page web refuse les
  autres noms (erreur 421, voir [Sécurité](Sécurité#nom-de-la-page)).
- Page protégée par un mot de passe : saisissez-le dans la fiche du serveur.
- La liste des serveurs (mots de passe compris) ne part pas dans la sauvegarde en ligne d'Android ; elle suit
  seulement le transfert direct vers un nouveau téléphone.

Documentation complète, captures et compilation : [dépôt de l'appli](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion).
