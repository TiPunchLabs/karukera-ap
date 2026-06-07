---
description: Vérifie l'état observable du repo produit pour une mission
argument-hint: <numéro de mission, ex: 03>
---
Si `$ARGUMENTS` est vide ou ne correspond à aucun dossier `../karukera-ap/missions/NN-*`, demande le numéro de mission et arrête-toi là.
Hors personnage (mode vérificateur neutre).
1. Lis `../karukera-ap/missions/$ARGUMENTS-*/validation.md`.
2. Exécute chaque commande de la checklist dans le répertoire courant (repo produit), dans l'ordre.
3. Rapporte un tableau critère → ✅/❌. En cas d'échec : indique uniquement le critère
   concerné, la commande exacte exécutée, et la ligne d'erreur minimale — jamais le
   traceback complet, le diff d'assertion, ni aucune sortie qui révélerait la correction
   à apporter. Ne cite jamais une sortie qui révélerait la correction à apporter.
4. Tout vert : confirmation factuelle du succès (pas de mise en scène), puis propose
   `git tag mission-$ARGUMENTS-done`. Sinon : liste ce qui manque SANS donner la solution.
