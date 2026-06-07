# Mission 02 — Révision

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

## Tiroirs

Les tiroirs sont classés par situation concrète rencontrée dans la mission.
La question est ce que tu rencontres ; le tiroir est le concept Python qui répond.

------

### Exploiter une donnée externe structurée

**QUEL format ?**

Le fichier est du **JSON** (JavaScript Object Notation). Python lit le JSON
nativement avec le module `json`. Un fichier JSON devient un objet Python :

| JSON | Python |
|---|---|
| `{ "key": "val" }` | `dict` |
| `[ 1, 2, 3 ]` | `list` |
| `"texte"` | `str` |
| `3.14` | `float` |
| `42` | `int` |
| `true` / `false` | `True` / `False` |
| `null` | `None` |

**COMMENT lire un fichier JSON ?**

```python
import json

with open("data/usgs-week.json", encoding="utf-8") as f:
    data = json.load(f)          # fichier → dict Python

# Pour lire depuis une chaîne (pas un fichier) :
data = json.loads('{"mag": 4.9}')  # chaîne → dict Python
```

**COMMENT naviguer dans un dict imbriqué ?**

Enchaîner les accès par clé ou par index :

```python
# data["features"] est une liste
# data["features"][0] est le premier dict de la liste
# data["features"][0]["properties"] est un autre dict
mag = data["features"][0]["properties"]["mag"]   # float
place = data["features"][0]["properties"]["place"]  # str
coords = data["features"][0]["geometry"]["coordinates"]  # list [lon, lat, depth]
```

------

### Découper le problème en fonctions

**COMMENT déclarer une fonction ?**

```python
def function_name(param1: type1, param2: type2) -> return_type:
    """Docstring explaining what the function does."""
    # ... body ...
    return value
```

**POURQUOI une fonction plutôt que du code à plat ?**

| Raison | Effet concret |
|---|---|
| **Nommable** | `load_quakes(path)` dit l'intention mieux que 4 lignes de code |
| **Réutilisable** | On l'appelle depuis plusieurs endroits sans copier-coller |
| **Testable** | En mission 04, on écrira `assert load_quakes(path) == [...]` |
| **Modifiable** | Si le format change, on corrige un seul endroit |

**COMMENT appeler une fonction et récupérer sa valeur de retour ?**

```python
result = my_function(arg1, arg2)
```

`return` dans la fonction envoie une valeur à l'appelant. Sans `return`, la
fonction retourne `None`.

------

### Sélectionner avec des conditions combinées

**COMMENT combiner deux conditions ?**

```python
if is_near_guadeloupe(lon, lat) and is_significant(mag, min_mag):
    nearby_significant.append(quake)
```

`and` : les **deux** conditions doivent être vraies.
`or` : **au moins une** condition doit être vraie.
`not` : inverse la condition.

Python évalue `and` en **court-circuit** : si la première condition est fausse,
la seconde n'est pas évaluée. Mettre la condition la plus rapide à évaluer en premier.

**COMMENT accéder à une clé dict sans risquer une `KeyError` ?**

```python
# Risqué : KeyError si "mag" est absent
mag = props["mag"]

# Sûr : retourne None si "mag" est absent
mag = props.get("mag")

# Sûr avec valeur par défaut
mag = props.get("mag", 0.0)
```

------

### Trier dans le bon ordre

**COMMENT trier une liste selon un critère ?**

`sorted()` retourne une **nouvelle liste** triée (ne modifie pas l'originale) :

```python
# Tri croissant par magnitude
sorted_quakes = sorted(quakes, key=lambda q: q["properties"]["mag"])

# Tri décroissant par temps (plus récent d'abord)
sorted_quakes = sorted(
    quakes,
    key=lambda q: q["properties"]["time"],
    reverse=True,
)
```

**QU'EST-CE qu'une `lambda` ?**

Une fonction anonyme à expression unique :

```python
lambda q: q["properties"]["time"]
# équivalent à :
def get_time(q):
    return q["properties"]["time"]
```

On l'utilise quand la fonction est simple et utilisée une seule fois.

------

### Convertir les dates epoch

**POURQUOI l'heure est un grand entier dans le JSON ?**

L'USGS (et la plupart des APIs) stockent les dates en **millisecondes** depuis le
1er janvier 1970 00:00 UTC (appelé « epoch Unix »). C'est un entier universel,
indépendant du fuseau horaire.

**COMMENT convertir en date lisible ?**

```python
from datetime import datetime, timezone

time_ms = 1780384492000          # valeur de l'USGS (Capesterre M4.9)
dt = datetime.fromtimestamp(time_ms / 1000, tz=timezone.utc)
print(dt.strftime("%Y-%m-%d %H:%M UTC"))
# → 2026-06-02 07:14 UTC
```

------

## Tables de référence rapide

### Module `json`

| Fonction | Usage | Exemple |
|---|---|---|
| `json.load(f)` | Lit un fichier JSON → objet Python | `data = json.load(f)` |
| `json.loads(s)` | Lit une chaîne JSON → objet Python | `data = json.loads('{"x": 1}')` |
| `json.dump(obj, f)` | Écrit un objet Python → fichier JSON | `json.dump(data, f)` |
| `json.dumps(obj)` | Écrit un objet Python → chaîne JSON | `s = json.dumps(data)` |

### Fonctions — syntaxe essentielle

```python
def nom(param: type) -> type_retour:
    """Docstring."""
    return valeur

# Appel
resultat = nom(argument)

# Valeur par défaut pour un paramètre
def filtre(quakes: list[dict], min_mag: float = 4.0) -> list[dict]:
    ...
```

### `sorted()` et `lambda`

| Syntaxe | Effet |
|---|---|
| `sorted(lst)` | Tri croissant (ordre naturel) |
| `sorted(lst, reverse=True)` | Tri décroissant |
| `sorted(lst, key=lambda x: x["val"])` | Tri selon `x["val"]` |
| `sorted(lst, key=lambda x: x["val"], reverse=True)` | Tri décroissant selon `x["val"]` |

### `datetime.fromtimestamp`

| Paramètre | Rôle |
|---|---|
| Premier argument | Timestamp en **secondes** (diviser par 1000 si ms) |
| `tz=timezone.utc` | Interprète en UTC (recommandé pour les APIs mondiales) |
| `.strftime(format)` | Formate la date en chaîne |

Formats utiles : `%Y` (année), `%m` (mois), `%d` (jour), `%H` (heure), `%M` (minute).

------

## Pièges classiques

### Epoch ms vs epoch s

```python
# FAUX — donne une date en ~l'an 58 000
dt = datetime.fromtimestamp(1780384492000, tz=timezone.utc)

# CORRECT — diviser par 1000 d'abord
dt = datetime.fromtimestamp(1780384492000 / 1000, tz=timezone.utc)
```

### Ordre [lon, lat] dans GeoJSON

```python
coords = feature["geometry"]["coordinates"]  # [lon, lat, depth]

# FAUX — latitude et longitude inversées
lat = coords[0]   # c'est en fait la longitude
lon = coords[1]   # c'est en fait la latitude

# CORRECT
lon = coords[0]
lat = coords[1]
depth = coords[2]
```

La convention usuelle note (latitude, longitude). GeoJSON fait l'inverse.

### `KeyError` vs `.get()`

```python
# Plantage si "mag" est absent du dict
mag = props["mag"]   # KeyError: 'mag'

# Retourne None si "mag" est absent
mag = props.get("mag")  # None — safe
```

### Paramètre mutable par défaut

```python
# À NE PAS FAIRE — le même objet list est partagé entre tous les appels
def append_to(val, lst=[]):
    lst.append(val)
    return lst

# CORRECT — créer un nouvel objet à chaque appel
def append_to(val, lst=None):
    if lst is None:
        lst = []
    lst.append(val)
    return lst
```

> ⚠️ Un paramètre par défaut mutable (`[]`, `{}`) est évalué **une seule fois** à la
> définition de la fonction, pas à chaque appel. Ce piège est subtil — retiens-le pour
> éviter des bugs étranges en mission 06.

------

## Glossaire FR → EN

| Français | Anglais (code / doc Python) | Note |
|---|---|---|
| fichier JSON | JSON file | *JavaScript Object Notation* |
| dictionnaire imbriqué | nested dict | Dict contenant d'autres dicts ou listes |
| chargement de données | data loading | Lire un fichier externe en mémoire |
| fonction | function | Bloc de code nommé et réutilisable |
| paramètre | parameter | Variable locale recevant un argument |
| valeur de retour | return value | Résultat renvoyé par `return` |
| annotation de type | type annotation | `param: str` ou `-> list[dict]` |
| constante | constant | Variable en MAJUSCULES, non modifiée après initialisation |
| nombre magique | magic number | Valeur littérale non expliquée dans le code |
| epoch Unix | Unix epoch | Référence temporelle : 1970-01-01 00:00:00 UTC |
| millisecondes | milliseconds | 1 seconde = 1000 ms — piège fréquent avec les APIs |
| tri | sort / sorting | Ordonner une liste selon un critère |
| fonction lambda | lambda / anonymous function | Fonction sans nom, à expression unique |
| filtrer | filter | Conserver uniquement les éléments satisfaisant une condition |
| boîte englobante | bounding box | Rectangle de coordonnées définissant une zone géographique |
