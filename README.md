# 🌀 Karukera AP — Devenir dev Python au sein d'une startup

> **Objectif** : devenir un dev Python expérimenté, capable de travailler en équipe —
> du fondamental (types, fonctions) jusqu'à l'expertise (async, profiling, refactoring,
> revue de code).
>
> **Public** : débutant Python sachant utiliser un terminal, avec des notions de programmation.
>
> **Durée indicative** : 25 missions, réparties en 5 arcs — comptez 3 à 6 heures par mission
> selon l'arc et votre rythme.
>
> **Prérequis** : maîtrise basique du terminal (navigation, exécution de commandes), Git
> installé, Python ≥ 3.12 installé, uv disponible.

------

## Sommaire

1. [Le concept](#le-concept)
2. [L'univers](#lunivers)
3. [L'équipe](#léquipe)
4. [Les 5 arcs](#les-5-arcs)
5. [Structure du dépôt](#structure-du-dépôt)
6. [Comment démarrer](#comment-démarrer)
7. [Les 6 fichiers d'une mission](#les-6-fichiers-dune-mission)
8. [Évaluation](#évaluation)

------

## Le concept

Ce parcours n'est **pas** organisé par technologie. Vous n'apprendrez pas un chapitre
intitulé « Async/await » puis un autre « Bases de données ». À la place, chaque mission
porte le nom d'un **problème réel** vécu au sein d'une startup — et c'est en le résolvant
que vous acquerrez les compétences Python correspondantes.

> 💡 **Note** : une mission ne s'appelle pas « Async/await » mais
> « Trop lent quand tout tombe en même temps ». La compétence Python est le *moyen* de
> résoudre un problème métier crédible, jamais l'objet annoncé.

Le principe fondateur : **par mission métier, jamais par technologie.**

Vous rejoignez l'équipe de **Karukera AP** (la startup derrière *Karukera Alerte & Prévention*) en tant que dev junior. L'équipe vous encadre comme dans
un vrai premier poste. Votre autonomie dans le scénario grandit avec votre compétence
réelle — jusqu'à faire vous-même la revue de code du stagiaire en Arc 4.

------

## L'univers

**Karukera AP** est une jeune startup civic-tech installée à Pointe-à-Pitre. Elle a été
fondée après le passage d'un ouragan qui a révélé le chaos informationnel : alertes
éparpillées entre préfecture, Météo France, EDF, mairies et WhatsApp.

Sa mission : **« Une seule source fiable pour toutes les alertes de Guadeloupe »**.

Son produit phare, **Karukera Alerte & Prévention**, agrège cyclones, séismes, coupures
d'eau/électricité, routes fermées et alertes préfectorales en une interface unifiée.
La Guadeloupe d'abord — puis l'arc antillais (Martinique, Dominique, Sainte-Lucie).

> Pour la bible complète de la startup (histoire, valeurs, stack), voir
> [`univers/startup.md`](univers/startup.md).

------

## L'équipe

Quatre collègues récurrents vous encadrent tout au long du parcours. L'IA les joue en
direct quand vous travaillez avec Claude Code ; leurs voix sont aussi intégrées dans
les fichiers statiques de chaque mission.

| Personnage | Rôle | Fonction pédagogique |
|---|---|---|
| **Élodie** | CEO cofondatrice, ex-sécurité civile | Non-technique. Porte la vision et l'urgence métier. Ses demandes ouvrent les arcs. |
| **Marco** | CTO cofondateur | Mentor principal en Arc 1-2. Assure la revue de code aux Arcs 1-2. Explique le *pourquoi* des choix techniques. |
| **Jessica** | Tech lead / senior dev | Exigeante et bienveillante. Fait les revues de code à partir de l'Arc 3, refuse de merger sans tests. |
| **Rudy** | Product Manager | Rédige le brief de chaque mission en ticket métier. Traduit le besoin, jamais la solution technique. |

> Pour les fiches complètes (voix, manies, règles de jeu de rôle), voir
> [`univers/personnages.md`](univers/personnages.md).

------

## Les 5 arcs

| Arc | Phase | Missions | Fil narratif |
|---|---|---|---|
| **Arc 1 — Bienvenue à bord** | Fondamentaux Python | 00 → 05 (6 missions) | Marco encadre de près. Tout se fait en scripts internes utiles à l'équipe. |
| **Arc 2 — Le prototype investisseurs** | POO, API externes, persistance | 06 → 10 (5 missions) | Élodie a un rendez-vous investisseurs. Il faut une démo qui marche. |
| **Arc 3 — Ouvrir le produit** | Async, API, interfaces | 11 → 15 (5 missions) | La démo a convaincu. Premiers utilisateurs réels : une mairie, l'astreinte interne. |
| **Arc 4 — Grandir sans casser** | Qualité, tests, travail d'équipe | 16 → 20 (5 missions) | L'équipe s'agrandit. Jessica impose les standards. Vous gagnez en autonomie. |
| **Arc 5 — Survivre en production** | Perf, debug, expertise | 21 → 24 (4 missions) | Saison cyclonique. Le produit est utilisé pour de vrai. Plus aucun filet. |

### Détail des missions par arc

**Arc 1 — Bienvenue à bord** *(fondamentaux Python)*

| # | Mission | Compétences |
|---|---|---|
| 00 | **Onboarding** — ton poste, ton repo | uv, Git init, structure du repo produit, premier commit |
| 01 | « La liste des contacts d'urgence est un fichier Excel » | variables, types, listes/dicts, lecture CSV, f-strings |
| 02 | « Le séisme de mardi, on l'a appris par WhatsApp » | boucles, conditions, fonctions, dicts imbriqués |
| 03 | « Trie-moi ces coupures d'eau » | tris, compréhensions, datetime, écriture de fichiers |
| 04 | « Un script qu'on peut relancer sans peur » | exceptions, arguments, idempotence, premiers tests |
| 05 | « Range ce code, on s'y perd » | modules, imports, package, branches Git, commits conventionnels |

**Arc 2 — Le prototype investisseurs** *(POO, API externes, persistance)*

| # | Mission | Compétences |
|---|---|---|
| 06 | « Une alerte, c'est quoi au juste ? » | classes, dataclasses → Pydantic v2, enums, type hints |
| 07 | « Va chercher les séismes en vrai » | httpx, API réelle, erreurs réseau, secrets |
| 08 | « Et les cyclones ? » | héritage, ABC, polymorphisme, 2ᵉ collecteur, feedparser |
| 09 | « Souviens-toi des alertes » | persistance JSON → SQLite, repository pattern, context managers |
| 10 | « Démo J-2 » 🏁 | intégration, script principal — la démo |

**Arc 3 — Ouvrir le produit** *(async, API, interfaces)*

| # | Mission | Compétences |
|---|---|---|
| 11 | « La mairie veut une API » | FastAPI : routes, schemas, dependency injection, docs auto |
| 12 | « Trop lent quand tout tombe en même temps » | async/await, asyncio.gather, collecteurs concurrents |
| 13 | « L'astreinte a besoin d'un outil » | CLI Typer + Rich, entry points |
| 14 | « Montre-moi ça sur une carte » | dashboard Streamlit, Folium, composants |
| 15 | « Qui a le droit de publier une alerte ? » 🏁 | auth simple, validation des entrées, sécurité de base |

**Arc 4 — Grandir sans casser** *(qualité, tests, travail d'équipe)*

| # | Mission | Compétences |
|---|---|---|
| 16 | « Jessica refuse de merger sans tests » | pytest : fixtures, mocks, couverture, TDD |
| 17 | « Le calcul de distance est copié trois fois » | repo annexe `karukera-geo` : packaging, pyproject, versioning |
| 18 | « Plus personne ne casse le main » | CI GitHub Actions, pre-commit, PR + revue de Jessica (IA) |
| 19 | « Ce module fait peur à tout le monde » | refactoring, code smells, patterns, mypy strict |
| 20 | « Le stagiaire doit pouvoir contribuer » 🏁 | docs, CONTRIBUTING — vous faites la revue de code |

**Arc 5 — Survivre en production** *(perf, debug, expertise)*

| # | Mission | Compétences |
|---|---|---|
| 21 | « Alerte cyclone : tenir la charge » | profiling, générateurs, caching, mémoire |
| 22 | « Vendredi 17h : l'API ment » | logging structuré, débogueur, git bisect, diagnostic |
| 23 | « Les alertes doivent partir toutes seules » | tâches de fond, scheduling, asyncio avancé, robustesse |
| 24 | « Le produit te survivra » 🎓 | **capstone** : feature complète en autonomie — brief → conception → TDD → PR → revue → release |

🏁 = jalon de fin d'arc · 🎓 = évaluation finale

------

## Structure du dépôt

Ce dépôt, `karukera-ap`, contient la **documentation pédagogique** — le *quoi-faire*.
Il est distinct du dépôt produit `karukera-alertes` — le *où-faire* — que vous créerez
vous-même à l'onboarding.

> On lit le dossier d'une mission dans ce dépôt, on code dans le dépôt produit
> `karukera-alertes`.

```
karukera-ap/                          ← ce dépôt (le quoi-faire)
├── README.md                          # concept, comment démarrer
├── prompt-maitre.md                   # source de vérité pédagogique
├── couverture-python.md               # matrice compétences ↔ missions
├── univers/
│   ├── startup.md                     # bible de Karukera AP
│   └── personnages.md                 # fiches des collègues IA
├── missions/
│   ├── 00-onboarding/
│   └── NN-slug-metier/                # 6 fichiers par mission
└── .claude/
    ├── CLAUDE.md                      # instructions de jeu de rôle
    └── commands/                      # /brief, /coup-de-main, /revue, /valide, /retro

karukera-alertes/                      ← créé par vous en mission 00 (le où-faire)
└── (grandit de mission en mission)
```

------

## Comment démarrer

**1. Ouvrir la première mission**

Rendez-vous dans [`missions/00-onboarding/briefing.md`](missions/00-onboarding/briefing.md).
Ce fichier contient le ticket d'onboarding de Rudy — tout ce qu'il faut pour créer votre
dépôt produit `karukera-alertes` et prendre vos marques dans l'équipe.

**2. Mode avec IA (recommandé)**

Lancez Claude Code dans ce dépôt (`karukera-ap`), puis tapez `/brief 00`. Rudy vous
accueille et lance la mission. Les personnages de l'équipe sont disponibles tout au long
du parcours via les commandes `/brief`, `/coup-de-main`, `/revue`, `/valide` et `/retro`.

**3. Mode sans IA**

Les 6 fichiers statiques de chaque mission suffisent pour progresser sans IA. Commencez
par `briefing.md`, appliquez l'état de départ décrit dans `setup.md`, suivez
`atelier-guide.md`, vérifiez avec `validation.md`. Une fois tous les critères au vert,
posez le tag `mission-NN-done` dans le dépôt produit.

> 💡 **Note** : les deux modes coexistent — vous pouvez alterner selon vos préférences ou
> la disponibilité de votre connexion.

------

## Les 6 fichiers d'une mission

Chaque dossier `missions/NN-slug-metier/` contient exactement 6 fichiers :

| Fichier | Rôle |
|---|---|
| `briefing.md` | Ticket de Rudy : problème métier, livrable en une phrase non technique. Fil d'Ariane (arc, mission précédente / suivante). |
| `atelier-guide.md` | Pas-à-pas : modèle mental (diagramme), intention avant code, points de vérification ✅. Maigrit d'arc en arc (volontaire : montée en autonomie). |
| `revision.md` | Les « tiroirs » ouverts par la mission : tables de syntaxe, pièges classiques Python, glossaire. |
| `defis.md` | Défis à livre fermé, chronométrés : refaire de zéro, déboguer un sabotage (patch fourni), audit de Jessica avec preuves. |
| `setup.md` | État de départ requis du repo produit (tag de la mission précédente, données fournies, sabotage à appliquer pour les défis). |
| `validation.md` | Checklist d'états observables : chaque critère vérifiable par une commande (pytest, ruff, mypy, sortie attendue). Tout vert → tag `mission-NN-done`. |

> 💡 **Note** : Git est la machine à snapshots — les tags `mission-NN-done` remplacent les
> snapshots de VM. Un simple `git checkout` suffit pour revenir à l'état de départ.

------

## Évaluation

**Formative — par mission** : la checklist `validation.md` liste des critères objectifs,
vérifiables par des commandes (pytest, ruff, mypy, exécution avec sortie attendue).
On vérifie *que le code est dans l'état attendu*, pas *que vous avez suivi la recette*.

**Sommative — défis** : les `defis.md` sont à livre fermé, chronométrés, avec compétences
mêlées. Les défis de débogage exigent une preuve (ligne de log, sortie de pdb), pas
une affirmation.

**Capstone — mission 24** : cycle complet en autonomie — brief → conception → TDD → PR →
revue finale de Jessica → release. C'est l'évaluation terminale du parcours.

------

> **Document créé le** : 2026-06-07
> **Auteur** : Xavier Gueret
> **Version** : 1.0
