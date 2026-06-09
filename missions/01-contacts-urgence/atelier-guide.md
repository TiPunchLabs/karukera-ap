# Mission 01 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

## Modèle mental

```
  FICHIER CSV                 MÉMOIRE PYTHON                SORTIE TERMINAL
  contacts.csv                                              
  ┌─────────────────┐         ┌──────────────────────┐      ┌─────────────────────┐
  │ name,org,role,  │  csv.   │ liste de dicts        │      │ Contacts – Sainte-  │
  │ phone,commune   │──────►  │ [                     │─────►│ Anne                │
  │ ...             │ Dict    │   { "name": "...",    │ filtre│                    │
  │ ...25 lignes... │ Reader  │     "phone": "...",   │ par  │ Nadège Cornély      │
  └─────────────────┘         │     "commune": "..." }│ commune│ Mairie Sainte-Anne │
                              │   ...                 │      │ 0590 00 00 09       │
                              │ ]                     │      └─────────────────────┘
                              └──────────────────────┘

  contacts.csv → [lecture csv.DictReader] → liste de dicts en mémoire
               → [filtre commune] → [affichage f-strings formatés]
```

Chaque ligne du CSV devient un **dictionnaire** Python (clés = noms de colonnes).
Toutes les lignes forment une **liste** de ces dictionnaires. On **filtre** cette liste
pour ne garder que la commune demandée, puis on **affiche** le résultat.

------

## Étape 1 — Copier les données dans le repo produit

**Intention :** Le script a besoin du fichier CSV pour fonctionner. On le copie dans un
dossier `data/` à la racine de `karukera-alertes`, qui accueillera tous les fichiers
de données brutes tout au long du parcours.

Depuis le dossier `karukera-alertes/` :

```bash
mkdir -p data scripts
cp ../karukera-ap/missions/01-contacts-urgence/donnees/contacts.csv data/
```

Vérifie que le fichier est bien là :

```bash
ls data/
```

**Sortie attendue :**

```
contacts.csv
```

Jette un œil aux premières lignes pour comprendre la structure :

```bash
head -5 data/contacts.csv
```

**Sortie attendue :**

```
name,organization,role,phone,commune
Sylvie Larose,EDF Guadeloupe SEI,Astreinte réseau,0590 00 00 01,Pointe-à-Pitre
Jean-Claude Montout,EDF Guadeloupe SEI,Responsable incidents,+590 590 00 00 02,Pointe-à-Pitre
Martine Céleste,SMGEAG,Astreinte eau potable,0590000003,Basse-Terre
Franck Darboux,SMGEAG,Ingénieur réseau,0590 00 00 04,Basse-Terre
```

> ✅ **Checkpoint :** `data/contacts.csv` existe et la première ligne affiche bien l'en-tête
> `name,organization,role,phone,commune`.

> 💡 **Concept — variables et types :** La première ligne du CSV s'appelle l'**en-tête** :
> elle donne les noms des colonnes. Les valeurs suivantes sont toutes des **chaînes de
> caractères** (`str` en Python), même les numéros de téléphone — un numéro de téléphone
> ne se calcule pas, donc pas de raison de le traiter comme un nombre.

------

## Étape 2 — Première version : un script qui affiche une bannière

**Intention :** Avant de lire le CSV, on crée le fichier script et on s'assure qu'il
s'exécute. On affiche un simple en-tête pour poser la structure du script et prendre
en main les variables, les f-strings et `print()`.

Crée le fichier `scripts/show_contacts.py` avec ce contenu :

```python
"""Display emergency contacts for a given commune — Karukera AP."""

# Title banner
title = "Karukera AP — Emergency Contacts"
separator = "=" * 50

print(separator)
print(f"  {title}")
print(separator)
```

Lance-le avec `uv run` :

```bash
uv run python scripts/show_contacts.py
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================
```

> ✅ **Checkpoint :** Le script s'exécute sans erreur et affiche la bannière.

> 💡 **Concept — f-strings :** `f"  {title}"` est une **f-string** (chaîne formatée).
> Les accolades `{}` sont remplacées par la valeur de la variable au moment de l'exécution.
> C'est la façon moderne d'insérer des variables dans du texte en Python.
>
> `"=" * 50` répète le caractère `=` cinquante fois — une façon concise de construire
> un séparateur visuel.

------

## Étape 3 — Lire le CSV dans une liste de dictionnaires

**Intention :** Charger tout le fichier CSV en mémoire sous la forme d'une liste de
dictionnaires. Chaque dictionnaire représente une ligne, avec les noms de colonnes comme
clés. On affiche le nombre de contacts trouvés pour vérifier que la lecture s'est bien
passée.

Modifie `scripts/show_contacts.py` pour ajouter la lecture CSV :

```python
"""Display emergency contacts for a given commune — Karukera AP."""

import csv

# Title banner
title = "Karukera AP — Emergency Contacts"
separator = "=" * 50

print(separator)
print(f"  {title}")
print(separator)

# Load all contacts from the CSV file
csv_path = "data/contacts.csv"

with open(csv_path, newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    contacts = list(reader)

print(f"\n{len(contacts)} contacts loaded.")
```

Lance le script :

```bash
uv run python scripts/show_contacts.py
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================

25 contacts loaded.
```

> ✅ **Checkpoint :** Le script affiche `25 contacts loaded.` (le fichier contient 25 lignes
> de données, en-tête non comptée).

> 💡 **Concept — listes et dictionnaires :**
>
> - Une **liste** (`list`) est une séquence ordonnée d'éléments : `[elem1, elem2, ...]`.
>   Ici, chaque élément est un dictionnaire.
> - Un **dictionnaire** (`dict`) est une collection de paires clé-valeur :
>   `{"name": "Sylvie Larose", "phone": "0590 00 00 01", ...}`.
>   On accède à une valeur par sa clé : `contact["name"]`.
> - `csv.DictReader` lit le fichier CSV ligne par ligne et produit automatiquement un
>   dictionnaire par ligne, en utilisant la première ligne (l'en-tête) comme clés.
>
> 💡 **Concept — `with open(...)`** : `open()` ouvre un fichier. Le `with` garantit
> que le fichier sera fermé proprement à la fin du bloc, même si une erreur survient.
> `newline=""` est requis par le module `csv` pour éviter des artefacts sur certains
> systèmes. `encoding="utf-8"` assure la bonne lecture des caractères accentués.

------

## Étape 4 — Filtrer par commune

**Intention :** Ne garder que les contacts de la commune demandée. On commence avec
la commune codée en dur (pour simplifier), puis on gère le cas où la commune n'existe
pas dans la liste.

Modifie `scripts/show_contacts.py` :

```python
"""Display emergency contacts for a given commune — Karukera AP."""

import csv

# Title banner
title = "Karukera AP — Emergency Contacts"
separator = "=" * 50

print(separator)
print(f"  {title}")
print(separator)

# Load all contacts from the CSV file
csv_path = "data/contacts.csv"

with open(csv_path, newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    contacts = list(reader)

# Filter by commune — hardcoded for now
target_commune = "Sainte-Anne"

filtered = [
    c for c in contacts
    if c["commune"].strip().casefold() == target_commune.strip().casefold()
]

if not filtered:
    print(f"\nNo contacts found for commune: {target_commune}")
else:
    print(f"\nContacts for {target_commune} ({len(filtered)} found):\n")
    for contact in filtered:
        print(f"  {contact['name']}")
        print(f"  {contact['organization']} — {contact['role'] or '—'}")
        print(f"  {contact['phone'] or '—'}")
        print()
```

Lance le script :

```bash
uv run python scripts/show_contacts.py
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================

Contacts for Sainte-Anne (4 found):

  Nadège Cornély
  Mairie de Sainte-Anne — Secrétaire générale
  0590 00 00 09

  Louis-Pierre Jabrun
  Mairie de Sainte-Anne — —
  0590 00 00 10

  Nadia Charlery
  EDF Guadeloupe SEI — Chargée communication crise
  0590000021

  Arnaud Lordinot
  Mairie de Sainte-Anne — Responsable technique
  0590 00 00 22

```

> ✅ **Checkpoint :** Le script affiche 4 contacts pour Sainte-Anne. Tu remarques que
> Louis-Pierre Jabrun n'a pas de rôle (`—`) — c'est intentionnel : le CSV d'Élodie a
> des champs manquants. Le `or '—'` gère ce cas proprement.

> 💡 **Concept — conditions et comparaison de chaînes :**
>
> - `.strip()` supprime les espaces en début et fin de chaîne — utile si le CSV contient
>   des espaces parasites autour des valeurs.
> - `.casefold()` normalise la casse pour la comparaison : `"sainte-anne"` et
>   `"Sainte-Anne"` seront considérés identiques. Préférer `.casefold()` à `.lower()`
>   pour les comparaisons car il gère mieux les caractères Unicode.
> - `if not filtered:` — si la liste filtrée est vide, Python évalue `not []` à `True`.
>   C'est une façon pythonique de tester si une liste est vide.
> - `contact['role'] or '—'` — si le champ `role` est une chaîne vide `""`, Python
>   l'évalue comme `False` et retourne `'—'` à la place.

------

## Étape 5 — Affichage en colonnes alignées

**Intention :** L'affichage actuel empile les informations sur plusieurs lignes.
Pour un opérateur pressé, un affichage tabulaire sur une seule ligne par contact est
plus lisible. On utilise les spécificateurs de largeur des f-strings.

Remplace la boucle d'affichage dans `scripts/show_contacts.py` :

```python
"""Display emergency contacts for a given commune — Karukera AP."""

import csv

# Title banner
title = "Karukera AP — Emergency Contacts"
separator = "=" * 50

print(separator)
print(f"  {title}")
print(separator)

# Load all contacts from the CSV file
csv_path = "data/contacts.csv"

with open(csv_path, newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    contacts = list(reader)

# Filter by commune — hardcoded for now
target_commune = "Sainte-Anne"

filtered = [
    c for c in contacts
    if c["commune"].strip().casefold() == target_commune.strip().casefold()
]

if not filtered:
    print(f"\nNo contacts found for commune: {target_commune}")
else:
    print(f"\nContacts for {target_commune} ({len(filtered)} found):\n")
    # Column headers
    print(f"  {'Name':<28} {'Organization':<30} {'Phone':<20}")
    print(f"  {'-'*28} {'-'*30} {'-'*20}")
    for contact in filtered:
        name = contact["name"].strip()
        org = contact["organization"].strip()
        phone = contact["phone"].strip() or "—"
        print(f"  {name:<28} {org:<30} {phone:<20}")
```

Lance le script :

```bash
uv run python scripts/show_contacts.py
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================

Contacts for Sainte-Anne (4 found):

  Name                         Organization                   Phone               
  ---------------------------- ------------------------------ --------------------
  Nadège Cornély               Mairie de Sainte-Anne          0590 00 00 09       
  Louis-Pierre Jabrun          Mairie de Sainte-Anne          0590 00 00 10       
  Nadia Charlery               EDF Guadeloupe SEI             0590000021          
  Arnaud Lordinot              Mairie de Sainte-Anne          0590 00 00 22       
```

> ✅ **Checkpoint :** L'affichage est tabulaire. Les colonnes sont alignées.

> 💡 **Concept — spécificateurs de format f-string :**
> `{valeur:<28}` aligne `valeur` à gauche dans une colonne de 28 caractères.
> `{valeur:>5}` aligne à droite. `{valeur:^10}` centre.
> Ces spécificateurs sont utiles pour tout affichage tabulaire en terminal.

------

## Étape 6 — Lire la commune depuis les arguments

**Intention :** Remplacer la commune codée en dur par un argument passé en ligne de
commande. On utilise `sys.argv`, qui contient la liste des arguments passés au script.
Si aucun argument n'est fourni, on affiche un message d'usage lisible — on ne plante pas.

Voici le script final complet `scripts/show_contacts.py` :

```python
"""Display emergency contacts for a given commune — Karukera AP."""

import csv
import sys

# --- Usage check ---
if len(sys.argv) < 2:
    print("Usage: uv run python scripts/show_contacts.py <commune>")
    print("Example: uv run python scripts/show_contacts.py Sainte-Anne")
    sys.exit(0)

target_commune = sys.argv[1]

# --- Banner ---
title = "Karukera AP — Emergency Contacts"
separator = "=" * 50

print(separator)
print(f"  {title}")
print(separator)

# --- Load contacts ---
csv_path = "data/contacts.csv"

with open(csv_path, newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    contacts = list(reader)

# --- Filter by commune ---
filtered = [
    c for c in contacts
    if c["commune"].strip().casefold() == target_commune.strip().casefold()
]

# --- Display results ---
if not filtered:
    print(f"\nNo contacts found for commune: {target_commune}")
    print("Check the spelling or try another commune name.")
else:
    print(f"\nContacts for {target_commune} ({len(filtered)} found):\n")
    print(f"  {'Name':<28} {'Organization':<30} {'Phone':<20}")
    print(f"  {'-'*28} {'-'*30} {'-'*20}")
    for contact in filtered:
        name = contact["name"].strip()
        org = contact["organization"].strip()
        phone = contact["phone"].strip() or "—"
        print(f"  {name:<28} {org:<30} {phone:<20}")
```

Lance le script avec différents arguments pour tester tous les cas :

```bash
# Cas 1 — commune existante
uv run python scripts/show_contacts.py Sainte-Anne
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================

Contacts for Sainte-Anne (4 found):

  Name                         Organization                   Phone               
  ---------------------------- ------------------------------ --------------------
  Nadège Cornély               Mairie de Sainte-Anne          0590 00 00 09       
  Louis-Pierre Jabrun          Mairie de Sainte-Anne          0590 00 00 10       
  Nadia Charlery               EDF Guadeloupe SEI             0590000021          
  Arnaud Lordinot              Mairie de Sainte-Anne          0590 00 00 22       
```

```bash
# Cas 2 — commune inconnue
uv run python scripts/show_contacts.py GrandBourg
```

**Sortie attendue :**

```
==================================================
  Karukera AP — Emergency Contacts
==================================================

No contacts found for commune: GrandBourg
Check the spelling or try another commune name.
```

```bash
# Cas 3 — aucun argument
uv run python scripts/show_contacts.py
```

**Sortie attendue :**

```
Usage: uv run python scripts/show_contacts.py <commune>
Example: uv run python scripts/show_contacts.py Sainte-Anne
```

> ✅ **Checkpoint :** Les trois cas fonctionnent. La commune inconnue ne provoque pas
> d'erreur Python — le script se termine proprement avec un message clair.

> 💡 **Concept — `sys.argv` :**
> `sys.argv` est une liste contenant le nom du script (`sys.argv[0]`) suivi de tous les
> arguments passés en ligne de commande. `sys.argv[1]` est donc le premier argument.
> Vérifier `len(sys.argv) < 2` avant d'accéder à `sys.argv[1]` évite un `IndexError`.
>
> `sys.exit(0)` termine le script avec un code de retour `0` (succès). Les shells
> interprètent le code de retour : `0` signifie « tout s'est bien passé ».

------

## Étape 7 — Commiter le travail

**Intention :** Sauvegarder l'état du travail dans l'historique Git avec un message de
commit qui dit ce que ce changement apporte.

En Arc 1, on commite directement sur `main` — la gestion des branches de feature est
introduite en mission 05.

```bash
git add data/contacts.csv scripts/show_contacts.py
git status
```

**Sortie attendue :**

```
On branch main
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   data/contacts.csv
        new file:   scripts/show_contacts.py
```

```bash
git commit -m "feat: add emergency contacts viewer"
```

**Sortie attendue :**

```
[main xxxxxxx] feat: add emergency contacts viewer
 2 files changed, ...
```

> ✅ **Checkpoint :** `git log --oneline` affiche au moins deux lignes — le commit initial
> de la mission 00 et ce nouveau commit.

> ⚠️ **Note — pas de tag ici.** Le tag `mission-01-done` est posé dans `validation.md`,
> après avoir vérifié que tous les critères sont au vert. Ne pas anticiper.

L'atelier est terminé. Passe à `validation.md` pour vérifier que tout est en ordre.
