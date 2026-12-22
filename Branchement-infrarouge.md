**En bref** : pour le plugin [Télécommande infrarouge](Plugin-Télécommande-infrarouge). Une **LED infrarouge
940 nm** commandée par un **transistor NPN**, sur la **broche 32 (GPIO12)**, alimentée en 5 V. En option, un
**récepteur 38 kHz** (TSOP38238, VS1838B) alimenté en **3,3 V** sur la broche 13 (GPIO27), pour apprendre les codes
d'une télécommande. Ces broches ne gênent pas la carte ADC. **Pi éteint et débranché** pendant le câblage.

## Les broches

| Fonction                         | Raspberry Pi      | Broche physique | Remarque                                       |
|----------------------------------|-------------------|-----------------|------------------------------------------------|
| **LED** : commande du transistor | GPIO12 (PWM0)     | **32**          | Fixe : le PWM du Pi produit la porteuse         |
| **LED** : alimentation           | 5 V               | **4**           | La broche 2 sert déjà à la carte ADC           |
| **LED** : masse                  | GND               | **34**          | Pas la masse de la carte ADC (6 ou 39)         |
| Récepteur : sortie (OUT)         | GPIO27            | **13**          | Réglage *Récepteur* du plugin (autres broches possibles) |
| Récepteur : alimentation (VCC)   | 3,3 V             | **17**          | **Jamais 5 V** : sa sortie serait alors à 5 V  |
| Récepteur : masse (GND)          | GND               | **14**          |                                                |

**Broches à ne pas utiliser** : 12, 35, 38 et 40 (I2S, carte ADC), 7 (horloge SCKI de la PCM1802). Le plugin ne
propose pas ces broches. Les cartes infrarouges toutes faites pour Raspberry Pi (« IR HAT », « LIRC board »)
utilisent souvent **GPIO18 (broche 12)**, déjà prise par la carte ADC : elles ne conviennent pas.

![Connecteur GPIO avec la carte ADC et la télécommande infrarouge. LED : alimentation 5 V sur la broche 4, commande GPIO12 sur la 32 (1 kΩ vers la base du transistor), masse sur la 34. Récepteur : sortie GPIO27 sur la 13, alimentation 3,3 V sur la 17, masse sur la 14. Carte ADC : broches 2, 6, 12, 35 et 38 ; SCKI de la PCM1802 sur la 7 ; broche 40 réservée à l'I2S](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/branchement-infrarouge-gpio.svg)

<details>
<summary>Version texte du schéma</summary>

```
  Raspberry Pi 2 à 4 · connecteur GPIO 40 broches, vu de dessus
  broche 1 côté carte microSD, ports USB / Ethernet vers le bas
  [nn] : carte ADC    <nn> : infrarouge    (nn) : libre

                        3V3   ( 1) [ 2]  5V              ◄── carte ADC
                GPIO2 · SDA   ( 3) < 4>  5V              ◄── LED : alimentation (5 V)
                GPIO3 · SCL   ( 5) [ 6]  GND             ◄── carte ADC
     PCM1802 ──► GPIO4 · SCKI [ 7] ( 8)  GPIO14 · TXD
                        GND   ( 9) (10)  GPIO15 · RXD
                     GPIO17   (11) [12]  GPIO18 · BCK    ◄── carte ADC
récepteur OUT ──► GPIO27      <13> <14>  GND             ◄── récepteur GND
                     GPIO22   (15) (16)  GPIO23
 récepteur VCC ──► 3V3        <17> (18)  GPIO24
              GPIO10 · MOSI   (19) (20)  GND
               GPIO9 · MISO   (21) (22)  GPIO25
              GPIO11 · SCLK   (23) (24)  GPIO8 · CE0
                        GND   (25) (26)  GPIO7 · CE1
              GPIO0 · ID_SD   (27) (28)  GPIO1 · ID_SC
                      GPIO5   (29) (30)  GND
                      GPIO6   (31) <32>  GPIO12 · PWM0   ◄── LED : commande (1 kΩ → base)
                     GPIO13   (33) <34>  GND             ◄── LED : masse
   carte ADC ──► GPIO19 · LRCK [35] (36)  GPIO16
                     GPIO26   (37) [38]  GPIO20 · DOUT   ◄── carte ADC
                        GND   (39) (40)  GPIO21
```
</details>

## L'émetteur : LED et transistor

Un GPIO ne fournit que quelques milliampères, trop peu pour une LED infrarouge qui porte à plusieurs mètres. Il
commande donc un transistor, et c'est le 5 V qui alimente la LED (70 à 100 mA, par impulsions).

![Circuit de l'émetteur : 5 V (broche 4), résistance de 47 Ω, LED infrarouge (anode en haut, patte longue), collecteur du transistor BC337 ; émetteur du transistor à la masse (broche 34) ; base commandée par GPIO12 (broche 32) à travers 1 kΩ. Entre 5 V et masse, au plus près du transistor : 100 µF électrolytique (+ vers le 5 V) et 100 nF céramique](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/circuit-led-infrarouge.svg)

| Composant              | Conseillé                                       | Équivalents                                          |
|------------------------|-------------------------------------------------|------------------------------------------------------|
| LED infrarouge         | **Vishay TSAL6200** (940 nm, 5 mm, ±17°)         | TSAL6100 (±10°, plus loin), TSAL6400, Osram SFH 4546, toute LED IR **940 nm** 5 mm |
| Transistor NPN         | **BC337-40**                                    | BC337-25, 2N2222A / PN2222A, 2N4401                  |
| Résistance de base     | **1 kΩ**                                        | 470 Ω à 2,2 kΩ                                      |
| Résistance de la LED   | **47 Ω** (≈ 70 mA), 1/4 W                       | 33 Ω (≈ 100 mA, plus de portée), 68 à 100 Ω (LED à moins de 1 m de l'appareil) |
| Condensateurs          | **100 µF** 10 V (électrolytique) + **100 nF** (céramique) | 220 µF                                     |

- **Pas de LED 850 nm** (éclairage des caméras) : les appareils hi-fi attendent du 940 nm.
- **Brochage du transistor** : BC337 vu côté plat, pattes en bas : **C, B, E**. Le PN2222A est dans l'autre sens
  (**E, B, C**) : vérifiez sur la fiche du vôtre.
- **Deux LED en série** (une devant l'ampli, une devant le lecteur CD) : résistance de 22 Ω.
- **Modules tout faits** : un module « émetteur infrarouge » à trois broches (VCC, GND, signal) convient s'il a son
  propre transistor ; alimentez-le en 5 V. Les modules à LED seule (type KY-005) sont alimentés par le GPIO
  lui-même : ils portent à moins d'un mètre, ce qui suffit si la LED est collée près de la fenêtre infrarouge de
  l'appareil.
- La LED peut être **éloignée** du Pi (1 à 2 m de fil) : torsadez ses deux fils, et gardez le transistor et les
  condensateurs près du Pi.

### Pour ne pas toucher au son

La LED tire des impulsions de courant à 38 kHz sur le 5 V qui alimente aussi la carte ADC :
- les **condensateurs**, soudés au plus près du transistor, fournissent ces impulsions à la place du Pi ;
- la **masse de la LED** revient par sa propre broche (34), pas par le fil de masse de la carte ADC ;
- un courant **modéré** (47 Ω) suffit pour quelques mètres.

Côté logiciel, la porteuse vient du PWM matériel du Pi : sur Pi 2 et Pi 3, aucun débordement de la capture audio
n'a été mesuré, même avec des rafales d'infrarouge de 300 ms et le flux VBAN en marche (voir
[le plugin](Plugin-Télécommande-infrarouge#effet-sur-le-son)). La **sortie casque** du Pi (jack 3,5 mm), qui
utilise le même PWM, ne doit pas servir en même temps ; AudioPiTx ne s'en sert pas.

## Le récepteur (apprentissage)

Facultatif : il sert à **apprendre** les touches d'une télécommande dont les codes ne sont pas dans la
bibliothèque du plugin, ou à déclencher une automatisation Home Assistant depuis la télécommande d'origine.

| Récepteur                | Brochage (dôme face à vous, pattes en bas) |
|--------------------------|--------------------------------------------|
| **Vishay TSOP38238**     | OUT, GND, VCC                              |
| TSOP4838, TSOP31238      | OUT, GND, VCC                              |
| VS1838B                  | OUT, GND, VCC                              |
| Module KY-022 (VS1838B)  | suivre le marquage : S (sortie), + , −     |

Un récepteur **38 kHz** apprend aussi les télécommandes à 36 kHz (Philips RC5 / RC6 : Marantz, Arcam, Cambridge)
et à 40 kHz (Sony), à courte distance : télécommande à 5–30 cm, appuis brefs. Un condensateur de 4,7 µF entre VCC
et GND, contre le récepteur, évite les parasites si les fils sont longs.

Autre broche que la 13 : choisissez-la dans le réglage **Récepteur infrarouge** du plugin ; elle sert aussitôt,
sans redémarrer le Pi.

## Vérifier

1. Activez le plugin (onglet **Plugins**) : la page web met l'émetteur en service, sans redémarrer.
2. Sur sa page **Télécommande**, les pastilles indiquent *Émetteur prêt* (et *Récepteur prêt*).
3. Regardez la LED **à travers l'appareil photo d'un téléphone** (la caméra avant de préférence) et appuyez sur une
   touche : la LED clignote en violet. L'œil, lui, ne voit rien.
4. Pointez la LED vers l'appareil : il doit réagir. Sinon : [Dépannage](Dépannage#télécommande-infrarouge).

**Raspberry Pi 5** : pas encore essayé. Le plugin utilise alors un autre pilote, sur la même broche 32.

---
Suite : [Télécommande infrarouge](Plugin-Télécommande-infrarouge).
