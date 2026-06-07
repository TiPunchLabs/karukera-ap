# Mission 03 — Révision

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

------

## Tiroirs

Les tiroirs sont classés par situation concrète rencontrée dans la mission.
La question est ce que tu rencontres ; le tiroir est le concept Python qui répond.

------

### QUAND ? — Travailler avec des dates et des durées

**COMMENT convertir une chaîne en date ?**

`datetime.strptime(chaine, format)` — « string parse time » :

```python
from datetime import datetime

# Format ISO
dt = datetime.strptime("2026-06-05 08:00", "%Y-%m-%d %H:%M")

# Format français SMGEAG
dt = datetime.strptime("05/06/2026 08h00", "%d/%m/%Y %Hh%M")
```

**COMMENT formater une date en chaîne ?**

`dt.strftime(format)` — l'inverse de `strptime` :

```python
dt = datetime(2026, 6, 5, 9, 0)
print(dt.strftime("%d/%m/%Y %H:%M"))   # → 05/06/2026 09:00
print(dt.strftime("%Y-%m-%d"))          # → 2026-06-05
```

**COMMENT calculer une durée ?**

Soustraire deux `datetime` donne un `timedelta` :

```python
from datetime import datetime, timedelta

debut = datetime(2026, 6, 5, 8, 0)
fin   = datetime(2026, 6, 5, 14, 30)
duree = fin - debut                     # timedelta(seconds=23400)

total_min = int(duree.total_seconds() // 60)   # 390
heures, minutes = divmod(total_min, 60)         # 6, 30
```

**COMMENT créer une durée fixe ?**

```python
from datetime import timedelta

dans_deux_jours = datetime.now() + timedelta(days=2)
dans_une_heure  = datetime.now() + timedelta(hours=1)
```

------

### LESQUELLES ? — Filtrer et transformer des listes

**COMMENT filtrer une liste sans boucle for explicite ?**

Compréhension de liste avec condition :

```python
# Syntaxe complète
[expression for element in iterable if condition]

# Filtrer les coupures non terminées
active = [o for o in outages if o["status"] != "done"]

# Filtrer les coupures en cours (dates)
ongoing = [o for o in active if o["start_dt"] <= now < o["end_dt"]]

# Filtrer les planifiées
planned = [o for o in active if o["start_dt"] > now]
```

**COMMENT construire un nouveau dict depuis une liste ?**

Compréhension de dictionnaire :

```python
# Compter les coupures par commune
counts = {commune: 0 for commune in communes}

# Depuis une liste existante
counts = {}
for o in outages:
    counts[o["commune"]] = counts.get(o["commune"], 0) + 1

# Avec une dict comprehension (plus avancé)
from collections import Counter
counts = dict(Counter(o["commune"] for o in outages))
```

**QUAND utiliser une compréhension vs une boucle `for` ?**

| Situation | Choix recommandé |
|---|---|
| Filtrage simple (une condition) | Compréhension |
| Transformation simple (une expression) | Compréhension |
| Logique complexe (plusieurs `if`, appels imbriqués) | Boucle `for` |
| Effets de bord (print, écriture fichier) | Boucle `for` — jamais dans une compréhension |

------

### DANS QUEL ORDRE ? — Tris multi-critères

**COMMENT trier selon plusieurs critères ?**

La clé de tri est un **tuple** : Python compare les éléments du tuple un par un.

```python
# Trier par commune, puis par heure de début
sorted_rows = sorted(rows, key=lambda r: (r["commune"], r["start_dt"]))

# Trier par commune (A→Z) puis par heure de fin décroissante
sorted_rows = sorted(rows, key=lambda r: (r["commune"], r["end_dt"]), reverse=True)
```

> ⚠️ `reverse=True` inverse **tous** les critères. Pour des ordres mixtes (A→Z sur un
> champ, Z→A sur un autre), utiliser `operator.itemgetter` ou deux passes de tri — technique
> abordée à l'Arc 4.

**COMMENT trier par un champ calculé ?**

```python
# Trier par durée de coupure (plus longues d'abord)
sorted_rows = sorted(
    rows,
    key=lambda r: r["end_dt"] - r["start_dt"],
    reverse=True,
)
```

**Tableau des patterns `sorted()` courants :**

| Besoin | Syntaxe |
|---|---|
| Tri croissant par clé simple | `sorted(lst, key=lambda x: x["key"])` |
| Tri décroissant | `sorted(lst, key=lambda x: x["key"], reverse=True)` |
| Tri multi-critères | `sorted(lst, key=lambda x: (x["a"], x["b"]))` |
| Tri sans modifier la liste originale | `sorted(lst, ...)` (retourne une nouvelle liste) |
| Tri en place (modifie la liste) | `lst.sort(key=...)` |

------

### OÙ ÉCRIRE ? — Écriture de fichiers

**COMMENT écrire un fichier texte ?**

```python
with open("chemin/vers/fichier.txt", "w", encoding="utf-8") as f:
    f.write("contenu du fichier\n")
```

**COMMENT ajouter du contenu à la fin d'un fichier existant ?**

```python
with open("chemin/vers/log.txt", "a", encoding="utf-8") as f:
    f.write(f"[{datetime.now()}] nouvelle ligne\n")
```

**Tableau des modes d'ouverture :**

| Mode | Comportement | Cas d'usage |
|---|---|---|
| `"r"` | Lecture seule. Erreur si le fichier n'existe pas. | Lire une config, un CSV |
| `"w"` | Écriture. **Crée ou écrase** le fichier. | Rapport quotidien (toujours recréé) |
| `"a"` | Ajout en fin. Crée le fichier s'il n'existe pas. | Journal de log (on accumule) |
| `"x"` | Crée uniquement. Erreur si le fichier existe déjà. | Éviter d'écraser accidentellement |

**POURQUOI `with open()` plutôt que `open()` seul ?**

```python
# RISQUÉ — si le script plante entre write() et close(), le fichier reste ouvert
f = open("rapport.txt", "w", encoding="utf-8")
f.write(texte)
f.close()   # peut ne jamais être atteint si une exception se produit avant

# CORRECT — close() est garanti même en cas d'erreur
with open("rapport.txt", "w", encoding="utf-8") as f:
    f.write(texte)
```

**POURQUOI toujours spécifier `encoding="utf-8"` ?**

Sans `encoding`, Python utilise l'encodage par défaut du système — qui varie entre
Windows (CP1252 souvent), macOS et Linux (UTF-8 en général). Un fichier écrit avec `é`
sur macOS peut être illisible sur Windows sans encodage explicite.

------

## Tables de référence rapide

### Codes `strptime` / `strftime` courants

| Code | Signification | Exemple |
|------|--------------|---------|
| `%Y` | Année 4 chiffres | `2026` |
| `%m` | Mois 01–12 | `06` |
| `%d` | Jour 01–31 | `05` |
| `%H` | Heure 00–23 (24h) | `08` |
| `%M` | Minutes 00–59 | `00` |
| `%S` | Secondes 00–59 | `30` |
| `%A` | Nom du jour (locale) | `Friday` |
| `%B` | Nom du mois (locale) | `June` |

### Compréhensions — syntaxe complète

```python
# Liste filtrée
[expr for x in iterable if cond]

# Liste transformée
[expr(x) for x in iterable]

# Dict comprehension
{key_expr: val_expr for x in iterable if cond}

# Set comprehension
{expr for x in iterable}
```

### `timedelta` — attributs et méthodes utiles

```python
d = timedelta(days=1, hours=6, minutes=30)
d.days          # 1
d.seconds       # 23400  (heure+minutes, pas les jours)
d.total_seconds()  # 108600.0  (total en secondes)
```

------

## Pièges classiques

### Comparer des dates sous forme de chaîne

```python
# FAUX — tri lexicographique, pas chronologique
"10/06/2026" < "02/06/2026"   # False — OK par accident
"2/06/2026"  < "10/06/2026"   # True  — FAUX : "2" > "1"

# CORRECT — parse d'abord, compare ensuite
d1 = datetime.strptime("10/06/2026 08h00", "%d/%m/%Y %Hh%M")
d2 = datetime.strptime("02/06/2026 08h00", "%d/%m/%Y %Hh%M")
d1 > d2   # True — correct
```

### Oubli du `with` pour l'écriture de fichier

```python
# Si le script plante ici ↓ le fichier ne sera jamais fermé
f = open("rapport.txt", "w")
f.write(build_report(...))   # ← exception possible
f.close()                    # ← jamais atteint

# Avec with : close() garanti dans tous les cas
with open("rapport.txt", "w", encoding="utf-8") as f:
    f.write(build_report(...))
```

### Oubli de `encoding="utf-8"` avec des accents

```python
# Peut produire une UnicodeEncodeError sur certains systèmes
with open("rapport.txt", "w") as f:
    f.write("Réparation fuite à Pointe-à-Pitre")

# Correct
with open("rapport.txt", "w", encoding="utf-8") as f:
    f.write("Réparation fuite à Pointe-à-Pitre")
```

### Compréhension trop complexe → revenir au for

```python
# Illisible — revenir au for
result = [
    f"{o['quartier']} ({format_duration(o['start_dt'], o['end_dt'])})"
    for o in sorted(outages, key=lambda o: o["start_dt"])
    if o["status"] != "done" and o["start_dt"] >= now
]

# Plus lisible avec un for
result = []
for o in sort_outages(filter_active(outages, now)):
    duration = format_duration(o["start_dt"], o["end_dt"])
    result.append(f"{o['quartier']} ({duration})")
```

------

## Glossaire FR → EN

| Français | Anglais (code / doc Python) | Note |
|---|---|---|
| coupure d'eau | water outage | Nom de domaine métier |
| analyse de date | date parsing | Convertir une chaîne en `datetime` |
| formatage de date | date formatting | Convertir un `datetime` en chaîne |
| horodatage | timestamp | Représentation d'un instant précis |
| durée | duration | Représentée par `timedelta` |
| delta de temps | timedelta | `datetime - datetime` → `timedelta` |
| compréhension de liste | list comprehension | `[x for x in ... if ...]` |
| compréhension de dict | dict comprehension | `{k: v for k, v in ...}` |
| filtrage | filtering | Conserver les éléments satisfaisant une condition |
| tri multi-critères | multi-key sort | Clé de tri = tuple |
| écriture de fichier | file writing | `open(..., "w")` |
| gestionnaire de contexte | context manager | `with` garantit la fermeture |
| mode d'ouverture | file mode | `"r"`, `"w"`, `"a"`, `"x"` |
| encodage | encoding | `utf-8` recommandé pour les fichiers texte |
