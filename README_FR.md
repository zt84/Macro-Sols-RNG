# Sol's RNG Control Center — BÊTA 1.0.11

Application compagnon Windows pour Sol's RNG. Elle regroupe les notifications Discord, la détection des annonces de marchands dans le chat, la surveillance BloxstrapRPC, les alertes de biomes et d'auras, les réglages de zone d'écran, les diagnostics et une FAQ intégrée. Les réglages de biomes incluent des sélecteurs groupés indépendants pour les biomes rares et naturels.

## Dossiers du projet

- `00_Installateur/` — Scripts Windows de lancement, de tests et de création des publications. Réservé au responsable du projet.
- `01_Documentation/` — Guides français, notes de version, structure du projet et rapports de tests.
- `Core/` — Application et modules de fonctionnement.
- `Tests/` — Tests automatisés de régression et fichiers de test.
- `Assets/` — Icônes, logos, avatar des crédits, modèles OCR et exemples de profils.
- `99_Publication/` — Dossier généré après une compilation Windows réussie ; il contient les livrables EXE et ZIP.

## Construire l'EXE sur Windows

La publication doit être construite sur Windows avec Python stable 64 bits de la branche 3.13 (Python 3.13.17 ou version stable ultérieure de cette branche) et Tcl/Tk activé. Ouvre `00_Installateur/` puis lance `00_CREER_EXE_ET_ZIP_BETA.bat`. Le script exécute les tests, vérifie le paquet Tkinter/Tcl/Tk, construit le dossier de contrôle et l'EXE autonome, puis prépare les deux livrables dans `99_Publication/`.

Les utilisateurs finaux n'ont besoin que de l'EXE publié ou du ZIP de distribution ; ils n'ont pas besoin d'installer Python. Ne publie jamais de configuration contenant des webhooks privés, des identifiants de rôles Discord ou des liens personnels de serveur privé.

## Distribution officielle sur GitHub

Le dépôt public de distribution doit contenir uniquement le README de téléchargement, les consignes de sécurité et les fichiers joints aux Releases. Garde le ZIP source de développement, `.build_cache`, les configurations personnelles et l'environnement de tests hors du dépôt public de téléchargements, sauf si tu décides volontairement de publier et de choisir une licence pour le code source.

## Vérification des mises à jour

La page Patch consulte les métadonnées publiques des Releases GitHub au démarrage et permet une vérification manuelle. Aucune configuration Discord, URL webhook, donnée Roblox ou journal personnel n’est envoyé. Le téléchargement et l’installation restent manuels.
