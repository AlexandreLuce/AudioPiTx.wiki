**En bref** : la page **http://audiopitx.local** (ou `http://IP-du-pi`) règle et surveille tout. Cinq onglets :
**Console** (son), **Statut** (flux), **Flux & réglages**, **Plugins**, **Système**. Elle s'affiche en français, en
anglais ou en allemand, dans tout navigateur récent, ordinateur ou téléphone.

## Repères communs

- **En-tête** : sous le nom AudioPiTx, le nom du Pi, son modèle et son adresse ; puis l'état des flux : une pastille par flux (**VBAN**, **Sendspin**, **DLNA**, **Snapcast**),
  puis **Santé** (incidents des flux en service sur la dernière minute : paquets perdus, débordements, recalages ;
  le détail flux par flux dans son infobulle, un clic ouvre l'onglet *Statut*) et **Connexion** (Wi-Fi et son signal,
  ou Ethernet ; temps de réponse de la box, mesuré par le Pi toutes les 10 s ; un clic ouvre l'onglet *Système*).
  Vert : tout va bien ; orange : à surveiller ; rouge : incidents. Un clic sur une pastille de flux ouvre sa zone.
  Liste **Français / English / Deutsch** : langue de la page. Bouton ⏻ : éteindre ou redémarrer le Pi.
- **Langue** : à la première visite, celle du navigateur (l'anglais s'il n'est ni en français ni en allemand) ; votre choix
  est ensuite retenu par ce navigateur. Il vaut pour la page et les cartes des plugins, messages du Pi compris. Restent en
  français : les journaux, ce wiki et les pages propres des plugins (enregistrements, télécommande, analyse, MIDI).
- **Onglets** : leur barre reste en haut de l'écran quand la page défile.
- **Zones repliables** : les zones des onglets *Flux & réglages*, *Plugins* et *Système* sont **réduites au
  départ** ; un clic sur l'en-tête (ou sa flèche) les déplie. Le navigateur retient celles que vous avez dépliées.
  Dans la *Console*, les cartes se replient et se déplacent (voir [Disposition de la console](#disposition-de-la-console)).
- **Aides** : les explications d'une zone sont repliées sous une pastille ⓘ titrée ; un clic les déplie.
- **Appliquer / Annuler** : chaque zone a son bouton **Appliquer**, actif seulement après une modification ;
  **Annuler** revient aux valeurs enregistrées.
- **Plusieurs pages ouvertes** (deux navigateurs, l'[appli Android](Appli-Android), le
  [contrôleur MIDI](Plugin-Surface-de-contrôle-MIDI)) : chacune suit en direct les changements faits ailleurs.

## Console

![Onglet Console : gain d'entrée, vumètres d'entrée et de sortie, égaliseur paramétrique, égaliseur 10 bandes](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-console.png)

### Vumètres

La carte **Niveaux** montre deux vumètres :
- **entrée** : le son de la carte ADC, après le gain d'entrée ;
- **sortie** : ce qui part sur le réseau, après tous les traitements et le gain général.

Chacun affiche la crête, le niveau moyen (RMS), la crête maintenue et un **voyant de saturation**. Visez des crêtes
d'entrée vers **−6 dBFS** ; en sortie, le voyant de saturation ne doit pas s'allumer.

Le voyant **BitPerfect**, en tête de la carte, s'allume quand la sortie du moteur est **identique au bit près** aux
24 bits de la carte ADC : gains d'entrée et de sortie à 0 dB, égaliseurs et filtre en bypass (ou absents). Éteint, son infobulle
dit ce qui recalcule le son. Les flux en 24 bits sans perte (VBAN 24 bits, Snapcast FLAC ou PCM, DLNA WAV ou FLAC,
Sendspin, écoute) transmettent alors le son de la carte tel quel.

### Gain d'entrée et gain général

Les cartes ADC n'ont pas de réglage de niveau : le bouton **Gain d'entrée** (à gauche des vumètres, −24 à +12 dB,
par pas de 0,5 dB, double-clic : 0 dB) relève une source trop faible, ou baisse une source trop forte. Il agit
**avant** les traitements et les vumètres d'entrée, et reste appliqué en bypass.

Le bouton **Gain général** (à droite des vumètres, mêmes plages) règle la **sortie** : il agit **après** tous les
traitements (égaliseurs, filtres, sirène, délai, écho et réverbération), juste avant les vumètres de sortie et les
flux, avec ou sans égaliseur, même en bypass. Il rattrape un égaliseur qui relève le niveau, ou baisse ce qui part
vers les lecteurs. Jusqu'à la page 2.33, il était dans la carte de l'égaliseur paramétrique et n'agissait qu'avec lui.

Le voyant rouge de l'entrée s'allume si la carte sature (baissez alors le niveau de la source : le gain n'y peut
rien) ou si le gain fait dépasser la pleine échelle (baissez le gain). Un gain numérique relève le bruit de fond
autant que le signal : il ne remplace pas une source au bon niveau.

### Écouter le flux

Le bouton **Écouter** joue dans le navigateur le flux exactement tel qu'il part sur le réseau (après égaliseur et
gain), avec un réglage de volume. Retard : environ 0,25 s jusqu'aux haut-parleurs de l'ordinateur (mesuré sous
Windows avec Edge) ; il augmente de lui-même après une coupure si le réseau est irrégulier. Débit : environ
4,6 Mbit/s en 96 kHz / 24 bits stéréo (réseau local, pas une connexion lente). Sans auditeur, rien n'est copié.

### Traitements du son et enregistreur

Chaque traitement du son est un plugin : sa carte apparaît dans la console tant qu'il est activé. Sans aucun, la
console le rappelle, avec un lien vers l'onglet *Plugins*.
- **Égaliseur paramétrique** 4 bandes : voir [Égaliseur](Égaliseur).
- **Égaliseur 10 bandes** : voir [Égaliseur 10 bandes](Plugin-Égaliseur-10-bandes).
- **Filtre résonant** (deux filtres, un kill chacun) : voir [Filtre résonant](Plugin-Filtre-résonant).
- **Sirène dub** : voir [Sirène dub](Plugin-Sirène-dub).
- **Délai analogique** : voir [Délai analogique](Plugin-Délai-analogique).
- **Écho et réverbération** : voir [Écho et réverbération](Plugin-Écho-et-réverbération).
- **Enregistreur**, au-dessus des vumètres, si son plugin est en marche : voir [Enregistreur](Plugin-Enregistreur).

Toutes ces cartes ont le même en-tête : **préréglages** 1-2-3 et **Rec**, l'icône **↺** (réglages par défaut, ou
égaliseur à plat ; deux appuis : le premier arme le bouton 3 s ; jamais le bypass ni les préréglages ; son survol
dit ce qu'elle remet) et le **Bypass**. Pour le direct, les cartes ne montrent que ce qui sert à jouer : les
explications sont au survol des boutons ou dans ce wiki, et seules les alertes utiles (saturation, auto-oscillation)
s'affichent en texte.

### Disposition de la console

- **Replier** : les cartes des traitements du son (égaliseurs, filtre, écho et réverbération) se réduisent à leur
  ligne de titre, de la hauteur de celle de l'enregistreur, d'un clic sur le titre (flèche ⌄). Leurs boutons de titre
  (**Bypass**, préréglages, **↺**…) restent à portée.
- **Déplacer** : la poignée ⠿, à gauche du titre de chaque carte (visible au survol à la souris), se glisse vers le
  haut ou le bas. Pendant le geste, toutes les cartes se réduisent à leur titre pour tenir dans l'écran. Au clavier :
  la touche Tab jusqu'à la poignée, puis les flèches haut et bas.
- Le navigateur retient l'ordre et les cartes repliées ; une nouvelle carte (plugin ajouté) prend sa place habituelle.
- Les indicateurs de bande des égaliseurs ne sont calculés par le Pi que si l'un d'eux est déplié dans la console
  affichée : les replier allège le processeur (voir [Mesures](Mesures)).

## Statut

![Onglet Statut : une rangée par flux (VBAN, Sendspin, DLNA) et Raspberry Pi](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-statut.png)

Une rangée par flux :
- **VBAN** : paquets par seconde (attendu ≈ 401,7/s à 96 kHz en 24 bits, 375/s en 16 bits), débit, incidents
  (paquets perdus quand le réseau est trop lent, envois refusés, débordements de la capture) ;
- **Sendspin** : connexion à Music Assistant, blocs audio par seconde, signal ;
- **DLNA** : lecteurs à l'écoute, débit, paquets perdus ;
- **Snapcast** : lecteurs à l'écoute, écart d'horloge de la carte (ppm) et trames corrigées, incidents ;
- **Santé des flux** : le même bilan que la pastille *Santé* de l'en-tête (incidents de la dernière minute) ;
- **Raspberry Pi** : processeur utilisé par le moteur audio et le flux VBAN, température, durée d'émission.

Un flux arrêté ou désactivé se réduit à sa ligne de titre ; un clic dessus ouvre ses réglages.

## Flux & réglages

![Onglet Flux & réglages : chaîne audio, zones Source audio, Flux VBAN, Flux Sendspin et Flux DLNA](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-flux.png)

En haut, la **chaîne audio** (entrée → traitements → VBAN / Sendspin / DLNA / Snapcast) résume l'état de chaque étage ;
le nœud **Traitements** donne une ligne par traitement en service (égaliseurs, filtres, sirène, délai, effets, gain
d'entrée), sans ascenseur à toutes les largeurs d'écran. Un clic mène à ses réglages. Puis une zone par élément, chacune de sa couleur :

1. **Source audio** (ambre, commune à tous les flux) : carte de capture, **carte ADC** (*Automatique*), **fréquence**,
   tampon ALSA (marge contre les débordements, sans retard ajouté) et période
   ALSA (*Auto* : 256 trames, soit 2,7 ms de retard de capture à 96 kHz).
2. **Flux VBAN** (turquoise) : voir [Flux VBAN](Flux-VBAN).
3. **Flux Sendspin** (violet) : voir [Flux Sendspin](Flux-Sendspin).
4. **Flux DLNA** (rose) : voir [Flux DLNA](Flux-DLNA).
5. **Flux Snapcast** (orange) : serveur, lecteurs (volume, coupure, retard propre), voir [Flux Snapcast](Flux-Snapcast).

**Appliquer la source** redémarre le moteur audio : une à deux secondes de coupure, sur tous les flux, qui
reprennent seuls. Résolution et canaux sont dans la zone Flux VBAN (depuis le moteur audio 2.0) : les autres flux reçoivent
toujours le flux commun en 24 bits stéréo.

## Plugins

Plugins installés (état, réglages, actions, journal) et catalogue : voir [Plugins](Plugins).

## Système

![Onglet Système : émetteur, Raspberry Pi (écritures sur la carte, alimentation), Wi-Fi, sauvegarde de la configuration, capture ALSA, émetteur en cours et journal](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-systeme.png)

- **Émetteur** : démarrer, arrêter, redémarrer. L'arrêter coupe tous les flux, l'écoute et les plugins ; pour
  n'arrêter que l'envoi VBAN, utilisez l'interrupteur de la zone *Flux VBAN*.
- **Raspberry Pi** : modèle, système, mémoire, place libre et **écritures sur la carte SD**, **clé ou disque
  USB** (nom, format, place libre ; **Éjecter** avant de la retirer, **Monter de nouveau**), **alimentation**
  (sous-tension détectée) ; **Redémarrer** et **Éteindre**. La clé sert aux plugins, comme
  l'[Enregistreur](Plugin-Enregistreur#sur-une-clé-usb).
- **Wi-Fi** (Pi avec Wi-Fi) : voir [Wi-Fi](WiFi).
- **Mises à jour** : version installée, dernière version publiée et ce qu'elle change, **Vérifier maintenant**,
  **Installer la mise à jour**, **Réinstaller la version précédente**, vérification quotidienne (à couper si
  besoin). Voir [Installation et mise à jour](Installation-et-mise-à-jour#depuis-la-page-web).
- **Rapport anonyme** (page 2.30.0 ou plus) : la configuration du Pi en quelques lignes (matériel, versions, flux et
  plugins en marche, santé), affichée en entier, à **Copier** ou à joindre d'un clic à un **retour d'essai sur
  GitHub**. Le Pi n'envoie rien. Voir [Participer](Participer#faire-un-retour-dessai).
- **Sauvegarde de la configuration** : voir [Sauvegarde et entretien](Sauvegarde-et-entretien).
- **Détails techniques** : paramètres réels de la capture ALSA, moteur audio et flux VBAN en cours (versions,
  carte ADC, flux commun, format VBAN, tampon, paquets envoyés), journal du moteur et du flux VBAN.

Le pied de page indique les versions : AudioPiTx, page web, moteur audio, passerelles.
