**En bref** : cinq fils (alimentation, masse, et trois signaux BCK, LRCK, DOUT), cavaliers en *Master*, *I2S*,
*96 kHz*. Brochage identique sur tous les Raspberry Pi 2 à 5. **Pi éteint et débranché** pendant le câblage.

## Les cinq fils

| Carte WM8782          | Raspberry Pi         | Broche physique  | Rôle                         |
|-----------------------|----------------------|------------------|------------------------------|
| **BCK** / BCLK / SCK  | GPIO18 (PCM_CLK)     | **12**           | Horloge bit (ADC → Pi)       |
| **LRCK** / WS / LRCLK | GPIO19 (PCM_FS)      | **35**           | Horloge trame G/D (ADC → Pi) |
| **DOUT** / SD / DATA  | GPIO20 (PCM_DIN)     | **38**           | Données audio (ADC → Pi)     |
| **VCC 5V** *ou* 3V3   | 5 V *ou* 3,3 V       | **2** *ou* **1** | Alimentation (voir plus bas) |
| **GND**               | GND                  | **6** (ou 39)    | Masse                        |
| MCLK / SCKI           | *non connecté*       | –                | Fournie par le quartz        |

![Branchement de la carte WM8782 sur le connecteur GPIO 40 broches : VCC sur la broche 2 (5 V), GND sur la 6, BCK sur la 12 (GPIO18), LRCK sur la 35 (GPIO19), DOUT sur la 38 (GPIO20)](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/branchement-gpio.svg)

**Repérer les broches** : connecteur vu de dessus, la broche 1 (carré sur le schéma) est côté carte microSD, ports
USB / Ethernet vers le bas ; même position sur les Pi 2, 3, 4 et 5. Sur Pi 400 et Pi 500, le connecteur est à
l'arrière du clavier : repérez la broche 1 sur le marquage. L'ordre des broches de la carte WM8782 change selon le
fabricant : fiez-vous à leurs **noms** (BCK, LRCK, DOUT…), pas à leur position.

<details>
<summary>Version texte du schéma</summary>

```
  Raspberry Pi 2 à 5 · connecteur GPIO 40 broches, vu de dessus
  broche 1 côté carte microSD, ports USB / Ethernet vers le bas
  [nn] : broche utilisée          (nn) : broche libre

                        3V3   ( 1) [ 2]  5V                ◄── VCC carte (5 V)
                GPIO2 · SDA   ( 3) ( 4)  5V
                GPIO3 · SCL   ( 5) [ 6]  GND               ◄── GND carte
                      GPIO4   ( 7) ( 8)  GPIO14 · TXD
                        GND   ( 9) (10)  GPIO15 · RXD
                     GPIO17   (11) [12]  GPIO18 · PCM_CLK  ◄── BCK
                     GPIO27   (13) (14)  GND
                     GPIO22   (15) (16)  GPIO23
                        3V3   (17) (18)  GPIO24
              GPIO10 · MOSI   (19) (20)  GND
               GPIO9 · MISO   (21) (22)  GPIO25
              GPIO11 · SCLK   (23) (24)  GPIO8 · CE0
                        GND   (25) (26)  GPIO7 · CE1
              GPIO0 · ID_SD   (27) (28)  GPIO1 · ID_SC
                      GPIO5   (29) (30)  GND
                      GPIO6   (31) (32)  GPIO12
                     GPIO13   (33) (34)  GND
LRCK ──► GPIO19 · PCM_FS      [35] (36)  GPIO16
                     GPIO26   (37) [38]  GPIO20 · PCM_DIN  ◄── DOUT
                        GND   (39) (40)  GPIO21 · PCM_DOUT
```
</details>

Variantes : VCC sur la broche 1 (3,3 V) si la carte s'alimente en 3,3 V ; masse aussi possible en 39, à côté des
signaux audio.

## Cavaliers et ponts de soudure

| Réglage       | Position            | Pourquoi                                             |
|---------------|---------------------|------------------------------------------------------|
| **M/S**       | **Master**          | La carte produit BCK et LRCK à partir de son quartz  |
| **Format**    | **I2S**             | Pas *left-justified*                                 |
| **Fréquence** | **96 kHz** (256 fs) | 24,576 MHz ÷ 256 = 96 kHz (ou 48 kHz = 512 fs)       |
| Longueur      | 24 bits             | Si le réglage existe                                 |

La fréquence choisie dans la page web (onglet *Flux & réglages*, zone *Source audio*) doit être **la même que celle
du cavalier**. Sinon le son est trop rapide, trop lent ou haché.

## Précautions

- **Alimentation** : la plupart des cartes WM8782 ont un régulateur et s'alimentent en **5 V**. Leurs signaux de
  sortie (BCK, LRCK, DOUT) sont alors en 3,3 V, puisque la partie numérique de la WM8782 fonctionne entre 2,7 et
  3,6 V. **N'envoyez jamais du 5 V sur un GPIO du Pi.**
- **Fils courts** (moins de 15 cm) : à 96 kHz, BCK tourne à environ 6 MHz.
- **Entrée** au niveau **ligne** seulement (voir [Matériel](Matériel#la-source-audio)). La carte n'a pas de réglage de
  niveau, et la WM8782 accepte 1 V eff. à 5 V : une source de 2 V (lecteur CD) peut la saturer. Régler alors le
  niveau avant la carte (préampli, sortie à volume variable), comme pour le [Bilan WM8782](Bilan-WM8782). Le gain
  d'entrée d'AudioPiTx agit après la conversion : il n'évite pas cette saturation.

## Vérifier

Après l'[installation](Installation-et-mise-à-jour), l'onglet *Système* de la page indique « Carte ADC : à quartz »
et les vumètres de la *Console* bougent avec la source. Sinon : [Dépannage](Dépannage#la-carte-adc).

---
Suite : [Installation et mise à jour](Installation-et-mise-à-jour).
