**En bref** : AudioPiTx est en **version 0.9** : il fonctionne, mais n'a été essayé que sur quelques
configurations. Le plus utile aujourd'hui est de l'**essayer sur votre matériel** et de raconter ce qui s'est passé,
même si tout a marché.

## Faire un retour d'essai

Le plus simple (page 2.30.0 ou plus) : onglet **Système**, zone **Rapport anonyme**, **Préparer le rapport** puis
**Ouvrir un retour d'essai sur GitHub**. Le formulaire s'ouvre dans votre navigateur avec la version, le Pi, la carte
et le rapport déjà remplis ; il reste à préciser le modèle de la carte et à dire ce qui a marché. Le rapport ne
contient ni nom, ni adresse, ni réseau Wi-Fi, ni mot de passe, ni réglage, et c'est vous qui l'envoyez : le Pi
n'envoie rien.

Sinon, [ouvrez une issue « Retour d'essai »](https://github.com/AlexandreLuce/AudioPiTx/issues/new/choose) avec :
- le **modèle de Pi** et le système (32 ou 64 bits) ;
- la **carte ADC** (modèle, vendeur, photo si possible) et la fréquence utilisée ;
- les **flux** utilisés (VBAN, Sendspin, DLNA, Snapcast) et les **lecteurs** (Music Assistant et sa version, modèle d'ampli,
  de TV, logiciel…) ;
- ce qui a marché, ce qui n'a pas marché, et le journal en cas d'erreur ;
- si vous avez le plugin [Analyse audio](Plugin-Analyse-audio) : le bruit de fond à vide, le rapport signal/bruit,
  la distorsion d'un sinus de test.

Ces retours alimentent la liste du matériel essayé ([Matériel](Matériel)), des lecteurs DLNA
([Flux DLNA](Flux-DLNA#lecteurs-testés-ou-connus)) et les [Mesures](Mesures).

## Signaler un problème

[Ouvrez une issue « Problème »](https://github.com/AlexandreLuce/AudioPiTx/issues/new/choose) : modèle de Pi, carte
ADC, version d'AudioPiTx (pied de page de la page web), ce que vous avez fait, ce qui se passe, et le journal (onglet
*Système*, ou `journalctl -u audiopitx-engine -u audiopitx-vban`). Consultez d'abord le [Dépannage](Dépannage).

Faille de sécurité : voir [Sécurité](Sécurité#signaler-une-faille).

## Proposer une idée

Ouvrez une issue pour en discuter. Les grands chantiers prévus sont dans la
[feuille de route](https://github.com/AlexandreLuce/AudioPiTx/blob/main/TODO.md) : mesures de la carte PCM1802,
plugin filtre résonant.

## Contribuer au code

- **Organisation** : voir [Fonctionnement interne](Fonctionnement-interne).
- **Langue** : interface, messages, commentaires et documentation en français.
- **Dépendances** : la page web, la passerelle DLNA et la bibliothèque des plugins n'utilisent que la bibliothèque
  standard de Python ; l'émetteur, seulement alsa-lib. Une fonction qui demande une bibliothèque a sa place dans un
  plugin.
- **Fins de ligne** : LF partout (imposé par `.gitattributes`).
- **Essais** : sur un vrai Pi avant toute proposition ; les égaliseurs ont leurs tests
  (`gcc -O2 -o /tmp/test_dsp emitter/test_dsp.c -lasound -lm && /tmp/test_dsp`).
- **Versions** : changer le numéro d'un composant (page web, moteur, flux, SDK, plugin) quand il change, puis
  régénérer le manifeste `release.json` : `python3 web/audiopitx_update.py --manifest . release.json`
  (`--check-manifest` vérifie qu'il est à jour). C'est lui que les Pi comparent à leur installation pour proposer
  une mise à jour : sans lui, une version republiée sous le même numéro passe inaperçue.
- **Proposition** : une *pull request* par sujet, en expliquant ce qui a été essayé, sur quel Pi.

Un plugin est le moyen le plus simple d'ajouter une fonction sans toucher au reste :
[Écrire un plugin](Écrire-un-plugin).

## Appli Android

L'appli [Companion](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion) a son propre dépôt : retours et
problèmes de l'appli dans ses issues.

## Documentation

Une erreur, un passage obscur dans ce wiki ? Signalez-le dans une issue.
