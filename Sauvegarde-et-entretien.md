**En bref** : exportez votre configuration une fois tout réglé (un fichier JSON, restaurable sur ce Pi ou un
autre) ; éteignez le Pi depuis la page plutôt qu'en le débranchant ; la carte SD s'use très peu, sauf si vous
enregistrez beaucoup.

## Sauvegarde de la configuration

Onglet **Système**, carte **Sauvegarde de la configuration** :

- **Exporter la configuration** télécharge un fichier JSON : source audio, flux VBAN, égaliseur, Sendspin, DLNA, Snapcast,
  Wi-Fi (point d'accès de secours, pays, réseaux connus) et plugins installés (marche / arrêt, réglages). Avec
  **Inclure les mots de passe**, il contient aussi ceux du Wi-Fi et des plugins (jeton Discord…) : à garder en
  lieu sûr.
- **Choisir un fichier de sauvegarde…** en affiche le résumé (Pi d'origine, date, contenu) ; **Restaurer sur ce
  Pi** l'applique. Chaque valeur est vérifiée comme dans la page : une valeur refusée est signalée et ignorée, le
  reste est appliqué. Les plugins absents sont installés depuis le catalogue (quelques minutes pour ceux qui ont des
  dépendances Python) ; un plugin venu d'une autre source est à réinstaller à la main. Les mots de passe absents du
  fichier gardent leur valeur actuelle.

**Remplacer un Pi** : exporter sur l'ancien, [installer](Installation-et-mise-à-jour) AudioPiTx sur le nouveau,
restaurer. Ne sont pas copiés : le nom du Pi, son identité Sendspin (Music Assistant le voit comme un nouvel
appareil, à approuver), son identifiant DLNA, les réglages de ses lecteurs Snapcast (volume, retard propre : gardés par le serveur
Snapcast) et le nom de son point d'accès de secours. Les flux redémarrent pendant
la restauration (quelques secondes de coupure).

## Éteindre et redémarrer

Bouton ⏻ en haut à droite de la page (ou onglet **Système**) : **Éteindre** ou **Redémarrer**, après confirmation.
Après l'extinction, attendez que la LED verte du Pi ne clignote plus avant de couper l'alimentation. Pour le
rallumer, rebranchez l'alimentation : la page se recharge d'elle-même quand le Pi répond de nouveau.

## Carte SD : limiter l'usure

Une carte SD s'use à l'écriture. Mesuré sur un Pi 3 en marche normale (flux VBAN et DLNA, plugins en marche) :
environ **5 Mo écrits par jour**. C'est négligeable : une carte de 16 Go tiendrait des dizaines d'années à ce
rythme.

Pourquoi si peu :
- Raspberry Pi OS garde son journal en mémoire vive, monte la carte en `noatime`, et sa mémoire d'échange (zram)
  est en mémoire compressée ;
- AudioPiTx garde niveaux, états et commandes en mémoire vive (`/dev/shm`, `/run/audiopitx`) ;
- les réglages ne sont écrits que quand ils changent, l'égaliseur 2 s après le dernier changement.

Ce qui écrit beaucoup, et seulement quand on s'en sert :
- **le plugin [Enregistreur](Plugin-Enregistreur)** : environ 1,4 Go par heure en FLAC 96 kHz / 24 bits, 2 Go en
  WAV. En automatique, il efface les plus anciens fichiers pour faire de la place, ce qui use la carte en continu.
  **Enregistrez sur une clé USB** (réglage *Support des enregistrements*, voir
  [Enregistreur](Plugin-Enregistreur#sur-une-clé-usb)) : la carte n'écrit alors plus rien pour lui. Sinon, gardez le
  FLAC (par défaut) et prenez une carte d'endurance (« High Endurance ») ;
- les installations et mises à jour (AudioPiTx, plugins, système) : quelques dizaines à quelques centaines de Mo,
  de temps en temps.

**Où le voir** : l'onglet **Système** affiche les écritures sur la carte, en moyenne par jour sur les dernières
24 h (mesurée toutes les 5 min) et au total depuis le démarrage.

Pour aller plus loin :
- **Système en lecture seule** (`sudo raspi-config` → *Performance Options* → *Overlay File System*) : plus aucune
  écriture sur la carte. Mais tout changement est perdu au redémarrage : réglages, plugins installés,
  enregistrements sur la carte, appairages. À n'activer qu'une fois tout réglé ; les enregistrements sur clé USB,
  eux, sont gardés.
- **Alimentation** : une sous-tension (signalée dans l'onglet Système) ou une coupure de courant pendant une
  écriture peut abîmer la carte. Utilisez une alimentation adaptée, et éteignez le Pi depuis la page.

## Mettre à jour

Voir [Installation et mise à jour](Installation-et-mise-à-jour#mise-à-jour).
