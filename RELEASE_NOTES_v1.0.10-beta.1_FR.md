# Sol's RNG Control Center — BÊTA 1.0.10

## Correctif du délai de détection des marchands

- La lecture OCR des marchands utilise maintenant son propre intervalle cible fixe de 1,0 seconde ; elle ne dépend plus du paramètre général `PollSeconds` des réglages d'écran/journaux. Un intervalle d'écran de 30 ou 60 secondes ne peut donc plus ralentir le scan Merchant. Une seconde est une cadence cible entre les débuts de cycles : une capture ou une OCR lente peut prendre plus longtemps, et les cycles dépassant 2,5 secondes sont signalés dans le journal.
- Les notifications Discord des marchands sont envoyées hors du thread de capture/OCR. Jusqu'à huit destinations webhook sont traitées en parallèle ; un webhook lent ou inaccessible ne bloque donc plus la surveillance des marchands.
- Le journal indique la cadence cible et signale les cycles OCR qui dépassent 2,5 secondes, pour faciliter le diagnostic d'un ralentissement de la capture Windows ou de la reconnaissance OCR.

## Fonctionnalités incluses

- Annonces Mari, Jester et Rin avec référence au démarrage et protection anti-doublon.
- Plusieurs destinations webhook Discord par catégorie.
- Notifications de biomes et d'auras, avec filtre de rareté des auras.
- Interface française et anglaise, Accueil guidé, FAQ, diagnostics et tests.

## Limites de la BÊTA

- Cette version doit encore être testée sur de vrais PC Windows 10/11 64 bits.
- La détection dépend de la zone de chat Roblox visible, de la qualité OCR et de la capture Windows.
- L'exécutable n'est pas signé ; télécharge-le uniquement depuis la page Releases de ce dépôt. Ne désactive pas les protections Windows pour le lancer.
