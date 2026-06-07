# Mission 05 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

## Modèle mental

```
AVANT (Arc 1, missions 01-04)              APRÈS (fin de cet atelier)
chaque script a résolu ses besoins
d'infra dans son coin :                     src/karukera_alertes/
                                            ├── __init__.py   (package)
show_contacts.py  chemin "data/" en dur     ├── config.py     (REFERENCE_NOW, chemins,
quake_report.py   bbox LON_MIN…LAT_MAX,     │                  bbox LON_MIN…LAT_MAX)
                  chemins en dur            ├── dates.py      (parse_date partagé)
water_report.py   parse_date + FORMAT_*,    └── io_utils.py   (write_report_atomic)
                  écriture atomique,
                  REFERENCE_NOW             scripts/*.py  (orchestration) importent
                                            chacun ce qui les concerne :
rien n'est partagé : le prochain            ├─ water     ← dates + config + io_utils
module qui en a besoin devra recopier       ├─ quake     ← config (bbox)
                                            └─ contacts  ← config (DATA_DIR)
```

**Ce que fait chaque étape :**

1. Créer la branche `refactor/shared-package`
2. Extraire `parse_date` vers `src/karukera_alertes/dates.py`
3. Extraire les constantes vers `src/karukera_alertes/config.py` (chemins + bbox)
4. Extraire l'écriture atomique vers `src/karukera_alertes/io_utils.py`
5. Faire importer `water_report.py` depuis le package
6. Dédupliquer aussi `quake_report.py` (bbox) et `show_contacts.py` (chemin data)
7. Corriger les tests — dette de la mission 04 remboursée
8. Installer ruff, voir le linter au travail, formater le projet
9. Demander la revue de Marco (`/revue`), puis merger la branche — le tag de fin est posé dans `validation.md`

------

## Étape 1 — Créer la branche de travail

**Intention :** Isoler ce chantier de refactoring du `main`. Si quelque chose se
casse en cours de route, `main` reste intact — on peut l'abandonner et recommencer.

```bash
git checkout -b refactor/shared-package
```

**Sortie attendue :**

```
Switched to a new branch 'refactor/shared-package'
```

Vérifie que tu es bien sur la nouvelle branche :

```bash
git branch
```

**Sortie attendue :**

```
  main
* refactor/shared-package
```

> 💡 **Concept — GitHub Flow :**
> La convention GitHub Flow est simple : `main` est **toujours stable et deployable**.
> Tout chantier — nouvelle fonctionnalité, refactoring, correction de bug — se fait sur
> une **branche dédiée**. Quand c'est prêt et que les tests passent, on merge sur `main`.
>
> Nommage des branches : `type/description-courte-en-minuscules`.
> Les types courants : `feature/`, `fix/`, `refactor/`, `chore/`, `docs/`.
>
> ```
> main   ──────────────────────────────────────────────► stable
>           │                                 ↑
>           └── refactor/shared-package ──────┘  ← on merge quand c'est OK
> ```

> ✅ **Checkpoint :** `git branch` affiche l'astérisque sur `refactor/shared-package`.

------

## Étape 2 — Extraire `parse_date` vers `dates.py`

**Intention :** Mettre la fonction de parsing de dates dans un module partagé du package.
Aujourd'hui seul `water_report.py` parse des dates au format SMGEAG — mais c'est exactement
le genre de brique que le prochain module qui lira un CSV daté voudra réutiliser. En la
sortant maintenant, on évite qu'elle soit recopiée plus tard. Corriger un bug de date =
corriger un fichier.

Crée `src/karukera_alertes/dates.py` :

```python
"""Shared date parsing utilities for Karukera AP scripts."""

from datetime import datetime

# Date formats found in SMGEAG exports
FORMAT_ISO = "%Y-%m-%d %H:%M"  # e.g. 2026-06-05 08:00
FORMAT_FR = "%d/%m/%Y %Hh%M"   # e.g. 05/06/2026 08h00


def parse_date(raw: str) -> datetime:
    """Parse a date string in ISO or French format.

    The SMGEAG export contains two date formats:
    - ISO-like:  2026-06-05 08:00
    - French:    05/06/2026 08h00

    The format is detected by the presence of '/' in the string.

    Args:
        raw: Raw date string from the CSV.

    Returns:
        A datetime object representing the parsed date.

    Raises:
        ValueError: If the string does not match any known format.
    """
    fmt = FORMAT_FR if "/" in raw else FORMAT_ISO
    try:
        return datetime.strptime(raw.strip(), fmt)
    except ValueError:
        raise ValueError(
            f"Format de date non reconnu : « {raw.strip()} »\n"
            f"  Formats attendus :\n"
            f"    ISO  : 2026-06-05 08:00\n"
            f"    FR   : 05/06/2026 08h00"
        )
```

Vérifie que le module est importable depuis le package :

```bash
uv run python -c "from karukera_alertes.dates import parse_date; print(parse_date('2026-06-05 09:00'))"
```

**Sortie attendue :**

```
2026-06-05 09:00:00
```

> 💡 **Concept — modules, imports et src layout :**
>
> Un **module** Python est un fichier `.py`. Un **package** est un dossier contenant
> un fichier `__init__.py`. Le fichier `__init__.py` peut être vide — il signale juste
> que le dossier est un package.
>
> L'import absolu `from karukera_alertes.dates import parse_date` se lit :
> « dans le package `karukera_alertes`, le module `dates`, la fonction `parse_date` ».
>
> Pourquoi ça marche sans `pip install` ? Parce que `uv init --package` a créé un projet
> avec un `pyproject.toml` qui déclare `karukera_alertes` comme package. Quand `uv run`
> est utilisé, uv installe automatiquement le projet en mode editable dans le venv —
> la première fois, tu verras `Building karukera-alertes...` dans la sortie.
>
> Le **src layout** (`src/karukera_alertes/` plutôt que `karukera_alertes/` à la racine)
> avait été préparé en mission 00 précisément pour ce moment : il évite les imports
> ambigus entre le dossier source et le package installé.
>
> ```
> karukera-alertes/
> ├── src/
> │   └── karukera_alertes/    ← le package (installé dans le venv)
> │       ├── __init__.py
> │       └── dates.py
> └── scripts/                  ← les scripts (pas dans le package)
>     └── water_report.py
> ```

> ✅ **Checkpoint :** L'import fonctionne et affiche `2026-06-05 09:00:00`.

------

## Étape 3 — Extraire les constantes vers `config.py`

**Intention :** Regrouper toutes les constantes partagées dans un seul fichier :
l'horloge de référence (`REFERENCE_NOW`, jusque-là dans `water_report.py`), les chemins
de dossiers (`data/`, `reports/`, codés en dur dans plusieurs scripts), et la boîte
géographique Guadeloupe (les bornes `LON_MIN`…`LAT_MAX`, aujourd'hui enfouies dans
`quake_report.py` alors que tout le produit en aura besoin).

Crée `src/karukera_alertes/config.py` :

```python
"""Shared configuration constants for Karukera AP scripts."""

from datetime import datetime
from pathlib import Path

# ---------------------------------------------------------------------------
# Reference clock — frozen for deterministic output during the ateliers.
# Override with --reference-now CLI argument for tests.
# ---------------------------------------------------------------------------
REFERENCE_NOW = datetime(2026, 6, 5, 9, 0)

# ---------------------------------------------------------------------------
# File system paths — relative to the project root (karukera-alertes/).
# ---------------------------------------------------------------------------
DATA_DIR = Path("data")
REPORTS_DIR = Path("reports")

# ---------------------------------------------------------------------------
# Geographic bounding box for the Guadeloupe region.
# Covers Guadeloupe and the immediate arc antillais segment.
# GeoJSON coordinate order: [longitude, latitude, depth]
# ---------------------------------------------------------------------------
LON_MIN = -62.0
LON_MAX = -61.0
LAT_MIN = 15.5
LAT_MAX = 16.7
```

Vérifie :

```bash
uv run python -c "from karukera_alertes.config import REFERENCE_NOW, DATA_DIR; print(REFERENCE_NOW, DATA_DIR)"
```

**Sortie attendue :**

```
2026-06-05 09:00:00 data
```

> 💡 **Concept — constantes partagées et `pathlib.Path` :**
>
> `Path("data")` représente un chemin de fichier de façon portable (Linux, macOS, Windows).
> Les opérations sur les chemins s'écrivent en Python plutôt qu'avec des concaténations
> de chaînes fragiles : `REPORTS_DIR / "water-2026-06-05.txt"` fonctionne sur tous les OS.
>
> Centraliser `REPORTS_DIR` dans `config.py` signifie que si l'équipe décide de changer
> le dossier de rapports, il y a **un seul fichier à modifier** — et tous les scripts
> suivent.

> ✅ **Checkpoint :** L'import affiche `2026-06-05 09:00:00 data`.

------

## Étape 4 — Extraire l'écriture atomique vers `io_utils.py`

**Intention :** La technique d'écriture atomique (fichier temporaire + renommage) était
codée dans `water_report.py`. Elle sera utile pour tout script qui écrit un fichier —
autant l'écrire une seule fois.

Crée `src/karukera_alertes/io_utils.py` :

```python
"""Shared I/O utilities for Karukera AP scripts."""

import os
from pathlib import Path


def write_report_atomic(path: Path | str, content: str) -> None:
    """Write content to a file atomically using a temporary file and rename.

    The file is written to a hidden `.tmp` sibling first, then renamed.
    This ensures the target file is either complete or absent — never partial.

    Args:
        path: Destination file path.
        content: Text content to write (UTF-8).
    """
    path = Path(path)
    tmp_path = path.parent / f".{path.name}.tmp"
    with open(tmp_path, "w", encoding="utf-8") as f:
        f.write(content)
    os.replace(tmp_path, path)
```

Vérifie :

```bash
uv run python -c "from karukera_alertes.io_utils import write_report_atomic; print('OK')"
```

**Sortie attendue :**

```
OK
```

> 💡 **Concept — `Path | str` comme type d'argument :**
> `path: Path | str` signifie « ce paramètre accepte un `Path` ou une chaîne `str` ».
> L'union de types avec `|` est disponible dès Python 3.10. La première ligne du corps
> de la fonction `path = Path(path)` normalise les deux cas en un seul `Path` — c'est
> un patron courant pour rendre une fonction flexible sans perdre la sécurité des types.

> ✅ **Checkpoint :** L'import affiche `OK`.

------

## Étape 5 — Faire importer `water_report.py` depuis le package

**Intention :** Remplacer les définitions dupliquées dans `water_report.py` par des
imports depuis le package. `parse_date`, `REFERENCE_NOW`, `REPORTS_DIR` et
`write_report_atomic` proviennent maintenant du package — plus de duplication. On commence
par `water_report.py` parce que c'est le script qui contenait le plus de briques à sortir ;
les deux autres scripts suivent à l'étape 6.

Voici le nouveau début de `scripts/water_report.py` (remplace les imports et les
constantes en haut du fichier — les fonctions `load_outages`, `filter_active`,
`sort_outages`, `build_report`, `main` restent inchangées) :

```python
"""Generate a water outage report from a SMGEAG CSV export."""

import argparse
import csv
import sys
from datetime import datetime, timedelta

from karukera_alertes.config import REFERENCE_NOW, REPORTS_DIR
from karukera_alertes.dates import parse_date
from karukera_alertes.io_utils import write_report_atomic
```

> ⚠️ **Garde `from datetime import datetime, timedelta`.** Le corps du fichier en a
> toujours besoin : `format_duration()` calcule un `timedelta`, et `main()` appelle
> `datetime.fromisoformat()` pour l'argument `--reference-now`. On ne supprime que
> l'import de `os` (l'écriture atomique passe désormais par `io_utils`).

Supprime les lignes suivantes qui étaient dans le fichier (elles viennent maintenant du
package) :

- `import os` — l'écriture atomique passe maintenant par `write_report_atomic`
- `REFERENCE_NOW = datetime(2026, 6, 5, 9, 0)` — maintenant dans `config.py`
- `FORMAT_ISO = "%Y-%m-%d %H:%M"` — maintenant dans `dates.py`
- `FORMAT_FR  = "%d/%m/%Y %Hh%M"` — maintenant dans `dates.py`
- La définition de `parse_date()` — maintenant dans `dates.py`

Dans `main()`, remplace l'écriture du rapport :

```python
    # Avant (mission 04) :
    # tmp_filename = "reports/.water-tmp"
    # with open(tmp_filename, "w", encoding="utf-8") as f:
    #     f.write(report_text)
    # os.replace(tmp_filename, report_filename)

    # Après (mission 05) :
    report_filename = REPORTS_DIR / f"water-{now.strftime('%Y-%m-%d')}.txt"
    write_report_atomic(report_filename, report_text)
```

Teste que le script fonctionne toujours :

```bash
uv run python scripts/water_report.py data/coupures.csv
```

**Sortie attendue :** le même rapport qu'en mission 04, sans erreur.

Vérifie qu'il n'y a plus de `strptime` dans `scripts/` :

```bash
grep -rn "strptime" scripts/
```

**Sortie attendue :** aucune ligne (le `strptime` est maintenant uniquement dans
`src/karukera_alertes/dates.py`).

> 💡 **Concept — imports absolus :**
> `from karukera_alertes.dates import parse_date` est un **import absolu** : il désigne
> précisément le module par son chemin complet depuis la racine du package. C'est la
> forme recommandée en Python moderne — elle est lisible, non ambiguë, et fonctionne
> quel que soit l'endroit depuis lequel le script est appelé.
>
> À ne pas confondre avec les **imports relatifs** (`from .dates import parse_date`) qui
> fonctionnent uniquement à l'intérieur d'un package et sont à éviter dans les scripts.

> ✅ **Checkpoint :** `water_report.py` tourne sans erreur. `grep -rn "strptime" scripts/`
> ne renvoie aucun résultat.

------

## Étape 6 — Dédupliquer `quake_report.py` et `show_contacts.py`

**Intention :** Le package ne sert à rien si un seul script l'utilise. Deux autres scripts
contiennent encore des constantes qui appartiennent désormais à `config.py` : la boîte
géographique dans `quake_report.py` et le chemin `data/` dans `show_contacts.py`. On les
fait importer depuis le package — c'est ce qui rend le modèle mental « les trois scripts
importent ce qui les concerne » réellement vrai.

> 💡 **Pourquoi pas l'écriture atomique pour `quake_report.py` ?**
> Parce que `quake_report.py` n'écrit aucun fichier : il affiche son rapport sur la sortie
> standard (`print`). Il n'a donc rien à importer depuis `io_utils`. La seule duplication
> à traiter ici, c'est la boîte géographique. On ne déplace que ce qui existe vraiment —
> pas de zèle.

### 6.1 — `quake_report.py` importe la bbox depuis `config.py`

Voici le nouveau début de `scripts/quake_report.py` (remplace les imports **et** le bloc
de constantes géographiques en haut du fichier — toutes les fonctions
`load_quakes`, `is_near_guadeloupe`, `is_significant`, `format_quake`, `main` restent
inchangées) :

```python
"""Report significant earthquakes near Guadeloupe from a USGS GeoJSON export."""

import json
import sys
from datetime import datetime, timezone

from karukera_alertes.config import LON_MIN, LON_MAX, LAT_MIN, LAT_MAX
```

Supprime le bloc qui était dans le fichier (il vient maintenant de `config.py`) :

```python
# --- Geographic bounding box for the Guadeloupe region ---
# Generous box covering Guadeloupe and the immediate arc segment
LON_MIN = -62.0
LON_MAX = -61.0
LAT_MIN = 15.5
LAT_MAX = 16.7
```

> 💡 **Garde `from datetime import datetime, timezone`.** `format_quake()` convertit
> l'horodatage epoch des séismes avec `datetime.fromtimestamp(..., tz=timezone.utc)` —
> ces deux noms restent utilisés. Le rapport séismes lit ses dates depuis un champ epoch
> (millisecondes), **pas** au format SMGEAG : il n'utilise donc pas `parse_date`, et il
> n'a rien à importer depuis `dates.py`. On ne déplace que ce qui est réellement partagé.

Teste que le script produit le même rapport qu'en mission 02 :

```bash
uv run python scripts/quake_report.py data/usgs-week.json 4.0
```

**Sortie attendue :** les 4 séismes proches de la Guadeloupe, comme en mission 02.

### 6.2 — `show_contacts.py` importe `DATA_DIR` depuis `config.py`

`show_contacts.py` (mission 01) est un script plat : du code au niveau du module, sans
fonctions. Le seul changement ici est de remplacer le chemin codé en dur par la constante
partagée. Ajoute l'import en haut, juste après `import sys` :

```python
import csv
import sys

from karukera_alertes.config import DATA_DIR
```

Puis remplace la ligne du chemin dans le corps du script :

```python
# Avant (mission 01) :
# csv_path = "data/contacts.csv"

# Après (mission 05) :
csv_path = DATA_DIR / "contacts.csv"
```

Teste que le script fonctionne toujours :

```bash
uv run python scripts/show_contacts.py Sainte-Anne
```

**Sortie attendue :** les 4 contacts de Sainte-Anne, comme en mission 01.

> ✅ **Checkpoint :** `quake_report.py` et `show_contacts.py` tournent sans erreur et
> n'ont plus de constante partagée codée en dur. Les trois scripts importent maintenant
> depuis `karukera_alertes`.

------

## Étape 7 — Corriger les tests

**Intention :** Les tests doivent toujours passer après le refactoring — c'est la preuve
qu'on n'a rien cassé. La dette de la mission 04 est partiellement remboursée : le package
`karukera_alertes` est maintenant importable proprement, sans bidouille `sys.path`.

Ouvre `tests/conftest.py`. La note dans le fichier annonçait :
> *« Clean module packaging arrives in mission 05 »*

Ce moment est arrivé. Le package est installé dans le venv par `uv` — plus besoin de
hack pour l'importer. Par contre, les scripts (`water_report.py`, etc.) ne sont pas dans
le package, donc le `sys.path` pour `scripts/` reste utile pour les tests qui importent
les scripts directement.

Remplace le contenu de `tests/conftest.py` :

```python
# tests/conftest.py
"""Pytest configuration — adds scripts/ to sys.path for direct imports.

Mission 05: karukera_alertes is now a proper package (installed by uv in editable
mode). The sys.path hack below only remains for scripts/ — not for the package.
"""
import sys
import os

# Allow tests to import scripts directly (water_report, etc.)
# karukera_alertes itself is installed by uv — no path hack needed for it.
sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "scripts"))
```

Mets à jour `tests/test_water_report.py` pour importer `parse_date` depuis le package
(test 3) — le reste des tests reste inchangé :

```python
"""Tests for water_report.py — mission 05 (refactored with package imports)."""

import os
import pytest
import water_report
from karukera_alertes.dates import parse_date


def test_nominal_report(tmp_path):
    """Full pipeline: load, filter, sort, write → report file contains expected commune."""
    csv_file = tmp_path / "test_coupures.csv"
    csv_file.write_text(
        "commune,quartier,start,end,reason,status\n"
        "Sainte-Anne,Bel-Air,2026-06-05 07:00,2026-06-05 13:00,casse canalisation,ongoing\n"
        "Sainte-Anne,Dubedou,2026-06-04 08:00,2026-06-04 14:00,maintenance,done\n",
        encoding="utf-8",
    )
    reports_dir = tmp_path / "reports"
    reports_dir.mkdir()
    original_cwd = os.getcwd()
    os.chdir(tmp_path)
    try:
        water_report.main([str(csv_file)])
    finally:
        os.chdir(original_cwd)
    report_files = list(reports_dir.glob("water-*.txt"))
    assert len(report_files) == 1
    report_content = report_files[0].read_text(encoding="utf-8")
    assert "Sainte-Anne" in report_content
    assert "Dubedou" not in report_content


def test_missing_file_exits_with_code_1():
    """Calling main() with a nonexistent CSV path must raise SystemExit with code 1."""
    with pytest.raises(SystemExit) as exc_info:
        water_report.main(["/tmp/this-file-does-not-exist-m05.csv"])
    assert exc_info.value.code == 1


def test_invalid_date_raises_value_error():
    """parse_date() from the package with an unrecognised string must raise ValueError."""
    with pytest.raises(ValueError, match="Format de date non reconnu"):
        parse_date("NOT-A-DATE")
```

Lance les tests :

```bash
uv run pytest -v
```

**Sortie attendue :**

```
============================= test session starts ==============================
collecting ... collected 3 items

tests/test_water_report.py::test_nominal_report PASSED
tests/test_water_report.py::test_missing_file_exits_with_code_1 PASSED
tests/test_water_report.py::test_invalid_date_raises_value_error PASSED

============================== 3 passed in ...s ===============================
```

> 💡 **Concept — les tests comme filet de sécurité du refactoring :**
> Les tests n'ont pas changé de comportement — ils testent toujours les mêmes cas.
> Mais ils prouvent maintenant que le refactoring n'a rien cassé : la fonction `parse_date`
> depuis le package se comporte exactement comme celle qui était dans le script.
>
> C'est ça, la valeur des tests en refactoring : pas de garantie sur le futur, mais une
> preuve immédiate que l'existant tient.

> ✅ **Checkpoint :** `3 passed`. Les tests sont verts.

------

## Étape 8 — Installer ruff, le voir travailler, formater

**Intention :** Ruff est un linter et formateur Python ultra-rapide. Il joue le rôle du
relecteur infatigable qui vérifie la qualité du code selon des règles cohérentes —
imports inutilisés, style, formatage. On l'installe une fois, il s'applique à tout le
projet.

Ajoute ruff aux dépendances de développement :

```bash
uv add --dev ruff
```

Lance la vérification :

```bash
uv run ruff check .
```

**Sortie attendue :**

```
All checks passed!
```

> ✅ C'est normal — et c'est une bonne nouvelle. Si tu as suivi le guide, ruff ne trouve
> aucune erreur : le code a été relu à chaque mission, et le refactoring n'a laissé aucun
> import inutilisé (on a justement gardé `timedelta` et `timezone` parce qu'ils servent
> encore). Un `ruff check` vert sur du code propre, ce n'est pas un échec du linter —
> c'est exactement ce qu'on veut en CI.

**Voir ruff travailler (démonstration contrôlée).** Pour observer ce que ruff détecte,
introduis volontairement une faute. Ajoute un import inutile en tête de
`scripts/show_contacts.py` (par exemple `import os` juste après `import sys`) :

```python
import csv
import sys
import os          # ← import volontairement inutile pour la démo
```

Relance la vérification sur ce fichier :

```bash
uv run ruff check scripts/show_contacts.py
```

**Sortie attendue :**

```
F401 [*] `os` imported but unused
 --> scripts/show_contacts.py:5:8
  |
3 | import csv
4 | import sys
5 | import os
  |        ^^
help: Remove unused import: `os`

Found 1 error.
[*] 1 fixable with the `--fix` option.
```

Voilà ruff au travail : `F401` signale un import présent mais jamais utilisé. Le marqueur
`[*]` indique que ruff sait corriger tout seul. Laisse-le faire, puis vérifie :

```bash
uv run ruff check --fix scripts/show_contacts.py
uv run ruff check scripts/show_contacts.py
```

**Sortie attendue après correction :**

```
All checks passed!
```

> 💡 **Pourquoi cette démo ?** Sur un code propre, le linter est silencieux — on ne *voit*
> pas ce qu'il fait. Introduire une faute maîtrisée puis la corriger permet de comprendre
> concrètement ce que ruff détecte et comment `--fix` le résout, sans attendre de tomber
> sur un vrai bug.

**Puis le formateur.** Le formateur uniformise la mise en forme — il ne change pas le
*sens* du code, seulement son apparence. Les scripts des missions 01 à 04 ont été écrits
à la main : certains ont des espacements que ruff normalise.

```bash
uv run ruff format .
```

**Sortie attendue (à titre indicatif — ton compte peut différer selon ce que tu as tapé) :**

```
4 files reformatted, 5 files left unchanged
```

Vérifie que tout est propre :

```bash
uv run ruff check . && uv run ruff format --check . && echo "Ruff clean"
```

**Sortie attendue :**

```
All checks passed!
9 files already formatted
Ruff clean
```

> 💡 **Concept — linter et formateur :**
> - **Linter** (`ruff check`) : détecte les erreurs de style, les imports inutilisés,
>   les variables non utilisées, les patterns dangereux. Il signale des problèmes de
>   *sens* du code.
> - **Formateur** (`ruff format`) : uniformise la mise en forme — indentation, guillemets,
>   longueur des lignes. Il ne change pas le *sens* du code, seulement son apparence.
>
> Ruff remplace flake8, isort et black en un seul outil. Il s'intègre dans l'éditeur
> (VSCode, PyCharm) pour corriger à la sauvegarde. Ici on l'utilise en ligne de commande
> — l'intégration éditeur vient plus tard.
>
> **Pourquoi ça compte :** un code homogène est un code lisible. Dans une équipe, le
> formateur supprime les débats stériles sur le style et les diffs inutiles entre
> préférences individuelles.

> ✅ **Checkpoint :** `ruff check .` affiche `All checks passed!`. `ruff format --check .`
> dit `X files already formatted`. (Si tu as fait la démo `import os`, assure-toi de
> l'avoir bien retiré avec `--fix` avant de continuer.)

------

## Étape 9 — Commiter et merger la branche

**Intention :** Sauvegarder le travail sur la branche avec un commit clair, puis merger
sur `main` et supprimer la branche de travail.

Vérifie une dernière fois que tout est propre :

```bash
uv run pytest -q && uv run ruff check . && echo "Tout vert"
```

**Sortie attendue :**

```
3 passed in ...s
All checks passed!
Tout vert
```

Commite le refactoring sur la branche :

```bash
git add src/karukera_alertes/dates.py \
        src/karukera_alertes/config.py \
        src/karukera_alertes/io_utils.py \
        scripts/water_report.py \
        scripts/quake_report.py \
        scripts/show_contacts.py \
        tests/conftest.py \
        tests/test_water_report.py \
        pyproject.toml uv.lock
git commit -m "refactor: extract shared package (dates, config, io_utils)"
```

**Sortie attendue :**

```
[refactor/shared-package xxxxxxx] refactor: extract shared package (dates, config, io_utils)
 10 files changed, ...
```

Avant de merger, fais relire ton travail. C'est ta **première revue de code** : la
branche est prête, les tests passent, c'est le moment de demander l'avis de Marco.

```text
/revue
```

> 💡 **Concept — la revue avant le merge :** dans un vrai dépôt, on ne merge pas son
> propre travail sans qu'un pair l'ait regardé. Marco lit ton diff par rapport au tag
> `mission-04-done`, classe ses retours (🔴 bloquant · 🟡 à améliorer · 🟢 bien vu) et te
> dit si c'est mergeable. Lis sa critique sans la prendre pour toi : distingue le
> fondamental de l'accessoire, corrige ce qui est bloquant, puis reviens ici.

Une fois la revue passée, reviens sur `main` et merge :

```bash
git switch main
git merge refactor/shared-package
```

**Sortie attendue :**

```
Updating xxxxxxx..xxxxxxx
Fast-forward
 ...
```

Supprime la branche de travail (elle est mergée, plus besoin) :

```bash
git branch -d refactor/shared-package
```

**Sortie attendue :**

```
Deleted branch refactor/shared-package (was xxxxxxx).
```

Vérifie l'historique :

```bash
git log --oneline
```

**Sortie attendue :**

```
xxxxxxx (HEAD -> main) refactor: extract shared package (dates, config, io_utils)
xxxxxxx feat: harden water report script with tests
xxxxxxx feat: add earthquake report script
...
```

> 💡 **Concept — types de commits Conventional Commits :**
>
> | Type | Quand l'utiliser |
> |---|---|
> | `feat:` | Nouvelle fonctionnalité pour l'utilisateur |
> | `fix:` | Correction de bug |
> | `refactor:` | Restructuration du code sans changement de comportement |
> | `chore:` | Tâche de maintenance (config, dépendances, CI) |
> | `docs:` | Documentation uniquement |
> | `test:` | Ajout ou modification de tests |
>
> Un message de commit se lit comme une **phrase à l'impératif en anglais** :
> `refactor: extract shared package` = « refactoriser : extraire le package partagé ».
> L'historique Git devient un journal lisible par toute l'équipe.
>
> 💡 **Concept — `git switch` vs `git checkout` :**
> `git switch branch-name` est la commande moderne pour changer de branche.
> `git checkout` fait la même chose mais fait aussi d'autres choses — ce qui le rend
> ambigu. Préfère `git switch` pour les branches.

> ⚠️ **Pas de tag ici.** Le tag `mission-05-done` est posé dans `validation.md` après
> avoir vérifié que tous les critères sont au vert.

> ✅ **Checkpoint :** `git log --oneline` affiche le commit de refactoring. La branche
> `refactor/shared-package` n'apparaît plus dans `git branch`. Les tests et ruff sont
> toujours verts sur `main`.

L'atelier est terminé. Passe à `validation.md` pour vérifier que tout est en ordre.
