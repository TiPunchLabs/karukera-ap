# Mission 04 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

------

## Modèle mental

```
  entrée douteuse ──► [garde : validation + exceptions précises] ──► traitement
                                                                         │
  sortie atomique ◄── renommer le fichier temporaire ◄────────────────────┘
  + preuve : tests pytest qui vérifient les cas limites
```

**Ce que fait chaque étape :**

1. Reproduire l'incident : constater le problème (traceback brut, fichier à moitié écrit)
2. Remplacer `sys.argv` par `argparse` — interface propre et `--help` gratuit
3. Attraper les erreurs de fichier et de format avec des exceptions précises
4. Enrichir `parse_date()` avec `raise ValueError` et un message utile
5. Écriture atomique : fichier temporaire puis renommage → jamais à moitié écrit
6. Premiers tests pytest : 3 tests qui prouvent que ça marche
7. Preuve d'idempotence : relancer deux fois donne le même fichier

------

## Étape 1 — Reproduire l'incident

**Intention :** Voir exactement ce que Marco a vu — un traceback brut et, dans certains
cas, un fichier partiellement écrit. Avant de corriger, on comprend ce qu'on corrige.

Lance le script sur un fichier qui n'existe pas :

```bash
uv run python scripts/water_report.py /chemin/inexistant.csv
```

**Sortie attendue :**

```
Traceback (most recent call last):
  File "scripts/water_report.py", line ..., in load_outages
    with open(path, encoding="utf-8", newline="") as f:
FileNotFoundError: [Errno 2] No such file or directory: '/chemin/inexistant.csv'
```

Crée maintenant un petit fichier CSV malformé pour simuler une donnée corrompue :

```bash
cat > /tmp/mauvais.csv << 'EOF'
commune,quartier,start,end,reason,status
Sainte-Anne,Bel-Air,NOT-A-DATE,2026-06-05 13:00,casse canalisation,ongoing
EOF
```

Lance le script sur ce fichier :

```bash
uv run python scripts/water_report.py /tmp/mauvais.csv
```

**Sortie attendue :**

```
Traceback (most recent call last):
  ...
ValueError: time data 'NOT-A-DATE' does not match format '%Y-%m-%d %H:%M'
```

> 💡 **Concept — anatomie d'un traceback :**
> Un traceback se lit **de bas en haut**. La dernière ligne dit **quoi** (`ValueError:
> time data 'NOT-A-DATE' …`) — c'est le type de l'exception et son message. Les lignes
> au-dessus montrent **où** dans le code l'erreur s'est produite (fichier, numéro de
> ligne, nom de la fonction). Commence toujours par la dernière ligne pour comprendre
> l'erreur, puis remonte pour trouver le contexte.
>
> Deux types d'erreur vus ici :
> - `FileNotFoundError` : le fichier demandé n'existe pas sur le disque.
> - `ValueError` : une valeur a la mauvaise forme pour l'opération demandée.

> ✅ **Checkpoint :** Tu as vu les deux tracebacks. Note les types d'exception exacts —
> tu vas les utiliser à l'étape suivante.

------

## Étape 2 — Remplacer `sys.argv` par `argparse`

**Intention :** Offrir une interface en ligne de commande propre : message d'aide
automatique (`--help`), messages d'erreur clairs si un argument est manquant, et un
argument optionnel `--reference-now` pour remplacer `REFERENCE_NOW` (utile pour les
tests). En chemin, on protège `main()` avec `if __name__ == "__main__":` — indispensable
pour que les tests puissent importer le script sans l'exécuter.

Voici le nouveau début de `scripts/water_report.py` (on garde toutes les fonctions de
la mission 03, on remplace uniquement les imports et la fonction `main`) :

```python
"""Generate a water outage report from a SMGEAG CSV export."""

import argparse
import csv
import os
import sys
from datetime import datetime, timedelta


# ---------------------------------------------------------------------------
# Reference clock (frozen for deterministic output during the atelier).
# Can be overridden with --reference-now for tests.
# ---------------------------------------------------------------------------
REFERENCE_NOW = datetime(2026, 6, 5, 9, 0)

# Date formats found in the SMGEAG export
FORMAT_ISO = "%Y-%m-%d %H:%M"      # e.g. 2026-06-05 08:00
FORMAT_FR  = "%d/%m/%Y %Hh%M"      # e.g. 05/06/2026 08h00
```

Puis remplace la fonction `main()` à la fin du fichier (garder toutes les autres
fonctions identiques) :

```python
def main(argv: list[str] | None = None) -> None:
    """Parse CLI arguments, filter outages, and write the report."""
    parser = argparse.ArgumentParser(
        description="Génère un rapport des coupures d'eau depuis un export SMGEAG.",
    )
    parser.add_argument(
        "csv_path",
        help="Chemin vers le fichier CSV d'export SMGEAG.",
    )
    parser.add_argument(
        "--reference-now",
        metavar="DATETIME",
        help="Horloge de référence ISO (ex: 2026-06-05T09:00). "
             "Par défaut : REFERENCE_NOW figé dans le script.",
    )
    args = parser.parse_args(argv)

    # Resolve reference clock
    if args.reference_now:
        now = datetime.fromisoformat(args.reference_now)
    else:
        now = REFERENCE_NOW

    all_outages = load_outages(args.csv_path)
    active = filter_active(all_outages, now)
    sorted_active = sort_outages(active)
    report_text = build_report(sorted_active, now)

    report_filename = f"reports/water-{now.strftime('%Y-%m-%d')}.txt"
    with open(report_filename, "w", encoding="utf-8") as f:
        f.write(report_text)

    print(report_text)
    print(f"\nRapport écrit dans : {report_filename}")


if __name__ == "__main__":
    main()
```

Teste le `--help` :

```bash
uv run python scripts/water_report.py --help
```

**Sortie attendue :**

```
usage: water_report.py [-h] [--reference-now DATETIME] csv_path

Génère un rapport des coupures d'eau depuis un export SMGEAG.

positional arguments:
  csv_path              Chemin vers le fichier CSV d'export SMGEAG.

options:
  -h, --help            show this help message and exit
  --reference-now DATETIME
                        Horloge de référence ISO (ex: 2026-06-05T09:00). Par
                        défaut : REFERENCE_NOW figé dans le script.
```

Teste sans argument :

```bash
uv run python scripts/water_report.py
```

**Sortie attendue :**

```
usage: water_report.py [-h] [--reference-now DATETIME] csv_path
water_report.py: error: the following arguments are required: csv_path
```

> 💡 **Concept — `argparse` :**
> `ArgumentParser` gère automatiquement `--help`, les arguments manquants, et les
> messages d'erreur — sans qu'on écrive une ligne de plus. `parse_args(argv)` accepte
> une liste explicite d'arguments : quand `argv=None`, argparse lit `sys.argv[1:]` (le
> comportement normal) ; quand on passe `["data/coupures.csv"]`, on simule une commande
> — c'est ce que les tests feront à l'étape 6.
>
> 💡 **Concept — `if __name__ == "__main__":` :**
> Quand Python exécute `water_report.py` directement, la variable `__name__` vaut
> `"__main__"`. Quand un autre fichier fait `import water_report`, `__name__` vaut
> `"water_report"`. Ce garde empêche `main()` de s'exécuter à l'import — indispensable
> pour les tests de l'étape 6.

> ✅ **Checkpoint :** `--help` affiche l'usage. Sans argument, le message d'erreur est
> propre (pas de traceback Python). Le script normal sur `data/coupures.csv` produit
> toujours le même rapport qu'en mission 03.

------

## Étape 3 — Attraper les erreurs de fichier et de format

**Intention :** Remplacer les tracebacks bruts par des messages actionnables écrits sur
`stderr`, et terminer proprement avec un code de sortie 1 (convention Unix : 0 = succès,
non-zéro = échec). L'utilisateur sait quoi corriger sans lire un traceback.

Modifie `load_outages()` pour attraper `FileNotFoundError` :

```python
def load_outages(path: str) -> list[dict]:
    """Load outages from a CSV file and parse date fields.

    Args:
        path: Path to the CSV file.

    Returns:
        List of outage dicts with parsed 'start_dt' and 'end_dt' fields.

    Raises:
        SystemExit: If the file cannot be found (error written to stderr).
    """
    try:
        f_handle = open(path, encoding="utf-8", newline="")
    except FileNotFoundError:
        print(
            f"Erreur : fichier introuvable — « {path} »\n"
            f"Vérifie que le chemin est correct et que le fichier existe.",
            file=sys.stderr,
        )
        sys.exit(1)

    outages = []
    with f_handle:
        reader = csv.DictReader(f_handle)
        for row in reader:
            row["start_dt"] = parse_date(row["start"])
            row["end_dt"] = parse_date(row["end"])
            outages.append(row)
    return outages
```

Teste avec un fichier inexistant :

```bash
uv run python scripts/water_report.py /chemin/inexistant.csv
```

**Sortie attendue (sur stderr) :**

```
Erreur : fichier introuvable — « /chemin/inexistant.csv »
Vérifie que le chemin est correct et que le fichier existe.
```

Vérifie le code de sortie :

```bash
uv run python scripts/water_report.py /chemin/inexistant.csv >/dev/null 2>&1
echo $?
```

**Sortie attendue :**

```
1
```

> 💡 **Concept — `try/except/else` et exceptions précises :**
> ```python
> try:
>     # code qui peut échouer
>     result = operation_risquée()
> except TypePrecis:
>     # gérer cette erreur spécifique
>     sys.exit(1)
> else:
>     # exécuté seulement si try n'a PAS levé d'exception
>     utiliser(result)
> ```
>
> **Piège — `except Exception` fourre-tout :**
> ```python
> try:
>     f = open(path)
> except Exception:   # attrape TOUT — KeyboardInterrupt, MemoryError, bugs...
>     print("Erreur")  # on ne sait pas quoi
> ```
> Attraper `Exception` masque des bugs réels et rend le débogage impossible. On attrape
> **le type précis qu'on attend** : `FileNotFoundError` pour un fichier absent,
> `ValueError` pour une valeur malformée. Les autres exceptions remontent naturellement
> — c'est voulu.
>
> `file=sys.stderr` écrit sur la sortie d'erreur standard (séparée de stdout) : les
> messages d'erreur ne se mélangent pas au rapport, et les pipelines Unix fonctionnent
> correctement (`script.py data.csv > rapport.txt` capture uniquement le rapport).

> ✅ **Checkpoint :** Fichier absent → message clair sur stderr, pas de traceback.
> `echo $?` affiche `1`. Le rapport normal fonctionne toujours.

------

## Étape 4 — Enrichir `parse_date` avec `raise ValueError`

**Intention :** Quand `parse_date()` reçoit une chaîne de date malformée, l'exception
Python par défaut ne dit pas quelle ligne du CSV contient le problème. On va lever notre
propre `ValueError` avec un message qui localise la donnée problématique — utile pour
l'équipe qui devra corriger le fichier.

Remplace `parse_date()` par cette version :

```python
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

Teste avec le fichier malformé de l'étape 1 :

```bash
uv run python scripts/water_report.py /tmp/mauvais.csv
```

**Sortie attendue :**

```
Traceback (most recent call last):
  ...
ValueError: Format de date non reconnu : « NOT-A-DATE »
  Formats attendus :
    ISO  : 2026-06-05 08:00
    FR   : 05/06/2026 08h00
```

> 💡 **Concept — `raise ValueError(...)` :**
> `raise` lève une exception depuis ton propre code. Ici on **re-lève** une exception
> avec un message enrichi : `except ValueError: raise ValueError(...)`. C'est le pattern
> « enrichissement d'erreur » — on attrape l'exception technique, on y ajoute du contexte
> métier (quelle valeur, quels formats attendus), et on la relève pour qu'elle remonte.
>
> On laisse cette erreur remonter sans `sys.exit()` parce qu'on gère
> `FileNotFoundError` (erreur utilisateur prévisible) différemment des erreurs de
> données corrompues (qui méritent un traceback complet pour déboguer).

> ✅ **Checkpoint :** Date malformée → message d'erreur qui dit la valeur problématique
> et les formats attendus. Fichier sain → rapport inchangé.

------

## Étape 5 — Écriture atomique

**Intention :** Empêcher le problème que Marco a vécu. L'écriture atomique garantit qu'un
fichier rapport est soit **complet**, soit **absent** — jamais à moitié écrit. La technique :
écrire dans un fichier temporaire, puis le renommer en une seule opération (le renommage
est atomique sur tous les systèmes de fichiers Unix).

Modifie la partie écriture dans `main()` :

```python
    # Atomic write: write to a temporary file, then rename atomically.
    # If the script crashes mid-write, the temp file is left behind but
    # the final report file is never in a partial state.
    report_filename = f"reports/water-{now.strftime('%Y-%m-%d')}.txt"
    tmp_filename = "reports/.water-tmp"

    with open(tmp_filename, "w", encoding="utf-8") as f:
        f.write(report_text)
    os.replace(tmp_filename, report_filename)

    print(report_text)
    print(f"\nRapport écrit dans : {report_filename}")
```

Lance deux fois de suite :

```bash
uv run python scripts/water_report.py data/coupures.csv
uv run python scripts/water_report.py data/coupures.csv
```

**Sortie attendue :** Le rapport s'affiche deux fois, identique. Aucun fichier temporaire
ne reste dans `reports/` :

```bash
ls reports/
```

**Sortie attendue :**

```
water-2026-06-05.txt
```

> 💡 **Concept — écriture atomique et idempotence :**
>
> **Écriture atomique** : `os.replace(src, dst)` renomme `src` en `dst` en une seule
> opération système — il n'y a pas d'état intermédiaire observable. Si le script plante
> pendant `f.write()`, le fichier temporaire `.water-tmp` peut rester incomplet, mais
> `water-2026-06-05.txt` n'est jamais touché.
>
> **Idempotence** : relancer deux fois le même script produit exactement le même état
> final. C'est une propriété précieuse pour les scripts d'équipe : on peut les relancer
> sans peur, sans vérifier l'état des fichiers avant.
>
> ```
> Sans atomicité :          Avec atomicité :
> open("rapport.txt")       open(".rapport-tmp")
>   write(ligne 1)            write(ligne 1)
>   CRASH                     write(ligne 2)     ← si crash ici : .rapport-tmp incomplet
>   → rapport.txt = 1 ligne   write(ligne 3)        mais rapport.txt intact
>                           os.replace(".rapport-tmp", "rapport.txt")
>                           → rapport.txt = complet ou absent
> ```

> ✅ **Checkpoint :** Deux exécutions successives produisent le même fichier. `ls reports/`
> ne montre que `water-2026-06-05.txt` — pas de `.water-tmp` résiduel.

------

## Étape 6 — Premiers tests pytest

**Intention :** Écrire trois tests automatiques qui prouvent que le script se comporte
correctement — une preuve rejouable, pas une déclaration. Un test = une situation,
une vérification, un résultat vert ou rouge.

**Installer pytest :**

```bash
uv add --dev pytest
```

**Sortie attendue :**

```
Resolved ... packages in ...
Installed pytest-... and ...
```

Crée le dossier `tests/` s'il n'existe pas :

```bash
mkdir -p tests
```

Crée `tests/conftest.py` avec le mécanisme d'import du script :

```python
# tests/conftest.py
"""Pytest configuration: add scripts/ to sys.path for direct imports."""
import sys
import os

# Add scripts/ to the Python path so tests can import water_report directly.
# Clean module packaging arrives in mission 05 — for now, this is the simple path.
sys.path.insert(0, os.path.join(os.path.dirname(__file__), "..", "scripts"))
```

> 💡 **Note sur l'import :** `sys.path.insert(0, "scripts")` dit à Python d'aller chercher
> les modules dans `scripts/` avant les dossiers habituels. C'est la solution simple pour
> importer `water_report` depuis les tests sans déplacer de fichiers. Le rangement propre
> du code (packages, imports propres) est l'objet de la mission 05 — on documente cette
> dette consciemment plutôt que de la cacher.

Crée `tests/test_water_report.py` avec les 3 tests complets :

```python
"""Tests for water_report.py — mission 04."""

import os
import pytest
import water_report


# ---------------------------------------------------------------------------
# Test 1 — Cas nominal : le script produit un rapport valide
# ---------------------------------------------------------------------------

def test_nominal_report(tmp_path):
    """Full pipeline: load, filter, sort, write → report file contains expected commune."""
    # Create a minimal valid CSV in the pytest temporary directory
    csv_file = tmp_path / "test_coupures.csv"
    csv_file.write_text(
        "commune,quartier,start,end,reason,status\n"
        "Sainte-Anne,Bel-Air,2026-06-05 07:00,2026-06-05 13:00,casse canalisation,ongoing\n"
        "Sainte-Anne,Dubedou,2026-06-04 08:00,2026-06-04 14:00,maintenance,done\n",
        encoding="utf-8",
    )

    # Create a reports/ directory inside tmp_path so the script can write there
    reports_dir = tmp_path / "reports"
    reports_dir.mkdir()

    # Monkeypatch the reports directory by changing cwd temporarily
    original_cwd = os.getcwd()
    os.chdir(tmp_path)
    try:
        water_report.main([str(csv_file)])
    finally:
        os.chdir(original_cwd)

    # The report file must exist
    report_files = list(reports_dir.glob("water-*.txt"))
    assert len(report_files) == 1, "Expected exactly one report file"

    report_content = report_files[0].read_text(encoding="utf-8")
    assert "Sainte-Anne" in report_content, "Commune Sainte-Anne should appear in report"
    assert "Dubedou" not in report_content, "Done outage (Dubedou) should be excluded"


# ---------------------------------------------------------------------------
# Test 2 — Fichier absent : exit code 1 (SystemExit)
# ---------------------------------------------------------------------------

def test_missing_file_exits_with_code_1():
    """Calling main() with a nonexistent CSV path must raise SystemExit with code 1."""
    with pytest.raises(SystemExit) as exc_info:
        water_report.main(["/tmp/this-file-does-not-exist-m04.csv"])
    assert exc_info.value.code == 1, "Exit code should be 1 for missing file"


# ---------------------------------------------------------------------------
# Test 3 — Date malformée : parse_date lève ValueError avec message utile
# ---------------------------------------------------------------------------

def test_invalid_date_raises_value_error():
    """parse_date() with an unrecognised string must raise ValueError."""
    with pytest.raises(ValueError, match="Format de date non reconnu"):
        water_report.parse_date("NOT-A-DATE")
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

> 💡 **Concept — `pytest` et ce que fait chaque test :**
>
> - `tmp_path` est un **fixture** pytest : un dossier temporaire créé pour chaque test et
>   supprimé après. On y place les fichiers de test sans polluer le projet.
> - `pytest.raises(SystemExit)` vérifie qu'une exception est bien levée — c'est la façon
>   correcte de tester les cas d'erreur.
> - `assert` est la vérification centrale : si la condition est fausse, le test échoue
>   avec un message clair.
>
> **Un test = une preuve rejouable.** `uv run pytest` peut tourner à n'importe quel
> moment, sur n'importe quelle machine, et produire le même résultat vert — sans
> intervention humaine.

> ✅ **Checkpoint :** `3 passed` dans la sortie de pytest. Si un test est rouge, lis le
> message d'assertion — il dit exactement ce qui diffère du comportement attendu.

------

## Étape 7 — Preuve d'idempotence et commit

**Intention :** Prouver par les faits que relancer deux fois produit le même état.

Lance le script deux fois :

```bash
uv run python scripts/water_report.py data/coupures.csv
uv run python scripts/water_report.py data/coupures.csv
```

Compare les deux exécutions :

```bash
diff <(uv run python scripts/water_report.py data/coupures.csv 2>/dev/null) \
     <(uv run python scripts/water_report.py data/coupures.csv 2>/dev/null)
```

**Sortie attendue :** aucune sortie (aucune différence).

Vérifie que tous les tests passent encore :

```bash
uv run pytest -q
```

**Sortie attendue :**

```
3 passed in ...s
```

Commite le travail :

```bash
git add scripts/water_report.py tests/conftest.py tests/test_water_report.py
git status
```

**Sortie attendue :**

```
On branch main
Changes to be committed:
        modified:   scripts/water_report.py
        new file:   tests/conftest.py
        new file:   tests/test_water_report.py
```

```bash
git commit -m "feat: harden water report script with tests"
```

**Sortie attendue :**

```
[main xxxxxxx] feat: harden water report script with tests
 3 files changed, ...
```

> ✅ **Checkpoint :** `git log --oneline` affiche le commit contenant « harden ».
> `uv run pytest -q` affiche `3 passed`. Le diff de deux exécutions successives est vide.

> ⚠️ **Note — pas de tag ici.** Le tag `mission-04-done` est posé dans `validation.md`,
> après avoir vérifié que tous les critères sont au vert.

L'atelier est terminé. Passe à `validation.md` pour vérifier que tout est en ordre.
