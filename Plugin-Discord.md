**En bref** : diffuse l'entrée dans un **salon vocal Discord** par un bot : en permanence, quand le son arrive
(il quitte le salon après un silence réglable) ou à la demande. Le son est encodé en Opus et chiffré de bout en bout
(DAVE).

## 1. Créer le bot (une fois)

Le plugin passe par un **bot** Discord, jamais par un compte utilisateur : automatiser un compte personnel est
interdit par les conditions de Discord et le fait bannir.

1. <https://discord.com/developers/applications> → **New Application** (nom affiché du bot, par exemple
   `AudioPiTx`).
2. Onglet **Bot** → **Reset Token** → copier le **jeton**. Il ne s'affiche qu'une fois ; gardez-le secret : il donne
   la main sur le bot. Aucun *Privileged Gateway Intent* n'est nécessaire.
3. Onglet **OAuth2** → **URL Generator** : cocher `bot`, puis les permissions **View Channels**, **Connect** et
   **Speak** ; ouvrir l'adresse générée et choisir le serveur (il faut y avoir le droit *Gérer le serveur*).
4. Dans Discord : **Paramètres utilisateur → Avancés → Mode développeur**, puis clic droit sur le salon vocal →
   **Copier l'identifiant du salon**.

## 2. Régler le plugin

Onglet **Plugins** :
1. ajouter **Discord** (l'installation des dépendances prend quelques minutes sur un Pi 2) ;
2. coller le **jeton** et l'**identifiant du salon** (ou son lien) ;
3. choisir la présence : **en permanence**, **quand le son arrive** ou **à la demande** (boutons *Rejoindre* /
   *Quitter*) ;
4. **Appliquer**, puis activer.

La carte du plugin montre le salon, le nombre d'auditeurs, le format reçu, la latence réseau, le tampon et le code
de confidentialité DAVE (le même que dans Discord).

## Son et charge

- Converti en 48 kHz / 16 bits / stéréo (format imposé par Discord), encodé en Opus au débit du salon (64 kbit/s
  sans boost, jusqu'à 384 kbit/s ; réglable). Le bot se tait pendant les silences.
- Retard ajouté par le plugin : 60 à 150 ms, plus le réseau et le client Discord.
- Sur un Pi 2 : environ 45 % d'un cœur en diffusion (complexité Opus réglable), 2 % hors du salon. Un Pi 3 ou plus
  est plus à l'aise.

## Bon à savoir

- Sorti du salon par un membre, le bot y revient au bout d'une minute (mode *en permanence*) : désactivez le plugin
  dans la page pour qu'il reste dehors.
- Le jeton n'est exporté dans la sauvegarde de la configuration qu'avec l'option **Inclure les mots de passe**.
- Bibliothèque système : `libopus0` (installée avec le plugin). Accès internet nécessaire.

Problèmes (jeton refusé, salon introuvable, bot muet) : [Dépannage](Dépannage#plugins).
