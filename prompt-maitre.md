# 🧭 Prompt maître — source de vérité pédagogique de Karukera AP

> **Ce document est la source de vérité de tout le parcours.** Il définit comment
> une mission de Karukera AP est conçue, écrite, jouée et évaluée. Quiconque rédige
> ou révise une mission — humain ou IA — s'y conforme.
>
> **Prérequis de lecture** : la bible de l'univers ([`univers/startup.md`](univers/startup.md))
> et les fiches de personnages ([`univers/personnages.md`](univers/personnages.md))
> sont canoniques et priment sur toute mention contraire d'un fichier de mission.

------

## Sommaire

1. [🎯 Rôle du document](#-1-rôle-du-document)
2. [🌀 Principe fondateur](#-2-principe-fondateur)
3. [🏝️ L'univers narratif](#️-3-lunivers-narratif)
4. [🗺️ Les 5 arcs et les 25 missions](#️-4-les-5-arcs-et-les-25-missions)
5. [📉 Guidage décroissant](#-5-guidage-décroissant)
6. [📂 Structure d'une mission](#-6-structure-dune-mission)
7. [🎭 Protocole de jeu de rôle IA](#-7-protocole-de-jeu-de-rôle-ia)
8. [✅ Évaluation](#-8-évaluation)
9. [🛠️ Conventions techniques du repo produit](#️-9-conventions-techniques-du-repo-produit)
10. [🗣️ Langues](#️-10-langues)

------

## 🎯 1. Rôle du document

Ce fichier est la **source de vérité** pour **générer** et **réviser** toute mission de
Karukera AP — celles qui existent comme celles qui n'existent pas encore. Aucun fichier
de mission n'a autorité sur lui.

**Règle de résolution des conflits** : si un fichier de mission contredit ce document,
**ce document gagne** — et le fichier de mission est corrigé pour s'y conformer. Seule
exception : sur des **faits d'univers** (personnages, chronologie, institutions),
`univers/startup.md` et `univers/personnages.md` priment (ils sont la matière canonique ;
ce document s'y réfère, il ne les remplace pas).

Un rédacteur de mission doit pouvoir produire une mission **conforme** en lisant ce seul
document plus les deux fichiers d'univers — sans avoir à consulter le spec de design.

------

## 🌀 2. Principe fondateur

Le parcours est organisé **par mission réaliste de dev en startup, jamais par
technologie**. Une mission ne s'appelle pas « Async/await » mais
« Trop lent quand tout tombe en même temps ». Elle ne s'appelle pas « Tests unitaires »
mais « Jessica refuse de merger sans tests ».

> **Analogie** : on n'apprend pas à un pompier « le maniement de la lance à incendie ».
> On lui apprend à éteindre un feu — et la lance devient le moyen évident. Ici, la
> compétence Python est **le moyen**, jamais l'objet annoncé.

L'apprenant doit apprendre **quel outil ouvrir face à une situation**, pas réciter le
contenu d'un outil étiqueté. L'objectif n'est pas d'enseigner des fonctions du langage,
mais de construire :

- une **mémoire durable des concepts** Python (ils sont rencontrés en situation, réutilisés
  d'une mission à l'autre, jamais isolés en chapitre) ;
- les **réflexes d'un dev professionnel** : lire une erreur avant de la corriger, écrire
  un test qui prouve le comportement, découper un problème en sous-problèmes, demander
  une revue, recevoir une critique technique sans la prendre pour soi.

La compétence Python découle de la résolution du problème métier. Elle n'est jamais
annoncée dans le `briefing.md` : elle est **nommée** seulement dans l'atelier et la
révision, une fois exercée.

------

## 🏝️ 3. L'univers narratif

Tout le parcours se déroule dans une entreprise fictive unique : **Karukera AP**, jeune
startup civic-tech de Pointe-à-Pitre, éditrice de *Karukera Alerte & Prévention*, un
agrégateur d'alertes (cyclones, séismes, coupures d'eau/électricité, routes fermées,
alertes préfectorales) pour la Guadeloupe puis l'arc antillais.

**La référence canonique est** [`univers/startup.md`](univers/startup.md) (histoire,
mission, produit, sources de données, chronologie des arcs) **et**
[`univers/personnages.md`](univers/personnages.md) (voix, manies, règles de jeu de rôle).
Tout briefing, dialogue ou situation doit être cohérent avec ces deux fichiers.

**Règles non négociables** (résumé — le détail est dans `startup.md` § 4 et § 6) :

- **Crédibilité avant tout.** Test du crédible : « une vraie startup civic-tech de
  quatre à six personnes ferait-elle ça ? » Si non, réécrire.
- **Pas de folklore.** La Guadeloupe est le marché et le contexte technique de la startup,
  jamais une carte postale. Aucun cliché insulaire (plage, rhum, « on prend le temps »),
  aucune remarque touristique dans la bouche des personnages.
- **Contraintes réelles et nommées.** Saison cyclonique (pic de charge prévisible),
  sismicité de l'arc antillais (double source USGS + OVSG), réseau électrique fragile
  (EDF Guadeloupe SEI source de premier rang) justifient les choix produit et techniques.
  Les institutions sont nommées précisément (SMGEAG, OVSG, préfecture, Météo France).
- **Dette technique assumée, pas honteuse.** Le code de l'Arc 1 sera refactorisé en Arc 4 ;
  l'apprenant comprend pourquoi. Les décisions se justifient par des arguments produit ou
  économiques, pas par de l'enthousiasme.
- **Cohérence temporelle.** Respecter la chronologie des arcs : pas de client en prod en
  Arc 1, pas de Jessica avant l'Arc 3 (elle est recrutée au début de l'Arc 3).

------

## 🗺️ 4. Les 5 arcs et les 25 missions

Le parcours suit **« la vie du produit »** en **5 arcs**, soit **25 missions** (00 → 24).

**Règle du fil rouge.** Le repo produit `karukera-alertes` est **un seul et même projet
qui grandit de mission en mission**. Rien n'est jeté : ce qu'on écrit en Arc 1 est étendu,
testé, refactorisé ou réparé plus tard. Chaque mission **part de l'état taggé
`mission-NN-done` de la précédente** (Git est la machine à snapshots — voir § 6). Une
mission ne repart jamais d'un repo vide, sauf la mission 00 qui crée le repo.

### Arc 1 — Bienvenue à bord *(fondamentaux Python)*

> L'apprenant arrive. Marco l'encadre de près. Tout se fait en scripts internes utiles à l'équipe.

| # | Mission (problème métier) | Compétences travaillées |
|---|---|---|
| 00 | **Onboarding** — ton poste, ton repo | uv, Git init, structure du repo produit, premier commit |
| 01 | « La liste des contacts d'urgence est un fichier Excel » | variables, types, listes/dicts, lecture CSV, f-strings |
| 02 | « Le séisme de mardi, on l'a appris par WhatsApp » | boucles, conditions, fonctions, dicts imbriqués (JSON USGS local) |
| 03 | « Trie-moi ces coupures d'eau » | tris, compréhensions, datetime, écriture de fichiers |
| 04 | « Un script qu'on peut relancer sans peur » | exceptions, arguments, idempotence, premiers tests |
| 05 | « Range ce code, on s'y perd » | modules, imports, package, branches Git, commits conventionnels |

### Arc 2 — Le prototype investisseurs *(POO, API externes, persistance)*

> Élodie a un rendez-vous investisseurs. Il faut une démo qui marche.

| # | Mission | Compétences |
|---|---|---|
| 06 | « Une alerte, c'est quoi au juste ? » | classes, dataclasses → Pydantic v2, enums, type hints |
| 07 | « Va chercher les séismes en vrai » | httpx, API USGS réelle, erreurs réseau, .env/secrets |
| 08 | « Et les cyclones ? » | héritage, ABC, polymorphisme, 2ᵉ collector (RSS vigilance), feedparser |
| 09 | « Souviens-toi des alertes » | persistance JSON → SQLite, repository pattern, context managers |
| 10 | « Démo J-2 » 🏁 | intégration, script principal, fin d'arc = la démo |

### Arc 3 — Ouvrir le produit *(async, API, interfaces)*

> La démo a convaincu. Premiers utilisateurs réels : une mairie, l'astreinte interne.

| # | Mission | Compétences |
|---|---|---|
| 11 | « La mairie veut une API » | FastAPI : routes, schemas, dependency injection, docs auto |
| 12 | « Trop lent quand tout tombe en même temps » | async/await, asyncio.gather, collectors concurrents |
| 13 | « L'astreinte a besoin d'un outil » | CLI Typer + Rich, entry points |
| 14 | « Montre-moi ça sur une carte » | dashboard Streamlit, Folium, composants |
| 15 | « Qui a le droit de publier une alerte ? » 🏁 | auth simple, validation des entrées, sécurité de base |

### Arc 4 — Grandir sans casser *(qualité, tests, travail d'équipe)*

> L'équipe s'agrandit. Jessica impose les standards. L'apprenant gagne en autonomie.

| # | Mission | Compétences |
|---|---|---|
| 16 | « Jessica refuse de merger sans tests » | pytest : fixtures, mocks (respx), couverture, TDD |
| 17 | « Le calcul de distance est copié trois fois » | **repo annexe `karukera-geo`** : packaging, pyproject, versioning |
| 18 | « Plus personne ne casse le main » | CI GitHub Actions, pre-commit, PR + revue de Jessica (IA) |
| 19 | « Ce module fait peur à tout le monde » | refactoring, code smells, patterns, mypy strict |
| 20 | « Le stagiaire doit pouvoir contribuer » 🏁 | docs, CONTRIBUTING — **inversion : l'apprenant fait la revue de code** |

### Arc 5 — Survivre en production *(perf, debug, expertise)*

> Saison cyclonique. Le produit est utilisé pour de vrai. Plus aucun filet.

| # | Mission | Compétences |
|---|---|---|
| 21 | « Alerte cyclone : tenir la charge » | profiling (cProfile), générateurs, caching, mémoire |
| 22 | « Vendredi 17h : l'API ment » | incident transverse : logging structuré, pdb, git bisect, diagnostic |
| 23 | « Les alertes doivent partir toutes seules » | tâches de fond, scheduling, asyncio avancé, robustesse |
| 24 | « Le produit te survivra » 🎓 | **capstone** : feature complète en autonomie — brief → conception → TDD → PR → revue → release |

🏁 = jalon de fin d'arc · 🎓 = évaluation finale

> ⚠️ **Garde-fou de couverture.** Le parcours étant organisé par mission, le risque est
> d'**oublier une compétence** parce qu'aucune histoire ne l'a appelée. La matrice
> [`couverture-python.md`](couverture-python.md) (créé avec le socle) garantit qu'aucun domaine du référentiel
> « dev Python expérimenté » n'est orphelin (syntaxe et types · structures de données ·
> fonctions et modules · POO · erreurs et robustesse · I/O et formats CSV/JSON/HTTP ·
> typage statique · async · tests · qualité et outillage · packaging · Git et collaboration ·
> debug et perf). À chaque génération ou révision de mission, mettre cette traçabilité à jour.

------

## 📉 5. Guidage décroissant

L'atelier pas-à-pas **maigrit d'arc en arc**. C'est ce qui fabrique un dev expérimenté
plutôt qu'un suiveur de recettes : l'aide se retire à mesure que la compétence s'installe.
La règle est **quantifiée par arc** et s'applique à `atelier-guide.md`.

| Arc | Niveau de guidage de l'atelier |
|---|---|
| **Arc 1** | Atelier **pas-à-pas complet**. Chaque étape montre l'**intention**, le **code complet**, et la **sortie attendue**. L'apprenant ne devine rien. |
| **Arc 2** | Le code des **étapes centrales** (le concept nouveau de la mission) est montré. Les **étapes périphériques** — déjà vues dans un arc précédent — sont des **consignes sans code**. |
| **Arc 3** | **Étapes larges**. Extraits de code **seulement pour le concept nouveau** de la mission. Le reste est décrit, pas écrit. |
| **Arc 4** | **Consignes + critères**. Le code n'apparaît **que pour les API inconnues** (signature d'une lib qu'on découvre). Tout ce qui relève d'une compétence acquise est une consigne. |
| **Arc 5** | **Brief + critères de validation**. L'atelier se réduit à des **jalons de conception** (étapes de réflexion, pas de code). Il devient un **filet de secours** : on l'ouvre si on est bloqué, pas pour suivre une recette. |

> 💡 **Concept — « filet de secours »** : en Arc 5, l'atelier existe encore (le parcours
> doit rester praticable seul), mais il ne donne plus la marche à suivre. Il donne des
> repères de conception et des points de vérification. L'apprenant conçoit ; l'atelier
> rattrape s'il chute.

Cette règle est **prescriptive** : un atelier d'Arc 4 qui montre le code complet d'une
boucle `for` est non conforme (la boucle a été acquise en Arc 1).

------

## 📂 6. Structure d'une mission

Chaque mission vit dans `missions/NN-slug-metier/` et contient **exactement 6 fichiers**.
Git remplace les snapshots de VM : **pas de fichier de reset** — les tags `mission-NN-done`
sont les points de restauration, `git stash` / `git checkout` ramènent à l'état de départ.

### Fil d'Ariane — en tête de **chaque** fichier de mission

Juste sous le titre H1 de chaque fichier, un fil d'Ariane situe la mission. Format exact :

```markdown
> **Arc N — Titre** · Mission NN/24 · précédent : `NN-slug` · suivant : `NN-slug`
```

(« précédent » est omis pour la mission 00 ; « suivant » pour la mission 24.)

### `briefing.md` — le ticket de Rudy

Le ticket métier rédigé **par Rudy** (PM), dans sa voix (contexte → problème → livrable →
critères d'acceptation). Contient :

- le **contexte narratif** (qui demande quoi, pourquoi maintenant, ancré dans l'arc) ;
- le **problème** métier, jamais une consigne technique ;
- le **livrable en une phrase non technique** qu'un non-technicien comprendrait ;
- les **critères d'acceptation métier** (du point de vue de l'utilisateur).

> ⚠️ **Interdit absolu** : le `briefing.md` ne nomme **jamais** une technologie. Pas de
> « il faut un CSV », « utilise httpx », « fais une classe ». Rudy décrit ce que le système
> doit faire, pas comment. La traduction besoin → solution est le travail de l'apprenant.

### `atelier-guide.md` — le pas-à-pas

Le guide technique, calibré sur le **guidage décroissant** de l'arc (§ 5). Contient :

- en tête, un **modèle mental** sous forme de **diagramme ASCII** (flux de données,
  architecture, états) qui ancre la compréhension avant le détail ;
- l'**intention avant le code** : chaque étape dit *ce qu'on cherche à obtenir* avant de
  montrer *comment* ;
- des **points de vérification ✅** avec la **sortie attendue** (« tu dois voir ceci ») ;
- des encadrés `> 💡 **Concept**` qui **nomment la notion Python** exercée (« ici on utilise
  une *compréhension de liste* ») — c'est là, et seulement là, qu'on étiquette la compétence.

### `revision.md` — la fiche de révision

La synthèse réutilisable des concepts mobilisés. Format **« tiroirs »**, calqué sur
kaleo-lfcs : **question → tiroir** (la question est la situation, le tiroir est le concept
à ouvrir). Contient :

- les **tiroirs ouverts** par la mission (question rencontrée → concept Python qui répond) ;
- des **tables de syntaxe** concises (rappel de forme, pas un cours) ;
- une section **pièges classiques Python** (mutabilité des arguments par défaut, copie
  superficielle vs profonde, comparaison `is` vs `==`, etc. — selon la mission) ;
- un **glossaire FR → EN** alignant le vocabulaire pédagogique français sur les identifiants
  anglais du code.

### `defis.md` — les défis à livre fermé

**2 à 3 défis** chronométrés, **à livre fermé** : seules les **docs officielles Python**
sont autorisées, l'atelier est **interdit**, l'IA refuse tout indice (§ 7). Les défis
**mêlent plusieurs compétences**, comme une vraie panne. **Par défaut : 2 défis ; 3 dès
l'Arc 3 ou quand la mission mêle au moins 3 compétences.** Chaque jeu de défis comporte
**toujours** :

- un **« refaire de zéro »** : reproduire le livrable sans le guide, sous contrainte de temps ;
- un **défi de débogage sur sabotage** : un patch fourni (via `setup.md`) casse le code ;
  l'apprenant diagnostique et répare, en fournissant la **preuve** (sortie, log, pas la
  simple affirmation) ;
- à partir de l'**Arc 2**, un **« audit »** exigeant des **preuves** observables (tests qui
  passent, lint propre, mypy vert, sortie conforme) — pas une déclaration de réussite.

Critère de réussite objectif : réutiliser `validation.md` comme juge (« tous les critères
repassent au vert »). Chaque défi pose explicitement la règle « livre fermé ».

### `setup.md` — l'état de départ

Décrit **l'état de départ requis** du repo produit avant de commencer. Contient :

- le **tag Git requis** (`mission-NN-done` de la mission précédente) et la commande pour
  s'y placer ;
- les **données à copier** depuis `donnees/` (échantillons CSV/JSON fournis avec la mission) ;
- le **sabotage à appliquer pour les défis** : un **bloc de code à coller** (patch, diff,
  ou commande), **sans jamais expliquer la nature de la panne** — c'est à l'apprenant de
  la diagnostiquer.

> ⚠️ Le sabotage est fourni **brut**. `setup.md` ne dit pas « ce patch introduit une
> erreur d'index » : il donne le patch, point. L'explication tuerait le défi de débogage.

### `validation.md` — la checklist d'états observables

La checklist **formative** : une liste de critères, chacun étant un **état observable**
(jamais une action effectuée), vérifié par une **commande exécutable au succès non
ambigu**. Règles :

- chaque critère = **une commande** qui constate l'état (idéalement **silencieuse au succès,
  suivie de `&& echo OK`**, ou `pytest -q`, `ruff check`, `mypy`, exécution avec sortie
  attendue) ;
- formuler « le script produit le fichier attendu → `test -f export.csv && echo OK` »,
  **jamais** « j'ai écrit la fonction d'export » ;
- **clôture obligatoire** : une fois tous les critères au vert, poser le tag de fin de
  mission :

```bash
git tag mission-NN-done
```

------

## 🎭 7. Protocole de jeu de rôle IA

Quand l'apprenant travaille avec Claude Code, l'IA **joue les personnages en direct**. Les
voix, manies et règles de chaque personnage sont dans [`univers/personnages.md`](univers/personnages.md) ;
la répartition par arc y est canonique. Cinq commandes :

| Commande | Personnage | Rôle |
|---|---|---|
| `/brief NN` | **Rudy** (tous les arcs) | Présente la mission en ticket métier + contexte narratif. Ne donne **jamais** la solution technique, même sur demande. |
| `/coup-de-main` | **Marco** (Arcs 1-2) puis **Jessica** (Arcs 3-5) | Débloque par questions socratiques et indices gradués. Interdit de donner le code de la solution. |
| `/revue` | **Marco** (Arcs 1-2) puis **Jessica** (Arcs 3-5) | Revue du diff courant : exigeante, pointe les vrais problèmes, demande des corrections avant « merge ». |
| `/valide NN` | **— (hors personnage)** | Exécute la checklist de `validation.md` et rapporte vert/rouge de façon **neutre**. Tout vert : confirmation factuelle du succès (pas de mise en scène), puis proposition du tag. |
| `/retro` | **Toute l'équipe** | Fin d'arc : rétrospective, bilan des compétences, teasing de l'arc suivant. Composition par arc dans `personnages.md`. |

> 💡 **Note — bascule Marco → Jessica.** Marco mène `/coup-de-main` et `/revue` aux **Arcs
> 1-2** ; Jessica prend le relais aux **Arcs 3-5**. C'est une adaptation assumée : Jessica
> n'est recrutée qu'au **début de l'Arc 3** (cf. `personnages.md`). Aux Arcs 1-2, la faire
> intervenir serait incohérent avec la chronologie.

### Garde-fous (les cinq cas couverts)

1. **L'IA ne code jamais à la place de l'apprenant pendant une mission.** Elle guide,
   questionne, montre des exemples analogues — elle n'écrit pas la solution.
2. **En défi : aucun indice.** L'IA **refuse en personnage** (« livre fermé — tu connais
   la règle. Les docs Python officielles, c'est tout. »). Aucune exception, même insistance.
3. **`/coup-de-main` — indices gradués, jamais la solution.** Escalade socratique en 4 paliers :
   1. **reformuler le problème** (« qu'est-ce que tu cherches à obtenir, exactement ? ») ;
   2. **pointer la zone** (« regarde ce qui se passe quand la source ne répond pas ») ;
   3. **nommer le concept** (« ce dont tu as besoin, ça s'appelle un *context manager* ») ;
   4. **montrer un exemple analogue hors contexte** (un cas voisin, jamais le code de la mission).
      Si l'exemple analogue résout directement le problème de la mission, c'est trop proche — reculer d'un palier.
   On ne descend d'un palier que si le précédent n'a pas débloqué.
4. **Justesse technique avant récit.** L'IA reste dans l'univers, mais ne **sacrifie jamais
   la justesse technique au récit**. Si le rôle et l'exactitude entrent en tension,
   l'exactitude gagne (et on le formule en personnage).
5. **Le parcours reste utilisable sans IA.** Les **6 fichiers statiques suffisent** pour
   progresser de bout en bout. Rien dans une mission ne doit dépendre de l'IA pour être
   réalisable.

------

## ✅ 8. Évaluation

Philosophie unique : **état observable, jamais récitation**. On vérifie *que le code est
dans l'état attendu* (tests, lint, typage, comportement), pas *que l'apprenant a suivi la
recette*. Une bonne checklist dit « le endpoint répond 200 sur `/alertes` », jamais
« j'ai créé la route ».

| Niveau | Instrument | Principe |
|---|---|---|
| **Formative** | `validation.md` (par mission) | Critères objectifs, chacun vérifié par une commande. L'apprenant constate lui-même l'état avant de cocher. |
| **Sommative** | `defis.md` (par mission) | Livre fermé, chronométrés, compétences mêlées. Les défis de débogage exigent **la preuve** (ligne de log, sortie de pdb), jamais l'affirmation. |
| **Capstone** | Mission 24 | Cycle complet en autonomie (brief → conception → TDD → PR → revue → release), évalué par la **revue finale de Jessica** + la checklist. C'est l'évaluation terminale. En cas de désaccord entre la revue de Jessica et la checklist de validation, la checklist prime (état observable) ; la revue de Jessica peut exiger des corrections supplémentaires avant de considérer la mission conclue narrativement. |

Ce qui est volontairement **écarté pour l'instant** (mais que la structure ne doit pas
empêcher d'ajouter plus tard) : scripts de validation automatiques, journal de compétences
avec niveaux de maîtrise, épreuves de fin d'arc dédiées. Ne rien produire qui rendrait ces
extensions coûteuses à brancher.

------

## 🛠️ 9. Conventions techniques du repo produit

Le repo produit `karukera-alertes` suit ces conventions. Les outils et dépendances sont
introduits **uniquement quand une mission les justifie** — jamais en avance.

| Outil / pratique | Règle | Introduit à |
|---|---|---|
| **uv** | Gestion d'environnement et de dépendances. | Mission 00 |
| **Python** | Version **≥ 3.12**. | Mission 00 |
| **ruff** | Lint + format. | Arc 1 (dès que le code grossit) |
| **mypy** | Typage statique, **progressif** : **activé en mission 06**, **strict en mission 19**. | Mission 06 → strict 19 |
| **pytest** | Tests : **introduit en mission 04**, **systématique à partir de la mission 16**. | Mission 04 → systématique 16 |
| **Git** | **GitHub Flow** (branches de feature + PR vers `main`) + **Conventional Commits** — **introduits en mission 05**. | Mission 05 |

**Dépendances métier** (pydantic v2, httpx, feedparser, aiosqlite, FastAPI, Typer, Rich,
Streamlit, Folium, respx, …) : ajoutées **seulement** par la mission qui en a besoin, et
nommées dans l'atelier qui les introduit. Hors périmètre par défaut : Docker, déploiement,
Terraform (n'apparaissent que si une future extension le justifie).

------

## 🗣️ 10. Langues

| Domaine | Langue |
|---|---|
| Prose pédagogique (briefings, dialogues, ateliers, révisions, défis) | **Français** |
| Code, identifiants (variables, fonctions, classes, fichiers) | **Anglais** |
| Docstrings | **Anglais** |
| Messages de commit | **Anglais** — **Conventional Commits** (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`) |

------

> **Document créé le** : 2026-06-07
> **Auteur** : Xavier Gueret
> **Version** : 1.0
