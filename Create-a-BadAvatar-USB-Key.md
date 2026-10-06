# Créer une clé USB BadAvatar

Cette page est commune aux méthodes [A](Method-A-External-USB-Drive) et
[B](Method-B-Internal-Drive-and-USB-Key) : elle explique comment préparer le support qui
lance le mod (dashboard **Aurora**) au démarrage de la console, sans rien souder ni ouvrir.

## Prérequis

- Une clé USB (ou un disque dur externe pour la [Method A](Method-A-External-USB-Drive)),
  fraîchement formatée en FAT32 (donc vide).

## Étapes

1. Branchez la clé/le disque USB sur votre ordinateur.
2. Ouvrez TinyXbox360BackupManager, allez dans la **Toolbox**.
3. Sur la carte **BadAvatar USB key**, cliquez sur **Create the BadAvatar USB key**.
4. Dans la fenêtre **Select the USB key for BadAvatar**, choisissez votre clé/disque dans la
   liste — vérifiez bien la taille et le nom pour ne pas vous tromper de support.
5. Si votre dashboard n'est pas en version 2.0.17559.0, cochez **« Also download and add the
   official system update »** : elle sera installée automatiquement au premier démarrage, en
   même temps que BadAvatar.
6. Validez : l'app télécharge les composants nécessaires (ABadAvatar, XeUnshackle, Aurora) et
   les installe sur le support.
7. Une fois terminé, éjectez proprement le disque.

> 📸 **Capture à prendre** : la Toolbox avec la carte « BadAvatar USB key », puis la fenêtre
> « Select the USB key for BadAvatar ».

## Démarrer la console avec la clé

1. Branchez la clé/le disque sur la Xbox 360, console éteinte.
2. **Avant d'allumer la console : déconnectez-la d'Internet, désactivez la connexion
   automatique de profil, et débranchez toute autre clé USB BadAvatar** (la console cherche
   d'abord une clé branchée) — c'est nécessaire pour éviter un bannissement de votre
   compte/console.
3. Allumez la console et laissez-la arriver jusqu'à l'écran de sélection du profil/avatar :
   le mod se déclenche automatiquement à cet écran, sans manipulation supplémentaire.
4. Le dashboard **Aurora** se lance à la place du dashboard habituel.

> 📸 **Capture à prendre** : l'écran de sélection de profil au moment où le mod démarre, puis
> l'écran d'accueil Aurora.

## Dépannage

- **Les avatars restent gris** : votre dashboard console n'est pas à jour. Faites une mise à
  jour système hors ligne (*Réglages système → Mise à jour de la console*) puis réessayez.
- **L'app refuse le disque à l'étape 4** : il n'est pas formaté en FAT32 — l'app ne formate rien
  elle-même, formatez-le vous-même (outil de formatage de votre système, système de fichiers
  « FAT32 ») puis réessayez.
- **Ça ne se lance pas sur la console** : vérifiez que le disque est bien branché avant
  l'allumage.
- **Non persistant** : cette méthode doit être refaite à chaque démarrage/redémarrage de la
  console. Pour ne plus avoir de clé à brancher, voir [Method C](Method-C-Fully-Internal).
