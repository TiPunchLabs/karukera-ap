# Mission 00 — Atelier guidé

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

## Modèle mental

```
   POSTE DE TRAVAIL                         DÉPÔT PRODUIT
   uv  ──── gère Python + dépendances       karukera-alertes/
   git ──── historise chaque étape          ├── README.md
                                            ├── pyproject.toml   (uv init)
   karukera-ap/   ◄── tu lis ici            ├── .gitignore
   karukera-alertes/ ◄── tu codes ici       └── src/karukera_alertes/__init__.py

   Les deux dossiers sont frères :
   ~/projets/
   ├── karukera-ap/        ← le parcours pédagogique
   └── karukera-alertes/   ← le produit que tu construis
```

Les deux outils travaillent ensemble : `uv` s'occupe de Python et des dépendances,
`git` s'occupe de l'historique. Ni l'un ni l'autre ne fait le travail de l'autre.

------

## Étape 1 — Installer uv sur ton poste

**Intention :** Avant de pouvoir gérer des projets Python, il faut un outil capable
d'installer Python lui-même et de gérer les dépendances par projet. `uv` remplace
`pip`, `venv` et `pyenv` en un seul outil, sans conflit entre projets.

**Commandes :**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Recharge ensuite ton shell (ou ouvre un nouveau terminal) :

```bash
source ~/.bashrc   # ou source ~/.zshrc selon ton shell
```

Vérifie l'installation :

```bash
uv --version
```

**Sortie attendue :**

```
uv 0.7.x (...)
```

> ✅ **Checkpoint :** La commande `uv --version` affiche un numéro de version commençant
> par `0.7` ou supérieur. Si tu vois `command not found`, recharge ton shell et recommence.

> 💡 **Concept — gestionnaire d'outils Python :** `uv` est écrit en Rust et remplace
> plusieurs outils classiques (`pip`, `virtualenv`, `pyenv`). Il gère à la fois les
> versions de Python et les dépendances du projet. C'est l'outil standard chez Karukera AP.

------

## Étape 2 — Installer Python 3.12 via uv

**Intention :** Plutôt que d'utiliser le Python installé par le système d'exploitation
(qui peut être incompatible ou absent), on installe la version exacte dont nos projets
ont besoin.

**Commandes :**

```bash
uv python install 3.12
```

Vérifie que Python 3.12 est disponible :

```bash
uv run python --version
```

**Sortie attendue :**

```
Python 3.12.x
```

> ✅ **Checkpoint :** La commande affiche `Python 3.12.x`. Si tu vois une version
> inférieure, vérifie que l'installation s'est terminée sans erreur.

> 💡 **Concept — isolation des versions Python :** `uv python install` télécharge et
> installe la version demandée sans toucher au Python système. Chaque projet peut ainsi
> déclarer sa propre version requise dans `pyproject.toml`.

------

## Étape 3 — Créer le dépôt produit

**Intention :** Créer le dossier `karukera-alertes` comme dossier frère de `karukera-ap`,
et l'initialiser comme projet Python avec une structure src. C'est la structure qu'on
utilisera tout au long du parcours.

**Important :** Ce dossier doit être créé au même niveau que `karukera-ap`, pas à
l'intérieur.

```bash
# Remonte au dossier parent de karukera-ap
cd ..

# Crée le dossier et initialise le projet
mkdir karukera-alertes
cd karukera-alertes
uv init --package .
```

**Sortie attendue :**

```
Initialized project `karukera-alertes`
```

Regarde ce que `uv` a généré :

```bash
ls -la
```

**Sortie attendue (contenu du dossier) :**

```
.
├── .python-version
├── README.md
├── pyproject.toml
└── src/
    └── karukera_alertes/
        └── __init__.py
```

Examine le fichier `pyproject.toml` généré :

```bash
cat pyproject.toml
```

**Sortie attendue (approximative) :**

```toml
[project]
name = "karukera-alertes"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.12"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

> ✅ **Checkpoint :** Le dossier `src/karukera_alertes/__init__.py` existe. Le fichier
> `pyproject.toml` mentionne `requires-python = ">=3.12"`.

> 💡 **Concept — src layout :** Le flag `--package` demande à `uv` de créer une
> structure *src layout* — le code source est dans `src/karukera_alertes/` plutôt qu'à
> la racine. Cette convention évite les imports ambigus et sera utile quand on empaquetera
> le projet en Arc 4. `pyproject.toml` est le fichier de configuration standard du projet
> Python moderne (PEP 517/518) : il remplace `setup.py` et `setup.cfg`.

------

## Étape 4 — Initialiser Git

**Intention :** Mettre le dépôt sous contrôle de version pour que chaque modification
soit tracée, réversible et partageable avec l'équipe.

**Commandes :**

```bash
git init -b main
```

**Sortie attendue :**

```
Initialized empty Git repository in /chemin/vers/karukera-alertes/.git/
```

Configure ton identité Git si ce n'est pas encore fait (Git refusera le premier commit
sans ces informations) :

```bash
git config user.name "Ton Prénom Nom"
git config user.email "ton.email@exemple.com"
```

Vérifie l'état initial du dépôt :

```bash
git status
```

**Sortie attendue :**

```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.python-version
	README.md
	pyproject.toml
	src/

nothing added to commit but untracked files present
```

> ✅ **Checkpoint :** `git status` indique `On branch main` et liste les fichiers
> générés par `uv` comme *untracked*.

> 💡 **Concept — dépôt Git :** `git init -b main` crée un dossier `.git/` caché qui
> contient tout l'historique du projet. Le flag `-b main` nomme la branche initiale
> `main` (convention actuelle). Aucun fichier n'est encore versionné : c'est `git add`
> puis `git commit` qui créent le premier instantané.

------

## Étape 5 — Écrire le `.gitignore`

**Intention :** Déclarer explicitement ce qui ne doit jamais entrer dans l'historique Git :
l'environnement virtuel, les caches Python, et surtout les fichiers de secrets.

Crée le fichier `.gitignore` à la racine de `karukera-alertes` :

```bash
cat > .gitignore << 'EOF'
# Python virtual environment (managed by uv)
.venv/

# Python bytecode caches
__pycache__/
*.pyc
*.pyo
*.pyd

# Distribution and packaging
dist/
build/
*.egg-info/

# Environment variables and secrets — NEVER commit these
.env
.env.*
!.env.example

# Editor and OS artifacts
.DS_Store
.idea/
.vscode/
*.swp
EOF
```

Vérifie le contenu :

```bash
cat .gitignore
```

> ✅ **Checkpoint :** Le fichier `.gitignore` existe et contient les lignes `.venv/`,
> `__pycache__/` et `.env`.

> 💡 **Concept — pourquoi `.env` dès le premier jour :** Les clés d'API, tokens et mots
> de passe vivent dans un fichier `.env` local, jamais dans le code. Ce fichier est dans
> `.gitignore` dès maintenant — c'est la règle de Marco, et elle n'a aucune exception.
> Un secret commité dans l'historique Git reste accessible même après suppression, car
> il est dans chaque clone existant. La prévention vaut infiniment mieux que le nettoyage.
> La ligne `!.env.example` autorise explicitement un fichier exemple avec des valeurs
> fictives : c'est ce qu'on commite pour documenter les variables nécessaires sans
> exposer les vraies valeurs.

------

## Étape 6 — Écrire le README du produit

**Intention :** Poser une documentation minimale qui explique à n'importe quel membre de
l'équipe ce que fait ce dépôt et comment démarrer — en 30 secondes.

Remplace le `README.md` généré par `uv` :

```bash
cat > README.md << 'EOF'
# karukera-alertes

Alert aggregation backend for Karukera Alerte & Prévention — a civic-tech product
collecting and normalizing official alerts (cyclones, earthquakes, power outages,
water cuts, road closures, prefectural alerts) for Guadeloupe and the Caribbean arc.

## Requirements

- Python ≥ 3.12
- [uv](https://docs.astral.sh/uv/) for environment and dependency management

## Getting started

```bash
# Clone the repository
git clone <repo-url>
cd karukera-alertes

# Install dependencies and activate the environment
uv sync

# Run the project
uv run python -m karukera_alertes
```

## Project structure

```
src/karukera_alertes/   # main package
pyproject.toml          # project metadata and dependencies
.env.example            # required environment variables (copy to .env and fill in)
```

## Environment variables

Copy `.env.example` to `.env` and fill in the values. Never commit `.env`.
EOF
```

> ✅ **Checkpoint :** Le fichier `README.md` contient le nom du projet, une description
> du produit, et les instructions de démarrage.

> 💡 **Concept — README comme contrat d'équipe :** Un bon README répond à une question
> précise : *« Je viens de cloner ce dépôt — que dois-je faire pour qu'il tourne ? »*
> Ce n'est pas de la documentation exhaustive ; c'est le minimum qui rend le projet
> utilisable par quelqu'un d'autre que son auteur.

------

## Étape 7 — Copier les assets Claude du parcours

**Intention :** Configurer le dépôt produit pour pouvoir utiliser les commandes IA du
parcours (`/brief`, `/revue`, `/coup-de-main`, `/valide`, `/retro`) directement depuis
`karukera-alertes`.

Les assets à copier sont préparés dans le dépôt pédagogique. Les commandes suivantes
supposent que `karukera-ap` et `karukera-alertes` sont dossiers frères.

```bash
cp ../karukera-ap/modeles/claude-produit/CLAUDE.md ./CLAUDE.md
mkdir -p .claude/commands
cp ../karukera-ap/modeles/claude-produit/commands/*.md .claude/commands/
```

Vérifie la structure créée :

```bash
ls CLAUDE.md .claude/commands/
```

**Sortie attendue :**

```
CLAUDE.md
.claude/commands/:
brief.md  coup-de-main.md  retro.md  revue.md  valide.md
```

> ✅ **Checkpoint :** `CLAUDE.md` existe à la racine et le dossier `.claude/commands/`
> contient 5 fichiers `.md`.

------

## Étape 8 — Premier commit

**Intention :** Créer le premier instantané de l'historique du projet : un commit propre
qui marque le point de départ officiel du produit.

Ajoute tous les fichiers à l'index :

```bash
git add pyproject.toml src/ .gitignore README.md .python-version CLAUDE.md .claude/
```

Vérifie ce qui va être commité :

```bash
git status
```

**Sortie attendue :**

```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   .claude/commands/brief.md
	new file:   .claude/commands/coup-de-main.md
	new file:   .claude/commands/retro.md
	new file:   .claude/commands/revue.md
	new file:   .claude/commands/valide.md
	new file:   .gitignore
	new file:   .python-version
	new file:   CLAUDE.md
	new file:   README.md
	new file:   pyproject.toml
	new file:   src/karukera_alertes/__init__.py
```

Crée le commit :

```bash
git commit -m "chore: bootstrap karukera-alertes"
```

**Sortie attendue :**

```
[main (root-commit) xxxxxxx] chore: bootstrap karukera-alertes
 11 files changed, ...
```

> ✅ **Checkpoint :** `git log --oneline` affiche une ligne avec le message
> `chore: bootstrap karukera-alertes`.

> 💡 **Concept — Conventional Commits :** Le message `chore: bootstrap karukera-alertes`
> suit la convention *Conventional Commits* : un **type** (`chore`), deux-points, espace,
> puis une **description courte en anglais à l'impératif**. Les types courants :
> - `feat:` — nouvelle fonctionnalité
> - `fix:` — correction de bug
> - `chore:` — tâche de maintenance (setup, configuration, ménage)
> - `docs:` — documentation uniquement
> - `test:` — ajout ou modification de tests
> - `refactor:` — refactoring sans changement de comportement
>
> Cette convention rend l'historique lisible par les humains *et* par les outils
> (changelogs automatiques, CI). On la suit chez Karukera AP dès le premier commit.

------

## Étape 9 — Poser le tag de fin de mission

**Intention :** Marquer l'état actuel du dépôt avec un tag Git : c'est le point de
restauration que les prochaines missions utiliseront comme état de départ.

```bash
git tag mission-00-done
```

Vérifie :

```bash
git tag
```

**Sortie attendue :**

```
mission-00-done
```

> ✅ **Checkpoint final :** `git tag` affiche `mission-00-done`. L'atelier est terminé.
> Passe à `validation.md` pour vérifier l'ensemble des critères avant de passer à la
> mission suivante.

> 💡 **Concept — tag Git :** Un tag est un pointeur nommé vers un commit précis. À la
> différence d'une branche, il ne bouge pas. Dans ce parcours, chaque `mission-NN-done`
> est un snapshot de l'état du produit à la fin de la mission : il permet de revenir à
> n'importe quel point (`git checkout mission-NN-done`), et les missions suivantes en
> partent toujours depuis le tag de la mission précédente.
