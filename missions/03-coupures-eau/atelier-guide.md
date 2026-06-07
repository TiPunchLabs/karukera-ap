# Mission 03 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

------

## Modèle mental

```
  FICHIER CSV                   MÉMOIRE PYTHON                      FICHIER TEXTE
  coupures.csv
  ┌────────────────────┐        ┌──────────────────────────────┐    ┌─────────────────────┐
  │ commune,quartier,  │        │ liste brute de 34 lignes      │    │ SMGEAG — Rapport    │
  │   start,end,       │ csv.   │ ↓ parse_date() × 2           │    │ ─────────────────── │
  │   reason,status    │ Dict   │ [                             │    │ Commune : Basse-... │
  │                    │ Reader │  { "commune": "Sainte-Anne",  │    │  [EN COURS] ...     │
  │ Sainte-Anne,       │ ─────► │    "start_dt": datetime(...), │─►  │  Début : ...        │
  │  Bel-Air,          │        │    "end_dt":   datetime(...), │    │                     │
  │  2026-06-05 07:00, │        │    "status": "ongoing", … }  │    │ Commune : Le Moule  │
  │  …,ongoing         │        │ ]                             │    │  [PLANIFIÉE] ...    │
  │                    │        │ ↓ filter_active()             │    └─────────────────────┘
  │ Le Moule,Zevallos, │        │   [o for o in … if ≠ "done"] │
  │ 05/06/2026 08h30,… │        │ ↓ sort_outages()             │
  └────────────────────┘        │   sorted(key=(commune,start)) │
                                └──────────────────────────────┘
                                           │
                               with open(…, "w") as f:
                                  f.write(report_text)
```

**Ce que fait chaque étape :**

1. `csv.DictReader` → liste de dicts (révision mission 01)
2. `parse_date()` → deux formats → `datetime` (nouveau : `strptime`)
3. Compréhension de liste → filtrer les coupures `done`
4. `sorted(key=lambda …)` → tri multi-critères par tuple (nouveau)
5. `timedelta` → calculer la durée (nouveau)
6. `with open(…, "w")` → écrire le rapport dans un fichier (nouveau)

------

## Étape 1 — Copier les données dans le repo produit

**Intention :** Placer l'export SMGEAG dans `data/`, comme on l'a fait pour les missions
précédentes.

Depuis le dossier `karukera-alertes/` :

```bash
cp ../karukera-ap/missions/03-coupures-eau/donnees/coupures.csv data/
```

Vérifie :

```bash
ls data/
```

**Sortie attendue :**

```
contacts.csv  coupures.csv  usgs-week.json
```

Ouvre `data/coupures.csv` dans ton éditeur et observe la structure. Deux choses à remarquer :
- La colonne `status` contient trois valeurs : `done`, `ongoing`, `planned`.
- Les colonnes `start` et `end` **ne sont pas dans le même format** selon les lignes — certaines
  utilisent le format ISO (`2026-06-05 08:00`), d'autres le format français du SMGEAG
  (`05/06/2026 08h00`). Ce mélange est délibéré : les agents du SMGEAG saisissent à la main.

> ✅ **Checkpoint :** `data/coupures.csv` existe et tu as observé les deux formats de date.

------

## Étape 2 — Lire le CSV et figer l'horloge

**Intention :** Créer le fichier script et ajouter la constante `REFERENCE_NOW`. Cette
constante fige l'horloge à `2026-06-05 09:00` pour que ton rapport soit identique à celui
de ce guide. Dans la vraie vie, on utiliserait `datetime.now()`.

Crée `scripts/water_report.py` :

```python
"""Generate a water outage report from a SMGEAG CSV export."""

import csv
import sys
from datetime import datetime, timedelta


# ---------------------------------------------------------------------------
# Reference clock (frozen for deterministic output during the atelier).
# In production, replace with: REFERENCE_NOW = datetime.now()
# ---------------------------------------------------------------------------
REFERENCE_NOW = datetime(2026, 6, 5, 9, 0)

# Date formats found in the SMGEAG export
FORMAT_ISO = "%Y-%m-%d %H:%M"      # e.g. 2026-06-05 08:00
FORMAT_FR  = "%d/%m/%Y %Hh%M"      # e.g. 05/06/2026 08h00


def load_outages(path: str) -> list[dict]:
    """Load outages from a CSV file and parse date fields.

    Args:
        path: Path to the CSV file.

    Returns:
        List of outage dicts with parsed 'start_dt' and 'end_dt' fields.
    """
    outages = []
    with open(path, encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            row["start_dt"] = parse_date(row["start"])
            row["end_dt"] = parse_date(row["end"])
            outages.append(row)
    return outages


# --- Quick test ---
outages = load_outages("data/coupures.csv")
print(f"Lignes chargées : {len(outages)}")
print(f"Première : {outages[0]['commune']} / {outages[0]['quartier']}")
print(f"  start_dt = {outages[0]['start_dt']}")
```

> ⚠️ Le script ne compilera pas encore — `parse_date` n'est pas définie. On l'ajoute à
> l'étape suivante. Lis d'abord l'encadré concept.

> 💡 **Concept — `REFERENCE_NOW` :**
> `datetime(2026, 6, 5, 9, 0)` crée un objet `datetime` représentant le 5 juin 2026 à 09h00.
> Figer l'horloge est une décision de conception : le script produit exactement le même rapport
> à chaque exécution pendant l'atelier — tu peux comparer avec la sortie de ce guide. Dans un
> script en production, on utilise `datetime.now()` pour obtenir l'heure courante.
>
> Les **constantes en majuscules** (`FORMAT_ISO`, `FORMAT_FR`) signalent « ne modifie pas
> cette valeur ». C'est une convention Python, pas une contrainte du langage (vu en mission 02).

------

## Étape 3 — Parser les deux formats de date avec `strptime`

**Intention :** Écrire `parse_date()`, la fonction qui convertit une chaîne de caractères
en objet `datetime`. Le SMGEAG mélange deux formats — il faut détecter lequel on a avant
d'appeler `strptime`.

Ajoute `parse_date` **avant** `load_outages` dans le fichier :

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
    """
    if "/" in raw:
        return datetime.strptime(raw.strip(), FORMAT_FR)
    return datetime.strptime(raw.strip(), FORMAT_ISO)
```

Lance le script :

```bash
uv run python scripts/water_report.py
```

**Sortie attendue :**

```
Lignes chargées : 34
Première : Sainte-Anne / Dubedou
  start_dt = 2026-06-02 08:00:00
```

> ✅ **Checkpoint :** 34 lignes chargées. La première est bien Sainte-Anne / Dubedou avec
> une date parsée en objet `datetime`.

> 💡 **Concept — `strptime` (string parse time) :**
> `datetime.strptime(chaine, format)` convertit une chaîne en `datetime` selon un motif.
> Les codes de format :
>
> | Code | Signification | Exemple |
> |------|--------------|---------|
> | `%Y` | Année 4 chiffres | `2026` |
> | `%m` | Mois 01–12 | `06` |
> | `%d` | Jour 01–31 | `05` |
> | `%H` | Heure 00–23 | `08` |
> | `%M` | Minutes 00–59 | `00` |
>
> L'inverse de `strptime` est `strftime` : `dt.strftime("%d/%m/%Y")` formate un `datetime`
> en chaîne.
>
> **Piège — comparer des dates en chaîne :**
> `"2026-06-10" > "2026-06-05"` fonctionne par accident (tri lexicographique).
> `"05/06/2026" > "02/06/2026"` donne `True`… mais `"10/06/2026" > "02/06/2026"` aussi,
> et `"09/06/2026" > "10/06/2026"` donne `False` — parce que "0" < "1". **On ne compare
> jamais des dates sous forme de chaînes.** On les parse en `datetime` d'abord.

------

## Étape 4 — Filtrer avec une compréhension de liste

**Intention :** Éliminer les coupures `done` en une seule ligne, avec une **compréhension
de liste** — la syntaxe Python pour construire une liste filtrée sans boucle `for` explicite.

Ajoute cette fonction après `load_outages` :

```python
def filter_active(outages: list[dict], now: datetime) -> list[dict]:
    """Return outages that are ongoing or planned (exclude finished ones).

    An outage is excluded when its status is 'done'.
    Ongoing:  start_dt <= now < end_dt
    Planned:  start_dt > now

    Args:
        outages: Full list of outage dicts with parsed date fields.
        now:     Reference datetime to determine current state.

    Returns:
        Filtered list containing only ongoing and planned outages.
    """
    return [o for o in outages if o["status"] != "done"]
```

Remplace le bloc de test au bas du fichier :

```python
# --- Quick test ---
outages = load_outages("data/coupures.csv")
print(f"Total : {len(outages)} coupures")

active = filter_active(outages, REFERENCE_NOW)
print(f"En cours / planifiées : {len(active)}")
print(f"Exclues (done) : {len(outages) - len(active)}")

# Show live status computed from dates (compare with the 'status' column)
ongoing = [o for o in active if o["start_dt"] <= REFERENCE_NOW < o["end_dt"]]
planned = [o for o in active if o["start_dt"] > REFERENCE_NOW]
print(f"  → calculé depuis les dates : {len(ongoing)} en cours, {len(planned)} planifiées")
```

Lance :

```bash
uv run python scripts/water_report.py
```

**Sortie attendue :**

```
Total : 34 coupures
En cours / planifiées : 21
Exclues (done) : 13
  → calculé depuis les dates : 8 en cours, 13 planifiées
```

> ✅ **Checkpoint :** 34 lignes totales, 13 exclues (done), 21 actives. Parmi les 21 actives :
> 8 en cours et 13 planifiées selon l'horloge figée à 09h00.

> 💡 **Concept — compréhension de liste :**
>
> ```python
> # Syntaxe complète
> [expression for element in iterable if condition]
>
> # Exemples équivalents :
> active = [o for o in outages if o["status"] != "done"]
>
> # … est exactement équivalent à :
> active = []
> for o in outages:
>     if o["status"] != "done":
>         active.append(o)
> ```
>
> La compréhension est plus concise et plus lisible **quand la logique reste simple**.
> Si la condition devient complexe (plusieurs `and`/`or`, appels imbriqués), reviens
> au `for` explicite — la lisibilité prime toujours sur la concision.
>
> **Compréhension de liste vs `filter()` :**
> Python a aussi une fonction `filter(func, iterable)`. La compréhension est préférée
> dans la communauté Python car elle est plus lisible sans lambda.

------

## Étape 5 — Tri multi-critères avec des tuples

**Intention :** Trier les coupures par commune d'abord, puis par heure de début à l'intérieur
de chaque commune — un **tri multi-critères**. La clé de tri est un **tuple** : Python
compare d'abord le premier élément, puis le second en cas d'égalité.

Ajoute cette fonction :

```python
def sort_outages(outages: list[dict]) -> list[dict]:
    """Sort outages by commune then by start datetime (ascending).

    Args:
        outages: List of outage dicts with 'commune' and 'start_dt' fields.

    Returns:
        A new sorted list.
    """
    return sorted(outages, key=lambda o: (o["commune"], o["start_dt"]))
```

Mets à jour le bloc de test :

```python
# --- Quick test ---
outages = load_outages("data/coupures.csv")
active = filter_active(outages, REFERENCE_NOW)
sorted_active = sort_outages(active)

# Show first few results to verify ordering
for o in sorted_active[:5]:
    print(f"{o['commune']:25}  {o['start_dt'].strftime('%d/%m %H:%M')}  {o['quartier']}")
```

Lance :

```bash
uv run python scripts/water_report.py
```

**Sortie attendue :**

```
Basse-Terre               05/06 08:00  Rivière-des-Pères
Basse-Terre               05/06 10:00  Morne-à-l'Eau
Basse-Terre               05/06 17:00  Rivière-des-Pères
Capesterre-Belle-Eau      05/06 07:30  Routhiers
Capesterre-Belle-Eau      05/06 11:00  Grande-Plaine
```

> ✅ **Checkpoint :** Les cinq premières lignes sont triées par commune (Basse-Terre avant
> Capesterre-Belle-Eau) puis par heure de début (08:00 avant 10:00 avant 17:00).

> 💡 **Concept — tri multi-critères avec tuple :**
>
> ```python
> key=lambda o: (o["commune"], o["start_dt"])
> ```
>
> La clé retourne un **tuple** de deux valeurs. Python trie les tuples
> **élément par élément** : il compare d'abord `o["commune"]` (ordre alphabétique) ;
> si deux communes sont identiques, il compare `o["start_dt"]` (ordre chronologique,
> car `datetime` supporte `<` et `>`).
>
> C'est le pattern universel pour les tris à plusieurs niveaux. On peut en enchaîner
> autant que nécessaire : `(commune, date, quartier)` trierait sur trois critères.

------

## Étape 6 — Calculer les durées et construire le rapport

**Intention :** Calculer la durée de chaque coupure avec `timedelta`, puis assembler le
texte du rapport.

Ajoute les deux fonctions suivantes :

```python
def format_duration(start: datetime, end: datetime) -> str:
    """Format the duration between two datetimes as a human-readable string.

    Args:
        start: Start datetime.
        end:   End datetime.

    Returns:
        Duration as 'Xh Ym' or 'Xh' when minutes are zero.
    """
    delta: timedelta = end - start
    total_minutes = int(delta.total_seconds() // 60)
    hours, minutes = divmod(total_minutes, 60)
    if minutes == 0:
        return f"{hours}h"
    return f"{hours}h {minutes:02d}m"


def build_report(outages: list[dict], now: datetime) -> str:
    """Build the full text report from a sorted, filtered list of outages.

    Args:
        outages: Sorted and filtered list of outage dicts.
        now:     Reference datetime used to label ongoing vs planned.

    Returns:
        A multi-line string ready to be written to a file.
    """
    separator = "=" * 60
    lines: list[str] = []

    lines.append(separator)
    lines.append("  SMGEAG — Rapport des coupures d'eau")
    lines.append(f"  Référence : {now.strftime('%d/%m/%Y %H:%M')}")
    lines.append(f"  Coupures affichées : en cours et à venir ({len(outages)} au total)")
    lines.append(separator)
    lines.append("")

    current_commune = ""
    for o in outages:
        if o["commune"] != current_commune:
            current_commune = o["commune"]
            lines.append(f"  {'─' * 40}")
            lines.append(f"  Commune : {current_commune}")
            lines.append(f"  {'─' * 40}")

        # Determine live status from parsed dates vs reference clock
        if o["start_dt"] <= now < o["end_dt"]:
            label = "EN COURS"
        else:
            label = "PLANIFIÉE"

        duration = format_duration(o["start_dt"], o["end_dt"])
        start_str = o["start_dt"].strftime("%d/%m/%Y %H:%M")
        end_str   = o["end_dt"].strftime("%d/%m/%Y %H:%M")

        lines.append(f"  [{label}] {o['quartier']}")
        lines.append(f"    Début : {start_str}  |  Fin : {end_str}  |  Durée : {duration}")
        lines.append(f"    Motif : {o['reason']}")
        lines.append("")

    lines.append(separator)
    return "\n".join(lines)
```

Remplace le bloc de test :

```python
# --- Quick test ---
outages = load_outages("data/coupures.csv")
active = filter_active(outages, REFERENCE_NOW)
sorted_active = sort_outages(active)
report = build_report(sorted_active, REFERENCE_NOW)
print(report)
```

Lance :

```bash
uv run python scripts/water_report.py
```

Le rapport complet doit s'afficher. Vérifie que :
- Les communes apparaissent dans l'ordre alphabétique
- Sainte-Anne **apparaît** dans le rapport : Bel-Air (EN COURS) et Beauregard + Bel-Air (PLANIFIÉES) y figurent — seuls les quartiers dont **toutes** les coupures sont `done` (Dubedou, Pirogue, Trianon, Douville) sont absents du rapport

> 💡 **Concept — `timedelta` :**
> Soustraire deux `datetime` donne un `timedelta` : `end - start`.
> Un `timedelta` représente une durée, pas une date.
>
> ```python
> from datetime import datetime, timedelta
>
> debut = datetime(2026, 6, 5, 8, 0)
> fin   = datetime(2026, 6, 5, 14, 30)
> duree = fin - debut          # timedelta(seconds=23400)
> print(duree.total_seconds()) # 23400.0
> # Conversion en heures et minutes :
> total_min = int(duree.total_seconds() // 60)   # 390
> heures, minutes = divmod(total_min, 60)         # 6, 30
> ```
>
> On peut aussi **créer** un timedelta : `timedelta(hours=2)`, `timedelta(days=1, hours=6)`.
> `datetime + timedelta` donne un nouveau `datetime` : pratique pour calculer une échéance.

------

## Étape 7 — Écrire le fichier et finaliser le script

**Intention :** Écrire le rapport dans `reports/water-YYYY-MM-DD.txt` avec `with open()`,
puis câbler la fonction `main()` avec les arguments CLI.

D'abord, crée le dossier `reports/` dans le repo produit si ce n'est pas déjà fait :

```bash
mkdir -p reports
```

Voici le script final complet `scripts/water_report.py` :

```python
"""Generate a water outage report from a SMGEAG CSV export."""

import csv
import sys
from datetime import datetime, timedelta


# ---------------------------------------------------------------------------
# Reference clock (frozen for deterministic output during the atelier).
# In production, replace with: REFERENCE_NOW = datetime.now()
# ---------------------------------------------------------------------------
REFERENCE_NOW = datetime(2026, 6, 5, 9, 0)

# Date formats found in the SMGEAG export
FORMAT_ISO = "%Y-%m-%d %H:%M"      # e.g. 2026-06-05 08:00
FORMAT_FR  = "%d/%m/%Y %Hh%M"      # e.g. 05/06/2026 08h00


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
    """
    if "/" in raw:
        return datetime.strptime(raw.strip(), FORMAT_FR)
    return datetime.strptime(raw.strip(), FORMAT_ISO)


def load_outages(path: str) -> list[dict]:
    """Load outages from a CSV file and parse date fields.

    Args:
        path: Path to the CSV file.

    Returns:
        List of outage dicts with parsed 'start_dt' and 'end_dt' fields.
    """
    outages = []
    with open(path, encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            row["start_dt"] = parse_date(row["start"])
            row["end_dt"] = parse_date(row["end"])
            outages.append(row)
    return outages


def filter_active(outages: list[dict], now: datetime) -> list[dict]:
    """Return outages that are ongoing or planned (exclude finished ones).

    An outage is excluded when its status is 'done'.
    Ongoing:  start_dt <= now < end_dt
    Planned:  start_dt > now

    Args:
        outages: Full list of outage dicts with parsed date fields.
        now:     Reference datetime to determine current state.

    Returns:
        Filtered list containing only ongoing and planned outages.
    """
    return [o for o in outages if o["status"] != "done"]


def sort_outages(outages: list[dict]) -> list[dict]:
    """Sort outages by commune then by start datetime (ascending).

    Args:
        outages: List of outage dicts with 'commune' and 'start_dt' fields.

    Returns:
        A new sorted list.
    """
    return sorted(outages, key=lambda o: (o["commune"], o["start_dt"]))


def format_duration(start: datetime, end: datetime) -> str:
    """Format the duration between two datetimes as a human-readable string.

    Args:
        start: Start datetime.
        end:   End datetime.

    Returns:
        Duration as 'Xh Ym' or 'Xh' when minutes are zero.
    """
    delta: timedelta = end - start
    total_minutes = int(delta.total_seconds() // 60)
    hours, minutes = divmod(total_minutes, 60)
    if minutes == 0:
        return f"{hours}h"
    return f"{hours}h {minutes:02d}m"


def build_report(outages: list[dict], now: datetime) -> str:
    """Build the full text report from a sorted, filtered list of outages.

    Args:
        outages: Sorted and filtered list of outage dicts.
        now:     Reference datetime used to label ongoing vs planned.

    Returns:
        A multi-line string ready to be written to a file.
    """
    separator = "=" * 60
    lines: list[str] = []

    lines.append(separator)
    lines.append("  SMGEAG — Rapport des coupures d'eau")
    lines.append(f"  Référence : {now.strftime('%d/%m/%Y %H:%M')}")
    lines.append(f"  Coupures affichées : en cours et à venir ({len(outages)} au total)")
    lines.append(separator)
    lines.append("")

    current_commune = ""
    for o in outages:
        if o["commune"] != current_commune:
            current_commune = o["commune"]
            lines.append(f"  {'─' * 40}")
            lines.append(f"  Commune : {current_commune}")
            lines.append(f"  {'─' * 40}")

        if o["start_dt"] <= now < o["end_dt"]:
            label = "EN COURS"
        else:
            label = "PLANIFIÉE"

        duration = format_duration(o["start_dt"], o["end_dt"])
        start_str = o["start_dt"].strftime("%d/%m/%Y %H:%M")
        end_str   = o["end_dt"].strftime("%d/%m/%Y %H:%M")

        lines.append(f"  [{label}] {o['quartier']}")
        lines.append(f"    Début : {start_str}  |  Fin : {end_str}  |  Durée : {duration}")
        lines.append(f"    Motif : {o['reason']}")
        lines.append("")

    lines.append(separator)
    return "\n".join(lines)


def main() -> None:
    """Parse CLI arguments, filter outages, and write the report."""
    if len(sys.argv) < 2:
        print("Usage: uv run python scripts/water_report.py <path_to_csv>")
        print("Example: uv run python scripts/water_report.py data/coupures.csv")
        sys.exit(0)

    csv_path = sys.argv[1]

    all_outages = load_outages(csv_path)
    active = filter_active(all_outages, REFERENCE_NOW)
    sorted_active = sort_outages(active)
    report_text = build_report(sorted_active, REFERENCE_NOW)

    report_filename = f"reports/water-{REFERENCE_NOW.strftime('%Y-%m-%d')}.txt"
    with open(report_filename, "w", encoding="utf-8") as f:
        f.write(report_text)

    print(report_text)
    print(f"\nRapport écrit dans : {report_filename}")


if __name__ == "__main__":
    main()
```

Lance le script :

```bash
uv run python scripts/water_report.py data/coupures.csv
```

**Sortie attendue :** (tronquée pour la lisibilité — la tienne doit être identique)

```
============================================================
  SMGEAG — Rapport des coupures d'eau
  Référence : 05/06/2026 09:00
  Coupures affichées : en cours et à venir (21 au total)
============================================================

  ────────────────────────────────────────
  Commune : Basse-Terre
  ────────────────────────────────────────
  [EN COURS] Rivière-des-Pères
    Début : 05/06/2026 08:00  |  Fin : 05/06/2026 16:00  |  Durée : 8h
    Motif : casse canalisation

  [PLANIFIÉE] Morne-à-l'Eau
    Début : 05/06/2026 10:00  |  Fin : 05/06/2026 18:00  |  Durée : 8h
    Motif : maintenance réservoir

  [PLANIFIÉE] Rivière-des-Pères
    Début : 05/06/2026 17:00  |  Fin : 06/06/2026 06:00  |  Durée : 13h
    Motif : réparation fuite

  ────────────────────────────────────────
  Commune : Capesterre-Belle-Eau
  ────────────────────────────────────────
  [EN COURS] Routhiers
    Début : 05/06/2026 07:30  |  Fin : 05/06/2026 14:30  |  Durée : 7h
    Motif : maintenance réservoir

  [PLANIFIÉE] Grande-Plaine
    Début : 05/06/2026 11:00  |  Fin : 06/06/2026 11:00  |  Durée : 24h
    Motif : tour d'eau

  [PLANIFIÉE] Routhiers
    Début : 05/06/2026 15:00  |  Fin : 05/06/2026 21:00  |  Durée : 6h
    Motif : casse canalisation

  ────────────────────────────────────────
  Commune : Le Moule
  ────────────────────────────────────────
  [EN COURS] Zevallos
    Début : 05/06/2026 08:30  |  Fin : 05/06/2026 15:00  |  Durée : 6h 30m
    Motif : réparation fuite

  [PLANIFIÉE] Boisvin
    Début : 05/06/2026 09:30  |  Fin : 06/06/2026 09:30  |  Durée : 24h
    Motif : tour d'eau

  [PLANIFIÉE] Zevallos
    Début : 05/06/2026 16:00  |  Fin : 05/06/2026 22:00  |  Durée : 6h
    Motif : maintenance réservoir

  ────────────────────────────────────────
  Commune : Les Abymes
  ────────────────────────────────────────
  [EN COURS] Perrin
    Début : 05/06/2026 06:30  |  Fin : 05/06/2026 12:30  |  Durée : 6h
    Motif : réparation fuite

  [PLANIFIÉE] Boissard
    Début : 05/06/2026 09:30  |  Fin : 06/06/2026 09:30  |  Durée : 24h
    Motif : tour d'eau

  [PLANIFIÉE] Perrin
    Début : 05/06/2026 13:30  |  Fin : 05/06/2026 20:00  |  Durée : 6h 30m
    Motif : casse canalisation

  ────────────────────────────────────────
  Commune : Petit-Bourg
  ────────────────────────────────────────
  [EN COURS] Belle-Plaine
    Début : 05/06/2026 08:00  |  Fin : 05/06/2026 14:00  |  Durée : 6h
    Motif : maintenance réservoir

  [PLANIFIÉE] Belle-Plaine
    Début : 05/06/2026 15:00  |  Fin : 06/06/2026 15:00  |  Durée : 24h
    Motif : tour d'eau

  ────────────────────────────────────────
  Commune : Pointe-à-Pitre
  ────────────────────────────────────────
  [EN COURS] Lauricisque
    Début : 05/06/2026 06:00  |  Fin : 05/06/2026 12:00  |  Durée : 6h
    Motif : casse canalisation

  [EN COURS] Bas-du-Fort
    Début : 05/06/2026 08:00  |  Fin : 06/06/2026 08:00  |  Durée : 24h
    Motif : maintenance réservoir

  [PLANIFIÉE] Henri-IV
    Début : 05/06/2026 10:00  |  Fin : 05/06/2026 16:00  |  Durée : 6h
    Motif : casse canalisation

  [PLANIFIÉE] Lauricisque
    Début : 05/06/2026 13:00  |  Fin : 05/06/2026 20:00  |  Durée : 7h
    Motif : tour d'eau

  ────────────────────────────────────────
  Commune : Sainte-Anne
  ────────────────────────────────────────
  [EN COURS] Bel-Air
    Début : 05/06/2026 07:00  |  Fin : 05/06/2026 13:00  |  Durée : 6h
    Motif : casse canalisation

  [PLANIFIÉE] Beauregard
    Début : 05/06/2026 11:00  |  Fin : 05/06/2026 17:00  |  Durée : 6h
    Motif : maintenance réservoir

  [PLANIFIÉE] Bel-Air
    Début : 05/06/2026 14:00  |  Fin : 05/06/2026 19:00  |  Durée : 5h
    Motif : tour d'eau

============================================================

Rapport écrit dans : reports/water-2026-06-05.txt
```

Vérifie que le fichier a bien été créé :

```bash
ls reports/
```

**Sortie attendue :**

```
water-2026-06-05.txt
```

> ✅ **Checkpoint :** Le rapport s'affiche et le fichier `reports/water-2026-06-05.txt` est
> créé. 21 coupures actives, 7 communes. Les quartiers dont toutes les coupures sont `done`
> (Dubedou, Pirogue, Trianon, Douville) sont absents. Les coupures multi-journées apparaissent
> avec leur durée.

> 💡 **Concept — `with open()` et context manager :**
> ```python
> with open("reports/water-2026-06-05.txt", "w", encoding="utf-8") as f:
>     f.write(report_text)
> ```
> Le mot-clé `with` crée un **context manager**. Il garantit que `f.close()` est appelé
> automatiquement à la fin du bloc — même si une erreur se produit à mi-chemin. Sans `with`,
> un fichier ouvert en écriture peut rester verrouillé si le script plante avant de le fermer.
>
> Modes d'ouverture utiles :
>
> | Mode | Signification |
> |------|--------------|
> | `"r"` | Lecture seule (défaut) |
> | `"w"` | Écriture — crée ou **écrase** le fichier |
> | `"a"` | Ajout en fin de fichier (append) |
>
> `encoding="utf-8"` est toujours recommandé pour les fichiers texte : il garantit que
> les caractères accentués (é, à, ù…) sont bien encodés, quel que soit le système.
>
> **F-string dans le nom de fichier :**
> ```python
> f"reports/water-{REFERENCE_NOW.strftime('%Y-%m-%d')}.txt"
> # → "reports/water-2026-06-05.txt"
> ```
> `strftime` formate un `datetime` en chaîne selon un motif — l'inverse de `strptime`.

------

## Étape 8 — Commiter le travail

**Intention :** Sauvegarder le travail dans l'historique Git.

```bash
git add data/coupures.csv scripts/water_report.py
mkdir -p reports
echo "# Generated reports — not committed" > reports/.gitkeep
git add reports/.gitkeep
git status
```

**Sortie attendue :**

```
On branch main
Changes to be committed:
        new file:   data/coupures.csv
        new file:   scripts/water_report.py
        new file:   reports/.gitkeep
```

```bash
git commit -m "feat: add water outage report"
```

**Sortie attendue :**

```
[main xxxxxxx] feat: add water outage report
 3 files changed, ...
```

> ✅ **Checkpoint :** `git log --oneline` affiche le nouveau commit contenant « water ».

> ⚠️ **Note — pas de tag ici.** Le tag `mission-03-done` est posé dans `validation.md`,
> après avoir vérifié que tous les critères sont au vert.

L'atelier est terminé. Passe à `validation.md` pour vérifier que tout est en ordre.
