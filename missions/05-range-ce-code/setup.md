# Mission 05 — État de départ

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

## Prérequis

Le tag `mission-04-done` doit exister dans le dépôt produit `karukera-alertes`.

Vérifie :

```bash
git tag | grep mission-04-done
```

**Sortie attendue :**

```
mission-04-done
```

Si le tag est absent, retourne à `validation.md` de la mission 04 et complète la
checklist avant de commencer.

------

## Données nécessaires

Aucune nouvelle donnée n'est nécessaire pour cette mission. Les fichiers `data/coupures.csv`
et `data/usgs-week.json` sont déjà présents depuis les missions précédentes.

------

## Sabotage — Défi 2 : import circulaire

> ⚠️ N'applique ce bloc **que** si tu travailles sur le défi 2. Ne l'applique pas
> pendant l'atelier principal.

Ajoute la ligne suivante à la **fin** de `src/karukera_alertes/config.py` :

```python
from karukera_alertes.dates import parse_date  # noqa: F401
```

Puis ajoute la ligne suivante au **début** de `src/karukera_alertes/dates.py`, juste
après `from datetime import datetime` :

```python
from karukera_alertes.config import FORMAT_ISO, FORMAT_FR  # noqa: F811
```

Ces deux lignes créent un cycle : `config` importe `dates`, et `dates` importe `config`.

Pour rétablir l'état propre après le défi :
- Supprime la ligne ajoutée dans `config.py`.
- Supprime la ligne ajoutée dans `dates.py`.

------

## Sabotage — Défi 3 : commits non conformes

> ⚠️ N'applique ce bloc **que** si tu travailles sur le défi 3. Ne l'applique pas
> pendant l'atelier principal.

Lance ces commandes depuis la racine de `karukera-alertes` :

```bash
echo "# placeholder" >> scripts/show_contacts.py
git add scripts/show_contacts.py
git commit -m "wip"

echo "# another placeholder" >> scripts/quake_report.py
git add scripts/quake_report.py
git commit -m "fix stuff"
```

Ces deux commits ont des messages non conformes aux Conventional Commits. L'historique
`git log --oneline` affichera `wip` et `fix stuff` parmi les commits récents.

Pour rétablir l'état propre après le défi (si tu veux repartir proprement) :

```bash
git reset HEAD~2             # retire les 2 derniers commits (garde les fichiers modifiés)
git checkout -- scripts/show_contacts.py scripts/quake_report.py
```
