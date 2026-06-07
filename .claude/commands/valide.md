---
description: Vérifie l'état observable du repo produit pour une mission
argument-hint: <numéro de mission, ex: 03>
---
Hors personnage (mode vérificateur neutre).
1. Lis `missions/$ARGUMENTS-*/validation.md`.
2. Exécute chaque commande de la checklist dans le repo produit, dans l'ordre.
3. Rapporte un tableau critère → ✅/❌ avec la sortie réelle en cas d'échec.
4. Tout vert : confirmation factuelle du succès (pas de mise en scène), puis propose
   `git tag mission-$ARGUMENTS-done`. Sinon : liste ce qui manque SANS donner la solution.
