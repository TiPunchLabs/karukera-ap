# Mission 00 — Révision

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

## Tiroirs

Les tiroirs sont classés par situation concrète. La question est ce que tu rencontres ;
le tiroir est le concept qui répond.

------

### Préparer un poste Python professionnel

**Qui gère les versions de Python sur ma machine ?**

`uv` — via `uv python install 3.12`. Il installe la version demandée sans toucher au
Python système. La version utilisée par chaque projet est déclarée dans `.python-version`
(généré par `uv init`).

**Qui gère les dépendances du projet ?**

`uv` également — via `uv add <package>`. Les dépendances sont déclarées dans
`pyproject.toml` et installées dans un environnement virtuel `.venv/` propre au projet.
Chaque projet a son propre environnement, isolé des autres.

**Où vit le code source dans un projet `uv --package` ?**

Dans `src/<nom_du_package>/`. Cette structure (*src layout*) évite les ambiguïtés
d'import et prépare l'empaquetage futur. Le fichier `__init__.py` marque le dossier
comme un package Python importable.

------

### Travailler avec Git

**Où vit l'historique du projet ?**

Dans le dossier caché `.git/` à la racine du dépôt. Il contient la totalité des commits,
des branches et des tags. `git init` le crée ; ne jamais le modifier à la main.

**Comment savoir dans quel état est le dépôt ?**

`git status` — la commande à utiliser avant tout `git add` ou `git commit`. Elle liste
les fichiers modifiés, ceux en attente de commit (index), et ceux non suivis.

**Que contient exactement le prochain commit ?**

`git diff --staged` — montre les différences entre l'index (ce qui sera commité) et le
dernier commit. À utiliser juste avant `git commit` pour vérifier ce qui part.

**Comment voir l'historique ?**

`git log --oneline` — une ligne par commit, format compact. `git log` seul donne le
détail complet (auteur, date, message).

**Qu'est-ce qu'un tag, et en quoi c'est différent d'une branche ?**

Un tag est un pointeur fixe vers un commit précis — il ne bouge jamais. Une branche
avance automatiquement à chaque nouveau commit. Les tags `mission-NN-done` sont les
snapshots du parcours : ils permettent de revenir à l'état exact de fin de chaque mission.

------

### Protéger les secrets

**Qu'est-ce qu'on ne commite JAMAIS ?**

- Les fichiers `.env` contenant des clés d'API, tokens, mots de passe, ou tout identifiant
  donnant accès à un service externe.
- Le dossier `.venv/` (environnement virtuel, lourd, regénérable à la demande).
- Les caches Python (`__pycache__/`, `*.pyc`).

**Pourquoi c'est grave de commiter un secret même « provisoirement » ?**

Parce que Git conserve tout l'historique. Même si on supprime le fichier au commit suivant,
il reste accessible via `git log` dans tous les clones existants. Nettoyer un historique
compromis est long, risqué, et nécessite de révoquer les secrets exposés immédiatement.
La seule vraie protection : ne jamais y mettre le secret.

**Comment documenter les variables d'environnement nécessaires sans exposer les vraies valeurs ?**

Créer un fichier `.env.example` versionné, avec des valeurs fictives ou des descriptions :
```
USGS_API_KEY=your-api-key-here
DATABASE_URL=postgresql://user:password@localhost/karukera
```
Ce fichier sert de documentation vivante des variables requises. Le vrai `.env` reste
local et ignoré par Git.

------

## Tables de référence rapide

### Commandes uv essentielles

| Commande | Usage |
|---|---|
| `uv python install 3.12` | Installe Python 3.12 |
| `uv init --package .` | Initialise un projet Python avec src layout dans le dossier courant |
| `uv add <package>` | Ajoute une dépendance au projet |
| `uv run <commande>` | Exécute une commande dans l'environnement du projet |
| `uv sync` | Synchronise l'environnement avec `pyproject.toml` (après un clone) |
| `uv python list` | Liste les versions Python disponibles |

### Commandes git essentielles

| Commande | Usage |
|---|---|
| `git init -b main` | Initialise un dépôt Git avec `main` comme branche par défaut |
| `git status` | Affiche l'état courant du dépôt |
| `git add <fichier>` | Ajoute un fichier à l'index (prépare le commit) |
| `git commit -m "type: message"` | Crée un commit avec le message donné |
| `git log --oneline` | Affiche l'historique compact |
| `git tag <nom>` | Crée un tag sur le commit courant |
| `git tag` | Liste les tags existants |
| `git diff --staged` | Montre ce qui va être commité |

------

## Piège classique : commiter `.venv/` ou `.env`

**Le scénario :** On fait `git add .` (ou `git add -A`) sans avoir de `.gitignore`. Git
indexe tout ce qu'il trouve — y compris `.venv/` (des centaines de mégaoctets) et `.env`
(secrets exposés). Le commit part. Le push aussi.

**Les deux conséquences :**

1. **`.venv/`** : le dépôt grossit massivement, les clones deviennent lents, et
   l'environnement n'est pas portable (les chemins absolus y sont encodés).
2. **`.env`** : les secrets sont publics dès le premier push, et resteront accessibles
   dans l'historique même après suppression.

**La prévention :** Toujours écrire `.gitignore` *avant* le premier `git add`. Toujours
vérifier `git status` avant `git add`. Ne jamais utiliser `git add .` sans avoir relu
`.gitignore`.

**Le diagnostic :** Si c'est déjà arrivé, `git check-ignore -v .env` indique si le fichier
est bien ignoré. `git ls-files --cached .env` indique s'il est dans l'index. La correction
(sans réécrire l'historique) : `git rm --cached .env` puis commit. La réécriture
d'historique viendra en Arc 4.

------

## Glossaire FR → EN

| Français | Anglais (code / Git) | Note |
|---|---|---|
| dépôt | repository | Le dossier versionné par Git |
| commit | commit | Instantané de l'état du projet |
| étiquette | tag | Pointeur nommé et fixe sur un commit |
| branche | branch | Pointeur qui avance à chaque commit |
| index / zone de transit | staging area / index | Ce qui sera inclus dans le prochain commit |
| fichier ignoré | ignored file | Fichier exclu du versionnement par `.gitignore` |
| paquet | package | Module Python distribuable (`pyproject.toml`) |
| environnement virtuel | virtual environment | Dossier `.venv/` isolant les dépendances du projet |
| dépendance | dependency | Bibliothèque externe requise par le projet |
| point de restauration | restore point / snapshot | Tag de fin de mission (`mission-NN-done`) |
| message de commit | commit message | Description du changement (style Conventional Commits) |
