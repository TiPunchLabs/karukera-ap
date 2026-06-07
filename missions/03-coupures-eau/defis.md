# Mission 03 — Défis

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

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

**Situation :** Rudy reçoit un message d'une autre mairie : un nouvel export SMGEAG vient
d'arriver pour la semaine prochaine. Il te demande de produire le rapport sur une
installation fraîche — sans aucun accès au code existant.

**Point de départ :**

```bash
mkdir -p /tmp/m03-defi1/data /tmp/m03-defi1/scripts /tmp/m03-defi1/reports
cp karukera-alertes/data/coupures.csv /tmp/m03-defi1/data/
```

**Travail à faire :**

Depuis `/tmp/m03-defi1/`, écris un script `scripts/water_report.py` qui :

1. Prend le chemin d'un fichier CSV en argument.
2. Affiche un message d'usage si aucun argument n'est fourni — le script ne plante pas.
3. Charge les coupures depuis le CSV. Les colonnes sont : `commune`, `quartier`, `start`,
   `end`, `reason`, `status`. Les dates peuvent être dans deux formats différents.
4. Exclut les coupures avec `status == "done"`.
5. Trie les coupures par commune puis par heure de début.
6. Affiche un rapport structuré par commune, avec pour chaque coupure : le quartier,
   les heures de début et de fin, la durée calculée, et le motif.
7. Écrit ce rapport dans un fichier `reports/water-YYYY-MM-DD.txt`.

Toute la logique doit être découpée en **au moins trois fonctions** en dehors de `main()`.

**Critère de réussite :** Les critères de `validation.md` passent au vert quand les
commandes sont adaptées pour pointer vers `/tmp/m03-defi1/`.

**Preuve exigée :** Montre la sortie de ces deux commandes avant de déclarer le défi
réussi :

```bash
python /tmp/m03-defi1/scripts/water_report.py /tmp/m03-defi1/data/coupures.csv
ls /tmp/m03-defi1/reports/
```

La première commande doit afficher un rapport structuré par commune sans traceback.
La seconde doit lister un fichier `water-*.txt`.

------

## Défi 2 — Sabotage : le script plante (15 min)

**Situation :** Rudy te transfère le nouvel export SMGEAG de la semaine. Tu lances le
script pour produire le rapport de Sainte-Anne — il plante sans produire de fichier.
Marco attend le rapport. À toi de trouver pourquoi.

**Mise en place du sabotage :** applique le bloc de `setup.md` § Sabotage défi 2
sur ta copie de `karukera-alertes/data/coupures.csv` avant de commencer.
**Ne lis pas ce bloc attentivement** — donne juste la commande et passe directement à
l'étape de diagnostic.

**Travail à faire :**

1. Lance ton script habituel :

```bash
uv run python scripts/water_report.py data/coupures.csv
```

2. Le script plante avec un traceback Python. **Note la ligne exacte du traceback
   qui t'a mis sur la piste.** C'est ta preuve de diagnostic — pas la solution, la ligne.

3. Identifie la cause : quelle ligne du CSV contient la donnée problématique ?
   Quelle valeur déclenche l'erreur ?

4. Étends `parse_date()` pour gérer ce troisième format en plus des deux existants.

> ⚠️ **Attention :** le nouveau format utilise aussi des tirets — il doit être distingué du format ISO sans `try/except` (regarde où se trouve l'année dans la chaîne).

5. Vérifie que le rapport produit après correction est cohérent — Zevallos doit
   apparaître avec ses bonnes heures.

**Preuve exigée :** Avant de déclarer le défi réussi, montre **trois éléments** :

1. **La ligne du traceback** qui t'a mis sur la piste (copie-colle la ligne exacte,
   pas une reformulation).
2. **La ligne du CSV** qui contenait la donnée problématique (copie-colle la ligne brute).
3. **La sortie finale** du script corrigé sur le fichier saboté :

```bash
uv run python scripts/water_report.py data/coupures.csv
```

Le script doit se terminer sans traceback, produire le fichier rapport, et afficher
Zevallos (Le Moule) dans le rapport avec une heure de début à 08h30.

------

## Bonus hors chrono — résumé par commune (dict comprehension)

Ce bonus n'est pas chronométré. Il n'est **pas obligatoire** pour valider la mission.

**Situation :** Marco aimerait qu'en fin de rapport, une ligne de synthèse indique
combien de coupures actives chaque commune a en ce moment.

**Travail à faire :**

Ajoute à la fin de `build_report()` un bloc de synthèse utilisant une
**compréhension de dictionnaire** :

```python
# Compter les coupures actives par commune
counts = {
    commune: sum(1 for o in outages if o["commune"] == commune)
    for commune in sorted({o["commune"] for o in outages})
}
```

Affiche ce dictionnaire en bas du rapport, formaté proprement. La sortie finale doit
ressembler à :

```
  ── Synthèse ───────────────────────────────────
  Basse-Terre           : 3 coupure(s)
  Capesterre-Belle-Eau  : 3 coupure(s)
  Le Moule              : 3 coupure(s)
  Les Abymes            : 3 coupure(s)
  Petit-Bourg           : 2 coupure(s)
  Pointe-à-Pitre        : 4 coupure(s)
  Sainte-Anne           : 3 coupure(s)
```

> 💡 Observe la **compréhension de set** `{o["commune"] for o in outages}` : les `{}`
> sans `:` créent un **ensemble** (valeurs uniques, sans doublons) — pas un dict.
> `sorted({...})` trie cet ensemble en liste.
