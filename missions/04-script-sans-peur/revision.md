# Mission 04 — Révision

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

------

## Tiroirs

Les tiroirs sont classés par situation concrète rencontrée dans la mission.
La question est ce que tu rencontres ; le tiroir est le concept Python qui répond.

------

### COMMENT rendre un script fiable ?

**ET SI l'entrée est mauvaise ?**

Attraper les exceptions précises au plus tôt, écrire un message actionnable sur stderr,
et terminer avec un code de sortie non-zéro :

```python
try:
    f = open(path, encoding="utf-8")
except FileNotFoundError:
    print(f"Erreur : fichier introuvable — « {path} »", file=sys.stderr)
    sys.exit(1)
```

**COMMENT échouer proprement ?**

Messages actionnables sur stderr + codes de sortie Unix :

```python
import sys

# Succès : sys.exit(0) ou ne pas appeler sys.exit
# Échec  : sys.exit(1)  — convention Unix pour "erreur"
sys.exit(1)

# Message d'erreur sur stderr (séparé du rapport sur stdout)
print("Erreur : ...", file=sys.stderr)
```

**COMMENT ne rien corrompre ?**

Écriture atomique : fichier temporaire → renommage :

```python
import os

tmp = "reports/.mon-fichier-tmp"
final = "reports/mon-fichier.txt"

with open(tmp, "w", encoding="utf-8") as f:
    f.write(contenu)
os.replace(tmp, final)   # atomique : final est soit intact, soit complet
```

**QUELLE PREUVE ?**

Tests pytest avec `assert` et `pytest.raises` :

```python
import pytest

def test_mon_comportement():
    result = ma_fonction(entrée_valide)
    assert result == valeur_attendue

def test_erreur_attendue():
    with pytest.raises(ValueError, match="texte dans le message"):
        ma_fonction(entrée_invalide)
```

------

### Tables de référence rapide

**`try/except/else/finally` — syntaxe complète**

```python
try:
    result = operation_risquee()
except TypeErreurPrecis as e:
    # gérer cette erreur spécifique
    print(f"Erreur : {e}", file=sys.stderr)
    sys.exit(1)
except AutreTypeErreur:
    # autre cas
    raise
else:
    # exécuté SEULEMENT si try n'a pas levé d'exception
    utiliser(result)
finally:
    # toujours exécuté (avec ou sans exception)
    nettoyage()
```

**Exceptions courantes**

| Exception | Quand | Exemple |
|---|---|---|
| `FileNotFoundError` | Fichier absent | `open("absent.csv")` |
| `ValueError` | Valeur de mauvaise forme | `int("abc")`, `strptime("mauvais", fmt)` |
| `KeyError` | Clé absente dans un dict | `d["cle_inexistante"]` |
| `PermissionError` | Accès refusé au fichier | `open("/etc/shadow", "w")` |
| `json.JSONDecodeError` | JSON malformé | `json.loads("{pas valide}")` |

**`argparse` — patterns minimaux**

```python
import argparse

parser = argparse.ArgumentParser(description="Description du script.")

# Argument positionnel (obligatoire)
parser.add_argument("csv_path", help="Chemin vers le fichier CSV.")

# Argument optionnel avec valeur
parser.add_argument("--reference-now", metavar="DATETIME", help="Horloge ISO.")

# Argument optionnel booléen (flag)
parser.add_argument("--verbose", action="store_true", help="Mode verbeux.")

args = parser.parse_args()   # lit sys.argv automatiquement
# ou : args = parser.parse_args(["data.csv"])  # pour les tests
```

**pytest — essentiels**

```python
import pytest

# Assertion simple
assert valeur == attendu

# Assertion avec message personnalisé
assert condition, "Message affiché si l'assertion échoue"

# Vérifier qu'une exception est levée
with pytest.raises(ValueError):
    fonction_qui_doit_lever()

# Vérifier le message de l'exception
with pytest.raises(ValueError, match="texte partiel"):
    fonction_qui_doit_lever()

# Fixture tmp_path : dossier temporaire propre par test
def test_exemple(tmp_path):
    fichier = tmp_path / "test.csv"
    fichier.write_text("contenu", encoding="utf-8")
    assert fichier.exists()
```

------

## Pièges classiques

### `except Exception` — le fourre-tout dangereux

```python
# DANGEREUX — attrape TOUT, y compris KeyboardInterrupt, MemoryError, bugs
try:
    f = open(path)
except Exception:
    print("Erreur")   # on ne sait pas quoi — impossible à déboguer

# CORRECT — attraper le type précis attendu
try:
    f = open(path)
except FileNotFoundError:
    print(f"Fichier absent : {path}", file=sys.stderr)
    sys.exit(1)
```

### Attraper trop tôt — masquer une erreur de logique

```python
# MAUVAIS — le try couvre trop de code
try:
    outages = load_outages(path)
    active = filter_active(outages, now)   # un bug ici serait avalé silencieusement
    report = build_report(active, now)
except FileNotFoundError:
    sys.exit(1)

# CORRECT — attraper seulement l'opération risquée
try:
    f = open(path, encoding="utf-8", newline="")
except FileNotFoundError:
    print(f"Fichier introuvable : {path}", file=sys.stderr)
    sys.exit(1)
# le reste du code en dehors du try
```

### Tester seulement le cas heureux

```python
# INSUFFISANT — ne prouve rien sur les cas limites
def test_rapport():
    result = build_report(outages_valides, now)
    assert result  # juste "non vide" — pas informatif

# COMPLET — cas nominal + cas limites + cas d'erreur
def test_rapport_nominal():
    assert "Sainte-Anne" in build_report(outages_valides, now)

def test_rapport_vide():
    assert "0 au total" in build_report([], now)

def test_date_invalide():
    with pytest.raises(ValueError):
        parse_date("NOT-A-DATE")
```

### Oublier `sys.exit(1)` après un message d'erreur

```python
# INCOMPLET — le script continue après le message d'erreur
if not os.path.exists(path):
    print(f"Erreur : {path} n'existe pas", file=sys.stderr)
    # ← manque sys.exit(1) — le script continue et plante plus loin

# CORRECT
if not os.path.exists(path):
    print(f"Erreur : {path} n'existe pas", file=sys.stderr)
    sys.exit(1)
```

------

## Glossaire FR → EN

| Français | Anglais (code / doc Python) | Note |
|---|---|---|
| exception | exception | Objet représentant une erreur |
| lever une exception | raise an exception | `raise ValueError(...)` |
| attraper une exception | catch an exception | `except ValueError:` |
| code de sortie | exit code | 0 = succès, non-zéro = échec |
| sortie d'erreur | stderr | `sys.stderr` — séparée de stdout |
| écriture atomique | atomic write | tmp + `os.replace` — jamais à moitié |
| idempotence | idempotency | relancer N fois = même état final |
| test unitaire | unit test | test isolé d'une fonction |
| assertion | assertion | `assert` — vérification dans un test |
| fixture | fixture | objet de setup fourni par pytest (`tmp_path`) |
| analyse d'arguments | argument parsing | `argparse.ArgumentParser` |
| argument positionnel | positional argument | obligatoire, sans `--` |
| argument optionnel | optional argument | avec `--nom`, peut avoir une valeur |
