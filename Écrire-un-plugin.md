**En bref** : un plugin est un dossier (ou une archive ZIP de ce dossier) avec un manifeste `plugin.json` et un
programme. La bibliothèque Python `audiopitx_plugin` (SDK 1.2) lui donne ses réglages, une copie du son, les niveaux,
et publie son état dans la page. Les plugins fournis, dans
[`plugins/`](https://github.com/AlexandreLuce/AudioPiTx/tree/main/plugins), servent d'exemples complets.

## Un premier plugin en 5 minutes

`plugin.json` :
```json
{
  "id": "mon-plugin",
  "name": "Mon plugin",
  "version": "1.0.0",
  "author": "Moi",
  "description": "Affiche le niveau de sortie (affiché dans la page).",
  "exec": ["python3", "main.py"],
  "settings": [
    {"key": "SEUIL_DB", "label": "Seuil (dBFS)", "type": "number", "min": -90, "max": 0, "step": 1, "default": -50}
  ],
  "actions": [{"id": "test", "label": "Tester"}]
}
```

`main.py` :
```python
import time
import audiopitx_plugin as ap

seuil = ap.setting("SEUIL_DB", -50, float)     # réglage de la page (str par défaut, ou int, float, bool)
ap.log("démarrage")                            # journal, visible dans la page
suivant = 0

with ap.Audio() as audio:                      # flux audio commun du moteur, après l'égaliseur
    for pkt in audio:                          # un bloc de 10 ms (24 bits stéréo) ; None après 1 s sans son
        if ap.stopping:                        # arrêt demandé (désactivation, mise à jour)
            break
        # pkt.pcm, pkt.rate, pkt.bits, pkt.ch : traiter ici chaque paquet si besoin
        if time.monotonic() < suivant:         # état et boutons : une fois par seconde suffit
            continue
        suivant = time.monotonic() + 1
        if ap.command() == "test":             # bouton d'action pressé
            ap.log("test !")
        if pkt is None:
            ap.status("Pas de son", ok=None)   # ok : True vert, False orange, None gris
            continue
        db = ap.peak_db()
        ap.status("Son présent" if db > seuil else "Silence", ok=True, Niveau=f"{db:.0f} dBFS")
```

> Ne publiez pas l'état à chaque paquet (400 par seconde) : une fois par seconde suffit. La page le tient pour
> périmé s'il n'a pas été republié depuis 30 s.

Mettez les deux fichiers dans un dossier, faites-en une archive ZIP, et envoyez-la depuis l'onglet **Plugins**
(**Ajouter** → archive). Activez-le : sa carte affiche l'état et le niveau.

## Le manifeste `plugin.json`

| Champ        | Rôle                                                                                       |
|--------------|--------------------------------------------------------------------------------------------|
| `id`         | Identifiant unique : 2 à 32 caractères `a-z`, `0-9`, `-`                                   |
| `name`, `version`, `author`, `description` | Affichés dans la page (`description` : 500 caractères au plus, sur une ligne) ; `version` sert aux mises à jour : des nombres séparés par des points (`1.2.0`), comparés un à un (`1.10.0` est plus récente que `1.9.2`, `1.5` vaut `1.5.0`). Une version plus récente remplace l'installée en gardant les réglages ; depuis le catalogue, une plus ancienne ne s'installe qu'après confirmation (*Revenir à x*) |
| `exec`       | Commande lancée dans le dossier du plugin : `python3`, `sh`, `bash` ou un programme du plugin, puis ses arguments |
| `settings`   | Réglages de la page (40 max) : `key` (MAJUSCULES, passée en **variable d'environnement**), `label`, `type` (`text`, `password`, `number`, `bool`, `select`, `url`), `default`, `help`, `required` ; `min`, `max`, `step` (nombres), `options` (choix : `[["valeur", "libellé"], …]`), `maxlength` (textes) ; `"choices": true` (type `text`, page 2.35.0) : liste déroulante dont les choix sont publiés par le plugin en marche (`ap.status(…, choices=…)`) |
| `actions`    | Boutons de la page (16 max) : `id`, `label`, `confirm` (question avant l'envoi, facultative) ; le plugin les lit avec `ap.command()` |
| `web_port`   | Port de la page du plugin (lien « Ouvrir sa page »), ou clé du réglage qui le contient     |
| `apt`        | Paquets Debian nécessaires (10 max, par exemple `["flac"]`) : installés avec le plugin, en root par la page, jamais par le plugin ; refusés s'ils obligent à en retirer d'autres |
| `groups`     | Accès matériel : `audio`, `gpio`, `i2c`, `spi`, `dialout`, `video`                         |
| `api`        | API de la page web permise : `eq` (lire et changer l'égaliseur et le gain d'entrée), `plugins` (voir les plugins installés et leur état, déclencher leurs actions), `storage` (éjecter ou monter de nouveau la clé USB). Le plugin reçoit un jeton propre, valable même si la page a un mot de passe, et limité à ce qu'il déclare |
| `storage`    | Supports où écrire en plus de `ap.STATE_DIR` : `usb` (clé ou disque USB montée par la page, dossier `AudioPiTx` seulement ; voir `ap.usb()`) |
| `dsp`        | Traitement du moteur audio mis en service tant que le plugin est activé : `peq` (égaliseur paramétrique), `geq10` (égaliseur 10 bandes), `filter` (filtre résonant), `echo` (écho et réverbération) |
| `hardware`   | Matériel mis en service par la page tant que le plugin est activé. GPIO (overlay chargé tout de suite, et ligne dans `config.txt`) : `ir-tx` (LED infrarouge sur GPIO12, broche 32), `ir-rx` (récepteur infrarouge, `{"pin": "CLÉ"}` : réglage `select` qui donne le GPIO) ; la page choisit l'overlay et ses paramètres, jamais le plugin ; ajouter `"groups": ["video"]` pour ouvrir `/dev/lirc*`. `bluetooth` (page 2.28.0) : radio débloquée, bluez-alsa en émetteur A2DP seul avec les codecs SBC, aptX, aptX HD et LDAC qu'il sait coder ; `{"setting": "CLÉ"}` : réglage qui donne la qualité SBC (`low`, `medium`, `high`, `xq`). Le plugin reçoit un utilisateur système à son nom, que le bus D-Bus accepte (BlueZ, bluez-alsa) ; ajouter `"groups": ["audio"]` pour bluez-alsa. `zerotier` (page 2.30.1) : dépôt officiel de ZeroTier ajouté à l'installation (à mettre avec `"apt": ["zerotier-one"]`), démon `zerotier-one` démarré avec le plugin et arrêté quand il est désactivé ; le plugin reçoit le jeton et le port de l'API locale du démon dans `AUDIOPITX_ZT_TOKEN` et `AUDIOPITX_ZT_PORT` |
| `requires`   | Programmes système nécessaires (`ffmpeg`…) : le plugin ne s'active pas s'ils manquent      |
| `requirements.txt` | (fichier à côté de `plugin.json`) dépendances Python, installées dans un environnement propre au plugin (sous un utilisateur sans droits ; un `.venv` livré dans l'archive est retiré) |

## La bibliothèque `audiopitx_plugin`

Python standard, déjà dans le chemin du plugin.

| Fonction                                   | Rôle                                                                   |
|--------------------------------------------|------------------------------------------------------------------------|
| `ap.setting(clé, défaut, type)`            | Valeur d'un réglage (`str`, `int`, `float`, `bool`)                    |
| `ap.log(...)`                              | Ligne de journal, visible dans la page                                 |
| `ap.status(texte, ok=True, data=None, choices=None, **éléments)` | État affiché sur la carte du plugin ; à republier au moins toutes les 30 s. `data` : petit dictionnaire lisible par les autres plugins (20 clés au plus, valeurs simples seulement : texte de 200 caractères au plus, nombre, booléen ou null ; listes et dictionnaires sont écartés). `choices` (SDK 1.5.0) : choix des réglages `"choices": true`, par exemple `{"DEVICE": [["valeur", "libellé"]]}` (50 au plus) |
| `ap.command()`                             | Bouton d'action pressé (son `id`), ou `None`                           |
| `ap.Audio(timeout=1, bits=24, block_ms=10, prefill=0)` | Flux audio commun, lu à son rythme : itérable de blocs (`pkt.pcm`, `pkt.rate`, `pkt.bits`, `pkt.ch`, `pkt.frames`, `pkt.seq`, `pkt.t` heure de capture, `pkt.lost` trames sautées ; PCM stéréo entrelacé, petit-boutiste, 24 bits, ou 16 avec `bits=16`), `None` après `timeout` s sans son ; `prefill` : secondes déjà capturées fournies d'emblée. Un plugin lent ne gêne personne : au-delà de 2 s de retard, il saute le son perdu (`seq` avance d'autant) |
| `ap.level()`, `ap.peak_db()`               | Niveaux et format publiés par l'émetteur, 20 fois par seconde           |
| `ap.STATE_DIR`                             | Dossier de données conservées (effacé à la désinstallation)            |
| `ap.stopping`                              | Arrêt demandé : finir proprement                                       |
| `ap.eq()`, `ap.set_eq(b1_gain=3.0, bypass=0)` | Lire et changer l'égaliseur (avec `"api": ["eq"]`) ; clés de `/api/eq`, dont `geq_bypass` et `geq_1` à `geq_10` |
| `ap.plugins()`, `ap.plugin_command(id, action)` | Plugins installés et leur état ; déclencher une action (avec `"api": ["plugins"]`) |
| `ap.usb()`                                 | Clé USB (avec `"storage": ["usb"]`) : `state`, `dir` (dossier où écrire, ou `None`), `free`, `total`, `label`, `fs_name`, `msg`. À relire souvent : à `ejecting`, fermer ses fichiers tout de suite |
| `ap.ApiError`                              | Erreur d'un appel à l'API                                              |
| `ap.web_guard(handler)`, `ap.web_server(port, handler)`, `ap.SEC_HEADERS` | Page propre au plugin : voir ci-dessous |

### Page propre au plugin

Un serveur `http.server` sur le port `web_port`. Appelez `if not ap.web_guard(self): return` au début de `do_GET` et
`do_POST` : il applique le mot de passe et le contrôle du nom de la page web. Ajoutez `ap.SEC_HEADERS` aux réponses
(en-têtes contre l'affichage dans un cadre). `ap.web_server(port, handler)` (SDK 1.4.2) crée ce serveur, un fil par
visiteur et 48 connexions au plus en même temps ; lancez son `serve_forever()` dans un fil. Exemples : `plugins/recorder/main.py`, `plugins/analyzer/`.

### Dans un autre langage

- Réglages : variables d'environnement.
- État : écrire `$RUNTIME_DIRECTORY/status.json`
  (`{"t": heure_unix, "text": "…", "ok": true, "items": [["clé", "valeur"]]}`).
- Actions : lire `$RUNTIME_DIRECTORY/cmd`.
- Flux audio : lire le flux commun `/run/audiopitx/audio` (mémoire partagée, lecture seule), décrit dans
  [`engine/audiobus.h`](https://github.com/AlexandreLuce/AudioPiTx/blob/main/engine/audiobus.h) ; en C, inclure
  ce fichier. Avant le moteur audio 2.0, l'émetteur envoyait des paquets VBAN au port écrit dans `$RUNTIME_DIRECTORY/monitor` :
  ce mécanisme n'existe plus.
- Niveaux : `/dev/shm/audiopitx-level`.

## Environnement d'exécution

Chaque plugin tourne dans son service `audiopitx-plugin-ID`, sous un utilisateur sans droits : système en lecture
seule (son propre code compris), données dans `ap.STATE_DIR` (`/var/lib/private/audiopitx-plugin-ID`), mémoire
limitée à 300 Mo, pas de périphériques sauf `groups`. Voir [Plugins](Plugins#sécurité).

Clé USB (`"storage": ["usb"]`) : la page web monte la clé dans `/media/audiopitx/usb`, dossier ouvert au seul groupe
`audiopitx-usb`, auquel le plugin est ajouté. Écrivez dans `ap.usb()["dir"]` (le dossier `AudioPiTx` de la clé,
lisible et modifiable par le groupe). Pour l'éjection, la page publie l'état `ejecting` et retente le démontage
pendant 15 s : relisez `ap.usb()` au moins chaque seconde et fermez vos fichiers dès que `dir` devient `None`. Une
clé arrachée fait échouer l'écriture (`OSError`) avant même que l'état ne change. L'[Enregistreur](Plugin-Enregistreur)
en est l'exemple complet.

## Essayer et déboguer

Sur le Pi, sans passer par la page :
```bash
cd plugins/mon-plugin && PYTHONPATH=/opt/audiopitx-plugins/lib AUDIOPITX_PLUGIN_ID=essai SEUIL_DB=-40 python3 main.py
```
Une fois installé : journal dans la page, ou `journalctl -u audiopitx-plugin-mon-plugin -f`.

## Publier

Publiez votre plugin dans un dépôt GitHub (avec `plugin.json` à la racine) : il s'installe en collant l'adresse
`https://github.com/compte/plugin` dans l'onglet **Plugins**. Pour l'ajouter aux plugins fournis, proposez-le :
[Participer](Participer).
