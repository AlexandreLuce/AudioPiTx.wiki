Les termes techniques de la documentation, dans l'ordre alphabétique.

**ADC** (*analog-to-digital converter*) : convertisseur analogique-numérique. La petite carte branchée au Pi qui
transforme le son de la source en échantillons numériques.

**ALSA** : la couche audio de Linux. L'émetteur y lit la carte ADC par périodes (256 trames par défaut) ; le tampon
est une marge contre les débordements.

**BCK, LRCK, DOUT** : les trois signaux I2S. BCK (horloge bit) cadence chaque bit, LRCK (horloge trame) indique le
canal gauche ou droit, DOUT porte les données.

**Bypass** : contourner un traitement. Égaliseur en bypass : le son passe sans être modifié.

**Cloche, plateau** : formes de bande d'égaliseur. Une cloche agit autour d'une fréquence ; un plateau agit sur tout
ce qui est en dessous (graves) ou au-dessus (aigus) d'une fréquence.

**Crête, RMS** : la crête est le plus haut niveau atteint ; le RMS (valeur efficace) est le niveau moyen, plus
proche du volume perçu. Leur écart est le *facteur de crête*.

**dBFS** (décibels sous la pleine échelle) : niveau numérique. 0 dBFS est le maximum ; au-delà, le son sature
(écrêtage). −6 dBFS est un bon niveau de crête.

**Diaphonie** : part d'un canal qui se retrouve dans l'autre.

**DLNA / UPnP** : normes de partage de médias sur le réseau domestique. Un *lecteur* (*renderer*) joue ce qu'on lui
envoie ; un *serveur de médias* (DMS) propose des contenus.

**DynamicUser** : utilisateur sans droits créé par systemd pour un service, le temps qu'il tourne. Utilisé pour les
passerelles et les plugins.

**Égaliseur paramétrique, graphique** : le paramétrique a peu de bandes, chacune réglable en fréquence et en
largeur ; le graphique a des bandes fixes (une par octave pour le 10 bandes).

**fs** : fréquence d'échantillonnage (par exemple 96 kHz). « 256 fs » : 256 fois cette fréquence.

**I2S** : bus numérique qui relie la carte ADC au Pi (trois fils de signal).

**Kill** : couper complètement une bande de fréquences, comme sur une table de mixage DJ.

**Maître, esclave** : sur le bus I2S, le maître produit les horloges. Dans AudioPiTx, la carte ADC est maître, le Pi
esclave.

**mDNS** : annonce des noms et services sur le réseau local (`audiopitx.local`, découverte de Sendspin).

**Music Assistant** : serveur de musique libre, souvent utilisé avec Home Assistant, qui regroupe sources et
lecteurs de la maison et synchronise l'écoute multipièce.

**Niveau ligne** : niveau de sortie standard des appareils audio (lecteur CD, préampli). Plus fort qu'un micro ou
une cellule phono.

**Overlay** : fichier de configuration matérielle chargé au démarrage du Pi. `i2s-adc-slave` active l'entrée I2S.

**Q** (largeur) : étroitesse d'une bande d'égaliseur. Q petit : bande large ; Q grand : bande étroite.

**Quartz** : composant qui produit une horloge très stable. La WM8782 en a un ; la PCM1802 reçoit son horloge du Pi.

**Rapport signal/bruit** (SNR) : écart entre le niveau du son et le bruit de fond, en dB. Plus il est grand, mieux
c'est.

**SCKI / MCLK** : horloge système d'une carte ADC (256 fs). Le Pi la fournit à la PCM1802 sur la broche 7.

**Sendspin** : protocole natif de Music Assistant (2.11 et plus) pour échanger du son entre appareils ; AudioPiTx
s'y présente comme une entrée ligne.

**Snapcast** : logiciel libre de son multipièce synchronisé : un serveur (`snapserver`) envoie le son horodaté à
des lecteurs (`snapclient`, appli Android, Snapweb dans un navigateur) qui le jouent au même instant.

**SSDP** : protocole de découverte des appareils DLNA / UPnP (UDP 1900).

**THD** (distorsion harmonique totale) : part des harmoniques ajoutées à un sinus pur par la chaîne audio.

**VBAN** : protocole simple pour envoyer du son en paquets UDP sur le réseau, reçu par le fournisseur *VBAN
Receiver* de Music Assistant.

**Vumètre** : indicateur de niveau du son.
