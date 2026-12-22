Du matériel au premier son, en neuf étapes. Chaque étape renvoie à sa page détaillée en cas de besoin.

## Avant de commencer

Il vous faut :
- un **Raspberry Pi** 2, 3, 4 ou 5, son alimentation et une **carte microSD** de 8 Go ou plus ;
- une **carte ADC I2S** : WM8782 avec quartz, ou PCM1802 sans quartz (pas sur Pi 5) ;
- 5 **fils Dupont** femelle-femelle (6 pour la PCM1802) ;
- de préférence un **câble Ethernet** ;
- un ordinateur avec [Raspberry Pi Imager](https://www.raspberrypi.com/software/), sur le même réseau que le Pi ;
- une source au **niveau ligne** (lecteur CD, préampli phono, sortie casque…) et un câble RCA ou jack.

Détails et conseils d'achat : [Matériel](Matériel).

## 1. Régler la carte ADC

Avant de la brancher, mettez la carte en **maître** (c'est elle qui donne la cadence) et en format **I2S** :
- **WM8782** : cavaliers *M/S* sur *Master*, format *I2S*, fréquence *96 kHz* ([détails](Branchement-WM8782#cavaliers-et-ponts-de-soudure)) ;
- **PCM1802** : MODE0, MODE1, FMT0 et PDW reliés par un fil à la broche 3.3V de la carte ; les plots « + » des ponts n'y sont pas reliés ([détails](Branchement-PCM1802#réglages-de-la-carte)).

## 2. Brancher la carte au Pi

Pi **éteint et débranché**. Cinq fils, mêmes broches sur tous les modèles :

| Carte        | Broche du Pi |
|--------------|--------------|
| VCC (5 V)    | 2            |
| GND          | 6            |
| BCK          | 12           |
| LRCK         | 35           |
| DOUT         | 38           |
| SCK (PCM1802 seulement) | 7 |

Schémas : [Branchement WM8782](Branchement-WM8782), [Branchement PCM1802](Branchement-PCM1802).

## 3. Préparer la carte microSD

Dans Raspberry Pi Imager :
1. *Appareil* : votre modèle ; *OS* : **Raspberry Pi OS (other) → Raspberry Pi OS Lite** (64 bits ; 32 bits sur Pi 2) ;
2. *Modifier les réglages* : nom d'hôte **`audiopitx`**, un utilisateur et son mot de passe, **SSH activé**, fuseau
   horaire (et le Wi-Fi si vous n'avez pas d'Ethernet) ;
3. écrire la carte, la mettre dans le Pi, brancher l'Ethernet, puis l'alimentation.

Dans votre box, réservez une **adresse IP fixe** au Pi : c'est plus simple pour la suite.

## 4. Copier AudioPiTx sur le Pi

Depuis votre ordinateur (terminal, PowerShell sous Windows) :
```bash
git clone https://github.com/AlexandreLuce/AudioPiTx.git
scp -r AudioPiTx <utilisateur>@audiopitx.local:
ssh <utilisateur>@audiopitx.local
```
Sans git : téléchargez l'archive de la [dernière version](https://github.com/AlexandreLuce/AudioPiTx/releases/latest),
décompressez-la dans un dossier `AudioPiTx` et copiez-le de la même façon.

## 5. Installer

Sur le Pi (dans la session `ssh`) :
```bash
sudo apt update && sudo apt full-upgrade -y
cd AudioPiTx && sudo ./install.sh
sudo reboot
```
L'installation prend quelques minutes (davantage sur un Pi 2) et demande un accès internet. Sur un Pi avec Wi-Fi, elle affiche à la fin
le nom et le mot de passe du **point d'accès de secours** : notez-les ([Wi-Fi](WiFi)).

## 6. Ouvrir la page web

Dans un navigateur : **http://audiopitx.local** (ou `http://` suivi de l'adresse IP du Pi). La page s'ouvre sur la
**Console**. Lancez la lecture sur votre source : les **vumètres d'entrée** doivent bouger.

Rien ne bouge, ou la page affiche « Pas de signal I2S » : voir [Dépannage](Dépannage#la-carte-adc).

## 7. Régler le niveau

Visez des crêtes d'entrée vers **−6 dBFS** : montez le volume de la source, ou utilisez le **gain d'entrée** de la
console. Le voyant rouge ne doit pas s'allumer. Le bouton **Écouter** joue le flux dans le navigateur : vérifiez
que le son est propre. Détails : [Page web](Page-web#console).

## 8. Choisir comment écouter

Une ou plusieurs de ces voies, selon votre installation :

| Vous avez…                       | Faites                                                                     |
|----------------------------------|----------------------------------------------------------------------------|
| Music Assistant 2.11 ou plus     | Activez **Sendspin** (onglet *Flux & réglages*), puis approuvez l'entrée dans Music Assistant : [Flux Sendspin](Flux-Sendspin) |
| Music Assistant, autre version   | Ajoutez le fournisseur **VBAN Receiver** dans Music Assistant : [Flux VBAN](Flux-VBAN) |
| Des lecteurs DLNA (PC Windows, Volumio, ampli réseau, TV) | Activez **DLNA**, puis **Lire** sur un lecteur : [Flux DLNA](Flux-DLNA) |
| Plusieurs pièces à faire jouer ensemble, sans Music Assistant | Activez **Snapcast**, puis installez `snapclient` (ou l'appli Snapcast) dans chaque pièce : [Flux Snapcast](Flux-Snapcast) |

## 9. Et ensuite ?

- Réglez le son : [Égaliseur](Égaliseur).
- Pilotez depuis votre téléphone : [Appli Android](Appli-Android).
- Ajoutez des fonctions : [Plugins](Plugins) (enregistreur, analyse audio, contrôleur MIDI…).
- Protégez la page par un mot de passe si votre réseau est partagé : [Sécurité](Sécurité).
- Exportez votre configuration une fois tout réglé : [Sauvegarde et entretien](Sauvegarde-et-entretien).
- Dites-nous si tout a marché sur votre matériel : [Participer](Participer).
