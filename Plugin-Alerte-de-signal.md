**En bref** : appelle une adresse web quand le son arrive, puis quand il s'arrête après un silence réglable.
Exemples : allumer l'ampli quand la platine démarre et l'éteindre après deux minutes de silence (webhook Home
Assistant), recevoir une notification (ntfy.sh).

## Réglages

| Réglage                          | Par défaut | Rôle                                                                     |
|----------------------------------|------------|--------------------------------------------------------------------------|
| Adresse appelée quand le son arrive | –       | Par exemple `http://homeassistant.local:8123/api/webhook/audiopitx-on` (vide : rien) |
| Adresse appelée quand le son s'arrête | –     | Vide : rien                                                              |
| Requête                          | POST       | **POST** avec un corps JSON (événement et niveau), ou **GET**            |
| Seuil de présence du son (dBFS)  | −50        | Niveau au-dessus duquel le son est « présent »                           |
| Son présent depuis (s)           | 1          | Évite de réagir à un bruit bref                                          |
| Silence depuis (s)               | 120        | Les blancs entre deux morceaux ne comptent pas                           |

En POST, le corps est par exemple `{"event": "on", "level_db": -12.5, "source": "AudioPiTx"}` (`"off"` à
l'arrêt). En GET, l'adresse est appelée telle quelle.

Boutons : **Tester « son présent »** et **Tester « silence »** appellent les adresses tout de suite, pour vérifier
le réglage.

## Exemple avec Home Assistant

1. Dans Home Assistant, créez une automatisation déclenchée par un **webhook** (identifiant par exemple
   `audiopitx-on`), qui allume l'ampli ; une seconde (`audiopitx-off`) qui l'éteint.
2. Dans le plugin : adresses `http://<home-assistant>:8123/api/webhook/audiopitx-on` et `…/audiopitx-off`,
   requête POST.
3. **Tester « son présent »** : l'ampli doit s'allumer.

Réglez le seuil au-dessus du bruit de fond de votre source (vumètre d'entrée, source à l'arrêt) : −50 dBFS convient
à la plupart des sources.

Voir aussi : [Plugins](Plugins).
