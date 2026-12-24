**En bref** : ajoute à la console un **délai de studio façon analogique**, à **bande** ou à **BBD**, avec le mélange
du son direct et des répétitions, le temps (tap tempo), les répétitions jusqu'à l'auto-oscillation, la tonalité, le
coupe-bas, la saturation et la modulation. Pas de page propre : tout se règle dans la console, dans l'[appli
Android](Appli-Android) ou avec la [surface de contrôle MIDI](Plugin-Surface-de-contrôle-MIDI).

## Utilisation

Installer le plugin puis l'**activer** (onglet *Plugins*) : la carte **Délai analogique** apparaît dans la
**Console**, **en bypass** : activer le plugin ne change pas le son tant qu'on ne retire pas le bypass.

- **Bande / BBD** : deux caractères.
  - **Bande** : pleurage lent, scintillement, légère dérive, saturation douce, répétitions adoucies (passe-bas 12 dB).
  - **BBD** (puce à transfert de charges, 4 096 étages) : répétitions plus sombres, d'autant plus que le temps est
    long (passe-bas 24 dB qui suit le temps), modulation en chorus, voie droite décalée.
- **Mélange** : 0 % son direct seul, 50 % les deux à −3 dB, 100 % répétitions seules (loi à puissance constante).
- **Temps** : 10 ms à 2 s. Le changer glisse d'une valeur à l'autre comme une bande qui accélère, sans saut ni clic.
  **Tap** : taper au rythme (deux fois ou plus) règle le temps.
- **Répétitions** : 0 à 110 %. Au-delà de 100 %, le délai **auto-oscille** (les répétitions ne s'éteignent plus) ; la
  saturation le tient borné. La carte le signale en orange.
- **Tonalité** (passe-bas, 500 Hz à 20 kHz), **coupe-bas** (20 Hz à 1 kHz), **saturation** et **modulation**
  (pleurage de la bande, chorus du BBD) agissent sur les répétitions seulement.
- **Graphique** : son direct, puis répétitions dans le temps, selon le mélange et les répétitions.
- En direct, la carte ne montre que le **tempo** (s'il est entre 30 et 300 BPM) et les alertes : aigus limités par
  le temps en BBD, auto-oscillation.
- **Bypass** : coupe l'envoi vers le délai ; les répétitions déjà là s'éteignent d'elles-mêmes (voyant **TRAÎNE**).
- **↺** (en-tête) : réglages par défaut (bande, 350 ms, répétitions 35 %, mélange 30 %…), bypass gardé ; deux appuis
  (le premier arme le bouton 3 s).

## Préréglages

**1** **2** **3** et **Rec** dans l'en-tête de la carte, comme les autres traitements. Préréglages d'usine : **Écho à
bande** (380 ms, répétitions 45 %), **Slapback** (110 ms, une répétition), **Ambiance BBD** (450 ms, modulation 45 %).
Ils sont gardés sur le Pi par le plugin.

## Avec la surface de contrôle MIDI

Groupe *Délai analogique* (plugin MIDI 1.6.0 ou plus) : mélange, temps, répétitions, tonalité, coupe-bas, saturation,
modulation (boutons rotatifs) ; bypass, BBD, tap tempo, préréglages 1 à 3 et Rec (pads).

## Place dans la chaîne

Après les égaliseurs, le filtre résonant et la [sirène dub](Plugin-Sirène-dub), avant l'écho et la réverbération :
la sirène part dans les répétitions. En bypass (ou plugin désactivé), le son passe **au bit près** et le voyant
**BitPerfect** reste allumé si rien d'autre ne recalcule le son.

## Mesures

- Tests du moteur (`DLY_ONLY=1 ./test_dsp`) : retard à l'échantillon près, mélange, décroissance des répétitions,
  filtres, modulation, bornes, auto-oscillation bornée, réglages tournés au hasard sans valeur aberrante.
- Charge (calcul seul, 96 kHz / 24 bits) : **6,7 %** d'un cœur du Pi 3 en bande, **7,0 %** en BBD. Pi 2 : pas encore
  mesuré.

Réglages (clés de `/api/eq`) : `dly_bypass`, `dly_mode` (0 bande, 1 BBD), `dly_time` (ms), `dly_fb` (%),
`dly_mix` (%), `dly_tone` (Hz), `dly_low` (Hz), `dly_drive` (%), `dly_mod` (%) ; `dly_on` est écrit par la page seule.

Voir aussi : [Écho et réverbération](Plugin-Écho-et-réverbération), [Plugins](Plugins).
