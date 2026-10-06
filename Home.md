# Comment modder une Xbox360 en 2026

Le but de ce guide est de modder logiciellement une Xbox360 le plus simplement possible, afin de pouvoir jouer rapidement à vos jeux favoris.
Ce guide ne vous indiquera pas où trouver vos jeux.

## Avant de commencer

- Vous avez vos jeux (ISO ou archives) déjà sur votre ordinateur.
- Vous avez téléchargé [TinyXbox360BackupManager](https://github.com/jeanmatthieud/TinyXbox360BackupManager) sur votre ordinateur.

## Prérequis de compatibilité

- **Toute console Xbox 360** (Fat, Slim, E) est compatible, à condition d'avoir la **dernière
  version du dashboard, la 2.0.17559.0** (vérifiable dans **Settings › System › Console Info**).
  Si ce n'est pas le cas, pas de panique : la mise à jour peut être installée **en même temps
  que le mod**, voir [Créer une clé USB BadAvatar](Create-a-BadAvatar-USB-Key).
- **Déconnectez la console d'Internet** avant de lancer l'exploit (câble Ethernet débranché,
  réseau Wi-Fi oublié) — sans quoi vous risquez un bannissement Xbox Live.
- **Désactivez la connexion automatique de profil** : bouton Guide Xbox → onglet **Settings** →
  **Profile** → **Sign-in Preferences** → désactivez l'**Auto Sign-in**. Cela permet au mod de
  se déclencher tout seul au démarrage, sans profil déjà connecté qui l'en empêcherait. Détails :
  [ConsoleMods](https://consolemods.org/wiki/Xbox_360:Bad_Update#Disabling_Profile_Auto_Sign-In_(ABadAvatar)).

## Comment fonctionne le mod

Si vous n'avez jamais moddé de Xbox 360, voici le principe, identique quelle que soit la méthode
choisie :

1. Un petit programme (l'« exploit », ici **BadAvatar**) se lance tout seul à l'écran de
   connexion des profils, au démarrage de la console — pas besoin de jeu ni de manipulation
   particulière.
2. Ce programme déclenche en cascade d'autres outils qui contournent les protections logicielles
   de la console.
3. Au bout de cette chaîne, un dashboard personnalisé, **Aurora**, se lance à la place du
   dashboard Microsoft habituel. C'est depuis Aurora que vous retrouverez et lancerez vos jeux.

Cette opération s'exécute automatiquement à chaque démarrage, en quelques secondes seulement,
tant que la clé USB ou le disque dur qui la contient reste branché sur la console (méthodes A et
B ci-dessous). Avec la méthode C, ce n'est pas différent : le mod doit être exécuté à chaque
démarrage également, sauf qu'il est installé sur le disque dur de la console elle-même, donc
aucun élément supplémentaire à brancher.

## Choix et mod de la console

Il y a trois choix qui s'offrent à vous, en fonction de votre Xbox 360 et du matériel à votre disposition.

| Méthode | Niveau | Mod / Jeux | Avantages | Inconvénients |
|---|---|---|---|---|
| [A. Disque USB externe](Method-A-External-USB-Drive) | Débutant | Les deux sur un disque dur externe, branché en permanence sur la console | Jeux copiés rapidement ; rien à démonter | Disque externe branché en permanence ; compatibilité Xbox OG limitée sans le [Toolbox de compatibilité](OG-Xbox-Compatibility) |
| [B. Disque interne, mod par clé USB](Method-B-Internal-Drive-and-USB-Key) | Intermédiaire | Mod sur une clé USB ; jeux sur le disque interne (copiés en FTP) | Une clé USB suffit, très discret | Copie des jeux lente (FTP) ; console et ordinateur doivent être sur le même réseau local |
| [C. Tout en interne](Method-C-Fully-Internal) | Expert | Les deux sur le disque dur de la console | Rien de branché au quotidien ; transferts très rapides | Adaptateur SATA/eSATA/USB nécessaire ; disque à ressortir pour ajouter des jeux (ou FTP, lent) ; incompatible Bad Storage (stockage > 500 Go) |

Quelle que soit la méthode choisie, il reste toujours possible par la suite d'envoyer des jeux
par FTP (voir la [Method B](Method-B-Internal-Drive-and-USB-Key)), tant qu'Aurora tourne sur la
console.

## Installation des jeux

Une fois votre cible connectée dans TinyXbox360BackupManager (l'étape de connexion dépend de la
méthode choisie), l'ajout de jeux se fait toujours de la même façon :

1. À la première connexion, une fenêtre **Target content storage** s'ouvre et propose les
   dossiers par défaut où stocker vos jeux. Cliquez sur **Confirm** — l'app ne redemandera plus.
2. Ajoutez vos jeux avec le bouton **+** (« Add new games (ISO / XBLA) ») ou par
   glisser-déposer. L'app détecte le type de fichier, le convertit et le copie au bon endroit.
3. Les jeux apparaissent dans la grille. Un clic sur un jeu permet de voir les éléments
   installés pour lui (disques, DLC…).

> 📸 **Capture à prendre** : la fenêtre « Target content storage » avec Confirm, puis la grille
> de jeux avec quelques jaquettes.

## Configuration d'Aurora

Une fois sur Aurora, quelques réglages sont à faire une bonne fois pour toutes (bouton **Start**
pour ouvrir **Settings**) :

- **Content → Manage Paths** : ajoutez les dossiers où l'app installe vos jeux (le chemin exact
  est indiqué par la Toolbox si un dossier manque) avec une profondeur de scan de 3 ou plus —
  c'est ce qui fait apparaître vos jeux dans la bibliothèque Aurora.
- **Assets** : télécharge les synopsis, notes et jaquettes depuis le Xbox Live Marketplace pour
  tous vos jeux — nécessite que la console ait accès à Internet. Vous pouvez reconnecter la
  console au réseau une fois sur Aurora : XeUnshackle bloque automatiquement l'accès à Xbox Live
  (« Live Block »), pas de risque de bannissement.
- **Profile** : permet de définir un profil en connexion automatique dans Aurora, pour ne plus
  avoir à le sélectionner à chaque démarrage.

> 📸 **Capture à prendre** : les écrans Settings → Content → Manage Paths, Assets et Profile
> d'Aurora.

## Pour aller plus loin
- [Augmenter la compatibilité des jeux Xbox (originale) sur votre 360](OG-Xbox-Compatibility)
