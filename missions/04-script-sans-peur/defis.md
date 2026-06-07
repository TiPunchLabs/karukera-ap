# Mission 04 — Défis

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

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

## Défi 1 — Appliquer le même traitement à un autre script (25 min)

**Situation :** Marco vient de voir la version durcie de `water_report.py`. Il te demande
d'appliquer le même traitement à `scripts/quake_report.py` (le script de la mission 02)
— sans le guide, sans regarder ce qu'on a fait pour le rapport d'eau.

**Point de départ :** le script `scripts/quake_report.py` tel qu'il existe dans ton repo.

**Travail à faire — sans guide, sans atelier :**

1. Remplace `sys.argv` par une interface structurée avec `ArgumentParser`. Arguments :
   - un chemin de fichier JSON (positionnel, obligatoire) ;
   - une magnitude minimale (optionnelle, valeur par défaut `4.0`) ;
   - le `--help` doit fonctionner.

2. Attrape les erreurs prévisibles avec des exceptions précises :
   - fichier absent → message clair sur stderr + sortie avec code 1 ;
   - JSON malformé (`json.JSONDecodeError`) → message indiquant que le fichier n'est pas
     un JSON valide + sortie avec code 1 ;
   - magnitude `None` dans les données : ton script doit survivre à un séisme sans
     magnitude (`"mag": null` — ça arrive dans le vrai flux USGS) ; prouve-le avec un
     petit JSON de test dans `tmp_path`, pas avec le fichier fourni (qui n'en contient
     pas) — le script doit ignorer ces séismes silencieusement, sans plantage.

3. Écris **au minimum 2 tests pytest** dans `tests/test_quake_report.py` :
   - un test qui vérifie qu'un fichier absent provoque une `SystemExit` avec code 1 ;
   - un test qui vérifie que le filtre par magnitude fonctionne sur un fichier JSON
     minimal écrit dans `tmp_path`.

4. Ajoute le mécanisme d'import dans `tests/conftest.py` si nécessaire (même approche
   que pour `water_report`).

**Critères de réussite :**

- `uv run pytest -q` : tous les tests passent (les 3 de `water_report` + les 2 nouveaux
  minimum de `quake_report`).
- `uv run python scripts/quake_report.py /inexistant.json 2>&1 | grep -qi "introuvable"` :
  la commande retourne vrai.
- `uv run python scripts/quake_report.py /inexistant.json >/dev/null 2>&1; echo $?` :
  affiche `1`.
- `uv run python scripts/quake_report.py --help | grep -qi usage` : retourne vrai.

**Preuve exigée :** Montre la sortie de ces deux commandes avant de déclarer le défi
réussi :

```bash
uv run pytest -q
uv run python scripts/quake_report.py /inexistant.json
```

La première doit afficher `5 passed` (minimum). La seconde doit afficher un message
d'erreur clair en français, sans traceback Python.

------

## Défi 2 — Sabotage : un test qui échoue (15 min)

**Situation :** Tu reçois ce message dans le canal Slack :

> *Marco : j'ai mis à jour la validation pour coller au dernier export SMGEAG. Applique
> le patch de `setup.md` avant de relancer les tests.*

Tu appliques le bloc de sabotage de `setup.md` § Sabotage défi 2, tu lances les tests
— et l'un d'eux est rouge.

**Mise en place :** applique le bloc de `setup.md` § Sabotage défi 2 sur le fichier
indiqué, **sans lire attentivement ce que le patch change**. Lance directement les tests
et observe le résultat.

**Travail à faire :**

1. Lance les tests :

```bash
uv run pytest -v
```

2. **Copie la ligne d'échec exacte** du rapport pytest (la ligne `FAILED` et la ligne
   `AssertionError`). C'est ta preuve de diagnostic — pas une reformulation.

   > 💡 **Indice dans l'indice :** tu remarqueras que le message d'assertion dit encore
   > « Sainte-Anne should appear » alors que l'assertion vérifie désormais « Le Moule ».
   > Ce décalage message/assertion est lui-même un CLUE : il t'indique *où* regarder
   > pour distinguer ce que le test *prétend* vérifier de ce qu'il *vérifie vraiment*.

3. Analyse : est-ce que le bug est dans le **test** ou dans le **code** ?
   - Si le test vérifie quelque chose qui a changé dans le code → corriger le code.
   - Si le test vérifie quelque chose d'incorrect → corriger le test.

4. Applique la correction sur le bon côté.

5. Relance les tests — ils doivent être tous verts.

**Preuve exigée :** Avant de déclarer le défi réussi, montre **trois éléments** :

1. **La ligne d'échec exacte** du pytest (copie-colle la ligne `AssertionError` ou
   `FAILED`, pas une reformulation).
2. **Ton diagnostic** : bug dans le test ou dans le code ? Pourquoi ?
3. **La sortie finale** après correction :

```bash
uv run pytest -q
```

La sortie doit afficher `3 passed` (ou plus si tu as les tests du défi 1).
