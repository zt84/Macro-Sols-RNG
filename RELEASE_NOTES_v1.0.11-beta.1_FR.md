# Sol's RNG Control Center — BÊTA 1.0.11

## Page Patch et vérification des mises à jour GitHub

- La page Patch consulte les Releases publiques de `zt84/Macro-Sols-RNG` au démarrage de l'application.
- Une action **Rechercher les mises à jour** est disponible directement dans la page Patch.
- Un badge rouge `!` apparaît uniquement lorsqu'une Release plus récente que la version installée est trouvée et n'a pas encore été consultée. Le tag déjà vu est mémorisé localement.
- La page Patch affiche le nom, le tag, la date de publication et les notes de version de la Release.
- Le bouton GitHub ouvre la page officielle de la Release. Le téléchargement et l'installation restent manuels : l'application ne télécharge et n'exécute jamais une mise à jour automatiquement.
- Le contrôle lit uniquement les métadonnées publiques des Releases. Il n'envoie aucune configuration, URL de webhook, lien Roblox, identifiant de rôle ou journal personnel.

## Important

Le logiciel reste en bêta. Une connexion Internet est nécessaire pour vérifier les Releases. Si GitHub est indisponible ou limite temporairement les requêtes, l'application continue de fonctionner et la page Releases peut être ouverte manuellement.
