**En bref** : un contrôleur MIDI USB (Akai MPK mini ou autre) règle l'égaliseur et le gain d'entrée avec ses
boutons rotatifs, et pilote l'enregistreur avec ses pads. Une page de configuration (port 8942) montre le dessin du
contrôleur et associe chaque bouton à une fonction.

![Page du plugin Surface de contrôle MIDI : dessin de l'Akai MPK mini avec la fonction et la valeur de chaque bouton rotatif et de chaque pad](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/plugin-midi.png)

## Mise en service

1. Brancher le contrôleur en **USB** sur le Pi (reconnu en quelques secondes, et retrouvé s'il est débranché puis
   rebranché).
2. Installer le plugin, puis l'activer.
3. Ouvrir sa page (lien **Ouvrir sa page**) : le dessin du contrôleur montre la fonction de chaque bouton et sa
   valeur.

## Associer les boutons

- Un clic sur un bouton ou un pad du dessin change sa fonction.
- **Apprendre** associe une fonction à la prochaine commande touchée sur le contrôleur (CC, note ou pitch bend, sur
  n'importe quel canal).
- Le panneau **Activité MIDI** affiche ce que le contrôleur envoie. Si le contrôleur envoie sur un canal où rien
  n'est associé (un autre programme), la page le signale.

| Fonction                        | Commande                                                                    |
|---------------------------------|-----------------------------------------------------------------------------|
| **Gain d'entrée, gain général** | Bouton rotatif : −24 à +12 dB par pas de 0,5 dB                             |
| **Bandes 1 à 4**                | Bouton rotatif : gain (±12 dB), fréquence (bornes de la bande, échelle logarithmique), largeur Q ; pad : kill, hors service |
| **Bande choisie**               | Quatre pads choisissent la bande ; trois boutons rotatifs règlent alors son gain, sa fréquence ou son Q, un pad son kill |
| **Bypass, égaliseur à plat**    | Pad : bypass marche / arrêt ; les 4 bandes à 0 dB, sans kill ni bande hors service ; préréglages 1 à 3 et Rec (1.4.0, plugin 1.1.0 ou plus) |
| **Égaliseur 10 bandes**         | Bouton rotatif : gain de chaque bande (±12 dB) ; pad : bypass, à plat, préréglages 1 à 3 et Rec (1.4.0) (si son plugin est activé) |
| **Filtre résonant** (1.2.0)     | Bouton rotatif : fréquence, résonance (0 à 100 %), gain ; pad : bypass, type suivant, pente 24 dB, préréglages 1 à 3 et Rec (1.4.0) (si son plugin est activé) |
| **Balayage DJ** (1.2.0)         | Un seul bouton rotatif : au milieu filtre neutre, à gauche passe-bas de 20 kHz à 60 Hz, à droite passe-haut de 20 Hz à 10 kHz ; pris en direct, sans attendre que le bouton rejoigne la valeur |
| **Écho et réverbération** (1.3.0) | Bouton rotatif : niveau, temps, répétitions, tonalité de l'écho ; niveau, taille, durée, amortissement, pré-délai de la réverbération ; pad : bypass, ping-pong, tap tempo, préréglages 1 à 5, Rec (puis un préréglage : l'enregistrer) (si son plugin est activé) |
| **Rec des préréglages** (1.4.0) | Chaque traitement a son Rec : Rec puis un pad de préréglage du même traitement enregistre (8 s pour choisir) ; un seul Rec armé à la fois |
| **Enregistreur**                | Pad : démarrer / arrêter, automatique marche / arrêt, nouveau fichier (s'il est installé et en marche) |

Les fonctions de l'égaliseur paramétrique agissent tant que le plugin *Égaliseur paramétrique* est activé (voir
[Égaliseur](Égaliseur)).

### Associations par défaut (préréglage AudioPiTx)

- **Boutons rotatifs** : K1 à K4 gain des bandes 1 à 4, K5 gain d'entrée, K6 gain général, K7 et K8 fréquence et Q
  de la bande choisie.
- **Pads, banque A** : 1 à 4 kill des bandes 1 à 4 ; 5 bypass ; 6 nouveau fichier ; 7 enregistrer / arrêter ;
  8 automatique.
- **Pads, banque B** : 1 à 4 choisissent la bande ; 5 égaliseur à plat.

## Akai MPK mini mk2

La page lit les 4 programmes mémorisés dans le contrôleur et peut :
- **Utiliser ce programme** : les associations suivent ses boutons et ses pads ;
- **Écrire le préréglage AudioPiTx** dans un programme : pads sur le canal 10 (notes 36 à 51, sans maintien),
  boutons rotatifs en CC 70 à 77, canal et octave du clavier gardés. Les pads ne jouent alors pas de notes du
  clavier, et le joystick ne tourne aucun bouton.

L'original est sauvegardé avant la première écriture (**Remettre l'original**), et chaque écriture est relue pour
vérification. Écrire ou remettre un programme le rend actif sur le MPK mini ; pour en changer, maintenir **PROG
SELECT** et toucher le pad du même numéro (**PROG CHANGE** ne change pas de programme).

## Réglages

- **Contrôleur** : *auto* (le premier branché, un MPK mini en priorité) ou une partie de son nom.
- **Boutons rotatifs** : **direct** (le réglage suit le bouton) ou **rattrapage** (le bouton n'agit qu'en passant
  par la valeur actuelle : pas de saut si le réglage a été changé depuis la page ou l'appli).

Les changements sont envoyés au plus 20 fois par seconde, appliqués en direct sans clic, et suivis aussitôt par la
console de la page web. Le plugin lit le MIDI brut d'ALSA, sans bibliothèque ; processeur négligeable.

Voir aussi : [Plugins](Plugins), [Égaliseur](Égaliseur), [Enregistreur](Plugin-Enregistreur).
