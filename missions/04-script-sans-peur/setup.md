# Mission 04 — Setup

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

------

## Prérequis

**Tag Git requis :** `mission-03-done`

Vérifie que ton dépôt `karukera-alertes` est bien à l'état de fin de la mission 03 :

```bash
git tag | grep mission-03-done
```

**Sortie attendue :**

```
mission-03-done
```

Si le tag est absent, termine la mission 03 et pose le tag avant de continuer.

------

## État de départ

Le dépôt `karukera-alertes` doit être dans l'état créé lors de la mission 03 :

```
karukera-alertes/
├── .claude/commands/
├── .gitignore
├── .python-version
├── CLAUDE.md
├── README.md
├── data/
│   ├── contacts.csv
│   ├── coupures.csv
│   └── usgs-week.json
├── pyproject.toml
├── reports/
│   └── .gitkeep
├── scripts/
│   ├── quake_report.py
│   ├── show_contacts.py
│   └── water_report.py
└── src/
    └── karukera_alertes/
        └── __init__.py
```

Aucune nouvelle donnée n'est nécessaire pour cette mission — on réutilise `data/coupures.csv`
de la mission 03.

------

## Sabotage — défi 2

Applique ce bloc **uniquement** quand tu arrives au défi 2. **Ne lis pas la nature
de la modification avant de lancer les tests** — c'est à toi de la diagnostiquer.

```bash
python3 -c "
path = 'tests/test_water_report.py'
content = open(path, encoding='utf-8').read()
content = content.replace(
    'assert \"Sainte-Anne\" in report_content',
    'assert \"Le Moule\" in report_content',
    1,
)
open(path, 'w', encoding='utf-8').write(content)
"
```

Lance ce bloc depuis le dossier `karukera-alertes/`, **puis** lance directement les tests
pour constater le comportement.
