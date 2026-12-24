**En bref** : ajoute à la console une **sirène dub** jouable en direct : un **pad** qui la fait sonner tant qu'on
appuie, un interrupteur **Maintenir**, la hauteur et le niveau sous la main, et, à la demande, l'oscillateur, la
modulation, l'enveloppe et le glissé. Elle est mélangée au son **avant le délai et l'écho** : elle part dans les
répétitions, comme sur une table de mixage dub. Jouable aussi depuis l'[appli Android](Appli-Android) et la
[surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI).

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : la carte **Sirène dub** apparaît dans la **Console**.
Elle ne sonne **jamais sans un geste** : activer le plugin ne change pas le son.

- **SIRÈNE** (pad) : sonne tant qu'il est tenu (souris, doigt, ou touche Espace / Entrée quand il a le focus). Au
  relâchement, la hauteur glisse et le son s'éteint selon le relâchement.
- **Maintenir** : sonne jusqu'au prochain appui (10 minutes au plus).
- Le voyant **SONNE** s'allume tant qu'elle sonne, relâchement compris, d'où qu'elle soit jouée (page, appli, MIDI).
- **Hauteur** (30 Hz à 5 kHz), **niveau** (−60 à −3 dBFS, crête de l'oscillateur ; un carré dépasse d'environ 1 dB
  après la tonalité).
- **Oscillateur** : sinus, triangle, carré, dent de scie (sans repliement : ondes à bande limitée).
- **Tonalité** : passe-bas, 200 Hz à 20 kHz.
- **Modulation** : sinus, triangle, carré (deux notes), rampe montante, rampe descendante ; **vitesse** 0,05 à 40 Hz,
  **profondeur** 0 à ±24 demi-tons autour de la hauteur.
- **Attaque** (1 ms à 2 s) et **relâchement** (5 ms à 8 s : −60 dB au bout de ce temps, puis extinction rapide).
- **Glissé** : −36 à +36 demi-tons pendant le relâchement (−12 : la sirène descend d'une octave en s'éteignant).
- **↺** (en-tête) : réglages par défaut (carré 600 Hz, modulation triangle 4 Hz ± 5 demi-tons, glissé −12, attaque
  5 ms, relâchement 600 ms, tonalité 6 kHz, −18 dBFS) ; deux appuis (le premier arme le bouton 3 s).

**Sécurité** : le pad tenu est renouvelé chaque seconde par la page (ou l'appli, ou la surface MIDI) ; si elle
disparaît (onglet fermé, téléphone en veille, réseau coupé), le Pi relâche la sirène **seul 2,5 s** après le dernier
renouvellement. Le niveau est borné à −3 dBFS ; arrêt, changement de forme et bypass se font sans clic.

## Préréglages

**1** **2** **3** et **Rec** dans l'en-tête, comme les autres traitements. Préréglages d'usine : **Sirène classique**
(les réglages par défaut), **Alerte** (sinus 900 Hz, modulation lente ± 7 demi-tons), **Laser** (dent de scie
1,2 kHz, rampe descendante 9 Hz ± 12 demi-tons, glissé −24).

## Avec la surface de contrôle MIDI

Groupe *Sirène dub* (plugin MIDI 1.6.0 ou plus) :
- **Sirène (tenir)** : un pad la fait sonner tant qu'il est enfoncé (voyant rouge sur les APC) ;
- **Sirène maintenue** : un pad l'allume ou l'éteint ;
- boutons rotatifs : hauteur, vitesse et profondeur de la modulation, glissé, relâchement, tonalité, niveau ;
- pads : forme suivante, modulation suivante, préréglages 1 à 3 et Rec.

La carte du plugin (onglet *Plugins*) a les boutons **Déclencher / arrêter (maintenue)**, **Arrêter**, **Réglages par
défaut**, les préréglages et **Préréglages d'usine**.

## Place dans la chaîne

Après les égaliseurs et le [filtre résonant](Plugin-Filtre-résonant), avant le [délai](Plugin-Délai-analogique) et
l'[écho et la réverbération](Plugin-Écho-et-réverbération). Tant qu'elle ne sonne pas, le son passe **au bit près**
(voyant **BitPerfect** gardé si rien d'autre ne recalcule le son).

## Mesures

- Tests du moteur (`FLT2_ONLY=1 ./test_dsp`) : muette au bit près, crête au niveau réglé (±0,3 dB), hauteur juste,
  mêmes voies gauche et droite, extinction complète, glissé et modulation aux bonnes hauteurs, borne de −3 dBFS.
- En vrai (Pi 3, flux d'écoute) : son ≈ 0,1 s après l'appui, 600 Hz stable, glissé au relâchement ; page fermée pendant
  l'appui : relâchée seule au bout de 2,5 s.
- Charge : **+1,9 %** d'un cœur du Pi 3 (96 kHz) pendant qu'elle sonne ; rien quand elle se tait.

## Pour les développeurs

- `GET /api/siren` : `{"gate", "mode" ("hold" ou "latch"), "left" (s)}`.
- `POST /api/siren` : `{"gate": 1, "mode": "hold"}` (à renouveler au moins toutes les 2,5 s), `{"gate": 1, "mode":
  "latch"}`, `{"gate": 0}` ou `{"toggle": 1}` ; refusé (409) si le plugin n'est pas activé. Droit `eq` pour un
  plugin (`"api": ["eq"]`).
- Réglages (clés de `/api/eq`) : `sir_wave` (0 à 3), `sir_pitch`, `sir_lfo` (0 à 4), `sir_rate`, `sir_depth`,
  `sir_sweep`, `sir_attack`, `sir_release`, `sir_tone`, `sir_level` ; `sir_on` est écrit par la page seule.

Voir aussi : [Plugins](Plugins).
