## À quoi sert AudioPiTx ?

À écouter une source **analogique** (platine vinyle avec préampli, lecteur CD, cassette, TV, radio…) sur les
lecteurs **réseau** de la maison : enceintes et groupes de Music Assistant, lecteurs DLNA et Snapcast, navigateur, téléphone,
salon Discord. Il peut aussi l'enregistrer et la mesurer.

## Faut-il Music Assistant ?

Non. Avec Music Assistant, le Pi devient une source de plus (flux [VBAN](Flux-VBAN) ou [Sendspin](Flux-Sendspin)),
avec l'écoute synchronisée dans plusieurs pièces. Sans lui, le [flux DLNA](Flux-DLNA) joue directement sur un PC
Windows, Volumio, un ampli réseau ou une TV ; le [flux Snapcast](Flux-Snapcast) joue au même instant dans plusieurs
pièces ; la page web comme l'[appli Android](Appli-Android) savent écouter le flux.

## Quel Raspberry Pi choisir ?

Un **Pi 2** suffit (environ 15 % d'un cœur pour l'émetteur et l'égaliseur). Un **Pi 3 ou plus** ajoute le Wi-Fi
et laisse de la marge pour les plugins gourmands (Discord, analyse audio). Le **Pi 5** ne fonctionne qu'avec une
carte à quartz (WM8782). Voir [Matériel](Matériel).

## Quelle carte ADC ?

**WM8782 avec quartz** dans le doute : tous les Pi, aucune soudure. **PCM1802 sans quartz** : très répandue et bon
marché, mais pas sur Pi 5 et avec quelques ponts à souder. Comparatif : [Matériel](Matériel#carte-adc--laquelle-choisir-).

## Puis-je brancher ma platine vinyle directement ?

Non : la carte attend un **niveau ligne**. Une cellule phono a besoin d'un **préampli phono** (intégré à certaines
platines, ou dans l'ampli : prenez sa sortie *Rec Out* ou *Tape Out*).

## Quelle qualité ?

Jusqu'à **96 kHz / 24 bits** stéréo, transmis sans conversion en VBAN, Sendspin, DLNA (WAV ou FLAC) et Snapcast (FLAC). Égaliseur en
bypass et gain à 0 dB, le son est identique au bit près à ce que fournit la carte. La qualité dépend surtout de la
carte ADC et de la source : les mesures de référence sont en cours ([Mesures](Mesures)).

## Quel retard ?

- Capture : 2,7 ms.
- Écoute dans le navigateur : environ 0,25 s.
- DLNA : de 0,1 s (Volumio) à 1,3 s (Lecteur Windows Media), selon le lecteur ([Flux DLNA](Flux-DLNA#retard)).
- Snapcast : le retard de lecture choisi, 1 s par défaut, le même pour tous les lecteurs ([Flux Snapcast](Flux-Snapcast#retard)).
- Music Assistant : selon ses lecteurs et ses réglages.

AudioPiTx convient à l'écoute ; pour un retour de scène en direct, le retard des lecteurs réseau est trop grand.

## Plusieurs flux à la fois ?

Oui : VBAN, Sendspin, DLNA (plusieurs lecteurs), Snapcast, l'écoute dans le navigateur et les plugins reçoivent le même son en
même temps.

## Wi-Fi ou Ethernet ?

L'**Ethernet** est conseillé, surtout en 96 kHz / 24 bits. Le Wi-Fi fonctionne (Pi 3, 4, 5) ; AudioPiTx coupe son
économie d'énergie, et ouvre un [point d'accès de secours](WiFi) si le Pi perd son réseau.

## Faut-il un accès internet ?

Pour l'installation et les mises à jour (paquets, passerelle Sendspin, dépendances des plugins), et pour le plugin
Discord. Le reste fonctionne sur le réseau local seul.

## La carte SD va-t-elle s'user ?

Très peu : environ 5 Mo écrits par jour en marche normale. Seul l'enregistrement écrit beaucoup. Voir
[Sauvegarde et entretien](Sauvegarde-et-entretien#carte-sd--limiter-lusure).

## Est-ce sûr sur mon réseau ?

Les services exposés tournent sans droits et la page refuse les attaques par un site extérieur ; ajoutez un mot de
passe si le réseau est partagé. Voir [Sécurité](Sécurité).

## La page existe-t-elle en anglais ?

Pas encore : la page, l'appli et cette documentation sont en français. Le
[README](https://github.com/AlexandreLuce/AudioPiTx#readme) a un résumé en anglais.

## Pourquoi la version 0.9 ?

AudioPiTx fonctionne au quotidien, mais n'a été essayé que sur quelques configurations. La 1.0 viendra avec les
essais d'autres utilisateurs et la fin de la
[feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md). Vous pouvez aider :
[Participer](Participer).
