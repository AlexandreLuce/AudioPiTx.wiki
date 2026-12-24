**AudioPiTx** transforme un Raspberry Pi équipé d'une petite carte de conversion analogique-numérique (ADC) en
**entrée ligne réseau** : une platine vinyle (avec son préampli), un lecteur CD, une platine cassette ou la sortie
audio d'une TV, branchés au Pi, deviennent une source écoutable sur tous les lecteurs de la maison, avec ou sans
[Music Assistant](https://music-assistant.io/).

![La console d'AudioPiTx : gain d'entrée, vumètres d'entrée et de sortie, égaliseur paramétrique et égaliseur 10 bandes](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/interface-console.png)

![Chaîne audio d'AudioPiTx : source au niveau ligne, carte ADC WM8782 ou PCM1802 reliée en I2S au Raspberry Pi 2 à 5 (moteur audio : gain, égaliseurs, effets, flux commun), puis VBAN (UDP 6980) et Sendspin (TCP 8928) vers Music Assistant, DLNA (TCP 8930) vers les lecteurs DLNA, Snapcast (TCP 1704) vers des lecteurs synchronisés, écoute dans le navigateur et l'appli Android, plugins (enregistreur, analyse, Discord)](https://raw.githubusercontent.com/AlexandreLuce/AudioPiTx/main/docs/img/schema-chaine.svg)

> **Version 0.9 (préversion).** AudioPiTx tourne au quotidien sur les Pi de test, mais n'a pas encore été essayé
> sur assez de configurations différentes pour être déclaré prêt pour la production. Vos essais nous aident :
> voir [Participer](Participer).

## Par où commencer ?

| Vous voulez…                                   | Lisez                                                                 |
|------------------------------------------------|-----------------------------------------------------------------------|
| Savoir si AudioPiTx est fait pour vous         | [Questions fréquentes](Questions-fréquentes), puis [Matériel](Matériel) |
| Monter et installer votre premier émetteur     | **[Démarrage rapide](Démarrage-rapide)** : du carton au premier son, pas à pas |
| Écouter dans Music Assistant                   | [Flux VBAN](Flux-VBAN) ou [Flux Sendspin](Flux-Sendspin)              |
| Écouter sans Music Assistant                   | [Flux DLNA](Flux-DLNA), [Flux Snapcast](Flux-Snapcast) (plusieurs pièces synchronisées), ou l'écoute dans le navigateur ([Page web](Page-web)) |
| Régler le son                                  | [Page web](Page-web) (gain d'entrée, vumètres), [Égaliseur](Égaliseur), [Filtre résonant](Plugin-Filtre-résonant), [Écho et réverbération](Plugin-Écho-et-réverbération) |
| Ajouter une fonction (enregistrer, mesurer…)   | [Plugins](Plugins)                                                    |
| Résoudre un problème                           | [Dépannage](Dépannage)                                                |
| Comprendre un terme (I2S, dBFS, VBAN…)         | [Glossaire](Glossaire)                                                |
| Écrire un plugin ou contribuer au code         | [Écrire un plugin](Écrire-un-plugin), [Fonctionnement interne](Fonctionnement-interne) |

## Ce que fait AudioPiTx

- **Quatre flux réseau, utilisables ensemble** : VBAN et Sendspin pour Music Assistant, DLNA pour les lecteurs du
  réseau (PC Windows, Volumio, amplis et TV), Snapcast pour jouer au même instant dans plusieurs pièces.
- **Haute résolution** : jusqu'à 96 kHz / 24 bits stéréo, transmis sans conversion.
- **Réglage du son** : gain d'entrée, vumètres et, en plugins, égaliseur paramétrique 4 bandes, égaliseur graphique
  10 bandes et filtre résonant, appliqués en direct et sans clic. Un voyant **BitPerfect** dit quand rien ne touche
  au son.
- **Page web** (sur le Pi, port 80) : tout se règle depuis un navigateur, y compris l'**écoute du flux**.
- **Appli Android** [Companion](Appli-Android) : pilote tous les émetteurs depuis un téléphone.
- **Wi-Fi** géré depuis la page, avec un **point d'accès de secours** si le Pi perd son réseau.
- **Plugins** : enregistreur, analyse audio, contrôleur MIDI, télécommande infrarouge de l'ampli, diffusion
  Discord, rubans LED WLED au rythme de la musique, émetteur Bluetooth (expérimental), accès à distance par
  ZeroTier, alerte vers Home Assistant…
- **Léger** : un Raspberry Pi 2 suffit (environ 15 % d'un cœur).

## Toutes les pages

**Démarrer** : [Démarrage rapide](Démarrage-rapide) · [Matériel](Matériel) ·
[Branchement WM8782](Branchement-WM8782) · [Branchement PCM1802](Branchement-PCM1802) ·
[Branchement infrarouge](Branchement-infrarouge) ·
[Installation et mise à jour](Installation-et-mise-à-jour)

**Utiliser** : [Page web](Page-web) · [Wi-Fi](WiFi) ·
[Sauvegarde et entretien](Sauvegarde-et-entretien) · [Sécurité](Sécurité) · [Appli Android](Appli-Android)

**Flux** : [Flux VBAN](Flux-VBAN) · [Flux Sendspin](Flux-Sendspin) · [Flux DLNA](Flux-DLNA) · [Flux Snapcast](Flux-Snapcast)

**Plugins** : [Plugins](Plugins) · [Alerte de signal](Plugin-Alerte-de-signal) ·
[Enregistreur](Plugin-Enregistreur) · [Analyse audio](Plugin-Analyse-audio) ·
[Égaliseur paramétrique](Égaliseur) · [Égaliseur 10 bandes](Plugin-Égaliseur-10-bandes) ·
[Filtre résonant](Plugin-Filtre-résonant) · [Écho et réverbération](Plugin-Écho-et-réverbération) · [Surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI) ·
[Télécommande infrarouge](Plugin-Télécommande-infrarouge) · [Discord](Plugin-Discord) · [WLED Audio Sync](Plugin-WLED-Audio-Sync) ·
[Émetteur Bluetooth](Plugin-Émetteur-Bluetooth) · [Accès à distance ZeroTier](Plugin-Accès-à-distance-ZeroTier) ·
[Écrire un plugin](Écrire-un-plugin)

**Aide et projet** : [Dépannage](Dépannage) · [Questions fréquentes](Questions-fréquentes) ·
[Glossaire](Glossaire) · [Mesures](Mesures) · [Essais de qualité](Essais-de-qualité) · [Bilan WM8782](Bilan-WM8782) · [Bilan PCM1802](Bilan-PCM1802) ·
[Essais de robustesse](Essais-de-robustesse) · [Fonctionnement interne](Fonctionnement-interne) ·
[Participer](Participer)
