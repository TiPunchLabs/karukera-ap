# 🛡️ Matrice de couverture Python

Garde-fou du parcours : chaque domaine du référentiel « dev Python expérimenté » doit être
couvert par **au moins une** mission. À mettre à jour à chaque mission générée ou révisée.

> **Règle de garde-fou.** Toute compétence non couverte déclenche soit l'enrichissement d'une
> mission existante, soit l'ajout d'un défi dédié — pas forcément une nouvelle mission.
> Quand une mission des Arcs 2-5 est finalisée, son auteur ajoute ici une section
> `### Mission NN — titre` avec le même tableau Compétence/Pointeurs que l'Arc 1, pointeurs
> réels inclus (ex. `atelier ét. 2, défi 1`).

------

## 🗺️ Tableau de synthèse — domaines → missions

| Domaine | Missions |
|---|---|
| Syntaxe et types de base | 01, 02, 03 |
| Structures de données (listes, dicts, sets, tuples) | 01, 02, 03, 21 |
| Fonctions et modules | 02, 04, 05, 13, 14 |
| POO (classes, héritage, ABC, dataclasses) | 06, 08, 10, 19 |
| Erreurs et robustesse (exceptions, logging) | 04, 07, 15, 22, 23 |
| I/O et formats (fichiers, CSV, JSON, HTTP) | 01, 02, 03, 07, 09, 11 |
| Typage statique (hints, mypy) | 06, 19 |
| Async (async/await, asyncio) | 12, 23 |
| Tests (pytest, fixtures, mocks, TDD) | 04, 16, 24 |
| Qualité et outillage (uv, ruff, pre-commit, CI) | 00, 05, 18 |
| Packaging et distribution | 05, 13, 17 |
| Git et collaboration (branches, PR, revue) | 00, 05, 18, 20, 24 |
| Debug et performance (pdb, profiling, générateurs) | 21, 22 |

Toutes les missions du parcours figurent au moins une fois dans ce tableau.

------

## 🔎 Détail par mission — Arc 1 (missions 00-05)

Les compétences sont listées mission par mission. Les pointeurs vers les étapes d'atelier et
les défis seront complétés lors de la revue de cohérence finale de l'Arc 1 (Task 14 du plan de
construction — voir `docs/superpowers/plans/2026-06-07-karukera-ap-socle-arc1.md`) — ils
figurent ici sous la forme `*(pointeurs : à compléter en revue finale)*`.

> Pour les Arcs 2-5, voir la règle de garde-fou ci-dessus.

### Mission 00 — Onboarding (ton poste, ton repo)

| Compétence exercée | Pointeurs |
|---|---|
| Installer et utiliser **uv** pour créer un environnement virtuel et gérer les dépendances | *(pointeurs : à compléter en revue finale)* |
| Initialiser un repo Git (`git init`, `.gitignore`, README) | *(pointeurs : à compléter en revue finale)* |
| Structurer un repo produit selon les conventions du projet (répertoires, `pyproject.toml`) | *(pointeurs : à compléter en revue finale)* |
| Créer un premier commit (message Conventional Commits, `git log`) | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Qualité et outillage*, *Git et collaboration*.

### Mission 01 — « La liste des contacts d'urgence est un fichier Excel »

| Compétence exercée | Pointeurs |
|---|---|
| Déclarer des **variables** et manipuler les **types de base** (str, int, float, bool) | *(pointeurs : à compléter en revue finale)* |
| Construire et parcourir des **listes** et des **dicts** | *(pointeurs : à compléter en revue finale)* |
| Lire un fichier **CSV** avec le module `csv` de la bibliothèque standard | *(pointeurs : à compléter en revue finale)* |
| Formater des chaînes avec les **f-strings** | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Syntaxe et types de base*, *Structures de données*,
> *I/O et formats*.

### Mission 02 — « Le séisme de mardi, on l'a appris par WhatsApp »

| Compétence exercée | Pointeurs |
|---|---|
| Écrire des **boucles** (`for`, `while`) et des **conditions** (`if/elif/else`) | *(pointeurs : à compléter en revue finale)* |
| Définir et appeler des **fonctions** (paramètres, valeur de retour, docstring) | *(pointeurs : à compléter en revue finale)* |
| Naviguer dans des **dicts imbriqués** (réponse JSON USGS en local) | *(pointeurs : à compléter en revue finale)* |
| Charger un fichier **JSON** avec le module `json` | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Syntaxe et types de base*, *Structures de données*,
> *Fonctions et modules*, *I/O et formats*.

### Mission 03 — « Trie-moi ces coupures d'eau »

| Compétence exercée | Pointeurs |
|---|---|
| Trier des collections avec `sorted()`, clé de tri (`key=`), ordre inverse | *(pointeurs : à compléter en revue finale)* |
| Écrire des **compréhensions de liste** (et de dict) | *(pointeurs : à compléter en revue finale)* |
| Manipuler des **dates et heures** avec le module `datetime` (parsing, formatage, comparaison) | *(pointeurs : à compléter en revue finale)* |
| Écrire dans un **fichier** (CSV, texte) avec gestion du contexte (`with open(...)`) | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Syntaxe et types de base*, *Structures de données*,
> *I/O et formats*.

### Mission 04 — « Un script qu'on peut relancer sans peur »

| Compétence exercée | Pointeurs |
|---|---|
| Gérer les **exceptions** (`try/except/finally`, exceptions personnalisées, `raise`) | *(pointeurs : à compléter en revue finale)* |
| Passer des **arguments en ligne de commande** (`argparse` ou `sys.argv`) | *(pointeurs : à compléter en revue finale)* |
| Concevoir un script **idempotent** (le relancer ne duplique pas les effets) | *(pointeurs : à compléter en revue finale)* |
| Écrire les **premiers tests** avec `pytest` (cas nominal, cas d'erreur) | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Fonctions et modules*, *Erreurs et robustesse*,
> *Tests*.

### Mission 05 — « Range ce code, on s'y perd »

| Compétence exercée | Pointeurs |
|---|---|
| Découper un fichier monolithique en **modules** Python et gérer les **imports** | *(pointeurs : à compléter en revue finale)* |
| Organiser un **package** (`__init__.py`, structure de répertoires) | *(pointeurs : à compléter en revue finale)* |
| Créer une **branche Git** de feature et ouvrir une PR (GitHub Flow) | *(pointeurs : à compléter en revue finale)* |
| Rédiger des **commits Conventional Commits** (`feat:`, `fix:`, `chore:`, etc.) | *(pointeurs : à compléter en revue finale)* |
| Recevoir une première **revue de code** via `/revue` (Marco) | *(pointeurs : à compléter en revue finale)* |

> Domaines de la matrice haute touchés : *Fonctions et modules*, *Packaging et distribution*,
> *Git et collaboration*, *Qualité et outillage*.

------

## 🧩 Compétences hors langage

Ces compétences transversales ne s'apprennent pas en lisant un chapitre : elles se forgent par
la pratique répétée au fil des missions.

| Compétence | Missions où elle est explicitement exercée |
|---|---|
| **Lecture de traceback** — localiser l'origine d'une erreur avant de corriger | 04, 22 |
| **Lecture de doc officielle** — trouver seul la réponse dans docs.python.org ou la doc d'une lib | défis à livre fermé de toutes les missions (dès 01) |
| **Découpage de problème** — identifier les sous-problèmes avant de coder | 24 (capstone), pratiqué progressivement dès 05 |
| **Revue de code reçue** — lire une critique technique, distinguer le fondamental de l'accessoire, corriger | dès 05 (Marco via `/revue`), 18, 19, 24 |
| **Revue de code donnée** — analyser le code de quelqu'un d'autre, formuler un retour constructif | 20 (inversion : l'apprenant fait la revue du stagiaire) |
| **Estimation** — calibrer le temps nécessaire à une tâche de dev | 24 (capstone : planification autonome) |

------

> **Document créé le** : 2026-06-07
> **Auteur** : Xavier Gueret
> **Version** : 1.0
