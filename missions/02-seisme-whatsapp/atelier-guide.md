# Mission 02 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

## Modèle mental

```
  FICHIER GeoJSON               MÉMOIRE PYTHON                   SORTIE TERMINAL
  usgs-week.json
  ┌──────────────────┐          ┌────────────────────────────┐    ┌───────────────────────┐
  │ {                │          │ liste de 15 features        │    │ Karukera AP —         │
  │  "features": [   │ json.    │ [                           │    │ Earthquake Report     │
  │   { "properties":│ load()   │   { "properties": {        │    │ ──────────────────    │
  │      "mag": 4.9, │ ──────►  │       "mag": 4.9,          │    │ M4.9 | 2026-06-03 ... │
  │      "place":...,│          │       "place": "Capesterre" │    │   depth: 10 km | ...  │
  │      "time": ... │          │     },                      │─►  │                       │
  │   },             │          │     "geometry": {           │    │ M5.1 | 2026-06-02 ... │
  │   ...            │          │       "coordinates":        │    │   depth: 28 km | ...  │
  │  ]               │          │         [-61.51, 15.92, 10] │    │                       │
  │ }                │          │     }                       │    │ 4 earthquake(s) found │
  └──────────────────┘          │   },                        │    └───────────────────────┘
                                │   ...                       │
                                │ ]                           │
                                └────────────────────────────┘

  json.load() → dict imbriqué → features list
      → [is_near_guadeloupe + is_significant] → filtre
      → sorted(key=time, reverse=True) → affichage formaté
```

Le JSON est un **dictionnaire imbriqué** : `data["features"]` est une liste de features,
chaque feature est un dict avec `"properties"` (mag, lieu, heure) et `"geometry"` (coordonnées).
Deux **fonctions** découpent le problème : une filtre par zone, l'autre par magnitude.

------

## Étape 1 — Copier les données dans le repo produit

**Intention :** Placer l'export USGS dans `data/` du repo produit, comme on l'a fait
pour le CSV en mission 01.

Depuis le dossier `karukera-alertes/` :

```bash
cp ../karukera-ap/missions/02-seisme-whatsapp/donnees/usgs-week.json data/
```

Vérifie que le fichier est bien là :

```bash
ls data/
```

**Sortie attendue :**

```
contacts.csv  usgs-week.json
```

> ✅ **Checkpoint :** `data/usgs-week.json` existe dans le repo produit.

------

## Étape 2 — Explorer le JSON dans le REPL

**Intention :** Avant d'écrire le script, comprendre la structure du fichier en naviguant
dedans interactivement. Le REPL Python (Read-Eval-Print Loop) est parfait pour ça.

Lance le REPL :

```bash
uv run python
```

Dans le REPL, tape ces commandes une par une :

```python
>>> import json
>>> with open("data/usgs-week.json") as f:
...     data = json.load(f)
...
>>> type(data)
<class 'dict'>
>>> list(data.keys())
['type', 'metadata', 'features']
>>> len(data["features"])
15
>>> f0 = data["features"][0]
>>> list(f0.keys())
['type', 'properties', 'geometry', 'id']
>>> data["features"][0]["properties"]["mag"]
2.9
>>> data["features"][0]["properties"]["place"]
'5 km WSW of Bouillante, Guadeloupe'
>>> data["features"][0]["properties"]["time"]
1780691515000
>>> data["features"][0]["geometry"]["coordinates"]
[-61.82, 16.07, 12.0]
>>> quit()
```

> ✅ **Checkpoint :** Tu peux naviguer dans le fichier. Tu vois que `time` est un grand
> entier — c'est une heure en **millisecondes** depuis le 1er janvier 1970. `coordinates`
> est une liste de trois valeurs : **longitude, latitude, profondeur en km**.

> 💡 **Concept — dicts imbriqués :**
> Un dict JSON peut contenir d'autres dicts ou des listes, à n'importe quelle profondeur.
> On accède aux valeurs par chaînes de clés : `data["features"][0]["properties"]["mag"]`
> lit : « dans `data`, la clé `"features"` donne une liste ; prend l'index 0 ; dedans,
> la clé `"properties"` donne un dict ; dans ce dict, la clé `"mag"` donne la magnitude ».
>
> 💡 **Concept — `json.load()` :**
> `json.load(f)` lit un fichier JSON et le convertit en objets Python natifs :
> `{}` → `dict`, `[]` → `list`, `"texte"` → `str`, `3.14` → `float`, `null` → `None`.
> C'est l'inverse de `json.dump()` qui convertit du Python en JSON.

------

## Étape 3 — Première fonction : `load_quakes`

**Intention :** Créer le fichier script et écrire la première fonction. Une fonction isole
une responsabilité (ici : ouvrir le fichier et retourner la liste des features). On peut
l'appeler, la tester, la réutiliser — sans copier-coller le code d'ouverture partout.

Crée `scripts/quake_report.py` :

```python
"""Report significant earthquakes near Guadeloupe from a USGS GeoJSON export."""

import json
import sys
from datetime import datetime, timezone


def load_quakes(path: str) -> list[dict]:
    """Load the features list from a USGS GeoJSON file.

    Args:
        path: Path to the GeoJSON file.

    Returns:
        List of GeoJSON feature dicts (one per earthquake).
    """
    with open(path, encoding="utf-8") as f:
        data = json.load(f)
    return data["features"]


# --- Quick test ---
quakes = load_quakes("data/usgs-week.json")
print(f"Loaded {len(quakes)} earthquakes.")
print(f"First: {quakes[0]['properties']['place']}")
```

Lance le script :

```bash
uv run python scripts/quake_report.py
```

**Sortie attendue :**

```
Loaded 15 earthquakes.
First: 5 km WSW of Bouillante, Guadeloupe
```

> ✅ **Checkpoint :** La fonction charge bien 15 séismes et retourne le premier lieu correct.

> 💡 **Concept — `def` / `return` / paramètres :**
> ```
> def load_quakes(path: str) -> list[dict]:
>      ^nom         ^paramètre  ^type de retour (annotation)
> ```
> - `def` déclare une fonction. `path` est un **paramètre** : une variable locale qui
>   reçoit la valeur passée lors de l'appel.
> - `return data["features"]` renvoie une valeur à l'appelant. Sans `return`, la fonction
>   retourne `None`.
> - `str` et `list[dict]` sont des **annotations de type** — elles documentent l'intention
>   sans l'imposer en Arc 1. Elles seront vérifiées par mypy dès la mission 06.
>
> Pourquoi une fonction plutôt que du code à plat ?
> 1. **Nommable** : `load_quakes(path)` dit ce qu'on fait mieux que quatre lignes de code.
> 2. **Réutilisable** : si on change le format, on corrige un seul endroit.
> 3. **Testable** : en mission 04, on écrira un test qui appelle cette fonction directement.

------

## Étape 4 — Deuxième fonction : `is_near_guadeloupe`

**Intention :** Filtrer par zone géographique. La Guadeloupe occupe un rectangle de
coordonnées approximatif qu'on définit comme **constantes nommées** au lieu de mettre
des nombres « magiques » dans le code.

**Attention au piège des coordonnées GeoJSON :** l'ordre est `[longitude, latitude, profondeur]`,
pas `[latitude, longitude]`. Longitude d'abord — c'est le contraire de l'intuition.
La Guadeloupe est à environ `lon -62.0 → -61.0`, `lat 15.5 → 16.7`.

Ajoute ces constantes et cette fonction **avant** le bloc de test en bas de `quake_report.py` :

```python
# --- Geographic bounding box for the Guadeloupe region ---
# Generous box covering Guadeloupe and the immediate arc segment
LON_MIN = -62.0
LON_MAX = -61.0
LAT_MIN = 15.5
LAT_MAX = 16.7


def is_near_guadeloupe(lon: float, lat: float) -> bool:
    """Return True if the coordinates fall within the Guadeloupe bounding box.

    GeoJSON coordinates are [longitude, latitude, depth] — longitude first.

    Args:
        lon: Longitude (GeoJSON index 0).
        lat: Latitude (GeoJSON index 1).

    Returns:
        True if the point is within the defined bounding box.
    """
    return LON_MIN <= lon <= LON_MAX and LAT_MIN <= lat <= LAT_MAX
```

Teste la fonction dans le bloc de test en bas du fichier (remplace les deux lignes `print`) :

```python
# --- Quick test ---
quakes = load_quakes("data/usgs-week.json")
print(f"Loaded {len(quakes)} earthquakes.")

# Test is_near_guadeloupe
coords_capesterre = [-61.51, 15.92, 10.0]
coords_puerto_rico = [-67.22, 18.54, 15.0]
print(f"Capesterre near Guadeloupe: {is_near_guadeloupe(coords_capesterre[0], coords_capesterre[1])}")
print(f"Puerto Rico near Guadeloupe: {is_near_guadeloupe(coords_puerto_rico[0], coords_puerto_rico[1])}")
```

Lance le script :

```bash
uv run python scripts/quake_report.py
```

**Sortie attendue :**

```
Loaded 15 earthquakes.
Capesterre near Guadeloupe: True
Puerto Rico near Guadeloupe: False
```

> ✅ **Checkpoint :** Le filtre géographique fonctionne. Capesterre est dans la zone,
> Puerto Rico non.

> 💡 **Concept — constantes nommées :**
> `LON_MIN = -62.0` est une variable comme les autres en Python — mais en MAJUSCULES
> par convention, elle signale « ne modifie pas cette valeur ». Ça évite les **nombres
> magiques** (`lon >= -62.0`) dispersés dans le code : si on élargit la zone, on change
> une seule ligne, pas dix.
>
> 💡 **Piège — ordre [lon, lat] dans GeoJSON :**
> La convention géographique usuelle note les coordonnées (latitude, longitude).
> GeoJSON fait l'inverse : `[longitude, latitude, profondeur]`. C'est un piège classique.
> Mémorise : `coords[0]` = longitude (axe E-O), `coords[1]` = latitude (axe N-S).

------

## Étape 5 — Troisième fonction : `is_significant` + filtre combiné

**Intention :** Ajouter la fonction de filtre par magnitude, puis combiner les deux
conditions dans une boucle pour construire la liste filtrée.

Ajoute `is_significant` après `is_near_guadeloupe` :

```python
def is_significant(mag: float | None, min_mag: float) -> bool:
    """Return True if the earthquake magnitude meets the threshold.

    Args:
        mag: Earthquake magnitude (may be None for incomplete records).
        min_mag: Minimum magnitude threshold.

    Returns:
        True if mag is not None and >= min_mag.
    """
    if mag is None:
        return False
    return mag >= min_mag
```

Puis remplace le bloc de test en bas par un filtre réel :

```python
# --- Quick test: filter ---
quakes = load_quakes("data/usgs-week.json")
min_mag = 4.0

nearby_significant = []
for quake in quakes:
    props = quake["properties"]
    coords = quake["geometry"]["coordinates"]
    lon, lat = coords[0], coords[1]

    if is_near_guadeloupe(lon, lat) and is_significant(props.get("mag"), min_mag):
        nearby_significant.append(quake)

print(f"Found {len(nearby_significant)} earthquakes near Guadeloupe with M >= {min_mag}.")
```

Lance :

```bash
uv run python scripts/quake_report.py
```

**Sortie attendue :**

```
Found 4 earthquakes near Guadeloupe with M >= 4.0.
```

> ✅ **Checkpoint :** 4 séismes passent le double filtre : zone + magnitude.

> 💡 **Concept — conditions combinées :**
> `if is_near_guadeloupe(lon, lat) and is_significant(props.get("mag"), min_mag):`
> Les deux conditions doivent être vraies. Python évalue `and` en **court-circuit** :
> si la première est fausse, il n'évalue pas la seconde.
>
> `props.get("mag")` retourne `None` si la clé `"mag"` est absente — plus sûr que
> `props["mag"]` qui lève une `KeyError`. `is_significant` gère `None` explicitement.

------

## Étape 6 — Tri par date et conversion de l'heure

**Intention :** Afficher les séismes du plus récent au plus ancien. Le champ `time` est
en **millisecondes** depuis l'epoch Unix — il faut le diviser par 1000 pour le convertir
en secondes, puis utiliser `datetime.fromtimestamp()`.

Ajoute la fonction `format_quake` après `is_significant` :

```python
def format_quake(feature: dict) -> str:
    """Format a single earthquake feature as a human-readable string.

    Args:
        feature: A GeoJSON feature dict with 'properties' and 'geometry'.

    Returns:
        A formatted two-line string for terminal display.
    """
    props = feature["properties"]
    coords = feature["geometry"]["coordinates"]
    lon, lat, depth = coords[0], coords[1], coords[2]

    mag = props["mag"]
    place = props["place"]
    time_ms = props["time"]

    # Convert epoch milliseconds to a readable datetime (UTC)
    dt = datetime.fromtimestamp(time_ms / 1000, tz=timezone.utc)
    dt_str = dt.strftime("%Y-%m-%d %H:%M UTC")

    return (
        f"M{mag:.1f} | {dt_str} | {place}\n"
        f"       depth: {depth:.0f} km | lon: {lon:.2f} lat: {lat:.2f}"
    )
```

Puis remplace le bloc de test pour ajouter le tri et un premier affichage :

```python
# --- Quick test: sort + display ---
quakes = load_quakes("data/usgs-week.json")
min_mag = 4.0

nearby_significant = []
for quake in quakes:
    props = quake["properties"]
    coords = quake["geometry"]["coordinates"]
    lon, lat = coords[0], coords[1]
    if is_near_guadeloupe(lon, lat) and is_significant(props.get("mag"), min_mag):
        nearby_significant.append(quake)

# Sort most recent first
sorted_quakes = sorted(
    nearby_significant,
    key=lambda q: q["properties"]["time"],
    reverse=True,
)

for quake in sorted_quakes:
    print(f"  {format_quake(quake)}")
    print()
```

Lance :

```bash
uv run python scripts/quake_report.py
```

**Sortie attendue :**

```
  M4.9 | 2026-06-03 07:14 UTC | 8 km SE of Capesterre-Belle-Eau, Guadeloupe
       depth: 10 km | lon: -61.51 lat: 15.92

  M5.1 | 2026-06-02 19:55 UTC | 18 km WNW of Portsmouth, Dominica
       depth: 28 km | lon: -61.63 lat: 15.60

  M4.2 | 2026-06-02 04:37 UTC | 22 km SW of Basse-Terre, Guadeloupe
       depth: 45 km | lon: -61.79 lat: 15.87

  M4.6 | 2026-05-30 06:29 UTC | 31 km S of Basse-Terre, Guadeloupe
       depth: 38 km | lon: -61.72 lat: 15.68
```

Le M4.9 de Capesterre — le séisme du WhatsApp — apparaît en premier.

> ✅ **Checkpoint :** Les séismes sont triés du plus récent au plus ancien.
> Le séisme de Capesterre apparaît en tête.

> 💡 **Concept — `sorted()` et `lambda` :**
> `sorted(iterable, key=..., reverse=True)` retourne une **nouvelle liste triée**.
> `key=lambda q: q["properties"]["time"]` est une **fonction anonyme** qui extrait
> la valeur de tri de chaque élément. Ici : « trie chaque `q` selon sa valeur
> `q["properties"]["time"]` ». `reverse=True` inverse l'ordre (plus grand d'abord).
>
> 💡 **Piège — epoch ms vs s :**
> L'USGS exprime le temps en **millisecondes** depuis l'epoch Unix.
> `datetime.fromtimestamp()` attend des **secondes**. Oublier `/ 1000` donne une date
> erronée (~2026+1000 ans). Ce piège est classique avec les APIs modernes.

------

## Étape 7 — Arguments CLI et version finale

**Intention :** Remplacer le bloc de test codé en dur par une vraie interface en ligne de
commande : le chemin du fichier en premier argument, la magnitude minimale en second
(optionnel, défaut 4.0). Puis ajouter l'en-tête d'affichage et le cas « aucun résultat ».

Voici le script final complet `scripts/quake_report.py` :

```python
"""Report significant earthquakes near Guadeloupe from a USGS GeoJSON export."""

import json
import sys
from datetime import datetime, timezone

# --- Geographic bounding box for the Guadeloupe region ---
# Generous box covering Guadeloupe and the immediate arc segment
LON_MIN = -62.0
LON_MAX = -61.0
LAT_MIN = 15.5
LAT_MAX = 16.7


def load_quakes(path: str) -> list[dict]:
    """Load the features list from a USGS GeoJSON file.

    Args:
        path: Path to the GeoJSON file.

    Returns:
        List of GeoJSON feature dicts (one per earthquake).
    """
    with open(path, encoding="utf-8") as f:
        data = json.load(f)
    return data["features"]


def is_near_guadeloupe(lon: float, lat: float) -> bool:
    """Return True if the coordinates fall within the Guadeloupe bounding box.

    GeoJSON coordinates are [longitude, latitude, depth] — longitude first.

    Args:
        lon: Longitude (GeoJSON index 0).
        lat: Latitude (GeoJSON index 1).

    Returns:
        True if the point is within the defined bounding box.
    """
    return LON_MIN <= lon <= LON_MAX and LAT_MIN <= lat <= LAT_MAX


def is_significant(mag: float | None, min_mag: float) -> bool:
    """Return True if the earthquake magnitude meets the threshold.

    Args:
        mag: Earthquake magnitude (may be None for incomplete records).
        min_mag: Minimum magnitude threshold.

    Returns:
        True if mag is not None and >= min_mag.
    """
    if mag is None:
        return False
    return mag >= min_mag


def format_quake(feature: dict) -> str:
    """Format a single earthquake feature as a human-readable string.

    Args:
        feature: A GeoJSON feature dict with 'properties' and 'geometry'.

    Returns:
        A formatted two-line string for terminal display.
    """
    props = feature["properties"]
    coords = feature["geometry"]["coordinates"]
    lon, lat, depth = coords[0], coords[1], coords[2]

    mag = props["mag"]
    place = props["place"]
    time_ms = props["time"]

    # Convert epoch milliseconds to a readable datetime (UTC)
    dt = datetime.fromtimestamp(time_ms / 1000, tz=timezone.utc)
    dt_str = dt.strftime("%Y-%m-%d %H:%M UTC")

    return (
        f"M{mag:.1f} | {dt_str} | {place}\n"
        f"       depth: {depth:.0f} km | lon: {lon:.2f} lat: {lat:.2f}"
    )


def main() -> None:
    """Parse arguments, filter quakes, and print a sorted report."""
    # --- Argument parsing (positional: path + optional min_mag) ---
    if len(sys.argv) < 2:
        print("Usage: uv run python scripts/quake_report.py <path> [min_mag]")
        print("Example: uv run python scripts/quake_report.py data/usgs-week.json 4.0")
        sys.exit(0)

    path = sys.argv[1]
    min_mag = float(sys.argv[2]) if len(sys.argv) >= 3 else 4.0

    # --- Load and filter ---
    quakes = load_quakes(path)

    nearby_significant = []
    for quake in quakes:
        props = quake["properties"]
        coords = quake["geometry"]["coordinates"]
        lon, lat = coords[0], coords[1]

        if is_near_guadeloupe(lon, lat) and is_significant(props.get("mag"), min_mag):
            nearby_significant.append(quake)

    # --- Sort by time descending (most recent first) ---
    sorted_quakes = sorted(
        nearby_significant,
        key=lambda q: q["properties"]["time"],
        reverse=True,
    )

    # --- Display ---
    separator = "=" * 60
    print(separator)
    print(f"  Karukera AP — Earthquake Report")
    print(f"  Source: {path}")
    print(f"  Filter: M >= {min_mag:.1f} | Near Guadeloupe")
    print(separator)

    if not sorted_quakes:
        print(f"\n  No earthquakes found matching the criteria.")
        print(f"  Try lowering the minimum magnitude threshold.\n")
        sys.exit(0)

    print(f"\n  {len(sorted_quakes)} earthquake(s) found — most recent first:\n")
    for quake in sorted_quakes:
        print(f"  {format_quake(quake)}")
        print()


if __name__ == "__main__":
    main()
```

Teste les trois cas :

```bash
# Cas 1 — seuil par défaut
uv run python scripts/quake_report.py data/usgs-week.json 4.0
```

**Sortie attendue :**

```
============================================================
  Karukera AP — Earthquake Report
  Source: data/usgs-week.json
  Filter: M >= 4.0 | Near Guadeloupe
============================================================

  4 earthquake(s) found — most recent first:

  M4.9 | 2026-06-03 07:14 UTC | 8 km SE of Capesterre-Belle-Eau, Guadeloupe
       depth: 10 km | lon: -61.51 lat: 15.92

  M5.1 | 2026-06-02 19:55 UTC | 18 km WNW of Portsmouth, Dominica
       depth: 28 km | lon: -61.63 lat: 15.60

  M4.2 | 2026-06-02 04:37 UTC | 22 km SW of Basse-Terre, Guadeloupe
       depth: 45 km | lon: -61.79 lat: 15.87

  M4.6 | 2026-05-30 06:29 UTC | 31 km S of Basse-Terre, Guadeloupe
       depth: 38 km | lon: -61.72 lat: 15.68

```

```bash
# Cas 2 — aucun résultat → sortie propre
uv run python scripts/quake_report.py data/usgs-week.json 9.9
```

**Sortie attendue :**

```
============================================================
  Karukera AP — Earthquake Report
  Source: data/usgs-week.json
  Filter: M >= 9.9 | Near Guadeloupe
============================================================

  No earthquakes found matching the criteria.
  Try lowering the minimum magnitude threshold.
```

```bash
# Cas 3 — aucun argument
uv run python scripts/quake_report.py
```

**Sortie attendue :**

```
Usage: uv run python scripts/quake_report.py <path> [min_mag]
Example: uv run python scripts/quake_report.py data/usgs-week.json 4.0
```

> ✅ **Checkpoint :** Les trois cas fonctionnent. Le M4.9 de Capesterre est en tête de
> liste. Aucun séisme de Puerto Rico, de Trinidad ou des Lesser Antilles au nord n'apparaît.
> Le seuil haut (9.9) produit un message clair sans erreur Python.

> 💡 **Concept — `if __name__ == "__main__":`**
> Ce bloc garantit que `main()` n'est appelé que quand on exécute le script directement
> (`uv run python scripts/quake_report.py`), pas quand on l'importe depuis un autre module.
> C'est la convention Python pour les scripts ayant une fonction principale.

------

## Étape 8 — Commiter le travail

**Intention :** Sauvegarder le travail dans l'historique Git.

```bash
git add data/usgs-week.json scripts/quake_report.py
git status
```

**Sortie attendue :**

```
On branch main
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   data/usgs-week.json
        new file:   scripts/quake_report.py
```

```bash
git commit -m "feat: add earthquake report script"
```

**Sortie attendue :**

```
[main xxxxxxx] feat: add earthquake report script
 2 files changed, ...
```

> ✅ **Checkpoint :** `git log --oneline` affiche le nouveau commit contenant « earthquake ».

> ⚠️ **Note — pas de tag ici.** Le tag `mission-02-done` est posé dans `validation.md`,
> après avoir vérifié que tous les critères sont au vert. Ne pas anticiper.

L'atelier est terminé. Passe à `validation.md` pour vérifier que tout est en ordre.
