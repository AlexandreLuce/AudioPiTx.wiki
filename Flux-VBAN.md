**En bref** : VBAN envoie le son en paquets UDP vers une adresse du réseau. Dans Music Assistant, le fournisseur
**VBAN Receiver** le reçoit et en fait une source lisible sur tous ses lecteurs. Actif par défaut.

## Côté AudioPiTx

Onglet **Flux & réglages**, zone **Flux VBAN** (turquoise) :
- **Marche / Arrêt** de l'envoi, immédiat et sans redémarrer l'émetteur : l'écoute, Sendspin, DLNA et les plugins
  continuent ;
- **adresse de Music Assistant** (l'adresse IP de la machine qui fait tourner Music Assistant) ;
- **port** : `6980` ;
- **nom du flux** : `Stream1` (à reprendre à l'identique dans Music Assistant) ;
- en direct : paquets par seconde, débit et incidents.

**Appliquer** l'adresse, le port ou le nom redémarre l'émetteur (une à deux secondes de coupure sur tous les flux).
L'interrupteur Marche / Arrêt, lui, ne coupe rien d'autre.

## Côté Music Assistant

*Paramètres → Fournisseurs → Ajouter → **VBAN Receiver*** (fournisseur de type source) :
- Port : `6980`
- Nom du flux : `Stream1`
- Adresse de l'émetteur : l'adresse IP du Raspberry Pi

Le flux apparaît comme une source lisible sur n'importe quel lecteur de Music Assistant. Si le fournisseur
n'apparaît pas, mettez Music Assistant à jour.

## Format et débit

Le format est celui de la **Source audio** (par exemple 96 kHz, 24 bits, stéréo), envoyé sans conversion, après
l'égaliseur et les gains. Commencez en **16 bits** ; passez en 24 bits si Music Assistant l'accepte. Si rien n'est
lu en 96 kHz, essayez 48 kHz (cavalier de la carte à quartz et page web ; page web seule avec la PCM1802) pour
isoler le problème.

Débit, en-têtes compris : environ 4,8 Mbit/s en 96 kHz / 24 bits stéréo, 3,2 Mbit/s en 96 kHz / 16 bits. Le flux part en continu, même
pendant les silences. Paquets attendus (onglet *Statut*) : ≈ 401,7 par seconde à 96 kHz en 24 bits, 375 en
16 bits.

## Réseau lent

L'envoi ne bloque jamais l'émetteur : si le réseau est saturé (Wi-Fi lent), le paquet est abandonné et compté dans
« paquets perdus ». La capture, l'écoute, Sendspin, DLNA et les plugins ne sont pas touchés. Si ce compteur
augmente : Ethernet, ou 16 bits / 48 kHz.

## VBAN ou Sendspin ?

Avec Music Assistant 2.11 ou plus, [Sendspin](Flux-Sendspin) est plus simple (rien à ajouter dans Music Assistant,
liaison chiffrée, détection de présence du signal). Les deux peuvent tourner ensemble.

Problèmes : [Dépannage](Dépannage#flux).
