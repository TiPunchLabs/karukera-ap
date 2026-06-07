# Mission 02 — Défis

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

> ⚠️ **Règle livre fermé.** Ces défis se font sans ouvrir l'atelier ni les fichiers de
> la mission. Les **docs officielles Python** sont autorisées
> ([docs.python.org/fr](https://docs.python.org/fr/3/)). L'atelier est interdit.
> L'IA refuse tout indice : si tu lui demandes de l'aide pendant un défi, elle répondra
> « livre fermé — tu connais la règle. »
>
> Chaque défi est **chronométré**. Lance le chrono avant de commencer, note l'heure de fin.
> Le temps dépensé est une information pour toi, pas une sanction.

------

## Défi 1 — Refaire de zéro (25 min)

**Situation :** Marco reçoit un message de Rudy : l'export USGS de la semaine vient
d'être téléchargé. Il te demande de lancer le rapport sur une installation fraîche —
sans aucun accès au code existant.

**Point de départ :**

```bash
mkdir -p /tmp/m02-defi1/data /tmp/m02-defi1/scripts
cp karukera-alertes/data/usgs-week.json /tmp/m02-defi1/data/
```

**Travail à faire :**

Depuis `/tmp/m02-defi1/`, écris un script `scripts/quake_report.py` qui :

1. Lit un fichier GeoJSON passé en premier argument.
2. Prend un seuil de magnitude en second argument (valeur par défaut : 4.0).
3. Affiche un message d'usage si aucun argument n'est fourni — le script ne plante pas.
4. Filtre les séismes par zone géographique proche de la Guadeloupe
   (utilise une boîte englobante de ton choix).
5. Ne retient que les séismes dont la magnitude est supérieure ou égale au seuil.
6. Affiche les résultats triés du plus récent au plus ancien.
7. Affiche un message clair si aucun séisme ne correspond — le script se termine sans
   erreur Python.

Toute la logique doit être découpée en **au moins deux fonctions** en dehors de `main()`.

**Critère de réussite :** Les critères de `validation.md` passent au vert quand les
commandes sont adaptées pour pointer vers `/tmp/m02-defi1/`.

**Preuve exigée :** Montre la sortie des deux commandes suivantes avant de déclarer le
défi réussi :

```bash
python /tmp/m02-defi1/scripts/quake_report.py /tmp/m02-defi1/data/usgs-week.json 4.0
python /tmp/m02-defi1/scripts/quake_report.py /tmp/m02-defi1/data/usgs-week.json 9.9
```

La sortie pour `4.0` doit afficher au moins un séisme avec `M4.` ou `M5.` dans la ligne.
La sortie pour `9.9` doit être un message lisible, sans traceback Python.

------

## Défi 2 — Sabotage : le script plante (15 min)

**Situation :** Rudy a téléchargé un export USGS inhabituel — certains séismes ont une
magnitude non renseignée. Ton script plante au lancement. Élodie attend le rapport.

**Mise en place du sabotage :** applique le bloc de `setup.md` § Sabotage défi 2
sur ta copie de `karukera-alertes/data/usgs-week.json` avant de commencer.

**Travail à faire :**

1. Lance ton script habituel :

```bash
uv run python scripts/quake_report.py data/usgs-week.json 4.0
```

2. Le script plante avec un traceback Python. **Note la ligne exacte du traceback
   qui t'a mis sur la piste.** C'est ta preuve de diagnostic — pas la solution,
   la ligne.

3. Identifie la cause (observe la valeur qui pose problème, sa position dans la
   structure JSON).

4. Choisis et documente ta stratégie de correction :
   - Option A : ignorer les séismes sans magnitude (avec un message d'avertissement).
   - Option B : les traiter comme magnitude 0.0 (ils passeront le filtre uniquement
     avec un seuil de 0.0).

   Lequel tu choisis, et pourquoi ? Note ta réponse — c'est ta preuve de décision.

5. Corrige le script pour que le rapport s'affiche sans traceback, quelle que soit
   la stratégie choisie.

**Preuve exigée :** Avant de déclarer le défi réussi, montre **trois éléments** :

1. **La ligne du traceback** qui t'a mis sur la piste (copie-colle la ligne exacte,
   pas une reformulation).
2. **Ta stratégie documentée** (option A ou B, avec ta justification en une phrase).
3. **La sortie finale** du script corrigé sur le fichier saboté :

```bash
uv run python scripts/quake_report.py data/usgs-week.json 4.0
```

Le script doit se terminer sans erreur Python et afficher les séismes restants.
