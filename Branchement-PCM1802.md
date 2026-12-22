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
| **POW**       | 3,3 V de la carte | –                 | À relier au **3.3V** de la carte : à l'état bas, la PCM1802 est en veille |
| FSY           | *non connecté*    | –                 | Sortie en mode maître                        |
| 3.3V          | –                 | –                 | Sortie du régulateur de la carte : sert à POW et aux réglages ci-dessous |

![Branchement de la carte PCM1802 sans quartz sur le connecteur GPIO 40 broches : +5V sur la broche 2, GND sur la 6, SCK sur la 7 (GPIO4, horloge fournie par le Pi), BCK sur la 12 (GPIO18), LRCK sur la 35 (GPIO19), DOUT sur la 38 (GPIO20) ; sur la carte, POW, MD0, MD1 et FMT0 reliés au 3.3V, OSR à 0, FSY non connecté](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/branchement-pcm1802.svg)

Pour repérer les broches du Pi : voir [Branchement WM8782](Branchement-WM8782#les-cinq-fils) (même connecteur).

## Réglages de la carte

Plots à souder, ou fils vers la broche **3.3V** de la carte. Sans rien, chaque broche est à 0 (résistance interne
de la PCM1802).

| Broche          | Niveau        | Pourquoi                                                                 |
|-----------------|---------------|--------------------------------------------------------------------------|
| **MODE0** (MD0) | **1** (3,3 V) | MODE1 = MODE0 = 1 : **maître 256 fs** (00, le réglage d'usine, est esclave) |
| **MODE1** (MD1) | **1** (3,3 V) |                                                                          |
| **FMT0**        | **1** (3,3 V) | FMT1 = 0, FMT0 = 1 : **I2S 24 bits** (00 est *left-justified*)           |
| **FMT1**        | 0             | Laisser libre                                                            |
| **OSR**         | **0**         | Obligatoire à 88,2 et 96 kHz. Certaines cartes le tirent à 1 par une résistance de 10 kΩ : le relier alors à GND |
| BYPAS           | 0             | Filtre de la composante continue actif                                   |

Sur certaines cartes, les plots « + » de la face inférieure ne sont reliés à rien : il faut alors un fil entre eux
et la broche **3.3V** de la carte. **Vérifiez au voltmètre**, carte alimentée : MD0, MD1, FMT0 et POW à 3,3 V.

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
fractionnaire. La fréquence est juste à quelques millionièmes près, mieux qu'un quartz courant, mais avec un peu de
gigue (de l'ordre de la nanoseconde) : rapport signal/bruit un peu moins bon qu'avec un quartz dans les aigus. Les
mesures détaillées sont prévues ([feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md),
chantier 2) ; les premiers essais sont dans [Mesures](Mesures#carte-pcm1802-sans-quartz).

**Pi 5** : non prévu (ses horloges et ses GPIO sont sur la puce RP1).

---
Suite : [Installation et mise à jour](Installation-et-mise-à-jour). En cas de problème :
[Dépannage](Dépannage#la-carte-adc).
