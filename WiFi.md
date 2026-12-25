**En bref** : sur un Pi avec Wi-Fi (Pi 3, 4, 5, Zero 2 W), les réseaux se gèrent depuis la page (onglet
**Système**, carte **Wi-Fi**). Si le Pi perd tout réseau, il ouvre son propre **point d'accès de secours**
`AudioPiTx-XXXX` pour qu'on puisse reprendre la main.

## Couper le Wi-Fi

L'interrupteur **Marche** de l'en-tête de la carte **Wi-Fi** coupe ou rallume la radio Wi-Fi du Pi :
- Pi **branché en Ethernet** : coupé jusqu'à ce qu'on le rallume, même après un redémarrage (confirmation
  demandée) ;
- **Wi-Fi seule connexion** du Pi : couper pour de bon rendrait la page injoignable ; le Pi ne le coupe que **pour un
  temps** (1 à 60 minutes, demandé à l'appui), puis le rallume seul. La carte montre le temps restant.
- Wi-Fi coupé exprès, le **point d'accès de secours** ne s'ouvre pas.

Essayé sur un Pi 3 (2026-12-24) : coupure pour 1 minute, radio rallumée et réseau retrouvé 70 s après l'appui ;
coupure pour de bon (Ethernet branché) et rallumage : réseau retrouvé en 5 s.

## Gérer les réseaux

La carte **Wi-Fi** montre le réseau utilisé (signal, canal, adresse) et les **réseaux connus** : **Se connecter**,
**Oublier**.
- **Rechercher les réseaux** liste ceux à portée ; un clic en choisit un. La recherche marche aussi pendant que le
  point d'accès de secours est ouvert (page 2.34.1).
- **Ajouter un réseau** : nom, mot de passe (vide pour un réseau ouvert), réseau masqué.
  - **Enregistrer** le garde pour plus tard : le Pi s'y connectera seul quand il sera à portée ;
  - **Enregistrer et se connecter** y passe tout de suite. S'il n'y arrive pas (mot de passe refusé), le Pi revient
    au réseau précédent, ou rouvre son point d'accès s'il était ouvert.
- **Plusieurs réseaux** peuvent être gardés (maison, atelier, partage de connexion d'un téléphone…), sans limite de
  nombre (essayé avec 13) : le Pi rejoint seul un réseau connu à portée. Depuis le point d'accès de secours, il les
  essaie du signal le plus fort au plus faible, les réseaux masqués en dernier.
- Une seule connexion à la fois : une seconde demande est refusée tant que la première n'est pas finie.

Changer de réseau change l'adresse du Pi : la page est alors à sa nouvelle adresse, ou à `http://audiopitx.local`.

**Pays** : le Wi-Fi n'émet que si le pays est réglé (réglementation radio). Raspberry Pi Imager le règle
normalement ; la carte permet de le changer.

**Économie d'énergie** : AudioPiTx coupe l'économie d'énergie du Wi-Fi à chaque démarrage, sur tous les réseaux ;
elle faisait des trous dans le son.

## Point d'accès de secours

Si le Pi n'a plus **aucun réseau** (ni Ethernet, ni Wi-Fi) pendant le délai choisi (1, 2, 5 ou 10 minutes ;
**2 par défaut**), il ouvre son propre réseau Wi-Fi, `AudioPiTx-XXXX`, protégé par un mot de passe. Nom et mot de
passe sont propres à chaque Pi : `install.sh` les affiche à la fin de l'installation, la carte Wi-Fi aussi (œil
pour afficher le mot de passe) ; ils se changent dans la même carte.

### Reprendre la main

1. Connecter un téléphone ou un ordinateur au réseau `AudioPiTx-XXXX`.
2. La page s'ouvre seule (portail captif) ; sinon, ouvrir `http://10.42.0.1`.
3. Onglet **Système**, carte **Wi-Fi** : **Rechercher les réseaux**, choisir le nouveau, saisir son mot de passe, puis
   **Enregistrer et se connecter**. Le point d'accès se ferme : reconnecter le téléphone à son réseau habituel et
   ouvrir `http://audiopitx.local`. Si le mot de passe est refusé, le point d'accès rouvre au bout de quelques
   secondes : s'y reconnecter et recommencer.

### Retour automatique

Tant qu'aucun appareil n'est connecté au point d'accès, le Pi retente ses réseaux connus toutes les 5 minutes (le
point d'accès se ferme de 10 s à une minute pendant l'essai), et le referme dès que l'un d'eux répond : après une
coupure de la box, il revient seul. Brancher un câble Ethernet referme aussi le point d'accès.

Boutons : **Ouvrir le point d'accès maintenant**, **Fermer**, **Retenter les réseaux connus**. Le secours peut être
désactivé.

### Bon à savoir

- Le point d'accès est en 2,4 GHz (compatible avec tous les appareils) et en **WPA2** seul : la puce Wi-Fi du Pi 3
  refuse le WPA3 en point d'accès.
- Pendant qu'il est ouvert, les flux réseau (VBAN, Sendspin, DLNA) sont coupés ; ils reprennent seuls au retour du
  réseau.
- Mot de passe oublié : branchez le Pi en Ethernet et ouvrez la carte Wi-Fi (œil), ou
  `sudo cat /etc/default/audiopitx-wifi`.
- Journal : `journalctl -u audiopitx-wifi`.

Essayé sur un Pi 3 Model B : coupure du Wi-Fi, point d'accès ouvert 2 min après, retour automatique sur le réseau
connu 5 min plus tard ; un téléphone et un PC Windows connectés, la page s'ouvre seule sur les deux.

Problèmes : [Dépannage](Dépannage#réseau-et-wi-fi).
