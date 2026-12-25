# Ma salle de sport — application web installable

## Contenu
- `index.html` : application (photos, catégories, fiches, deux profils de poids, historique)
- `manifest.webmanifest` : configuration d'installation
- `sw.js` : cache hors ligne
- `icon-192.png` et `icon-512.png` : icônes

## Mise en ligne
Une PWA doit être publiée sur une adresse HTTPS pour pouvoir être installée depuis Safari.
La méthode la plus simple :
1. Crée un compte sur GitHub.
2. Crée un dépôt public nommé `ma-salle-de-sport`.
3. Ajoute les 5 fichiers de ce dossier à la racine du dépôt.
4. Dans Settings > Pages, choisis Deploy from a branch, puis `main` et `/ (root)`.
5. Attends la publication. Ton URL sera du type `https://TON-PSEUDO.github.io/ma-salle-de-sport/`.

## Installation sur iPhone
1. Ouvre l'URL dans Safari (pas dans le navigateur intégré d'une autre application).
2. Appuie sur Partager.
3. Choisis « Sur l'écran d'accueil » puis « Ajouter ».
4. Lance l'application depuis sa nouvelle icône.

## Données et confidentialité
Les données sont stockées dans le navigateur sur l'appareil (localStorage). L'application fonctionne hors ligne après son premier chargement, mais les données ne sont pas synchronisées entre appareils et peuvent être perdues si les données du site sont effacées. Utilise régulièrement « Exporter ma sauvegarde » et conserve le fichier dans Fichiers/iCloud Drive.
