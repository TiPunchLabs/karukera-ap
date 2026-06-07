# Mission 01 — Révision

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

## Tiroirs

Les tiroirs sont classés par situation concrète rencontrée dans la mission.
La question est ce que tu rencontres ; le tiroir est le concept Python qui répond.

------

### Lire un fichier et récupérer les données

**OÙ sont les données ?**

Dans un fichier CSV. Un CSV (*Comma-Separated Values*) est un fichier texte où chaque
ligne représente un enregistrement et chaque colonne est séparée par une virgule.
La première ligne est généralement l'en-tête — les noms des colonnes.

**SOUS QUELLE FORME en mémoire ?**

Une **liste de dictionnaires**. `csv.DictReader` lit chaque ligne du CSV et la convertit
en un dictionnaire Python dont les clés sont les noms de colonnes de l'en-tête.

```python
# Après lecture avec csv.DictReader :
contacts = [
    {"name": "Sylvie Larose", "organization": "EDF Guadeloupe SEI",
     "role": "Astreinte réseau", "phone": "0590 38 41 20", "commune": "Pointe-à-Pitre"},
    {"name": "Martine Céleste", "organization": "SMGEAG",
     "role": "Astreinte eau potable", "phone": "0590471832", "commune": "Basse-Terre"},
    # ...
]
```

**COMMENT ouvrir un fichier CSV correctement ?**

```python
import csv

with open("data/contacts.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    contacts = list(reader)
```

Les deux paramètres obligatoires :
- `newline=""` : demande à Python de ne pas interpréter les fins de ligne lui-même —
  le module `csv` s'en charge. Sans ça, certains fichiers produisent des lignes vides.
- `encoding="utf-8"` : lit les caractères accentués (é, è, à, etc.) correctement.

------

### Parcourir et filtrer les données

**COMMENT parcourir tous les contacts ?**

Avec une boucle `for` sur la liste :

```python
for contact in contacts:
    print(contact["name"])
```

**COMMENT filtrer pour ne garder qu'une commune ?**

Avec une compréhension de liste et une condition :

```python
filtered = [c for c in contacts if c["commune"] == "Sainte-Anne"]
```

**COMMENT comparer des chaînes sans être sensible à la casse ?**

Avec `.casefold()` des deux côtés :

```python
filtered = [
    c for c in contacts
    if c["commune"].strip().casefold() == target.strip().casefold()
]
```

`"sainte-anne"` et `"Sainte-Anne"` seront considérés identiques.

**COMMENT tester si la liste filtrée est vide ?**

```python
if not filtered:
    print("Aucun résultat.")
```

`not []` vaut `True` en Python — tester `if not ma_liste` est la façon pythonique de
vérifier qu'une liste est vide (préférable à `if len(ma_liste) == 0`).

------

### Supprimer les doublons d'une liste

**COMMENT supprimer les doublons d'une liste ?**

Sans recourir aux ensembles (`set`), on maintient deux listes : une pour mémoriser les
clés déjà vues, une pour accumuler les lignes uniques.

```python
seen = []
unique_rows = []
for row in rows:
    key = (row["name"], row["phone"])
    if key not in seen:
        seen.append(key)
        unique_rows.append(row)
```

> 💡 `key not in seen` est un **test d'appartenance** : Python vérifie si `key` figure
> déjà dans la liste `seen`. `.append()` ajoute un élément à la fin d'une liste.

------

### Afficher proprement

**COMMENT afficher une valeur dans une chaîne de texte ?**

Avec une f-string :

```python
name = "Nadège Cornély"
print(f"Nom : {name}")   # affiche : Nom : Nadège Cornély
```

**COMMENT aligner du texte en colonnes ?**

Avec les spécificateurs de format dans les f-strings :

```python
print(f"  {name:<28} {organization:<30} {phone:<20}")
```

| Spécificateur | Effet |
|---|---|
| `:<28` | Aligne à gauche dans 28 caractères (complète avec des espaces) |
| `:>28` | Aligne à droite dans 28 caractères |
| `:^28` | Centre dans 28 caractères |

**COMMENT afficher une valeur par défaut si un champ est vide ?**

```python
phone = contact["phone"].strip() or "—"
```

Si `contact["phone"]` est une chaîne vide `""`, Python l'évalue comme `False` et
retourne `"—"` à la place. C'est une utilisation courante de l'opérateur `or`.

------

### Lire les arguments de la ligne de commande

**COMMENT récupérer ce que l'utilisateur a tapé après le nom du script ?**

`sys.argv` est une liste fournie par Python :

```python
import sys

# sys.argv[0] = nom du script
# sys.argv[1] = premier argument
# sys.argv[2] = deuxième argument, etc.

# Exemple : uv run python scripts/show_contacts.py Sainte-Anne
# sys.argv = ["scripts/show_contacts.py", "Sainte-Anne"]
```

**COMMENT éviter un plantage si l'utilisateur ne passe pas d'argument ?**

```python
if len(sys.argv) < 2:
    print("Usage: uv run python scripts/show_contacts.py <commune>")
    sys.exit(0)

target_commune = sys.argv[1]
```

Toujours vérifier `len(sys.argv)` avant d'accéder à `sys.argv[1]` — sinon Python
lève une `IndexError`.

------

## Tables de référence rapide

### Méthodes `str` courantes

| Méthode | Effet | Exemple |
|---|---|---|
| `.strip()` | Supprime les espaces (et sauts de ligne) en début et fin | `"  ok  ".strip()` → `"ok"` |
| `.lstrip()` | Supprime uniquement en début | `"  ok  ".lstrip()` → `"ok  "` |
| `.rstrip()` | Supprime uniquement en fin | `"  ok  ".rstrip()` → `"  ok"` |
| `.lower()` | Met tout en minuscules | `"BASSE-TERRE".lower()` → `"basse-terre"` |
| `.casefold()` | Met en minuscules (plus complet pour l'Unicode) | `"ß".casefold()` → `"ss"` |
| `.upper()` | Met tout en majuscules | `"basse-terre".upper()` → `"BASSE-TERRE"` |
| `.startswith(s)` | Teste si la chaîne commence par `s` | `"0590384122".startswith("0590")` → `True` |
| `.split(sep)` | Découpe la chaîne selon le séparateur | `"a,b,c".split(",")` → `["a", "b", "c"]` |
| `.replace(a, b)` | Remplace toutes les occurrences de `a` par `b` | `"0590 38 41".replace(" ", "")` → `"059038 41"` |

### Méthodes `list` courantes

| Méthode | Effet | Exemple |
|---|---|---|
| `.append(x)` | Ajoute `x` à la fin de la liste | `lst = [1, 2]; lst.append(3)` → `lst` vaut `[1, 2, 3]` |

### Opérateurs d'appartenance

| Opérateur | Effet | Exemple |
|---|---|---|
| `x in lst` | `True` si `x` est présent dans `lst` | `"a" in ["a", "b"]` → `True` |
| `x not in lst` | `True` si `x` est **absent** de `lst` | `"z" not in ["a", "b"]` → `True` |

### `csv.DictReader` — usage essentiel

| Élément | Description |
|---|---|
| `csv.DictReader(f)` | Crée un lecteur qui produit un dict par ligne |
| Clés du dict | Prises dans la première ligne du CSV (en-tête) |
| `list(reader)` | Lit tout le fichier en mémoire d'un coup |
| `newline=""` | Paramètre obligatoire à passer à `open()` avec `csv` |
| `encoding="utf-8"` | Paramètre recommandé pour les caractères accentués |

### Spécificateurs de format f-string

| Syntaxe | Effet | Exemple |
|---|---|---|
| `{v:<N}` | Aligne à gauche sur N caractères | `f"{'ok':<10}"` → `"ok        "` |
| `{v:>N}` | Aligne à droite sur N caractères | `f"{'ok':>10}"` → `"        ok"` |
| `{v:^N}` | Centre sur N caractères | `f"{'ok':^10}"` → `"    ok    "` |
| `{v:.Nf}` | Nombre flottant à N décimales | `f"{3.14159:.2f}"` → `"3.14"` |
| `{v:0Nd}` | Entier sur N chiffres, complété par des zéros | `f"{7:03d}"` → `"007"` |

------

## Pièges classiques

### Comparaison de chaînes sensible à la casse

```python
# À éviter — ne trouve rien si la casse diffère
if contact["commune"] == "sainte-anne":  # ne matchera pas "Sainte-Anne"
    ...

# Correct — insensible à la casse
if contact["commune"].casefold() == "sainte-anne".casefold():
    ...
```

### Accéder à `sys.argv[1]` sans vérifier la longueur

```python
# Plantage si aucun argument n'est passé
commune = sys.argv[1]  # IndexError: list index out of range

# Correct
if len(sys.argv) < 2:
    print("Usage: ...")
    sys.exit(0)
commune = sys.argv[1]
```

### Oublier `newline=""` avec le module `csv`

Sur certaines plateformes (Windows en particulier), oublier `newline=""` produit des
lignes vides entre chaque ligne de données. C'est une exigence documentée du module
`csv` en Python 3 : toujours écrire `open(fichier, newline="", encoding="utf-8")`.

### Traiter un numéro de téléphone comme un entier

Un numéro de téléphone commence souvent par `0` ou `+`. Si on le convertit en `int`,
le `0` initial disparaît et les opérations arithmétiques n'ont aucun sens.
Les numéros de téléphone sont et restent des **chaînes de caractères**.

### Mutabilité des listes — modifier pendant l'itération

```python
# À ne pas faire — comportement imprévisible
for item in ma_liste:
    if condition:
        ma_liste.remove(item)  # modifie la liste pendant qu'on l'itère

# Correct — filtrer produit une nouvelle liste
filtered = [item for item in ma_liste if not condition]
```

------

## Glossaire FR → EN

| Français | Anglais (code / doc Python) | Note |
|---|---|---|
| fichier CSV | CSV file | *Comma-Separated Values* |
| en-tête | header | Première ligne d'un CSV — noms des colonnes |
| lecteur CSV | CSV reader | Objet produit par `csv.DictReader` |
| dictionnaire | dictionary / dict | Structure clé → valeur en Python |
| liste | list | Séquence ordonnée d'éléments |
| chaîne de caractères | string / str | Type Python pour le texte |
| f-string | f-string / formatted string literal | Chaîne préfixée par `f` avec `{}` |
| argument en ligne de commande | command-line argument | Valeur passée après le nom du script |
| filtrer | filter | Garder les éléments qui satisfont une condition |
| valeur par défaut | default value | Valeur utilisée si le champ est vide ou absent |
| sensible à la casse | case-sensitive | Distinction majuscules / minuscules |
| insensible à la casse | case-insensitive | Sans distinction de casse |
