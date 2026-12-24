**En bref** : les petites cartes PCM1802 (souvent bleues ou violettes) n'ont pas de quartz. Le Pi leur fournit
leur horloge par un sixième fil (broche 7), et quelques broches de la carte doivent être reliées au 3,3 V. Pi 2, 3,
4, Zero 2 W, CM3 et CM4 ; **pas le Pi 5**.

## Pourquoi un fil de plus

La PCM1802 a besoin d'une horloge système **SCKI** de 256 fois la fréquence d'échantillonnage (24,576 MHz à
96 kHz). Le Pi la produit sur **GPIO4 (broche 7)**. La carte, réglée en **maître 256 fs**, en tire elle-même BCK et
LRCK : le Pi reste esclave I2S, comme avec la WM8782.

## Les six fils

| Carte PCM1802 | Raspberry Pi      | Broche physique   | Rôle                                         |
|---------------|-------------------|-------------------|----------------------------------------------|
| **BCK**       | GPIO18 (PCM_CLK)  | **12**            | Horloge bit (ADC → Pi)                       |
| **LRCK**      | GPIO19 (PCM_FS)   | **35**            | Horloge trame G/D (ADC → Pi)                 |
| **DOUT**      | GPIO20 (PCM_DIN)  | **38**            | Données audio (ADC → Pi)                     |
| **SCK** (SCKI)| GPIO4 (GPCLK0)    | **7**             | Horloge système (Pi → ADC)                   |
| **+5V**       | 5 V               | **2**             | Alimentation (régulateur 3,3 V sur la carte) |
| **GND**       | GND               | **6** (ou 9, 39)  | Masse                                        |
| **PDW** (ou POW) | 3,3 V de la carte | –              | À relier au **3.3V** de la carte : à l'état bas, la PCM1802 est en veille |
| FSY           | *non connecté*    | –                 | Sortie en mode maître                        |
| 3.3V          | –                 | –                 | Sortie du régulateur de la carte (alimenté par le +5V) : sert à PDW et aux réglages ci-dessous ; rien à brancher sur le Pi |

![Branchement de la carte PCM1802 sans quartz sur le connecteur GPIO 40 broches : +5V sur la broche 2, GND sur la 6, SCK sur la 7 (GPIO4, horloge fournie par le Pi), BCK sur la 12 (GPIO18), LRCK sur la 35 (GPIO19), DOUT sur la 38 (GPIO20) ; sur la carte, fils à ajouter de la broche 3.3V (sortie du régulateur) vers PDW, MD0, MD1 et FMT0, OSR à 0, FSY non connecté](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/branchement-pcm1802.svg)

Pour repérer les broches du Pi : voir [Branchement WM8782](Branchement-WM8782#les-cinq-fils) (même connecteur).

## Réglages de la carte

Fils vers la broche **3.3V** de la carte (souder les ponts ne suffit pas : voir la note sous le tableau). Sans rien,
chaque broche est à 0 (résistance interne de la PCM1802).

| Broche          | Niveau        | Pourquoi                                                                 |
|-----------------|---------------|--------------------------------------------------------------------------|
| **MODE0** (MD0) | **1** (3,3 V) | MODE1 = MODE0 = 1 : **maître 256 fs** (00, le réglage d'usine, est esclave) |
| **MODE1** (MD1) | **1** (3,3 V) |                                                                          |
| **FMT0**        | **1** (3,3 V) | FMT1 = 0, FMT0 = 1 : **I2S 24 bits** (00 est *left-justified*)           |
| **FMT1**        | 0             | Laisser libre                                                            |
| **OSR**         | **0**         | Obligatoire à 88,2 et 96 kHz. Certaines cartes le tirent à 1 par une résistance de 10 kΩ : le relier alors à GND |
| BYPAS           | 0             | Filtre de la composante continue actif                                   |

> **À savoir : les plots « + » ne sont pas reliés au 3,3 V.** Sur la carte CJMCU ci-dessous (et d'autres), le
> régulateur de la carte produit bien le 3,3 V à partir du +5V et le sort sur sa broche **3.3V**, mais le côté « + »
> des ponts BYPAS, MODE0, MODE1, FMT0 et FMT1 n'y est pas relié : un pont soudé seul laisse la broche à 0. Ajoutez
> un fil, **sur la carte**, entre sa broche **3.3V** et le côté « + » de **MODE0**, **MODE1** et **FMT0**, ainsi que
> la broche **PDW**. Rien de plus à brancher sur le Pi. **Vérifiez au voltmètre**, carte alimentée : PDW, MODE0,
> MODE1 et FMT0 à 3,3 V.

![Dos de la carte CJMCU PCM1802 : broches SCK, PDW, LRCK, FSY, BCK, DOUT, GND, 3.3V et +5V à gauche ; au centre, ponts BYPAS, MODE0, MODE1, FMT0, FMT1 et OSR, chacun avec un plot « + » (« − » pour OSR)](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/pcm1802-cjmcu-dessous.png)

## Fréquence et reconnaissance

- **Fréquence** : 44,1, 48, 88,2 ou 96 kHz, au choix dans la page (pas de cavalier : c'est le Pi qui donne la
  cadence).
- **Reconnaissance automatique** (réglage *Carte ADC* de la zone *Source audio* : *Automatique*) : l'émetteur
  démarre la capture sans horloge ; une carte à quartz envoie aussitôt ses échantillons. Sinon, après 1 s, il
  produit SCKI sur la broche 7, puis la coupe un instant pour vérifier que les échantillons viennent bien d'elle
  (2 à 3 s au démarrage). Une carte à quartz ne reçoit donc jamais d'horloge. *Avec quartz* et *Sans quartz*
  forcent le choix.
- **Où le voir** : l'onglet *Système* et le journal de l'émetteur indiquent la carte reconnue.

![Onglet Système d'un Pi 2 avec une carte PCM1802 : carte ADC sans quartz, horloge SCKI 24,576 MHz fournie par le Pi sur GPIO4 ; journal de l'émetteur : « Carte ADC sans quartz détectée (PCM1802) »](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/pcm1802-systeme.png)

## Qualité de l'horloge

SCKI vient d'une horloge fixe du Pi (PLLD : 500 MHz sur Pi 2 et 3, 750 MHz sur Pi 4), divisée par un diviseur
fractionnaire. La fréquence est juste à quelques millionièmes près, mieux qu'un quartz courant. Mesurée au J-test,
la gigue n'est que de 4 à 9 ps, dix fois moins qu'avec la WM8782 à quartz : l'absence de quartz ne coûte rien. Le
détail est dans le [Bilan PCM1802](Bilan-PCM1802).

**Pi 5** : non prévu (ses horloges et ses GPIO sont sur la puce RP1).

## Brancher la source

- **Niveau** : une résistance de **30 à 33 kΩ** en série sur chaque voie pour une source de 2 V (lecteur CD) ;
  l'entrée de la carte fait environ 20 kΩ.
- **Masse** : un fil court entre la masse de l'entrée RCA et une broche GND du Pi, le Pi et la source sur la même
  multiprise ; sinon, un ronflement de raies à 23 Hz et ses multiples apparaît (boucle de masse par le câble RCA).
- **Grave** : les petits condensateurs d'entrée de la carte atténuent et distordent le grave (−6,7 dB à 20 Hz) ;
  des condensateurs à film de 2,2 à 4,7 µF devraient le corriger.

Tous les réglages et leur effet : [Bilan PCM1802](Bilan-PCM1802#réglages-conseillés).

---
Suite : [Installation et mise à jour](Installation-et-mise-à-jour). En cas de problème :
[Dépannage](Dépannage#la-carte-adc).
