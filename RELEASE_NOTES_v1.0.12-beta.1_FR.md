# Sol's RNG Control Center — BÊTA 1.0.12

## Correctif de la page Patch

- Correction de l'empilement des zones de défilement lors de la vérification GitHub.
- La page Patch détruit maintenant son ancien contenu avant chaque rafraîchissement.
- Une seule zone de défilement et une seule barre verticale doivent rester visibles, au démarrage comme après la réponse de GitHub.
- La vérification continue de consulter uniquement les métadonnées publiques des Releases GitHub.
- Les mises à jour restent manuelles : aucun EXE ou ZIP n'est téléchargé ni exécuté automatiquement.

## Vérification

- Régression ajoutée pour empêcher l'empilement des pages Patch.
- Scénarios de comparaison de versions couverts : version locale en avance, version à jour et nouvelle Release disponible.
- La suite automatisée doit être exécutée sur le ZIP source avant publication ; la construction et le lancement de l'EXE doivent être validés sur Windows 10/11 64 bits.

## BÊTA

Cette version reste une bêta. La capture OCR, BloxstrapRPC, Discord et les performances peuvent varier selon les PC. Consulte les notes et télécharge uniquement depuis cette page officielle.
