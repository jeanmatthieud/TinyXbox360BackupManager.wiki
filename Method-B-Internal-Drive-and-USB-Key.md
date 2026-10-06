# Method B : Jeux sur disque interne, mod via clé USB (intermédiaire)

Une petite clé USB sert uniquement à lancer le mod à chaque démarrage ; les jeux sont copiés
directement sur le **disque dur interne** de la console via le réseau (FTP).

## Prérequis

- Une clé USB (pas besoin qu'elle soit grande, elle ne contient pas les jeux).
- La console et l'ordinateur sur le **même réseau local** (idéalement la console reliée en
  Ethernet, plus stable qu'en Wi-Fi pour un transfert de fichiers).
- **Extinction automatique désactivée** sur la console (*Réglages système → Console → Options
  d'alimentation → Extinction automatique* → Désactivée) : un transfert FTP peut prendre du
  temps, la console ne doit pas s'éteindre toute seule en cours de route.

## Étapes

1. Suivez [Créer une clé USB BadAvatar](Create-a-BadAvatar-USB-Key) pour préparer votre clé USB.
2. Branchez la console en Ethernet à votre réseau local (box/routeur), **sans accès à
   Internet/Xbox Live** — par exemple en la reliant directement à votre ordinateur, ou sur un
   réseau/box dont l'accès internet est coupé.
3. Démarrez la console avec la clé branchée (voir « Démarrer la console avec la clé » dans
   [Créer une clé USB BadAvatar](Create-a-BadAvatar-USB-Key)).
4. Dans TinyXbox360BackupManager, cliquez sur l'icône **Select a target** (bas à gauche) →
   **Remote Xbox 360 over Network (WiFi / Ethernet)**. L'app recherche automatiquement votre
   Xbox 360 sur le réseau et affiche son IP si elle la trouve.
5. Si elle n'est pas trouvée, cliquez sur **Enter manually** et renseignez l'IP et les
   identifiants FTP (`xboxftp` / `xboxftp` par défaut) — sur la console, dans Aurora, appuyez
   sur **Select** pour afficher son IP, puis **Start → Modules → FTP Server** pour les
   identifiants. Cliquez sur **Connect**.
6. Ajoutez vos jeux : voir la section « [Installation des jeux](Home#installation-des-jeux) »
   de la page d'accueil. Chaque jeu est converti sur votre ordinateur puis envoyé à la console
   par FTP — c'est l'étape la plus longue, soyez patient.
7. Pensez à faire les réglages Aurora décrits dans « [Configuration d'Aurora](Home#configuration-daurora) », notamment **Content → Manage Paths** pour que vos jeux apparaissent.

> 📸 **Capture à prendre** : l'écran réseau d'Aurora avec l'IP visible, puis la fenêtre de
> connexion FTP dans l'app remplie, puis un transfert de jeu en cours.

## Dépannage

- **Le transfert est très lent** : c'est normal, le FTP est plus lent qu'une copie USB directe.
  De plus, un seul transfert à la fois est effectué, pour respecter les capacités techniques du
  serveur FTP de la Xbox 360 (l'app s'en charge automatiquement).
- **Impossible de se connecter en FTP** : vérifiez l'IP (elle peut changer si la console
  redémarre) et que console/ordinateur sont bien sur le même réseau.
