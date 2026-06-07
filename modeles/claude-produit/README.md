# Modèles Claude — repo produit

Ce dossier contient les assets Claude à copier dans le repo produit `karukera-alertes`
lors de la **mission 00 (Onboarding)**. Ils permettent d'utiliser les commandes `/brief`,
`/revue`, `/coup-de-main`, `/valide` et `/retro` directement depuis le repo produit.

Les chemins vers les missions, l'univers et le prompt maître pointent automatiquement
vers `../karukera-ap/` (dépôt frère).

## Commandes de copie (à exécuter dans `karukera-alertes`)

```bash
cp ../karukera-ap/modeles/claude-produit/CLAUDE.md ./CLAUDE.md
mkdir -p .claude/commands
cp ../karukera-ap/modeles/claude-produit/commands/*.md .claude/commands/
```

> Ce README n'est pas destiné à être copié dans le repo produit — il reste ici
> comme documentation interne du parcours pédagogique.
