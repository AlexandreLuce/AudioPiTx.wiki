**En bref** : AudioPiTx est en **version 0.9** : il fonctionne, mais n'a été essayé que sur quelques
configurations. Le plus utile aujourd'hui est de l'**essayer sur votre matériel** et de raconter ce qui s'est passé,
même si tout a marché.

## Faire un retour d'essai

Le plus simple (page 2.30.0 ou plus) : onglet **Système**, zone **Rapport anonyme**, **Préparer le rapport** puis
**Ouvrir un retour d'essai sur GitHub**. Le formulaire s'ouvre dans votre navigateur avec la version, le Pi, la carte
et le rapport déjà remplis ; il reste à préciser le modèle de la carte et à dire ce qui a marché. Le rapport ne
contient ni nom, ni adresse, ni réseau Wi-Fi, ni mot de passe, ni réglage, et c'est vous qui l'envoyez : le Pi
n'envoie rien.

Exemple, le rapport du Pi 3 de test (page 2.30.2) : c'est tout ce qu'il contient.

```
Rapport anonyme AudioPiTx (format 1, 2026-12-23)
AudioPiTx : 0.9.3 · page 2.30.2 · moteur 2.5.0
Autres composants : DLNA 1.3.0, SDK des plugins 1.4.0, Sendspin 1.2.0, Snapcast 1.1.0, flux VBAN 1.0
Pi : Raspberry Pi 3 Model B Rev 1.2 · 1 Go · aarch64 · Debian GNU/Linux 13 (trixie) · noyau 6.18.65+rpt-rpi-v8
Capture : I2SADC · carte à quartz · 96 kHz · S32_LE
Cartes son : I2S-ADC (simple-card), vc4-hdmi
Flux : VBAN arrêté (24I) · Sendspin arrêté · DLNA en marche (wav) · Snapcast arrêté
Plugins : analyzer 1.2.0 (arrêté), bluetooth 0.1.0, discord 1.0.1 (arrêté), echo 1.0.0, eq10 1.1.0 (arrêté), filter 1.1.0, ir 1.0.0 (arrêté), midi 1.5.1, peq 1.1.0 (arrêté), recorder 1.3.0 (arrêté), wled 1.0.1, zerotier 0.1.0 (arrêté)
Réseau : Wi-Fi
Santé : allumé depuis 0,6 j · 0 débordement(s) de la capture · moteur redémarré 0 fois · alimentation : rien à signaler · 48 °C
```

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
émetteur Bluetooth à finir, puis tout ce qu'il manque pour la 1.0 (essais dans la durée, contrôles automatiques,
sécurité, essais par d'autres).

## Contribuer au code

- **Organisation** : voir [Fonctionnement interne](Fonctionnement-interne).
- **Langue** : interface, messages, commentaires et documentation en français. La page web est aussi traduite en anglais et
  en allemand : chaque texte nouveau ou changé de la page, d'un `plugin.json` ou d'un message du serveur va dans
  `web/lang/en.json` et `web/lang/de.json` (le texte français est la clé, `{0}`, `{1}`… ses parties variables).
  `python3 tools/langues.py` dit ce qui manque ou ne sert plus.
- **Dépendances** : la page web, la passerelle DLNA et la bibliothèque des plugins n'utilisent que la bibliothèque
  standard de Python ; l'émetteur, seulement alsa-lib. Une fonction qui demande une bibliothèque a sa place dans un
  plugin.
- **Fins de ligne** : LF partout (imposé par `.gitattributes`).
- **Essais** : sur un vrai Pi avant toute proposition, puis les [contrôles automatiques](#contrôles-automatiques)
  (`sh tools/verifier.sh`, sur le Pi ou un PC Linux).
- **Versions** : changer le numéro d'un composant (page web, moteur, flux, SDK, plugin) quand il change, puis
  régénérer le manifeste `release.json` : `python3 web/audiopitx_update.py --manifest . release.json`
  (`--check-manifest` vérifie qu'il est à jour). C'est lui que les Pi comparent à leur installation pour proposer
  une mise à jour : sans lui, une version republiée sous le même numéro passe inaperçue.
- **Proposition** : une *pull request* par sujet, en expliquant ce qui a été essayé, sur quel Pi.

Un plugin est le moyen le plus simple d'ajouter une fonction sans toucher au reste :
[Écrire un plugin](Écrire-un-plugin).

## Contrôles automatiques

À chaque poussée sur `main`, à chaque *pull request* et à chaque tag, GitHub Actions lance les contrôles
(onglet [Actions](https://github.com/AlexandreLuce/AudioPiTx/actions)) ; une erreur y est vue avant d'être publiée.
Ce sont les étapes de [`tools/verifier.sh`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/tools/verifier.sh),
qu'on peut lancer aussi sur un Pi (dépôt cloné ou dossier copié, sans droits root) : `sh tools/verifier.sh`, ou
seulement certaines étapes (`sh tools/verifier.sh python api`).

| Étape     | Ce qui est vérifié |
|-----------|--------------------|
| `c`       | Moteur audio et flux VBAN compilés avec les options d'`install.sh`, **avertissements bloquants**, pour trois cibles : armhf avec NEON (Pi 2, 3, Zero 2 en 32 bits), armhf sans NEON, arm64 ; overlays de la carte ADC (`dtc`) ; tests du traitement (`test_dsp` : gain, égaliseurs, filtres, kills, délai, écho, sirène, trame I2S décalée…) et du flux commun (`test_bus`), lancés sous QEMU sur GitHub |
| `python`  | Compilation de tous les fichiers Python ; tests sans matériel : lecteur du flux commun, rapport anonyme (aucune donnée personnelle), choix du codec et connexion Bluetooth, protocoles infrarouges |
| `api`     | La page web démarrée sur une fausse arborescence ([`tools/test_api.py`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/tools/test_api.py)) : chaque route GET et POST, valeurs refusées et bornes, en-tête `X-AudioPiTx`, mot de passe, contrôle du nom d'hôte (421), jeton des plugins, JSON abîmé, vumètres et écoute en continu. Les commandes système (`systemctl`, `nmcli`…) sont remplacées par des leurres qui notent leurs appels : le test vérifie aussi que chaque réglage redémarre le bon service, et rien d'autre |
| `plugins` | Chaque `plugin.json` lu par le même contrôle que la page, `id` identique au nom du dossier |
| `shell`   | `shellcheck` sur `install.sh` et les scripts |
| `release` | `release.json` identique au manifeste régénéré : simple avertissement entre deux releases, **bloquant sur un tag**, qui doit aussi être la version du projet (`v` + `RELEASE`) |

L'[appli Android](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion) est compilée de même (version debug)
à chaque poussée sur son dépôt.

## Publier une version

Liste de contrôle avant chaque release, dans l'ordre :

1. **Contrôles automatiques** verts sur `main`, et `sh tools/verifier.sh` sur un vrai Pi en 32 bits et un en
   64 bits (les tests de `test_bus` suivent l'horloge réelle : un vrai Pi reste la référence).
2. **Versions** : chaque composant changé a son nouveau numéro, `RELEASE` de `web/audiopitx_web.py` est la
   nouvelle version, puis `python3 web/audiopitx_update.py --manifest . release.json`.
3. **Installation neuve** : carte SD neuve (Raspberry Pi OS Lite trixie), `install.sh` ([Démarrage
   rapide](Démarrage-rapide)) ; la page s'ouvre, la carte ADC est reconnue, le son arrive sur les vumètres.
4. **Mise à jour depuis la release précédente** : un Pi resté sur la version précédente, carte *Mises à jour* de
   l'onglet Système, *Installer* ; réglages (égaliseurs, flux, mot de passe, Wi-Fi) et plugins conservés.
5. **Retour en arrière** : *Réinstaller la version précédente* sur ce même Pi, puis de nouveau la mise à jour ;
   réglages intacts à chaque fois.
6. **Écoute sur chaque flux**, une minute au moins, sans coupure : VBAN et Sendspin dans Music Assistant, un lecteur
   DLNA, Snapcast, l'écoute dans le navigateur et dans l'appli Android.
7. **Robustesse** : `services rafale malforme` de l'[outil des essais](Essais-de-robustesse), sans débordement.
8. **Numéro** : toujours plus haut que celui des versions déjà installées ; un Pi refuse une version au numéro plus
   bas, protection contre un retour en arrière.
9. **Publication** : tag `vX.Y.Z` (les contrôles vérifient alors `release.json` et le tag), release
   GitHub avec ses notes, puis **archive signée** jointe à la release : `sh tools/signer_release.sh vX.Y.Z --envoyer`,
   sur le PC qui garde la clé (jamais sur GitHub) ; sans elle, les Pi refusent d'installer la version depuis la page.
   Appli Companion au même numéro si elle a changé.

## Appli Android

L'appli [Companion](https://github.com/AlexandreLuce/AudioPiTx-AndroidCompanion) a son propre dépôt : retours et
problèmes de l'appli dans ses issues.

## Documentation

Une erreur, un passage obscur dans ce wiki ? Signalez-le dans une issue.
