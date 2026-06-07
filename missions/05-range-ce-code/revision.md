# Mission 05 — Fiche de révision

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

## Tiroirs

### Où va le code partagé entre plusieurs scripts ?

Dans un **module** du package (`src/karukera_alertes/`). Un module = un fichier `.py`
avec une responsabilité claire. Un package = un dossier avec un `__init__.py`.

```
src/karukera_alertes/
├── __init__.py     ← signal : c'est un package (peut être vide)
├── config.py       ← constantes partagées
├── dates.py        ← fonctions de parsing de dates
└── io_utils.py     ← utilitaires d'I/O
```

### Comment importer depuis le package dans un script ?

Avec un **import absolu** — la forme recommandée :

```python
from karukera_alertes.dates import parse_date
from karukera_alertes.config import REFERENCE_NOW, REPORTS_DIR
from karukera_alertes.io_utils import write_report_atomic
```

L'import absolu désigne le module par son chemin complet depuis la racine du package.
Il est lisible, non ambigu, et fonctionne quel que soit l'endroit depuis lequel le
script est appelé.

### Comment s'assure-t-on qu'on n'a rien cassé en refactorisant ?

On **lance les tests avant et après** chaque modification. Si les tests passaient avant
et passent encore après, le comportement observable est inchangé.

```bash
uv run pytest -q   # avant le refactoring → tous verts
# ... modifications ...
uv run pytest -q   # après le refactoring → tous verts
```

Un test qui passe = une preuve qu'une fonctionnalité fonctionne. Plusieurs tests qui
passent = un filet de sécurité pour le refactoring.

### Comment travaille-t-on sur un chantier sans risquer de casser `main` ?

En créant une **branche Git** dédiée au chantier.

```bash
git checkout -b refactor/shared-package  # créer et basculer
# ... travailler, commiter ...
git switch main                           # revenir sur main
git merge refactor/shared-package         # intégrer le travail
git branch -d refactor/shared-package     # supprimer la branche
```

`main` reste intact pendant tout le chantier. Si le chantier échoue, on le supprime
et `main` est toujours dans l'état précédent.

### Qui surveille la qualité et la cohérence du style ?

**Ruff** — linter + formateur Python :

```bash
uv run ruff check .          # détecte les problèmes (imports inutilisés, style...)
uv run ruff check --fix .    # corrige automatiquement les problèmes simples
uv run ruff format .         # uniformise la mise en forme
uv run ruff format --check . # vérifie sans modifier (mode CI)
```

------

## Tables de syntaxe

### Imports

| Forme | Exemple | Quand l'utiliser |
|---|---|---|
| `import module` | `import os` | Module stdlib utilisé avec `os.replace(...)` |
| `from package.module import name` | `from karukera_alertes.dates import parse_date` | Import absolu recommandé |
| `from package import module` | `from pathlib import Path` | Module qu'on utilise souvent |
| `from module import *` | — | **Jamais** — pollue le namespace, rend les dépendances invisibles |

### Commandes Git — branches

| Commande | Description |
|---|---|
| `git checkout -b nom` | Créer une branche et basculer dessus |
| `git switch nom` | Basculer sur une branche existante |
| `git branch` | Lister les branches (astérisque = branche courante) |
| `git merge nom` | Merger `nom` dans la branche courante |
| `git branch -d nom` | Supprimer une branche (refuse si non mergée) |
| `git branch -D nom` | Supprimer une branche de force (perd les commits non mergés) |

### Conventional Commits — types

| Type | Quand l'utiliser | Exemple |
|---|---|---|
| `feat:` | Nouvelle fonctionnalité pour l'utilisateur | `feat: add earthquake report script` |
| `fix:` | Correction de bug | `fix: handle missing date field in CSV` |
| `refactor:` | Restructuration sans changement de comportement | `refactor: extract shared package` |
| `chore:` | Maintenance (config, dépendances, outillage) | `chore: add ruff to dev dependencies` |
| `docs:` | Documentation uniquement | `docs: update README with setup steps` |
| `test:` | Ajout ou modification de tests | `test: add coverage for missing file case` |

### Commandes ruff

| Commande | Effet |
|---|---|
| `uv run ruff check .` | Vérifier tout le projet |
| `uv run ruff check --fix .` | Corriger automatiquement les erreurs simples |
| `uv run ruff format .` | Formater tout le projet |
| `uv run ruff format --check .` | Vérifier le formatage sans modifier (CI) |
| `uv run ruff check fichier.py` | Vérifier un seul fichier |

------

## Pièges classiques

### Import circulaire

```python
# config.py
from karukera_alertes.dates import parse_date   # ← config importe dates

# dates.py
from karukera_alertes.config import FORMAT_ISO  # ← dates importe config
# => ImportError: cannot import name 'FORMAT_ISO' from partially initialized module
```

**Cause :** Python charge `config` → commence à charger `dates` → `dates` demande
`config` → mais `config` n'est pas encore complètement chargé → erreur.

**Solution :** Éviter les cycles. Si `A` importe `B`, `B` ne doit pas importer `A`.
Restructurer : mettre les constantes dans `config.py`, les fonctions dans `dates.py`,
`dates.py` n'importe pas depuis `config.py`.

### `from module import *`

```python
from karukera_alertes.dates import *   # ← importe tout ce que contient dates.py
```

**Problème :** On ne sait plus d'où vient chaque nom. Si deux modules exportent un
nom identique, l'un écrase l'autre silencieusement. Les outils comme ruff ne peuvent
plus vérifier les imports inutilisés.

**Règle :** Toujours nommer explicitement ce qu'on importe.

### Refactorer sans tests

Refactorer sans suite de tests, c'est déplacer du code sans filet. Le script peut
sembler fonctionner sur les cas habituels mais casser sur les cas limites (fichier
absent, date malformée, sortie vide) que les tests couvraient.

**Règle :** Avant de refactoriser, vérifier que `uv run pytest` est vert. Après le
refactoring, vérifier qu'il est toujours vert.

### Branche jamais mergée

Une branche oubliée sur laquelle du travail a été fait mais jamais mergé sur `main`.
Au bout de quelques semaines, personne ne sait ce qu'elle contient ni si elle est
encore utile.

**Règle :** Merger ou supprimer une branche dès que le chantier est terminé. `git branch`
doit rester propre.

------

## Glossaire FR → EN

| Terme français | Identifiant anglais | Note |
|---|---|---|
| module | `module` | Fichier `.py` importable |
| package | `package` | Dossier avec `__init__.py` |
| import absolu | absolute import | `from pkg.module import name` |
| import relatif | relative import | `from .module import name` — éviter dans les scripts |
| branche | branch | Ligne de développement indépendante dans Git |
| merger | merge | Intégrer une branche dans une autre |
| linter | linter | Outil qui analyse le code sans l'exécuter |
| formateur | formatter | Outil qui uniformise la mise en forme du code |
| import circulaire | circular import | A importe B, B importe A — erreur |
| constante | constant | Variable en MAJUSCULES dont la valeur ne doit pas changer |
| src layout | src layout | Convention : code source dans `src/` plutôt qu'à la racine |
