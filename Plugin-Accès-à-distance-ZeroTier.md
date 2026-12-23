**En bref** : relie le Pi à votre réseau privé [ZeroTier](https://www.zerotier.com/). La page web, l'[appli
Android](Appli-Android) et SSH restent joignables hors de la maison (téléphone en 4G, autre lieu), sans ouvrir de
port sur la box. Seuls les appareils de votre réseau ZeroTier voient le Pi ; le son ne passe pas par ZeroTier.

## Ce qu'il faut

- Un compte gratuit sur [my.zerotier.com](https://my.zerotier.com) (ou votre propre contrôleur ZeroTier) et un
  réseau créé dessus. Son **identifiant** fait 16 caractères, par exemple `8bd5124fd6e1a2b3`.
- L'application ZeroTier sur le téléphone ou le PC qui doit joindre le Pi, membre du même réseau.
- Raspberry Pi OS trixie ou bookworm (32 ou 64 bits), avec accès à internet. Page web 2.30.1 ou plus récente.

`zerotier-one` n'est dans aucune version de Debian. À l'installation du plugin, la page ajoute donc le **dépôt
officiel de ZeroTier** (`/etc/apt/sources.list.d/audiopitx-zerotier.sources`). La clé de signature de ZeroTier est
fournie avec AudioPiTx (empreinte `74A5 E9C4 58E1 A431 F1DA 57A7 1657 1988 23E5 2A61`). Elle ne vaut que pour ce
dépôt. Si ZeroTier est déjà installé, ou si son dépôt est déjà déclaré, rien n'est ajouté.

## Mise en route

1. Onglet **Plugins** : ajoutez **Accès à distance ZeroTier**, puis activez-le. La carte affiche
   « Nœud a1b2c3d4e5 prêt » : c'est l'adresse du Pi dans ZeroTier.
2. Écrivez l'identifiant du réseau dans le réglage, puis **Appliquer**. La carte passe à « À autoriser ».
3. Sur my.zerotier.com, page du réseau, liste **Members** : cochez **Auth** en face du nœud du Pi. Donnez-lui un nom
   au passage.
4. Quelques secondes plus tard, la carte affiche « Connecté à « nom du réseau » : 10.147.17.5 » et le lien
   **Page web** à ouvrir depuis un appareil du réseau.

Dans l'appli Android, ajoutez un serveur avec cette adresse : le téléphone pilote le Pi d'où qu'il soit, tant que
ZeroTier y est connecté.

## Réglages

| Réglage | Par défaut | Rôle |
|---|---|---|
| Identifiant du réseau ZeroTier | – | Les 16 caractères du réseau (chiffres et lettres a à f). Vide : le Pi ne rejoint aucun réseau, la carte montre seulement son nœud |
| Relevé de l'état (s) | 5 | Intervalle entre deux relevés de l'état de ZeroTier |

Boutons : **Rejoindre le réseau** (rejoint de nouveau après un « Quitter ») et **Quitter le réseau** (avec
confirmation). « Quitter » tient même après un redémarrage, jusqu'à « Rejoindre » ou un autre identifiant.

## Ce que montre la carte

| Message | Ce qu'il faut faire |
|---|---|
| **Connecté à « … » : adresse** (vert) | Rien : ouvrez le lien **Page web** depuis un appareil du réseau |
| **À autoriser** (orange) | Cochez **Auth** pour ce nœud dans la liste des membres du réseau |
| **Connexion au réseau…** | Attendre ; au-delà d'1 min : identifiant faux, ou contrôleur injoignable |
| **Réseau introuvable** | Vérifiez l'identifiant |
| **Connecté, sans adresse** | Dans le réseau, activez l'attribution automatique (*IPv4 Auto-Assign*) |
| **Hors ligne depuis plus d'1 min** | Le Pi ne joint pas internet, ou le port UDP 9993 sortant est bloqué |

Lignes de la carte :
- **Nœud** et **Version** de ZeroTier ;
- **Réseau**, **Adresses**, **Interface** (`zt…`) ;
- **Pairs** : appareils du réseau que le Pi voit, en direct ou par relais ;
- **Liaison** seulement si ZeroTier passe par un relais TCP, plus lent (UDP bloqué).

## Ce que fait la page web

Le démon `zerotier-one` tourne en root, car il crée une interface réseau. Il est géré par la page, jamais par le
plugin :
- **plugin activé** : le service du plugin démarre `zerotier-one` avec lui, y compris au démarrage du Pi ;
- **plugin désactivé ou désinstallé** : `zerotier-one` est arrêté et ne démarre plus avec le Pi ;
- **ZeroTier installé à la main** avant le plugin : la page ne l'arrête jamais.

Le plugin, lui, tourne sans droits. Il pilote le démon par son API locale (`127.0.0.1:9993`), avec le jeton que la
page lui remet dans un fichier lisible par root seul. Ce jeton n'est pas dans la sauvegarde de la configuration.

Le plugin impose trois réglages au réseau rejoint :
- adresses attribuées par le réseau : oui ;
- route par défaut : non ;
- adresses publiques : non.

Le trafic du Pi, flux audio compris, reste donc sur le réseau local : seul le réseau privé ZeroTier passe par
l'interface `zt…`. Le plugin ne quitte que les réseaux qu'il a lui-même rejoints. Un réseau rejoint à la main
(`sudo zerotier-cli join …`) reste en place ; la carte le montre dans **Autres réseaux**.

Désinstaller le plugin laisse le paquet, le dépôt et l'identité du Pi (`/var/lib/zerotier-one`). Réinstallé, le
plugin retrouve le même nœud, déjà autorisé dans le réseau. Pour tout retirer :
```bash
sudo apt purge zerotier-one
sudo rm /etc/apt/sources.list.d/audiopitx-zerotier.sources /usr/share/keyrings/audiopitx-zerotier.asc
```

## Sécurité

Tout membre autorisé de votre réseau ZeroTier joint le Pi comme s'il était sur le réseau local : page web, SSH,
flux. **Mettez un mot de passe à la page** ([Sécurité](Sécurité)) si le réseau ZeroTier n'est pas à vous seul. Gardez
le réseau **privé** (réglage par défaut de my.zerotier.com) : chaque nouvel appareil doit alors être autorisé à la
main. Désactiver le plugin coupe l'accès à distance ; si vous êtes connecté par ZeroTier à ce moment, la page se
ferme.

## Essais

Faits sur le Pi 3 (Raspberry Pi OS trixie 64 bits, Wi-Fi, page 2.30.1, ZeroTier 1.16.2) :
- installation depuis le catalogue : dépôt ajouté, paquet arm64 installé (2,8 Mo), service arrêté tant que le plugin
  n'est pas activé ;
- réseau privé de test créé sur le contrôleur intégré au Pi lui-même : « À autoriser », puis connecté après
  autorisation (adresse obtenue, page web joignable par elle, route limitée au réseau privé, pas de route par défaut) ;
- « Quitter », « Rejoindre », désactivation (démon arrêté, interface retirée), réactivation et démarrage du service
  du plugin seul, comme au démarrage du Pi (le démon démarre avec lui) ;
- activation ou désactivation : 4,5 à 5,6 s ; charge : démon 0,3 % d'un cœur, plugin 0,4 % (relevé toutes les 3 s).

Pas encore fait : un accès depuis un téléphone hors de la maison, avec un réseau de my.zerotier.com.
