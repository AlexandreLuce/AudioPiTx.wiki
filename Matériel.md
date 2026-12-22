**En bref** : un Raspberry Pi 2 à 5, une carte ADC I2S (WM8782 ou PCM1802), cinq ou six fils, et de préférence un
câble Ethernet. Aucune soudure avec une WM8782 à cavaliers ; quelques fils à ajouter sur la carte avec une PCM1802.

## Raspberry Pi

Tout Raspberry Pi à connecteur GPIO 40 broches :

| Modèle                         | Alimentation                                  | Système conseillé | Wi-Fi |
|--------------------------------|-----------------------------------------------|-------------------|-------|
| Raspberry Pi 2 (v1.1 ou v1.2)  | 5 V / 2 A, micro-USB                          | 32 bits           | non   |
| Raspberry Pi 3 (B, B+, A+)     | 5 V / 2,5 A, micro-USB                        | 64 bits           | oui   |
| Raspberry Pi 4, Pi 400         | 5 V / 3 A, USB-C                              | 64 bits           | oui   |
| Raspberry Pi 5, Pi 500         | 5 V / 5 A, USB-C (3 A suffit sans disque USB) | 64 bits           | oui   |

Raspberry Pi Zero 2 W et modules CM3 à CM5 : même brochage, même installation.

- **Puissance** : AudioPiTx a été développé et mesuré sur un Pi 2 ; il y occupe environ 15 % d'un cœur. Les modèles
  suivants ont davantage de marge (plugins gourmands comme Discord ou l'analyse audio).
- **Alimentation** : utilisez une alimentation adaptée au modèle. Une sous-tension rend le Pi instable et peut abîmer
  la carte microSD ; la page la signale (onglet *Système*).
- **Carte microSD** : 8 Go ou plus. Si vous comptez enregistrer beaucoup (plugin Enregistreur), enregistrez sur une
  **clé USB** (FAT32, exFAT ou ext4), ou choisissez une carte d'endurance (« High Endurance ») : voir
  [Sauvegarde et entretien](Sauvegarde-et-entretien#carte-sd--limiter-lusure).
- **Réseau** : l'Ethernet est conseillé. Le Wi-Fi fonctionne (Pi 3, 4, 5), mais un Wi-Fi chargé ou un Pi loin de la
  box peut faire des trous dans le flux.

## Carte ADC : laquelle choisir ?

La carte ADC convertit le son analogique en numérique et l'envoie au Pi par le bus **I2S**. AudioPiTx reconnaît
automatiquement les deux types de carte ci-dessous : rien à régler dans la page.

|                      | **WM8782 avec quartz**                         | **PCM1802 sans quartz**                          |
|----------------------|------------------------------------------------|--------------------------------------------------|
| Horloge              | Son quartz de 24,576 MHz                       | Fournie par le Pi (un fil de plus, broche 7)     |
| Raspberry Pi         | 2, 3, 4 et 5                                   | 2, 3, 4, Zero 2 W, CM3, CM4 (**pas le Pi 5**)    |
| Fréquence            | Choisie par cavalier sur la carte (et dans la page) | Choisie dans la page seulement               |
| Préparation          | Cavaliers                                      | Fils vers la broche 3,3 V de la carte            |
| Qualité              | Référence                                      | Un peu moins bonne dans les aigus (gigue de l'horloge du Pi) |
| Branchement          | [Branchement WM8782](Branchement-WM8782)       | [Branchement PCM1802](Branchement-PCM1802)       |

Dans le doute : **WM8782 avec quartz**. La PCM1802 est très répandue et bon marché, et fonctionne bien, mais
demande un peu plus de préparation. Performances mesurées de la WM8782 : [Bilan WM8782](Bilan-WM8782).

> D'autres cartes ADC I2S *maîtres* (qui produisent leurs horloges) devraient fonctionner de la même façon que la
> WM8782 : l'overlay utilise un pilote générique. Si vous en essayez une, dites-le dans [Participer](Participer).

## La source audio

L'entrée de la carte attend un **niveau ligne** : lecteur CD, préampli, sortie d'une platine cassette, d'une TV,
sortie casque d'un appareil. **Pas de micro, ni de platine vinyle branchée directement** : une cellule phono a besoin
d'un préampli phono (intégré à certaines platines ou à un ampli, sur sa sortie *Rec Out* ou *Tape Out*).

## Le reste

- **Fils Dupont** femelle-femelle : 5 pour la WM8782, 6 pour la PCM1802, les plus courts possible (moins de 15 cm).
- Un **câble RCA ou jack** selon les entrées de votre carte ADC.
- Facultatif : un boîtier, un contrôleur MIDI USB ([Surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI)), une
  LED infrarouge et un transistor pour piloter l'ampli ([Branchement infrarouge](Branchement-infrarouge)).

---
Suite : [Branchement WM8782](Branchement-WM8782) ou [Branchement PCM1802](Branchement-PCM1802), puis
[Installation et mise à jour](Installation-et-mise-à-jour).
