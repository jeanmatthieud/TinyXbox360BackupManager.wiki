# Augmenter la compatibilité des jeux Xbox (originale)

La Xbox 360 joue aux jeux Xbox (originale) via un émulateur de Microsoft. Il ne vit pas avec
vos jeux : il occupe une partition à part du disque dur, appelée **`HddX`**. Cette partition
n'existe que sur les disques formatés en usine par Microsoft — un disque tiers, reformaté, ou
qui a perdu cette partition **ne peut tout simplement pas lancer de jeu Xbox (originale)**,
quoi qu'affiche le dashboard.

Le tableau **Toolbox** de TinyXbox360BackupManager permet de recréer/mettre à jour cette
partition.

> [!WARNING]
> **Expérimental.** Cette opération remplace la partition, en effaçant d'abord ce qui s'y
> trouve. **Cochez « Backup the current compatibility files first (zip file) »** au premier
> essai — vous choisissez où l'archive est enregistrée.

## Prérequis

- Aucune cible connectée dans l'app (déconnectez-vous d'abord, comme pour l'outil BadAvatar) —
  c'est cet outil qui vous fera choisir la console, à l'étape 6 : par le réseau (console
  allumée, Aurora lancé) ou par le disque dur branché à l'ordinateur.
- Si la partition `HddX` n'existe pas du tout sur votre disque, cet outil ne peut pas la créer
  — il vous l'indiquera. Il faut d'abord la recréer avec l'homebrew *HDD Compatibility
  Partition Fixer* (lancé sur la console) ou avec FATXplorer.

## Étapes

1. Déconnectez toute cible dans l'app si besoin.
2. Allez dans la **Toolbox** → carte **Original Xbox compatibility**.
3. Cochez **« Backup the current compatibility files first (zip file) »** si c'est votre
   premier passage.
4. Choisissez le pack à installer (voir tableau ci-dessous).
5. Cochez **« Update the per-title configs to support more games »** pour ajouter les fichiers
   de configuration par jeu les plus à jour (utilisés par le **Xefu Spoofer**, voir Dépannage) —
   ils permettent de régler au mieux chaque jeu.
6. Lancez l'installation. Dans la fenêtre **« Which Xbox 360 should get the compatibility
   files? »**, choisissez **Remote Xbox 360 over Network (WiFi / Ethernet)** ou **Xbox 360
   Internal Hard Drive (FATX)**, puis **Next** pour confirmer.

> 📸 **Capture à prendre** : la carte « Original Xbox compatibility » dans la Toolbox, avec le
> sélecteur de pack visible.

## Quel pack choisir ?

| Pack | Ce que c'est | Console |
|---|---|---|
| **Retail — non modifié** | Les émulateurs officiels, tels que sur un disque d'origine. | N'importe quelle console, même stock |
| **Hacké — sans liste blanche** | Les mêmes, sans restriction ni liste de jeux autorisés, plus des émulateurs plus récents. | JTAG / RGH / XDK uniquement |
| **Hacké — avec HUD** | Comme ci-dessus, mais le guide Xbox 360 reste accessible en jeu (utilise plus de mémoire, quelques jeux tournent moins bien). | JTAG / RGH / XDK uniquement |

Sur une console modée via ce guide, choisissez un pack **Hacké** pour augmenter la compatibilité avec vos jeux.

Pour les utilisateurs avancés, il est possible d'ajouter ses propres packs (une simple URL) dans
la page **Settings** de l'app ; ils viennent s'ajouter à la liste, après les packs par défaut.

## Restaurer une sauvegarde

L'icône **« Restore a compatibility backup (.zip) »** (en haut à droite de la carte) permet de
reprendre une archive que l'outil a créée précédemment et de la remettre sur une console, avec
les mêmes étapes que pour installer un pack.

## Dépannage

- **Un jeu plante, se fige ou n'avance pas dans les menus** : ce n'est souvent pas une mauvaise
  copie du jeu, mais le mauvais **émulateur** sélectionné pour ce jeu précis. Utilisez le script
  **Xefu Spoofer** sur la console (dans Aurora : *Back → Scripts → Aurora Repo Browser →
  Utility Scripts → Xefu Spoofer*) pour choisir la bonne révision, en consultant la
  [liste de compatibilité ConsoleMods](https://consolemods.org/wiki/Xbox_360:Original_Xbox_Games_Compatibility_List).
- **Un jeu se fige avec un écran noir** : désactivez les plugins avant de lancer le jeu
  (serveurs stealth, HvP2, Aurora Crash Patcher), ou appuyez sur Eject juste après l'allumage
  pour démarrer plugins désactivés.
- **Un jeu perd beaucoup d'images/seconde** (GTA III, Vice City, Halo CE, Counter-Strike…) :
  passez l'affichage de la console en 480p.
- **Après un changement de pack, un jeu se comporte bizarrement** : essayez de vider le cache
  système (*Réglages système → Système → Stockage → Vider le cache système*).
