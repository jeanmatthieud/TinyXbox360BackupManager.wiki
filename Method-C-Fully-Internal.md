# Method C : Jeux et mod sur disque interne (expert)

Le mod est installé **directement sur le disque dur de la console** : plus besoin de clé USB
au démarrage. Les jeux sont copiés en branchant ce même disque sur votre ordinateur.

> [!WARNING]
> **Expérimental, réservé aux utilisateurs à l'aise avec un adaptateur de disque et l'idée de
> faire une sauvegarde avant.** Préférez la [Method A](Method-A-External-USB-Drive) ou la
> [Method B](Method-B-Internal-Drive-and-USB-Key) en cas de doute.

## Prérequis

- Un adaptateur SATA/eSATA ou SATA/USB pour brancher le disque de la console sur votre
  ordinateur.
- Les droits nécessaires pour accéder au disque brut depuis TinyXbox360BackupManager :
  - **Windows** : lancer l'app en tant qu'administrateur (clic droit → *Exécuter en tant
    qu'administrateur*).
  - **macOS** : lancer l'app depuis le Terminal avec `sudo` (voir le
    [README du projet](https://github.com/jeanmatthieud/TinyXbox360BackupManager#electric_plug-using-the-consoles-hard-drive)).
  - **Linux** : donner l'accès au disque avec `setfacl` (voir le
    [README du projet](https://github.com/jeanmatthieud/TinyXbox360BackupManager#electric_plug-using-the-consoles-hard-drive)).

> [!CAUTION]
> **Ne laissez jamais votre ordinateur formater, initialiser ou « réparer » ce disque.**
> Windows/macOS ne reconnaissent pas son système de fichiers et proposeront de le faire —
> acceptez et vous perdez tout. Sur l'invite, cliquez **Annuler** (Windows), **Ignorer**
> (macOS) ; sur Linux, le disque n'apparaît simplement dans aucun gestionnaire de fichiers,
> c'est normal. Faites une sauvegarde avant votre première écriture.

## Étapes

1. Éteignez la console et sortez son disque dur — la procédure dépend du modèle :
   - [Xbox 360 E](https://www.ifixit.com/Guide/Xbox+360+E+Hard+Drive+Replacement/22179)
   - [Xbox 360 S (Slim)](https://www.ifixit.com/Guide/Xbox+360+S+Hard+Drive+Replacement/3184)
   - [Xbox 360 (Fat)](https://web.archive.org/web/20250822204040/https://www.chlazza.net/xboxhdd.html)
2. Branchez le disque à votre ordinateur via l'adaptateur. **Si votre système propose de
   formater/initialiser le disque, refusez** (voir l'avertissement ci-dessus).
3. Lancez TinyXbox360BackupManager avec les droits nécessaires (voir Prérequis).
4. Allez dans la **Toolbox** → sur la carte **BadAvatar on a console hard drive**, cliquez sur
   **Install BadAvatar on an internal console hard drive** pour l'installer directement sur ce
   disque.
5. Cliquez sur l'icône **Select a target** → **Xbox 360 Internal Hard Drive (FATX)** →
   sélectionnez le disque dans la liste.
6. Ajoutez vos jeux : voir la section « [Installation des jeux](Home#installation-des-jeux) »
   de la page d'accueil — la copie est locale, donc rapide.
7. Une fois terminé, débranchez le disque et remontez-le dans la console.
8. Rallumez la console **sans aucune clé USB branchée** : le mod se lance de lui-même.

> 📸 **Capture à prendre** : la carte « BadAvatar on a console hard drive » dans la Toolbox,
> puis la fenêtre de connexion avec « Xbox 360 Internal Hard Drive (FATX) » sélectionné.

## Dépannage

- **Le disque n'apparaît pas dans l'app** : vérifiez les droits d'accès (voir Prérequis) —
  sans eux, les disques apparaissent grisés.
- **Mon disque fait plus de 500 Go et le mod refuse de s'installer** : il s'agit probablement
  d'un disque **Bad Storage**, non supporté pour installer BadAvatar. Il reste toutefois
  possible d'y installer vos jeux directement (étape 5 et suivantes) — il vous faudra alors
  passer par la [Method B](Method-B-Internal-Drive-and-USB-Key) pour lancer le mod via une clé USB.
- Pour retirer le mod du disque, connectez-vous au disque (« Xbox 360 Internal Hard Drive
  (FATX) »), puis sur la page **Device status**, carte **BadAvatar on the hard drive**, cliquez
  sur **Remove BadAvatar from this hard drive**.
