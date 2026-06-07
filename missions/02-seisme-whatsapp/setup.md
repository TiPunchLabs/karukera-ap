# Mission 02 — Setup

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

## Prérequis

**Tag Git requis :** `mission-01-done`

Vérifie que ton dépôt `karukera-alertes` est bien à l'état de fin de la mission 01 :

```bash
git tag | grep mission-01-done
```

**Sortie attendue :**

```
mission-01-done
```

Si le tag est absent, termine la mission 01 et pose le tag avant de continuer.

------

## État de départ

Le dépôt `karukera-alertes` doit être dans l'état créé lors de la mission 01 :

```
karukera-alertes/
├── .claude/commands/
├── .gitignore
├── .python-version
├── CLAUDE.md
├── README.md
├── data/
│   └── contacts.csv
├── pyproject.toml
├── scripts/
│   └── show_contacts.py
└── src/
    └── karukera_alertes/
        └── __init__.py
```

Le dossier `data/` existe déjà depuis la mission 01. L'atelier te guide pour y copier
le fichier GeoJSON.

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
import json

with open('data/usgs-week.json', encoding='utf-8') as f:
    data = json.load(f)

# Patch one feature
for feat in data['features']:
    if feat['id'] == 'pt26154001':
        feat['properties']['mag'] = None
        break

with open('data/usgs-week.json', 'w', encoding='utf-8') as f:
    json.dump(data, f, indent=2)
"
```

Lance ce bloc depuis le dossier `karukera-alertes/`, **puis** lance directement le script
pour constater le comportement.
