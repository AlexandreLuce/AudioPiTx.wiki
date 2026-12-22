**En bref** : Sendspin est le protocole natif de Music Assistant (2.11 ou plus récent). Le Pi y apparaît comme une
**entrée ligne** (*Live Input*), sans fournisseur à ajouter, par une liaison chiffrée. Désactivé par défaut.

## Mise en service

1. Page web, onglet **Flux & réglages**, zone **Flux Sendspin** (violet) : choisir le nom affiché dans Music
   Assistant (par défaut `AudioPiTx`), puis basculer l'interrupteur **Activé** de l'en-tête de la zone (appliqué
   aussitôt ; les autres champs se valident par **Appliquer**).
2. Le Pi s'annonce sur le réseau (mDNS `_sendspin._tcp`, port 8928) ; Music Assistant s'y connecte de lui-même en
   quelques secondes. La zone affiche *Connecté, au repos*.
3. Dans Music Assistant, **approuver l'entrée** de l'appareil, puis la choisir comme source d'un lecteur ou d'un
   groupe. La zone affiche alors *Flux en cours*.

## Réglages

- **Accès** : *Sans appairage* (par défaut) suffit sur un réseau domestique ; *Appairage obligatoire* réserve
  l'entrée aux serveurs appairés. Pour appairer : **Appairer avec Music Assistant** (ouvre l'appairage 5 minutes),
  lancer l'appairage depuis Music Assistant, puis saisir le code affiché par la page. La liaison est chiffrée dans
  tous les cas (protocole Noise).
- **Seuil de présence du signal** : au-dessus (crête de sortie) pendant 0,5 s, l'entrée est signalée « présente » ;
  en dessous pendant 5 s, « absente ». Music Assistant peut s'en servir pour démarrer et arrêter la lecture
  automatiquement.

## Format et débit

PCM 24 bits stéréo à la fréquence de la **Source audio** (par exemple 96 kHz), au bit près, après égaliseur et
gains (flux audio commun du moteur ; la résolution et les canaux de VBAN ne concernent que VBAN). Environ 4,6 Mbit/s en 96 kHz / 24 bits, **seulement pendant l'écoute**.

## Bon à savoir

- Le [flux VBAN](Flux-VBAN) continue en parallèle : on peut utiliser l'un, l'autre ou les deux.
- La passerelle tourne sous un utilisateur sans droits ; son identité et ses appairages sont dans
  `/var/lib/audiopitx-sendspin` (conservés aux mises à jour, pas copiés par la sauvegarde de la configuration).
- Music Assistant doit être sur le **même sous-réseau** que le Pi (l'annonce mDNS ne traverse pas les routeurs).

Problèmes : [Dépannage](Dépannage#flux).
