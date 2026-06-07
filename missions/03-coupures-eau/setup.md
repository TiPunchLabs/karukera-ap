# Mission 03 — Setup

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

------

## Prérequis

**Tag Git requis :** `mission-02-done`

Vérifie que ton dépôt `karukera-alertes` est bien à l'état de fin de la mission 02 :

```bash
git tag | grep mission-02-done
```

**Sortie attendue :**

```
mission-02-done
```

Si le tag est absent, termine la mission 02 et pose le tag avant de continuer.

------

## État de départ

Le dépôt `karukera-alertes` doit être dans l'état créé lors de la mission 02 :

```
karukera-alertes/
├── .claude/commands/
├── .gitignore
├── .python-version
├── CLAUDE.md
├── README.md
├── data/
│   ├── contacts.csv
│   └── usgs-week.json
├── pyproject.toml
├── scripts/
│   ├── quake_report.py
│   └── show_contacts.py
└── src/
    └── karukera_alertes/
        └── __init__.py
```

Le dossier `data/` existe déjà. L'atelier te guide pour y copier le fichier CSV.

------

## Données

Le fichier de données de la mission est fourni dans le dépôt pédagogique. L'atelier
(étape 1) te donne la commande exacte pour le copier dans `karukera-alertes/data/`.

------

## Sabotage — défi 2

Applique ce bloc **uniquement** quand tu arrives au défi 2. **Ne lis pas la nature
de la panne avant de lancer le script** — c'est à toi de la diagnostiquer.

```bash
python3 -c "
content = open('data/coupures.csv', encoding='utf-8').read()
content = content.replace('2026-06-05 08:30', '05-06-2026 08:30', 1)
open('data/coupures.csv', 'w', encoding='utf-8').write(content)
"
```

Lance ce bloc depuis le dossier `karukera-alertes/`, **puis** lance directement le script
pour constater le comportement.
