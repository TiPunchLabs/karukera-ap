# Mission 01 — Setup

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

## Prérequis

**Tag Git requis :** `mission-00-done`

Vérifie que ton dépôt `karukera-alertes` est bien à l'état de fin de la mission 00 :

```bash
git tag | grep mission-00-done
```

**Sortie attendue :**

```
mission-00-done
```

Si le tag est absent, termine la mission 00 et pose le tag avant de continuer.

------

## État de départ

Le dépôt `karukera-alertes` doit être dans l'état créé lors de la mission 00 :

```
karukera-alertes/
├── .claude/commands/
├── .gitignore
├── .python-version
├── CLAUDE.md
├── README.md
├── pyproject.toml
└── src/
    └── karukera_alertes/
        └── __init__.py
```

Les dossiers `data/` et `scripts/` n'existent pas encore — l'atelier te guide pour les
créer.

------

## Données

Le fichier de données de la mission est fourni dans le dépôt pédagogique. L'atelier
(étape 1) te donne la commande exacte pour le copier dans `karukera-alertes/data/`.

Le fichier est l'export CSV d'Élodie « en l'état » — il contient ce qu'il contient,
sans nettoyage préalable. C'est intentionnel : les défis exploitent les imperfections
de ce fichier réel.

------

## Aucun sabotage à appliquer

Le « sabotage » de cette mission est déjà dans les données : le fichier CSV fourni
contient des lignes en double, des formats de téléphone hétérogènes et un champ vide.
Ce sont les bugs que le défi 2 te demande de corriger.

Pas de bloc de sabotage pour cette mission : les défauts sont déjà dans l'export réel
d'Élodie (doublons, formats hétérogènes, champ vide) — c'est le sabotage du monde réel.

**Ne modifie pas le fichier CSV avant de commencer l'atelier.**
