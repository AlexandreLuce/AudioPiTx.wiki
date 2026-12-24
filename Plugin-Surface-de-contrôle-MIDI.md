**En bref** : un contrôleur MIDI USB règle les égaliseurs, le filtre résonant, l'écho et la réverbération avec ses
boutons et ses curseurs, rappelle leurs préréglages et pilote l'enregistreur avec ses pads. Les principales surfaces
du marché sont reconnues dès qu'on les branche (Akai, Novation, Korg, Behringer, Arturia, Mackie Control) ; les
autres s'associent par apprentissage. Une page de configuration (port 8942) montre le dessin du contrôleur et la
fonction de chaque commande.

![Page du plugin Surface de contrôle MIDI : dessin de l'Akai MPK mini avec la fonction et la valeur de chaque bouton rotatif et de chaque pad](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/plugin-midi.png)

## Mise en service

1. Brancher le contrôleur en **USB** sur le Pi (reconnu en quelques secondes, et retrouvé s'il est débranché puis
   rebranché).
2. Installer le plugin, puis l'activer.
3. Ouvrir sa page (lien **Ouvrir sa page**) : le profil du contrôleur est choisi tout seul, et le dessin montre la
   fonction et la valeur de chaque commande.

## Contrôleurs reconnus (1.5.0)

Chaque profil connaît la disposition d'usine du contrôleur et lui donne des associations par défaut. Le profil est
choisi d'après le nom du contrôleur (**Reconnu seul**), ou à la main dans la liste en haut de la page. Chaque profil
garde ses propres associations : passer d'un contrôleur à l'autre ne perd rien.

| Contrôleur | Configuration attendue | Retour vers le contrôleur |
|---|---|---|
| **Akai MPK mini mk2** | Disposition lue dans le programme du MPK (voir plus bas) | – |
| **Akai MPK mini mk3** | Programme d'usine : boutons CC 70 à 77, pads canal 10 (notes 36 à 51) | – |
| **Akai APC mini mk2** | D'usine : 9 curseurs, 64 pads, boutons de piste et de scène | Pads en couleur : vifs en marche, en veilleuse sinon |
| **Akai APC mini** (première version) | D'usine | Pads allumés en marche |
| **Novation Launch Control XL** (mk2) | Templates d'usine ou utilisateur, tous les canaux | Voyants (SysEx) : vert en marche, ambre en veilleuse |
| **Novation Launchkey Mini mk3** | Hors mode DAW : potentiomètres CC 21 à 28, pads en mode Drum | – |
| **Korg nanoKONTROL2** | Scène d'usine, mode CC | Voyants S, M, R si le *LED Mode* est sur *External* (KORG KONTROL Editor) |
| **Behringer X-Touch Mini** | Mode standard, couches A et B d'usine (canal 11) | Anneaux des encodeurs et voyants des boutons |
| **Arturia MiniLab 3** | Programme utilisateur d'usine | – |
| **Mackie Control (MCU)** : Behringer X-Touch, X-Touch One, X-Touch Extender, iCON Platform M+, QCon… | Mode Mackie Control | Curseurs motorisés, anneaux des V-Pots, voyants, écran (nom et valeur de chaque voie) |
| **Autre contrôleur** (générique) | Quelconque | Facultatif : note ou CC renvoyé à la valeur du réglage |

Seul le MPK mini mk2 a été essayé avec le vrai contrôleur. Les autres profils suivent la documentation des fabricants :
un écart se corrige avec **Apprendre**, et un [retour d'essai](https://github.com/AlexandreLuce/AudioPiTx/issues/new/choose)
aide à fixer le profil.

**Profil générique** : chaque commande touchée sur le contrôleur apparaît dans le dessin (*Commandes reçues*) ; un
clic dessus lui donne une fonction. **Oublier les commandes reçues** retire celles qui n'ont pas de fonction.

## Associer les commandes

- Un clic sur une commande du dessin change sa fonction.
- **Apprendre** associe une fonction à la prochaine commande touchée sur le contrôleur : CC (bouton rotatif,
  curseur, bouton), note (pad), pitch bend (curseur motorisé), changement de programme (pédalier), sur n'importe
  quel canal.
- Le panneau **Activité MIDI** affiche ce que le contrôleur envoie. Si le contrôleur envoie sur un canal où rien
  n'est associé (un autre programme, un autre template), la page le signale.
- **Correspondances par défaut** remet les associations d'usine du profil en cours.

### Mode de chaque commande

- Bouton rotatif : **absolu** (0 à 127) ou **relatif** (encodeur sans fin : chaque message dit de combien tourner,
  donc jamais de saut de valeur). Les trois codages courants sont pris en charge : *1 / 127* (complément à 2),
  *65 / 63* (décalé de 64) et *1 / 65* (signe et valeur, Mackie). En **auto** (commande apprise), un encodeur relatif
  est reconnu de lui-même dès qu'on le tourne, et son codage deviné ; le mode peut être imposé dans le tableau.
  Plus l'encodeur tourne vite, plus le réglage avance.
- **CC 14 bits** (un CC 0 à 31 suivi de son CC + 32) : reconnus tout seuls, pour une résolution de 16 384 pas au lieu
  de 128.
- Pad ou bouton d'une fonction marche / arrêt : **bascule** (chaque appui inverse) ou **suit la commande** (en
  marche tant qu'il est enfoncé, par exemple un kill façon DJ ; ou un interrupteur du contrôleur).

### Retour vers le contrôleur

Case **Retour vers le contrôleur** (profils qui le permettent, en marche par défaut pour ceux qui ont des voyants) :
dix fois par seconde, le plugin renvoie l'état des réglages, même changés ailleurs (page web, appli, préréglage).
Voyants des fonctions en marche, du préréglage en cours, de la bande choisie, de l'enregistrement et du « Rec »
armé ; anneaux des encodeurs ; curseurs motorisés remis à la valeur ; écran Mackie avec le nom et la valeur de la
fonction de chaque voie (celle du V-Pot pendant 2 s quand on le tourne). Une commande qui vient d'être bougée n'est
pas reprise pendant 0,4 s, pour ne pas lutter contre la main.

## Fonctions

| Fonction                        | Commande                                                                    |
|---------------------------------|-----------------------------------------------------------------------------|
| **Gain d'entrée, gain général** | Bouton rotatif : −24 à +12 dB par pas de 0,5 dB                             |
| **Bandes 1 à 4**                | Bouton rotatif : gain (±12 dB), fréquence (bornes de la bande, échelle logarithmique), largeur Q ; pad : kill, hors service |
| **Bande choisie**               | Quatre pads choisissent la bande ; trois boutons rotatifs règlent alors son gain, sa fréquence ou son Q, un pad son kill |
| **Bypass, égaliseur à plat**    | Pad : bypass marche / arrêt ; les 4 bandes à 0 dB, sans kill ni bande hors service ; préréglages 1 à 3 et Rec (1.4.0, plugin 1.1.0 ou plus) |
| **Égaliseur 10 bandes**         | Bouton rotatif : gain de chaque bande (±12 dB) ; pad : bypass, à plat, préréglages 1 à 3 et Rec (1.4.0) (si son plugin est activé) |
| **Filtre résonant** (1.2.0)     | Bouton rotatif : fréquence, résonance (0 à 100 %), gain ; pad : bypass, type suivant, pente 24 dB, préréglages 1 à 3 et Rec (1.4.0) ; **filtre 2** et **kill** de chaque filtre (1.6.0, plugin Filtre résonant 2.0) (si son plugin est activé) |
| **Sirène dub** (1.6.0)          | Pad **Sirène (tenir)** : sonne tant qu'il est enfoncé (renouvelé chaque seconde, relâchée par le Pi 2,5 s après si le plugin s'arrête) ; pad **Sirène maintenue** ; bouton rotatif : hauteur, vitesse, profondeur, glissé, relâchement, tonalité, niveau ; pad : forme suivante, modulation suivante, préréglages 1 à 3 et Rec (si son plugin est activé) |
| **Délai analogique** (1.6.0)    | Bouton rotatif : mélange, temps, répétitions, tonalité, coupe-bas, saturation, modulation ; pad : bypass, BBD, tap tempo, préréglages 1 à 3 et Rec (si son plugin est activé) |
| **Balayage DJ** (1.2.0)         | Un seul bouton rotatif ou curseur : au milieu filtre neutre, à gauche passe-bas de 20 kHz à 60 Hz, à droite passe-haut de 20 Hz à 10 kHz ; pris en direct, sans attendre que le bouton rejoigne la valeur ; avec un encodeur relatif (1.5.0), un cran fait 1 % de la course |
| **Écho et réverbération** (1.3.0) | Bouton rotatif : niveau, temps, répétitions, tonalité de l'écho ; niveau, taille, durée, amortissement, pré-délai de la réverbération ; pad : bypass, ping-pong, tap tempo, préréglages 1 à 5, Rec (puis un préréglage : l'enregistrer) (si son plugin est activé) |
| **Rec des préréglages** (1.4.0) | Chaque traitement a son Rec : Rec puis un pad de préréglage du même traitement enregistre (8 s pour choisir) ; un seul Rec armé à la fois |
| **Enregistreur**                | Pad : démarrer / arrêter, automatique marche / arrêt, nouveau fichier (s'il est installé et en marche) |

Les fonctions de l'égaliseur paramétrique agissent tant que le plugin *Égaliseur paramétrique* est activé (voir
[Égaliseur](Égaliseur)).

### Associations par défaut

Les profils reprennent les mêmes habitudes : les gains des 4 bandes sur les premiers curseurs (ou boutons), le gain
d'entrée et le gain général à côté, puis le balayage DJ, l'écho et la réverbération ; les kills et les bypass sur la
première rangée de pads ou de boutons, le choix de la bande sur la suivante, les préréglages et l'enregistreur
ensuite. Le dessin de la page montre la fonction exacte de chaque commande.

Pour les claviers à 8 boutons et 16 pads (MPK mini, Launchkey Mini) :
- **Boutons rotatifs** : K1 à K4 gain des bandes 1 à 4, K5 gain d'entrée, K6 gain général, K7 et K8 fréquence et Q
  de la bande choisie.
- **Pads, banque A** : 1 à 4 kill des bandes 1 à 4 ; 5 bypass ; 6 nouveau fichier ; 7 enregistrer / arrêter ;
  8 automatique.
- **Pads, banque B** : 1 à 4 choisissent la bande ; 5 égaliseur à plat.

Surfaces Mackie Control : voies 1 à 4 pour les bandes (curseur : gain ; V-Pot : fréquence ; MUTE : kill ; SOLO :
hors service ; SELECT : choisir la bande), voie 5 gain d'entrée et balayage DJ, voie 6 écho, voie 7 réverbération,
voie 8 gain et résonance du filtre, curseur master : gain général, molette : fréquence de la bande choisie, ● et ▶ :
enregistrer et automatique, F1 à F8 : préréglages.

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

- **Contrôleur** : *auto* (le premier branché, un contrôleur connu en priorité) ou une partie de son nom.
- **Boutons rotatifs** : **direct** (le réglage suit le bouton) ou **rattrapage** (le bouton n'agit qu'en passant
  par la valeur actuelle : pas de saut si le réglage a été changé depuis la page ou l'appli). Sans objet pour les
  encodeurs relatifs, et pour les commandes que le retour remet à la valeur (curseurs motorisés, anneaux).

Les associations des versions précédentes sont gardées : à la première connexion, celles qui avaient été apprises
passent au profil du contrôleur branché.

Les changements sont envoyés au plus 20 fois par seconde, appliqués en direct sans clic, et suivis aussitôt par la
console de la page web. Le plugin lit le MIDI brut d'ALSA, sans bibliothèque ; processeur négligeable.

Voir aussi : [Plugins](Plugins), [Égaliseur](Égaliseur), [Enregistreur](Plugin-Enregistreur).
