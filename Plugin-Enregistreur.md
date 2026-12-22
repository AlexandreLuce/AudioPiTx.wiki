**En bref** : enregistre l'entrée sur la carte SD ou sur une **clé USB**, en **FLAC** (sans perte, par défaut) ou en **WAV**, au format de
la source. Démarrage **automatique** quand le son arrive (avec quelques secondes de pré-enregistrement pour ne pas
couper le début) ou **à la demande**. Fichiers découpés, plus anciens effacés au-delà de la place permise.

## Réglages

| Réglage                                    | Par défaut | Rôle                                                       |
|--------------------------------------------|------------|------------------------------------------------------------|
| Démarrage                                  | Automatique | *Automatique* : quand le son arrive ; *À la demande* : boutons. État au lancement du plugin |
| Support des enregistrements                | Carte SD   | *Carte SD du Pi*, ou *Clé ou disque USB* branché sur le Pi : voir [Sur une clé USB](#sur-une-clé-usb) |
| Format des fichiers                        | FLAC       | FLAC : environ deux fois plus petit, deux fois moins d'écritures sur la carte |
| Compression FLAC (0 à 8)                   | 5          | Plus haut : fichiers un peu plus petits, plus de calcul    |
| Seuil de présence du son (dBFS)            | −50        | Déclenchement de l'automatique                             |
| Arrêt après un silence de (s)              | 30         | Mode automatique                                           |
| Pré-enregistrement (s)                     | 2          | 0 à 10 s gardées avant le déclenchement                    |
| Durée d'un fichier (min)                   | 60         | Au-delà, l'enregistrement continue dans un nouveau fichier |
| Place maximale des enregistrements (Go)    | 2          | Les plus anciens sont effacés au-delà (sur le support choisi) |
| Place à laisser libre sur le support (Mo)  | 500        | L'enregistrement s'arrête avant                            |
| Port de la page des enregistrements        | 8940       |                                                            |

## Piloter l'enregistrement

Tant que le plugin est **en marche** (qu'il enregistre ou non), la **console** de la page web montre ses commandes
au-dessus des vumètres : statut, détail (durée, taille et fichier pendant l'enregistrement ; seuil et place libre
sinon), boutons et lien **Fichiers** vers sa page. Mêmes commandes dans la carte du plugin (onglet *Plugins*), sur
sa page, dans l'[appli Android](Appli-Android) et sur les pads d'un [contrôleur MIDI](Plugin-Surface-de-contrôle-MIDI).
Aucune ne redémarre le plugin.

| Statut         | Signification                                                                             |
|----------------|-------------------------------------------------------------------------------------------|
| **En cours**   | Un fichier s'écrit (voyant rouge clignotant)                                              |
| **En attente** | L'automatique démarrera au son (au-dessus du seuil) ; ou **Enregistrer** attend le son de l'émetteur |
| **En pause**   | **Arrêter** pendant le son, en automatique : reprise au prochain son, après un silence    |
| **Arrêt**      | Rien ne démarrera seul (automatique suspendu, ou démarrage *à la demande*)                |

| Bouton                      | Effet                                                                                  |
|-----------------------------|----------------------------------------------------------------------------------------|
| **Enregistrer / Démarrer**  | Enregistre tout de suite, même sans son, jusqu'à **Arrêter**                           |
| **Arrêter**                 | Termine le fichier. En automatique, pendant le son : reprise seulement après un silence (sinon il redémarrerait aussitôt) |
| **Nouveau fichier**         | Coupe le fichier en cours et continue dans un nouveau, sans perdre un échantillon      |
| **Suspendre l'automatique** | Plus de démarrage sur le son (l'enregistrement automatique en cours s'arrête)          |
| **Reprendre l'automatique** | Démarrage sur le son de nouveau actif                                                  |
| **Éjecter la clé USB**      | Ferme le fichier en cours, puis démonte la clé : elle peut être retirée                |

> Le réglage *Démarrage* ne fixe que l'état **au lancement** du plugin : après une mise à jour ou un redémarrage du
> plugin réglé en *Automatique*, l'automatique reprend. Suspendez-le de nouveau si besoin.

## Récupérer les fichiers

Page du plugin (lien **Ouvrir sa page**, ou **Fichiers** dans la console ; port 8940) : enregistrements de la carte
SD et de la clé USB, chacun avec sa place libre, **Télécharger**, **Effacer**, et les mêmes boutons de commande. La
liste de la carte SD reste affichée tant qu'elle contient des fichiers, même après le passage à la clé. La page est
protégée par le mot de passe de la page web s'il y en a un.

Une clé peut aussi être lue directement sur un ordinateur : les fichiers sont dans `AudioPiTx/Enregistrements`.

## Sur une clé USB

Réglage **Support des enregistrements** → *Clé ou disque USB*. La carte SD ne s'use plus, et la place n'est
limitée que par la clé.

- **Formats** : FAT32, exFAT ou ext4 (la première partition lisible). Une clé neuve est en général en FAT32 ou
  exFAT : rien à faire. NTFS n'est pas pris en charge : formatez la clé en exFAT. Une clé de 32 Go tient environ
  25 h en FLAC 96 kHz / 24 bits.
- **Branchement** : la clé est montée toute seule en quelques secondes, au démarrage du Pi ou à chaud. L'onglet
  *Système* l'affiche (nom, format, place libre). Une seule clé est utilisée à la fois.
- **Retrait** : appuyez d'abord sur **Éjecter la clé USB** (carte du plugin, sa page, ou onglet *Système*) et
  attendez « vous pouvez la retirer ». Le fichier en cours est fermé proprement, l'enregistreur revient à l'**Arrêt**
  (automatique suspendu). **Monter de nouveau** (onglet *Système* ou page du plugin) la reprend sans la débrancher.
- **Retirée sans éjecter** : l'enregistrement s'arrête dans la seconde et l'enregistreur revient à l'Arrêt, mais
  les dernières secondes (jusqu'à une trentaine) restées en mémoire sont perdues : le dernier fichier est tronqué
  (la plupart des lecteurs le lisent jusqu'à la coupure). Windows peut proposer de réparer la clé : acceptez.
- **Sans clé** : rien n'est enregistré, rien n'est écrit sur la carte SD à la place. La console l'indique
  (« Clé USB absente ou inutilisable : rien n'est enregistré »). Rebranchez-la, puis **Démarrer** ou **Reprendre l'automatique**.

Le plugin n'a accès qu'à la clé (dossier `AudioPiTx`), pas au reste du système : voir
[Plugins](Plugins#sécurité).

## Place et usure de la carte

- 96 kHz / 24 bits : environ **2 Go par heure en WAV**, 1 à 1,4 Go en FLAC.
- Sur la carte SD, en automatique plusieurs heures par jour, la carte s'use : préférez une
  [clé USB](#sur-une-clé-usb), ou une carte d'endurance (« High Endurance »). Voir
  [Sauvegarde et entretien](Sauvegarde-et-entretien#carte-sd--limiter-lusure).
- En FLAC, le fichier est encodé au fil de l'eau par le programme `flac` (installé avec le plugin) ; après une
  coupure de courant, il reste lisible.

Processeur, sur un Pi 2 : 17 % d'un cœur en WAV, 33 % en FLAC (niveau 5).

Voir aussi : [Plugins](Plugins).
